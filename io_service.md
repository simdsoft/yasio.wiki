## start_service
void start_service(endpoint/endpoints, callback)  
功能：启动网络服务  
参数说明:  
**endpoint/endpoints**: 信道地址ip/域名:端口， 格式:  
```lua
{host="ip138.com", port="80"}
```
或多个信道
```lua
{
    {host="ip138.com", port="80"},
    {host="baidu.com", port="80"}
}
```
**callback**: 网络事件回调函数, 示例:
```lua
function(event)
  local kind = event:kind()
end
```
完整调用示例:
```lua
local service = io_service.new()
service:start_service({host="ip138.com", port="80"}, function(event)
        local kind = event:kind()
        if(kind == YEK_CONNECT_RESPONSE) then
            if(event:status() == 0) then
                print('[%d] connect succeed.', event:cindex())
            else
                print('[%d] connect failed!', event:cindex())
            end
        end
    end)
```
注意: start_service只是启动服务器，配置支持信道个数，不会发起连接，只有调用open打开信道时才会发起连接

## stop_service
void stop_service()  
功能：停止网络服务

## set_option
功能：设置选项

## open
void open(cindex,cmask)  
功能：打开信道  
参数说明:  
cindex: 信道索引，start_service传入的列表  
cmask: 信道掩码  
  + yasio.YCM_TCP_CLIENT: 将信道打开为tcp客户端，将会发起远端服务器的tcp连接
  + yasio.YCM_TCP_SERVER: 将信道打开为tcp服务端, 启动本地tcp服务器
  + yasio.YCM_UDP_CLIENT: 将信道打开为udp客户端, 和和远端udp建立绑定, 以便进行udp通讯
  + yasio.YCM_UDP_SERVER: 将信道打开为udp服务端, windows平台不支持此掩码

## close
void close(cindex)  
void close(transport)  
功能：关闭信道或会话, 断开tcp连接或关闭udp映射

## write
void write(transport, data)  
功能：向指定会话发送数据  
参数说明:  
transport: 传输回话句柄  
data: 要发送的数据, 对于Lua可以是obstream或者string类型； 对于js可以是string,ArrayBuffer,Uint8Array,Int8Array

## dispatch_events
void dispatch_events(max_events)  
功能: 分派网络事件  
参数说明:  
max_events: 每次调用从事件队列分派最大事件数，通常固定为64,128,256就足够了  
  
备注: 对于游戏引擎，通常使用方法是在渲染线程每帧调用此函数来实现网络事件分派回调发生在渲染线程，以便直接根据业务逻辑更新游戏界面