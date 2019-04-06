## read_i[x]
从流中读取有符号整数，流内部的数据偏移指针会根据读取整数字节大小，做相应增加

## read_u[x]
从流中读取无符号符号整数，流内部的数据偏移指针会根据读取整数字节大小，做相应增加

## read_f
从流中读取单精度浮点数，流内部的数据偏移指针+4字节

## read_lf
从流中读取双精度浮点数，流内部的数据偏移指针+8字节

## read_string
从流中读取字符串，流内部数据指针+(4+字符串长度)字节

## read_v
函数原型: ```string/ArrayBuffer read_v(lfl, raw)```  
从流中读取通用数据:  
参数说明:  
   lfl：数据大小字段长度bits(8,16,32bits), 可不传,默认值32  
   raw: lua忽略此参数, 返回string类型; javascript: false:返回字符串, true返回ArrayBuffer对象, 默认值false  

## read_bytes
函数原型: ```string/ArrayBuffer read_bytes(n)```  
从流中读取固定字节数据，流内部指针+n  
lua返回string类型, javascript返回ArrayBuffer类型  

## seek
函数原型: ```int seek(offset, whence)```  
功能: 类似posix API: lseek  

## length
```int length()```  
功能: 返回流字节数

## Example
Lua:
```lua
local msg = {}
local ibs = event:take_packet()

-- 读取1字节整数
msg.cmd = ibs:read_i8()

-- 跳过4字节长度域
ibs:read_i32()

msg.seq = ibs:read_i16() 
msg.content = ibs:read_v()
```
JavaScript:
```javascript
var msg = {};
var ibs = event.take_packet();

// 读取1字节整数
msg.cmd = ibs.read_i8();

// 跳过4字节长度域
ibs.read_i32();

msg.seq = ibs.read_i16();
msg.content = ibs.read_v();
```