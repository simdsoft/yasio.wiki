## docs
See: https://github.com/simdsoft/yasio/tree/master/docs  

## history
The early purpose of this lib:  
  As we known, there is posix socket api at all platforms, but when we want to create connection with socket, we need write serval lines code to do it, but with this lib, only need 2 lines, such as:  
  yasio::inet::xxsocket client;  
  client.pconnect("baidu.com", 80);  
 
v0.1: only two file xxsocket.h, xxsocket.cpp for compatible with win32 & linux. libname: xxsocket  
  
v1.x: Make it can be used at mobile platforms: android, ios. libname: xxsocket  
  
v2.x: Async tcp support, wp8 compatible. libname: mini-asio  
  
v3.x: io_service model, multi channels support, server support, udp support, ipv6 only support, kcp intrgrated, lock-free & wait-free SPSC queue, custom dns resolver support, multicast support. libname: yasio

## Usage
### C++
```cpp
#include "yasio/yasio.hpp"
using namespace yasio;
using namespace yasio::inet;

int main()
{
  io_service service({"www.ip138.com", 80});
  service.set_option(YOPT_S_DEFERRED_EVENT, 0);
  service.start_service([&](event_ptr&& ev) {
    switch (ev->kind())
    {
      case YEK_PACKET: {
        auto packet = std::move(ev->packet());
        fwrite(packet.data(), packet.size(), 1, stdout);
        fflush(stdout);
        break;
      }
      case YEK_CONNECT_RESPONSE:
        if (ev->status() == 0)
        {
          auto transport = ev->transport();
          if (ev->cindex() == 0)
          {
            obstream obs;
            obs.write_bytes("GET /index.htm HTTP/1.1\r\n");

            obs.write_bytes("Host: www.ip138.com\r\n");

            obs.write_bytes("User-Agent: Mozilla/5.0 (Windows NT 10.0; "
                            "WOW64) AppleWebKit/537.36 (KHTML, like Gecko) "
                            "Chrome/79.0.3945.117 Safari/537.36\r\n");
            obs.write_bytes("Accept: */*;q=0.8\r\n");
            obs.write_bytes("Connection: Close\r\n\r\n");

            service.write(transport, std::move(obs.buffer()));
          }
        }
        break;
      case YEK_CONNECTION_LOST:
        printf("The connection is lost.\n");
        break;
    }
  });
  // open channel 0 as tcp client
  service.open(0, YCM_TCP_CLIENT);
  getchar();
}
```

### Lua
```lua
  local service = yasio.io_service.new({"www.ip138.com", 80})
  service.set_option(YOPT_S_DEFERRED_EVENT, 0)
  local respdata = ''
  service.start_service(function(ev)
    local evk = ev.kind()
    if (evk == yasio.YEK_PACKET) then
        respdata = respdata .. ev:packet():to_string()
    elseif evk == yasio.YEK_CONNECT_RESPONSE then
        if (ev:status() == 0) then
          auto transport = ev:transport();
            local obs = yasio.obstream.new()
            obs.write_bytes("GET /index.htm HTTP/1.1\r\n");

            obs.write_bytes("Host: www.ip138.com\r\n");

            obs.write_bytes("User-Agent: Mozilla/5.0 (Windows NT 10.0; "
                            "WOW64) AppleWebKit/537.36 (KHTML, like Gecko) "
                            "Chrome/79.0.3945.117 Safari/537.36\r\n");
            obs.write_bytes("Accept: */*;q=0.8\r\n");
            obs.write_bytes("Connection: Close\r\n\r\n");

            service.write(transport, obs);
        end
     elseif evk == yasio.YEK_CONNECTION_LOST then
        print("The connection is lost.\n");
     end
  end);
  // open channel 0 as tcp client
  service.open(0, YCM_TCP_CLIENT);
  _G.yservice = service // Store service to global table as a singleton instance
```

### build
```sh
git clone https://github.com/simdsoft/yasio
cd yasio
git submodule update --init --recursive
cd build
cmake ..
# use cmake to build examples & tests, or open yasio.sln with visual studio(2013~2019 supported)
# at win32 platform
cmake --build . --config Debug
```