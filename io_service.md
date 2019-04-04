## start_service
功能：启动网络服务

## stop_service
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
功能：关闭信道或会话

## write
功能：向指定会话发送数据

## dispatch_events
功能: 分派网络事件