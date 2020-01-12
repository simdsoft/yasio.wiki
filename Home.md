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