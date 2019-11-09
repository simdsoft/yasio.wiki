## Simple FTP server for windows only
```cpp
/// very simple ftp server by yasio, only support file retrive command
#include "yasio/yasio.hpp"
#include "yasio/obstream.hpp"

#include <unordered_set>
#include <unordered_map>

using namespace yasio;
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

class ftp_server;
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

namespace xsftpd
{
class ftp_handlers;
};
typedef uint32_t ftp_cmd_id_t;
class ftp_session : public std::enable_shared_from_this<ftp_session>
{
  typedef uint32_t cmd_id_t;
  friend class ftp_server;
  friend class xsftpd::ftp_handlers;
  enum class transfer_status
  {
    NONE = 0,
    LIST = 1,
    FILE,
  };

public:
  ftp_session(io_service& service, transport_handle_t ctl)
      : service_(service), thandle_ctl_(ctl), thandle_transfer_(nullptr),
        status_(transfer_status::NONE)
  {
    session_id_ = reinterpret_cast<int>(thandle_ctl_->ud_);
  }

  // say hello to client, we can start ftp service
  void say_hello()
  {
    using namespace std; // for string literal operator 'sv'
    stock_reply("220"sv, u8"x-studio Pro embedded FTP Server © 2020."sv, false);
    stock_reply("220"sv, "Please visit https://x-studio.net/"sv);
  }

  void handle_packet(std::vector<char>& packet)
  {
    std::stringstream ss;
    ss.write(packet.data(), packet.size());

    std::string cmd, param;
    ss >> cmd;
    ss >> param;
    cmd.resize(sizeof(ftp_cmd_id_t));
    auto handler_id = *reinterpret_cast<const uint32_t*>(cmd.c_str());
    auto it         = handlers_.find(handler_id);
    if (it != handlers_.end())
      it->second(*this, param);
    else
    {
      using namespace std; // for string literal operator 'sv'
      stock_reply("500"sv, "Syntax Error."sv);
    }
  }

  void stock_reply(std::string_view code, std::string_view resp_data, bool finished = true)
  {
    printf("reply code:%s, msg: %s\n", code.data(), resp_data.data());

    obstream obs;
    
    using namespace std; // for string literal operator 'sv'
    if (!code.empty())
    {
    
      obs.write_bytes(code);
      obs.write_bytes(finished ? " "sv : "-"sv);
      obs.write_bytes(resp_data);
      obs.write_bytes("\r\n"sv);
    }
    else
    {
      obs.write_bytes(resp_data);
      obs.write_bytes("\r\n"sv);
    }

    if (code == "226")
      this->status_ = transfer_status::NONE;

    service_.write(this->thandle_ctl_, std::move(obs.mutable_buffer()), [=]() {
      if (code == "226" && this->thandle_transfer_ != nullptr)
      {
        service_.close(this->thandle_transfer_);
        this->thandle_transfer_ = nullptr;
      }
    });
  }

  void open_transimt_session(transport_handle_t thandle) {}

private:
  io_service& service_;
  transport_handle_t thandle_ctl_;
  transport_handle_t thandle_transfer_;
  transfer_status status_;

  int session_id_;

  static std::unordered_map<ftp_cmd_id_t, std::function<void(ftp_session&, const std::string&)>>
      handlers_;
};
typedef std::shared_ptr<ftp_session> ftp_session_ptr;
std::unordered_map<ftp_cmd_id_t, std::function<void(ftp_session&, const std::string&)>>
    ftp_session::handlers_;

namespace xsftpd
{
using namespace std;
class ftp_handlers
{
  static std::string endpoint_to_string(ip::endpoint& ep, unsigned short port)
  {
    std::stringstream ss;
    ss << "(" << (int)ep.in4_.sin_addr.s_net << "," << (int)ep.in4_.sin_addr.s_host << ","
       << (int)ep.in4_.sin_addr.s_lh << "," << (int)ep.in4_.sin_addr.s_impno << ","
       << ((port >> 8) & 0xff) << "," << (port & 0xff) << ")";

    return ss.str();
  }
  /// ---------- All supported commands handlers ------------
  static void process_USER(ftp_session& session, const std::string& param)
  {
    session.stock_reply("331"sv, yasio::strfmt(127, "Password required for %s.", param.c_str()));
  }
  static void process_PASS(ftp_session& session, const std::string& param)
  {
    session.stock_reply("230"sv, "Login succeed."sv);
  }
  static void process_SYST(ftp_session& session, const std::string& param)
  {
    session.stock_reply("215"sv, "WINDOWS"sv);
  }
  static void process_PWD(ftp_session& session, const std::string& param)
  {
    session.stock_reply("215"sv, "\"/\""sv);
  }
  static void process_TYPE(ftp_session& session, const std::string& param)
  {
    session.stock_reply("200"sv, "Switching to binary mode."sv);
  }
  static void process_SIZE(ftp_session& session, const std::string& param)
  {
    auto size = fsutil::get_file_size(param);
    if (size > 0)
    {
      session.stock_reply("213"sv, std::to_string(size));
    }
    else
    {
      session.stock_reply("550"sv, fsutil::is_dir_exists(param) ? "not a plain file."sv
                                                                : "No such file or directory."sv);
    }
  }
  static void process_CWD(ftp_session& session, const std::string& param)
  {
    if (fsutil::is_dir_exists(param))
    {
      // TODO:
      session.stock_reply("250"sv, "OK."sv);
    }
    else
    {
      session.stock_reply(
          "550"sv, yasio::strfmt(127, "CWD failed, \"%s\": directory not found.", param.c_str()));
    }
  }
  static void process_PASV(ftp_session& session, const std::string& param)
  {
    static unsigned short port = 20525;
    ++port;
    std::string msg = "Entering passive mode ";
    msg += endpoint_to_string(session.thandle_ctl_->local_endpoint(), port);
    session.stock_reply("227", msg);

    int cindex   = session.session_id_;
    auto channel = session.service_.cindex_to_handle(cindex);
    if (channel != nullptr)
    {
      if (!session.service_.is_open(cindex))
      {
        session.service_.set_option(YOPT_CHANNEL_REMOTE_PORT, cindex, port);
        session.service_.open(cindex, YCM_TCP_SERVER);
      }
      session.stock_reply("227", msg);
    }
    else
    { // not channle to transfer data

    }
  }
  static void process_LIST(ftp_session& session, const std::string& param)
  {
    // session.stock_reply("150"sv, "Sending directory listing."sv);
    session.status_ = ftp_session::transfer_status::LIST;
    // process_transmit();
  }
  static void process_RETR(ftp_session& session, const std::string& param)
  {
    if (fsutil::is_file_exists(param))
    {
      // session.stock_reply("150"sv, "Opening BINARY mode for file transfer."sv);
      session.status_ = ftp_session::transfer_status::FILE;
      // process_transmit();
    }
    else
    {
      session.stock_reply("550"sv, "No such file or directory."sv);
    }
  }
  static void process_QUIT(ftp_session& session, const std::string& param)
  {
    session.stock_reply("221"sv, "Bye."sv);
  }
  static void process_AUTH(ftp_session& session, const std::string& param)
  {
    session.stock_reply("502"sv, yasio::strfmt(127, "Explicit %s authentication not allowed.", param.c_str()));
  }
  static void process_OPTS(ftp_session& session, const std::string& param)
  {
    session.stock_reply("211"sv, "Always in UTF8 mode."sv);
  }
  static void process_FEAT(ftp_session& session, const std::string& param)
  {
    session.stock_reply("211"sv, "Features:"sv, false);
    session.stock_reply(""sv, "UTF8"sv, false);
    session.stock_reply("211"sv, "End"sv);
  }

public:
  // register all supported commands handlers
  static void init_handlers_once()
  {
#define FTP_REGISTER(cmd) register_handler(#cmd, process_##cmd);
    if (ftp_session::handlers_.empty())
    {
      FTP_REGISTER(USER);
      FTP_REGISTER(PASS);
      FTP_REGISTER(SYST);
      FTP_REGISTER(PWD);
      FTP_REGISTER(TYPE);
      FTP_REGISTER(SIZE);
      FTP_REGISTER(CWD);
      FTP_REGISTER(PASV);
      FTP_REGISTER(LIST);
      FTP_REGISTER(RETR);
      FTP_REGISTER(QUIT);
      FTP_REGISTER(AUTH);
      FTP_REGISTER(OPTS);
      FTP_REGISTER(FEAT);
    }
  }

  static void register_handler(std::string cmd,
                               std::function<void(ftp_session&, const std::string&)> handler)
  {
    cmd.resize(sizeof(ftp_cmd_id_t));
    ftp_session::handlers_.emplace(*reinterpret_cast<const uint32_t*>(cmd.c_str()),
                                   std::move(handler));
  }
};
}; // namespace xsftpd

class ftp_server
{
public:
  ftp_server() { xsftpd::ftp_handlers::init_handlers_once(); }
  void run(u_short port = 21)
  {
    // max support 10 clients
    std::vector<io_hostent> hosts{{"0.0.0.0", 21}};

    for (auto i = 1; i <= 10; ++i)
    {
      hosts.push_back({"0.0.0.0", 0});
      this->avails_.push_back(i);
    }

    service_.set_option(YOPT_NO_NEW_THREAD, 1);
    service_.set_option(YOPT_DEFER_EVENT, 0);
    service_.set_option(YOPT_DEFER_HANDLER, 0);

    service_.schedule(std::chrono::seconds(1), [=](bool) {
      service_.set_option(YOPT_CHANNEL_LFBFD_PARAMS, 0, 16384, -1, 0, 0);
      service_.set_option(YOPT_CHANNEL_LFBFD_PARAMS, 1, 16384, -1, 0, 0);
      service_.open(0, YCM_TCP_SERVER);
    });

    service_.start_service(&hosts.front(), hosts.size(), [=](event_ptr&& ev) {
      auto thandle = ev->transport();
      switch (ev->kind())
      {
        case YEK_PACKET:
          if (ev->cindex() == 0)
          {
            dispatch_packet(thandle, std::move(ev->packet()));
          }
          else
          {
            ; // ignore
          }
          break;
        case YEK_CONNECT_RESPONSE:
          if (ev->status() == 0)
          {
            if (ev->cindex() == 0)
            {
              on_open_session(thandle);
            }
            else
            {
              on_open_transmit_session(ev->cindex(), thandle);
            }
          }
          break;
        case YEK_CONNECTION_LOST:
          if (ev->cindex() == 0)
          {
            on_close_session(thandle);
          }
          break;
      }
    });
  }

  void on_open_session(transport_handle_t thandle)
  {
    if (!this->avails_.empty())
    {
      auto cindex      = this->avails_.back();
      thandle->ud_ = reinterpret_cast<void*>(cindex);
      auto result =
          this->sessions_.emplace(cindex, std::make_shared<ftp_session>(service_, thandle));
      if (result.second)
      {
        this->avails_.pop_back();
        result.first->second->say_hello();
      }
      else
      {
        assert(false);
        service_.close(thandle);
      }
    }
    else
    { // close directly
      service_.close(thandle);
    }
  }

  void on_close_session(transport_handle_t thandle)
  {
    auto it = this->sessions_.find(reinterpret_cast<int>(thandle->ud_));
    if (it != this->sessions_.end())
    {
      printf("the ftp session:%p is ended, cindex=%d\n", thandle, it->first);
      this->avails_.push_back(it->first);
      this->sessions_.erase(it);
    }
  }

  void on_open_transmit_session(int cindex, transport_handle_t thandle)
  {
    auto it = this->sessions_.find(cindex);
    if (it != this->sessions_.end())
    {
      it->second->open_transimt_session(thandle);
    }
    else
    {
      printf("Error: no ftp session for file transfer channel: %d", cindex);
      service_.close(thandle);
    }
  }

  void dispatch_packet(transport_handle_t thandle, std::vector<char>&& packet)
  {
    auto it = this->sessions_.find(reinterpret_cast<int>(thandle->ud_));
    if (it != this->sessions_.end())
    {
      it->second->handle_packet(packet);
    }
    else
    {
      printf("Error: cann't dispatch for a unregistered session: %p, will close it.", thandle);
      service_.close(thandle);
    }
  }

#if 0
  void process_transmit()
  {
    if (this->transmit_handle != nullptr)
    {
      if (this->status == 1)
      {
        printf("FTP-DATA\n");
        std::vector<char> pdu;

        yasio::obstream obs;
        obs.write_bytes(R"(
-rw-rw-r--    1 500      450          1568937340 Jun 29 2020 shwj.mkv
)");
        service.write(this->transmit_handle, std::move(obs.mutable_buffer()),
                      [=](void) { stock_reply(226, "Done."); });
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

    std::string cmd, arg;
    ss >> cmd;

    printf("Receive cmd: %s\n", mesg.c_str());

    if (cmd == "USER")
    {
      ss >> arg;
      stock_reply(331, yasio::strfmt(127, "Password required for %s.", arg.c_str()));
    }
    else if (cmd == "PASS")
    {
      stock_reply(230, "Login succeed.");
    }
    else if (cmd == "SYST")
    {
      stock_reply(215, "WINDOWS");
    }
    else if (cmd == "PWD")
    {
      stock_reply(257, "\"/\"");
    }
    else if (cmd == "TYPE")
    {
      stock_reply(200, "Switching to binary mode.");
    }
    else if (cmd == "SIZE")
    {
      ss >> arg;
      ss.str("");
      auto size = fsutil::get_file_size(arg);
      if (size > 0)
      {
        ss << size;
        stock_reply(213, ss.str());
      }
      else
      {
        stock_reply(550, fsutil::is_dir_exists(arg) ? "not a plain file."
                                                    : "No such file or directory.");
      }
    }
    else if (cmd == "CWD")
    {
      ss >> arg;
      if (fsutil::is_dir_exists(arg))
      {
        // SetCurrentDirectoryA(path.c_str());
        stock_reply(250, "OK.");
      }
      else
      {
        ss.str("");
        ss << "CWD failed. \"" << arg << "\": directory not found.";
        stock_reply(550, ss.str());
      }
    }
    else if (cmd == "PASV")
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
    else if (cmd == "LIST")
    {
      stock_reply(150, "Sending directory listing.");
      status = 1;
      process_transmit();
    }
    else if (cmd == "RETR")
    {
      ss >> arg;
      if (fsutil::is_file_exists(arg))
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
    else if (cmd == "QUIT")
    {
      stock_reply(221, "Bye.");
    }
    else if (cmd == "AUTH")
    {
      ss >> arg;

      stock_reply(502, yasio::strfmt(127, "Explicit %s authentication not allowed.", arg.c_str()));
    }
    else if (cmd == "OPTS")
    {
      stock_reply(211, "Always in UTF8 mode.");
    }
    else if (cmd == "FEAT")
    {
      stock_reply(211, "Features:", false);
      stock_reply(-1, "UTF8", false);
      stock_reply(211, "End");
    }
    else
    {
      stock_reply(500, "Syntax Error.");
    }
  }

  void stock_reply(int code, std::string_view message, bool finished = true)
  {
    printf("reply code:%u, msg: %s\n", code, message.data());
    std::string msg;
    if (code > 0)
    {
      msg = yasio::strfmt(127, (finished ? "%d %s\r\n" : "%u-%s\r\n"), code,
                          !message.empty() ? message.data() : "");
    }
    else
    {
      msg = yasio::strfmt(127, " %s\r\n", !message.empty() ? message.data() : "");
    }

    if (code == 226)
      this->status = 0;

    service.write(this->control_handle, std::vector<char>(msg.c_str(), msg.c_str() + msg.size()),
                  [=]() {
                    if (code == 226 && this->transmit_handle != nullptr)
                    {
                      service.close(this->transmit_handle);
                      this->transmit_handle = nullptr;
                    }
                  });
  }
#endif

private:
  io_service service_;

  // the avaiable session_id, session id is channle index
  std::vector<int> avails_;
  std::unordered_map<int, ftp_session_ptr> sessions_;
};

int main(int argc, char** argv)
{
  ftp_server server;

  server.run();

  return 0;
}
```