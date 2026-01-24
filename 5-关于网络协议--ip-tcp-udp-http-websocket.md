1 HTTP = HyperText Transfer Protocol

2 TCP = Transmission Control Protocol

3 UDP = User Datagram Protocol

4 IP = Internet Protocol

5 websocket


# 1 HTTP = HyperText Transfer Protocol

超文本传输协议
最早的 HTTP 设计目标是：

在网络上传输“带链接的文档”

所谓 HyperText：

不只是纯文本

可以包含：

链接（超链接）

图片

样式

后来变成任意数据（JSON、二进制）

所以这个名字 非常“网页时代”

# 2 TCP = Transmission Control Protocol
拆词：

Transmission：传输

Control：控制

Protocol：协议

👉 传输控制协议

1️⃣ Control 控制什么？

TCP 的“控制”主要是：

顺序控制（不乱序）

重传控制（丢了就补）

流量控制（你慢我就少发）

拥塞控制（网络堵了就降速）

👉 TCP 的目标只有一个：

可靠地传字节

⚠️ 注意：
TCP 不知道“请求 / 响应 / 消息”


# 3 UDP = User Datagram Protocol

拆词：

User：用户态 / 应用层

Datagram：数据报

Protocol：协议

👉 用户数据报协议
Datagram = 一包一包的数据


# 4 Internet Protocol
Internet：互联网
Protocol：协议

是不是感觉……名字异常“朴素”？
对，它就是整个互联网的根协议之一。

IP 负责“把一包数据从 A 送到 B（尽力而为）”

注意四个字：
👉 尽力而为（best effort）

====

三、IP 不干的事（非常关键）

IP 刻意不做下面这些事：

❌ 不保证到达

❌ 不保证顺序

❌ 不保证不重复

❌ 不关心内容是什么

❌ 不关心谁是用户

这听起来很“摆烂”，但这是 设计智慧。

IP 真正关心的只有两件事
1️⃣ 地址（Address）

源 IP

目标 IP

👉 你是谁，你要去哪里

2️⃣ 路由（Routing）

这一跳往哪走？

IP 数据包会被一跳一跳地转发：

========================================================================================

所以整体来讲

互联网的每一层 其实都是在分层干着不同的事情

每一层 尽量 只实现一层 【很简单很明白的】功能

比如 ip

ip只负责到达 所以他只需要有地址就好  别的不需要

当然有了地址 还需要路由

或者说 这个地址怎么能走到

因此 ip包的包头会有如下信息

0                   1                   2                   3  
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Version|  IHL  |Type of Service|        Total Length         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|       Identification        |Flags|      Fragment Offset    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Time to Live |   Protocol   |        Header Checksum       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       Source IP Address                     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Destination IP Address                   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Options (可选) + Padding                 |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

**IHL   就是包头的长度**

Internet Header Length

Total Length（16 bit）

整个 IP 包长度

包括：IP 头 + 数据

最大：65535 字节



Type of Service（8 bit）

现在叫 DSCP / ECN

DSCP：优先级（QoS）

ECN：拥塞通知（不用丢包也能告诉你“堵了”）

👉 给路由器用的“服务质量提示”


Identification（16 bit）

👉 分片用的“包身份证”

同一个原始大包

被分成多个 IP 分片

Identification 一样



Source IP（32 bit）
Destination IP（32 bit）

其他细节就不管了



