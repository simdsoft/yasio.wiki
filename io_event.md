网络事件
##  kind
int kind()  
功能：获取事件类型  
返回值： 
yasio.YEK_PACKET: 数据包事件  
yasio.YEK_CONNECT_RESPONSE: 连接响应事件  
yasio.YEK_CONNECTION_LOST: 连接丢失事件  
  
## status
int status()
返回值: 0: 正常， 非0： 出错
说明: 业务只需要处理0和非0的情况，无需关心具体状态码，非0时可选择做简单打印记录

## transport
handle transport()
功能: 获取事件当前的传输器句柄，用户使用时可以在YEK_CONNECT_RESPONSE事件，且事件状态码为0时调用此函数获取并保存句柄，以便调用io_service的write接口向远端发送数据