## Simple FTP server for windows only
```cpp
/// very simple ftp server by yasio, only support file retrive command
#include "yasio/yasio.hpp"
#include <fstream>
using namespace yasio::inet;

namespace fsutil
{
bool is_dir_exists(std::string_view dir)
{
  WIN32_FILE_ATTRIBUTE_DATA attrs = {0};
  return GetFileAttributesExA(dir.data(), GetFileExInfoStandard, &attrs) &&
         !!(attrs.dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY);
}

bool is_file_exists(std::string_view filename)
{
  WIN32_FILE_ATTRIBUTE_DATA attrs = {0};
  return GetFileAttributesExA(filename.data(), GetFileExInfoStandard, &attrs) &&
         !(attrs.dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY);
}
long long get_file_size(std::string_view path)
{
  if (path.empty())
    return -1;
  WIN32_FILE_ATTRIBUTE_DATA attrs = {0};
  if (GetFileAttributesExA(path.data(), GetFileExInfoStandard, &attrs) &&
      !(attrs.dwFileAttributes & FILE_ATTRIBUTE_DIRECTORY))
    return static_cast<long long>(attrs.nFileSizeHigh) << 32 |
           static_cast<unsigned long long>(attrs.nFileSizeLow);
  return -1;
}
} // namespace fsutil

struct ftp_result
{
  ftp_result() {}
  ftp_result(unsigned code_, const std::string& message_) : code(code_), message(message_) {}
  void set(unsigned code, std::string message)
  {
    this->code    = code;
    this->message = std::move(message);
  }
  unsigned code;
  std::string message;
};

static void append_string(std::vector<char>& pdu, std::string_view strContent)
{
  pdu.insert(pdu.end(), strContent.begin(), strContent.end());
}

class transmit_session : public std::enable_shared_from_this<transmit_session>
{
public:
  static void start_transmit(std::string_view filename,
                             std::function<int(std::vector<char>, std::function<void()>)> send_cb,
                             std::function<void()> complete_cb)
  {
    auto session = std::make_shared<transmit_session>(filename, send_cb, complete_cb);
    session->start();
  }

public:
  transmit_session(std::string_view filename,
                   std::function<int(std::vector<char>, std::function<void()>)>& send_cb,
                   std::function<void()>& complete_cb)
      : send_cb_(std::move(send_cb)), complete_cb_(std::move(complete_cb))
  {
    this->fp_ = fopen(filename.data(), "rb");
  }
  ~transmit_session()
  {
    if (this->fp_)
      fclose(this->fp_);
    printf("the transmit_session: %p destroyed!\n", this);
  }

  void start()
  {
    if (this->fp_)
    {
      handle_write();
    }
  }

  void handle_write()
  {
    auto n = fread(buffer_, 1, YASIO_ARRAYSIZE(buffer_), this->fp_);
    if (n > 0)
    {
      auto self = shared_from_this();
      if (send_cb_(std::vector<char>(buffer_, buffer_ + n),
                   std::bind(&transmit_session::handle_write, self)) < 0)
      {
        complete_cb_();
      }
    }
    else
    { // done
      complete_cb_();
    }
  }

  std::function<int(std::vector<char>, std::function<void()>)> send_cb_;
  std::function<void()> complete_cb_;

  FILE* fp_ = nullptr;
  char buffer_[2 * 1024 * 1024];
};

class ftp_server
{
public:
  void start(u_short port = 21)
  {
    io_hostent hosts[] = {{"0.0.0.0", 21}, {"0.0.0.0", 20525}};
    service.start_service(hosts, _ARRAYSIZE(hosts), [=](event_ptr&& ev) {
      auto thandle = ev->transport();
      switch (ev->kind())
      {
        case YEK_PACKET:
          if (ev->cindex() == 0)
          {
            handle_packet(thandle, std::move(ev->packet()));
          }
          else
          {
            printf("request transfer data");
          }
          break;
        case YEK_CONNECT_RESPONSE:
          if (ev->status() == 0)
          {
            clients.emplace(thandle, 0);
            if (ev->cindex() == 0)
            {
              control_handle = thandle;
              stock_reply(220, "Welcome to FTP of x-studio Pro.");
            }
            else
            {
              this->transmit_handle = thandle;
              process_transmit();
            }
          }
          break;
      }
    });

    service.set_option(YOPT_DEFER_EVENT, 1);
    service.set_option(YOPT_DEFER_HANDLER, 1);
    service.set_option(YOPT_CHANNEL_LFBFD_PARAMS, 0, 16384, -1, 0, 0);
    service.set_option(YOPT_CHANNEL_LFBFD_PARAMS, 1, 16384, -1, 0, 0);
    service.open(0, YCM_TCP_SERVER);
    service.open(1, YCM_TCP_SERVER);
  }

  void process_transmit()
  {
    if (this->transmit_handle != nullptr)
    {
      if (this->status == 1)
      {
        printf("FTP-DATA\n");
        std::vector<char> pdu;
        append_string(pdu,
                      R"(
-rw-rw-r--    1 500      450          1568937340 Jun 29 2020 shwj.mkv
)");
        service.write(this->transmit_handle, pdu, [=](void) { stock_reply(226, "Done."); });
      }
      else if (this->status == 2)
      {
        printf("FTP-DATA\n");
        printf("start transmit at socket.fd=%d\n",
               (int)this->transmit_handle->socket_->native_handle());
        transmit_session::start_transmit(
            R"(D:\dev\x-studio\deps\yasio\build\test\cpptest\shwj.mkv)",
            [=](std::vector<char> buffer, std::function<void()> handler) {
              return service.write(this->transmit_handle, std::move(buffer), std::move(handler));
            },
            [=]() { stock_reply(226, "Done."); });
      }
      else
      {
        printf("The connection established, wait command.\n");
      }
    }
    else
    {
      printf("Got client command ready, wait income connection.\n");
    }
  }

  void handle_packet(transport_handle_t thandle, std::vector<char>&& packet)
  {
    auto it = clients.find(thandle);
    if (it != clients.end())
    {
      std::string msg(packet.data(), packet.size());
      std::istringstream is(msg);
      std::string s;
      getline(is, s);
      process_line(thandle, s);
    }
  }
  inline static std::string& replace(std::string& string, const std::string& replaced_key,
                                     const std::string& replacing_key)
  {
    std::string::size_type pos = 0;
    while ((pos = string.find(replaced_key, pos)) != std::string::npos)
    {
      (void)string.replace(pos, replaced_key.length(), replacing_key);
      pos += replacing_key.length();
    }
    return string;
  }
  void process_line(transport_handle_t thandle, const std::string& mesg)
  {
    std::stringstream ss(mesg);

    std::string command, path;
    ss >> command;

    printf("command=%s\n", command.c_str());

    if (command == "USER")
    {
      std::string username;
      ss >> username;
      stock_reply(230, "Login successful."); // session.set_username(username);
    }
    else if (command == "SYST")
    {
      stock_reply(215, "WINDOWS");
    }
    else if (command == "PWD")
    {
      char workdir[MAX_PATH];
      GetCurrentDirectoryA(MAX_PATH, workdir);
      stock_reply(257, workdir);
    }
    else if (command == "TYPE")
    {
      // ftp_transfer_type type = read_transfer_type(stream);
      stock_reply(200, "Switching to Binary mode.");
    }
    else if (command == "SIZE")
    {
      ss >> path;
      ss.str("");
      auto size = fsutil::get_file_size(path);
      if (size > 0)
      {
        ss << size;
        stock_reply(213, ss.str());
      }
      else
      {
        stock_reply(550, fsutil::is_dir_exists(path) ? "not a plain file."
                                                     : "No such file or directory.");
      }
    }
    else if (command == "CWD")
    {
      ss >> path;
      if (fsutil::is_dir_exists(path))
      {
        SetCurrentDirectoryA(path.c_str());
        stock_reply(250, "OK");
      }
      else
      {
        ss.str("");
        ss << "CWD failed. \"" << path << "\": directory not found.";
        stock_reply(550, ss.str());
      }
    }
    else if (command == "PASV")
    {
      static unsigned short port = 20525;
      std::string msg            = "Entering passive mode ";
      auto ipaddr                = thandle->local_endpoint().ip();
      replace(ipaddr, ".", ",");
      msg.append(ipaddr);
      msg.push_back(',');
      msg.append(std::to_string(port >> 8));
      msg.push_back(',');
      msg.append(std::to_string(port & 0xff));

      stock_reply(227, msg);
    }
    else if (command == "LIST")
    {
      stock_reply(150, "Sending directory listing.");
      status = 1;
      process_transmit();
    }
    else if (command == "RETR")
    {
      ss >> path;
      if (fsutil::is_file_exists(path))
      {
        stock_reply(150, "Opening BINARY mode for file transfer.");
        status = 2;
        process_transmit();
      }
      else
      {
        stock_reply(550, "No such file or directory.");
      }
    }
    else if (command == "QUIT")
    {
      stock_reply(221, "Bye.");
    }
    else
    {
      stock_reply(500, "Syntax Error.");
    }
    /* else if (command == "PASS")
    {
    } */
  }

  void stock_reply(unsigned int code, std::string_view message)
  {
    printf("reply code:%u, msg: %s\n", code, message.data());
    auto msg = yasio::strfmt(127, "%u %s\r\n", code, !message.empty() ? message.data() : "");

    if (code == 226)
      this->status = 0;

    service.write(this->control_handle, std::vector<char>(msg.c_str(), msg.c_str() + msg.size()),
                  [=]() {
                    if (code == 226)
                    {
                      service.close(this->transmit_handle);
                      this->transmit_handle = nullptr;
                    }
                  });
  }

  void handle_close(transport_handle_t thandle) { clients.erase(thandle); }
  void dispatch() { service.dispatch_events(); }

private:
  std::map<transport_handle_t, int> clients;
  io_service service;
  transport_handle_t control_handle  = nullptr;
  transport_handle_t transmit_handle = nullptr;
  std::shared_ptr<deadline_timer> timer;

  int status = 0;
};

int main(int argc, char** argv)
{
  ftp_server server;

  server.start();

  while (true)
  {
    server.dispatch();
    Sleep(50);
  }
  return 0;
}

```