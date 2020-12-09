## docs
See: https://docs.yasio.org/

## Unreal Engine integartion showcase:
UnLua: [patch diff](https://github.com/yasio/UnLua/compare/v1.1.0-b336eae...master)
sluaunreal: [patch diff](https://github.com/yasio/sluaunreal/compare/for_4.25-38ec255...for_4.25)

## history
The early purpose of this lib:  
  As we known, there is posix socket api at all platforms, but when we want to create connection with socket, we need write serval lines code to do it, but with this lib, only need 2 lines, such as:  
  yasio::inet::xxsocket client;  
  client.pconnect("baidu.com", 80);  
 
v0.1: only two file xxsocket.h, xxsocket.cpp for compatible with win32 & linux. libname: xxsocket  
  
v1.x: Make it can be used at mobile platforms: android, ios. libname: xxsocket  
  
v2.x: Async tcp support, wp8 compatible. libname: mini-asio  
  
v3.x: io_service model, multi channels support, server support, udp support, ipv6 only support, kcp intrgrated, lock-free & wait-free SPSC queue, custom dns resolver support, multicast support. libname: yasio

## perform write operation latency
yasio: ```60~100(us)/0.06~0.1(ms)```  
cocos2d-x WebSocket Implementation: ```> 0.2~6ms``` 
  
So yasio is faster than cocos2d-x WebSocket Implementation **30x**  

## mirrors:
* http://gitea.yasio.org:3000/mirrors/yasio
* https://gitee.com/mirrors/yasio

## per transport size:
- [yasio][1607503563052][global] the yasio-3.34.0 is initialized, the size of per transport is 65952 when object_pool enabled.
- [yasio][1607416983628][global] the yasio-3.34.1 is initialized, the size of per transport is 65944 when object_pool enabled.