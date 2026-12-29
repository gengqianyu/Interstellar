# 传输层核心解析：TCP 与 UDP

**传输层（Transport Layer，OSI 第四层）**负责在两台主机的**应用程序（进程）**之间建立端到端（End-to-End）的逻辑通信通道，通过**端口号（Port）**把网络层送达的数据精准分发给对应的进程。

传输层最核心的两个数据承载协议是：

- **TCP（Transmission Control Protocol，传输控制协议）**：面向连接、可靠、有序、基于字节流的单播协议。
- **UDP（User Datagram Protocol，用户数据报协议）**：无连接、尽力而为、保留消息边界、低开销的数据报协议。

> **概念澄清**：TCP 和 UDP 属于**传输层数据承载协议**（并非仅负责控制的“控制协议”），它们本身不产生业务数据，而是为应用层数据加上传输层首部进行封装与复用/解复用。此外，**分段（Segmentation）**是 TCP 的能力：**只有 TCP 会按 MSS（Maximum Segment Size，最大报文段大小）对字节流进行分段；UDP 不会在传输层分段**，若应用层一次性提交超过 **MTU（Maximum Transmission Unit，最大传输单元，链路层单帧能承载的最大网络层数据长度，以太网通常为 1500 字节）** 的 UDP 数据报，则要么在网络层被 IPv4 分片（容易因单分片丢失导致整包报废），要么因置位 DF（Don't Fragment，禁止分片）而被直接丢弃。

---

## 一、UDP 用户数据报协议

UDP 首部固定只有 **8 字节（Byte）**，极简高效：

```text
 0               15 16              31
+------------------+------------------+
|   Source Port    | Destination Port |
+------------------+------------------+
|    UDP Length    |   UDP Checksum   |
+------------------+------------------+
|            Data (Payload)           |
+-------------------------------------+
```

- **Source Port（16 bit）**：源端口号（可选，不需要回包时可填 0）。
- **Destination Port（16 bit）**：目的端口号。
- **UDP Length（16 bit）**：UDP 首部 + 载荷的总字节数（最小值 8，理论最大 65535；实际还受 IP 层总长度上限与 MTU 约束）。
- **UDP Checksum（16 bit）**：校验和，计算范围覆盖 **IP 伪首部（Pseudo-Header，含源/目的 IP、协议号、UDP 长度）+ UDP 首部 + 数据载荷**。

> **重大纠错：UDP Checksum 的真实作用**
> UDP 校验和**仅用于检测传输过程中的比特损坏（如翻转出错）**。一旦校验失败，接收端内核只会**静默丢弃**该数据报（在 IPv4 中该字段甚至可选填 0；在 IPv6 中强制校验）。**UDP 绝不会要求发送端重传，也不能检测是否发生丢包！** 如果业务需要丢包重传或有序性，必须由应用层（如 QUIC、KCP、RTP/RTCP）自行实现。

### 既然 UDP 不可靠，为什么仍被广泛使用？

- **报头极小、无握手延迟**：省去三次握手和拥塞预热，非常适合 **DNS（Domain Name System，域名系统）**、**DHCP**、实时音视频（**VoIP / WebRTC**）。
- **无重传队头阻塞**：音视频通话宁可丢掉一帧花屏，也不能为了重传旧帧让画面卡住几百毫秒。实时多媒体通常在 UDP 之上封装 **RTP（Real-time Transport Protocol，实时传输协议）**，利用 RTP 首部序列号和时间戳处理乱序与抖动：

```text
+-----------+------+-----+-----+------+-----+
| Ethernet2 | IPv4 | UDP | RTP | VoIP | FCS |
+-----------+------+-----+-----+------+-----+
```

- **支持多播与广播**：TCP 是严格的点到点单播协议；组播（Multicast）与广播（Broadcast）只能基于 UDP 实现。
- **便于构建自定义可靠协议**：如基于 UDP 的 **QUIC / HTTP/3**、游戏同步协议，可在用户态灵活定制拥塞控制与多路复用，避免受限于操作系统内核 TCP 升级缓慢的约束。

---

## 二、TCP 传输控制协议

TCP 是一种**面向连接、可靠、有序、全双工、基于字节流**的单播传输层协议。

> **补充**：TCP 并不是唯一的面向连接传输层协议。现代网络中还有 **SCTP（Stream Control Transmission Protocol，流控制传输协议，多用于电信信令）**、基于 UDP 构建的 **QUIC** 等也提供面向连接和可靠传输能力。

### 1. TCP 报头格式（20~60 字节）

现代 TCP 报头（含 RFC 3168 明确的 `CWR` / `ECE` 拥塞通知标志）标准布局如下：**4 bit 首部长度 + 4 bit 保留位 + 8 bit 标志位**。

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-------------------------------+-------------------------------+
|          Source Port          |       Destination Port        |
+-------------------------------+-------------------------------+
|                        Sequence Number                        |
+---------------------------------------------------------------+
|                    Acknowledgment Number                      |
+-------+-------+---------------+-------------------------------+
|Data   |Resv   |C|E|U|A|P|R|S|F|                               |
|Offset |(4 bit)|W|C|R|C|S|S|Y|I|          Window Size          |
|(4 bit)|       |R|E|G|K|H|T|N|N|                               |
+-------+-------+---------------+-------------------------------+
|           Checksum            |         Urgent Pointer        |
+-------------------------------+-------------------------------+
|                    Options (0~40 Bytes)                       |
+---------------------------------------------------------------+
```

### 2. 核心字段详解

- **Source Port / Destination Port（各 16 bit）**：标识收发双方的应用程序进程，与源/目的 IP、协议号共同构成**五元组**。
- **Sequence Number（序列号，32 bit）**：**按字节（Byte）编号，而不是按“包”计数！** 它标识本报文段载荷中**第一个字节**在整个字节流里的偏移序号，用于接收端按序重组数据、去除重复报文。
  - **示例**：主机 A 的初始数据字节从序号 `1001` 开始。若 A 发送一个含 `500` 字节的数据段（覆盖 `1001~1500`），该段 `seq=1001`；下一个 `500` 字节数据段（覆盖 `1501~2000`）的 `seq=1501`。
- **Acknowledgment Number（确认号，32 bit）**：同样**按字节编号**，采用**累积确认**语义，表示**期望收到的下一个字节的序号**（即该序号之前的字节已全部连续收到）。
  - 承接上例：若 B 正确收到 `1001~1500` 和 `1501~2000`，则 B 回复 `ACK=1, ack=2001`。如果 `1501~2000` 丢包而后续 `2001~2500` 到达，B 仍只能回 `ack=1501`（重复 ACK），提示 A 缺失了从 `1501` 开始的字节。
- **Data Offset / Header Length（首部长度，4 bit）**：单位是 **4 字节（32-bit Word）**。无选项时值为 `5`（`5 × 4 = 20` 字节），最大值为 `15`（`15 × 4 = 60` 字节，因此 Options 最多 `40` 字节）。
- **Reserved（保留位，4 bit）**：目前置 0，供未来协议扩展使用。
- **8 个标志位（Flags，各占 1 bit）**：
  - **`CWR`（Congestion Window Reduced）**：发送端通知对端自己已响应 `ECE` 并缩小了拥塞窗口。
  - **`ECE`（ECN-Echo）**：**ECN（Explicit Congestion Notification，显式拥塞通知）**回显标志，通知发送端路径上出现了拥塞。
  - **`URG`（Urgent）**：指示 `Urgent Pointer` 字段有效。
  - **`ACK`（Acknowledgment）**：为 `1` 时确认号字段有效。TCP 规定，**连接建立后所有传送的报文段（包括 `FIN` 挥手报文）都必须把 `ACK` 置为 `1`**。
  - **`PSH`（Push）**：提示接收端协议栈尽快将缓冲数据交付给上层应用，不必等待缓冲区攒满。
  - **`RST`（Reset）**：复位连接，表示出现严重异常（如连接不存在、进程崩溃或拒绝非法连接），收到后立即销毁连接，不走四次挥手。
  - **`SYN`（Synchronize）**：同步初始序列号（**ISN，Initial Sequence Number**），用于请求建立连接。
  - **`FIN`（Finish）**：表示发送方已无业务数据要发，请求关闭自己这一方向的发送通道。
- **Window Size（窗口大小，16 bit）**：接收端通过此字段向发送端通告自己的**接收窗口（`rwnd`，Receive Window）**，用于**流量控制（Flow Control）**，防止发得太快撑爆接收方缓冲区。
  - 报头字段本身最大为 `65535` 字节（约 64 KB）。在高速长肥管道（高带宽高延迟）中远远不够，因此现代 TCP 普遍启用 **RFC 7323 的 Window Scale（窗口扩大因子）** 选项：握手时协商左移位数（0~14），可将实际 `rwnd` 扩大至约 **`65535 × 2^14 ≈ 1 GB`**。
- **Checksum（校验和，16 bit）**：覆盖 **IP 伪首部 + TCP 首部 + TCP 数据载荷**。它仅用于检测传输比特差错，**绝对不能防止恶意篡改或中间人攻击**（攻击者改包后可重新计算校验和）；防篡改与机密性需由 **TLS** 或 **IPsec** 提供。
- **Urgent Pointer（紧急指针，16 bit）**：仅当 `URG=1` 时有效。按 RFC 793/1122 定义，它表示从本报文 `seq` 开始的偏移量，用来标出“紧急数据”结束的位置（注意不同系统实现历史上存在 +0/+1 歧义，且按 **RFC 6093** 建议，现代应用——包括 SSH/终端信号——已基本弃用 TCP 紧急机制）。

---

## 三、TCP 三次握手与内核双队列

![TCP-IP.gif](TCP-IP.gif)

![TCP有限状态机.png](TCP有限状态机.png)

TCP 通信前必须通过**三次握手（Three-Way Handshake）**同步双方的初始序列号（`ISN`）并协商参数（如 MSS、Window Scale、SACK）。

```text
          CLIENT                                    SERVER
CLOSED     |                                          |     CLOSED
           |                                          |     LISTEN (listen())
connect()  |       SYN=1, seq=x (ISN_c)               |
SYN_SENT   |----------------------------------------->|     SYN_RCVD
           |                                          |
           |  SYN=1, ACK=1, seq=y (ISN_s), ack=x+1    |
ESTABLISHED|<-----------------------------------------|
           |                                          |
           |       ACK=1, seq=x+1, ack=y+1            |
           |----------------------------------------->|     ESTABLISHED
           |<============== 双向数据传输 =============>|
```

1. 服务端先创建 **TCB（Transmission Control Block，传输控制块）** 并进入 **`LISTEN`** 状态，内核为该监听 Socket 维护**半连接队列（SYN Queue）**与**全连接队列（Accept Queue）**。
2. 客户端发送 `SYN=1, seq=x`，进入 **`SYN_SENT`** 状态。常规 TCP 中，**`SYN` 报文不携带应用层数据，但消耗 1 个序号**（**例外**：开启 **TFO，TCP Fast Open** 后，客户端可在**后续重连**的 `SYN` 中携 Cookie 捎带少量首包数据，详见 [`LongLink.md`](LongLink.md)）。
3. 服务端收到 `SYN` 后将连接放入**半连接队列**，回复 `SYN=1, ACK=1, seq=y, ack=x+1`，进入 **`SYN_RCVD`** 状态。该报文同样不带应用数据，但消耗 1 个序号。
4. 客户端收到后回复 `ACK=1, seq=x+1, ack=y+1`，进入 **`ESTABLISHED`** 状态。纯 `ACK` 不消耗序号（若携带数据则按字节数推进序号）。
5. 服务端收到第三次 `ACK` 后，将连接从半连接队列移入**全连接队列**，进入 **`ESTABLISHED`** 状态，等待应用调用 `accept()` 取走。

### 为什么需要三次握手而不是两次？

核心原因是**防止网络中滞留的失效旧 `SYN` 报文导致服务端误建连接、白白浪费资源**，同时让双方都确认自己的“收、发能力”正常。

- 若只有两次握手：客户端第 1 个 `SYN` 因网络拥塞滞留，超时重发完成了一次完整会话并关闭；随后旧 `SYN` 终于到达服务端，服务端回 `SYN+ACK` 后立刻单方面进入 `ESTABLISHED` 并分配资源等待，而客户端根本无意建连，造成长期僵尸连接。
- 采用三次握手：客户端收到失效旧 `SYN` 引发的 `SYN+ACK` 时，会发现上下文不匹配，直接回 **`RST`** 拒绝而不发第三次 `ACK`，服务端便不会误建连接。

### 时序图 1：TCP 三次握手与内核 SYN/Accept 双队列

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端 (Client)
    participant SK as 服务端内核 (Kernel)
    participant SA as 服务端应用 (App)

    SA->>SK: socket() + bind() + listen(backlog)
    Note over SK: 创建 SYN 半连接队列 + Accept 全连接队列
    C->>SK: SYN=1, seq=x (进入 SYN_SENT)
    Note over SK: 校验并入队 SYN 半连接队列 (SYN_RCVD)
    SK-->>C: SYN=1, ACK=1, seq=y, ack=x+1
    Note left of C: 客户端进入 ESTABLISHED
    C->>SK: ACK=1, seq=x+1, ack=y+1
    Note over SK: 移出 SYN 队列，入队 Accept 全连接队列 (ESTABLISHED)
    SA->>SK: accept() 取出已连接 Socket
    SK-->>SA: 返回 conn_fd，开始读写业务数据
```

---

## 四、TCP 四次挥手与半关闭状态

TCP 是**全双工（Full-Duplex）**连接，两个方向必须各自独立关闭。因此正常断开通常需要**四次挥手（Four-Way Wavehand）**，且符号统一用 `u`（主动方下一个发送序号）、`v`（被动方当前序号）、`w`（被动方发完尾数据后的序号）：

```text
           主动关闭方 (A)                             被动关闭方 (B)
ESTABLISHED |                                           | ESTABLISHED
close()     |      FIN=1, ACK=1, seq=u, ack=v           |
FIN_WAIT_1  |------------------------------------------>|
            |                                           | CLOSE_WAIT (半关闭)
            |      ACK=1, seq=v, ack=u+1                |
FIN_WAIT_2  |<------------------------------------------|
            |   (B 仍可继续向 A 发送剩余未完数据)          |
            |                                           |
            |      FIN=1, ACK=1, seq=w, ack=u+1         | close()
TIME_WAIT   |<------------------------------------------| LAST_ACK
(Linux 60s) |                                           |
            |      ACK=1, seq=u+1, ack=w+1              |
CLOSED      |------------------------------------------>| CLOSED
```

1. 主动关闭方 A 调用 `close()` / `shutdown(SHUT_WR)`，发送 **`FIN=1, ACK=1, seq=u`**，进入 **`FIN_WAIT_1`**（`FIN` 即使不带数据也消耗 1 个序号）。
2. 被动关闭方 B 收到后回复 **`ACK=1, seq=v, ack=u+1`**，进入 **`CLOSE_WAIT`**；A 收到后进入 **`FIN_WAIT_2`**。此时处于**半关闭（Half-Close）**状态：A→B 方向已关闭，但 B→A 方向仍可继续发送未完数据。
3. B 的应用层读取到 `EOF` 并处理完剩余数据后，调用 `close()`，发送 **`FIN=1, ACK=1, seq=w, ack=u+1`**（注意 **`ACK` 必须为 1**），进入 **`LAST_ACK`**。
4. A 收到 `FIN` 后回复 **`ACK=1, seq=u+1, ack=w+1`**，进入 **`TIME_WAIT`**；B 收到此 `ACK` 后立即进入 **`CLOSED`**。

### 为什么建立连接是 3 次，关闭连接是 4 次？

建立连接时，服务端收到 `SYN` 后处于 `LISTEN` 状态，没有业务数据要发，可以把 `ACK` 和 `SYN` 合并成一个报文发出。关闭连接时，收到对方的 `FIN` 只代表对方不发了，自己很可能还有数据要收尾，因此通常先立即回 `ACK`，等数据全部发完后再单独发 `FIN`（若无剩余数据，TCP 也可优化为三次挥手）。

### 为什么主动关闭方必须等待 `TIME_WAIT`（2MSL）？

- **MSL（Maximum Segment Lifetime，报文段最大生存时间）**：报文在网络中允许存活的最长时间。理论上等待 `2MSL`。
- **原因一**：保证最后一个 `ACK` 可靠到达。若该 `ACK` 丢失，被动方会重传 `FIN+ACK`，处于 `TIME_WAIT` 的主动方就能收到并重发 `ACK`，同时重置计时器。
- **原因二**：让本连接在网络中残留的所有旧报文全部自然消亡，避免后续复用相同四元组建立新连接时收到“前世”的延迟数据包。
- **平台差异纠错**：Linux 内核并没有使用固定的 `120s`，而是通过 `TCP_TIMEWAIT_LEN` 硬编码为 **`60` 秒**（相当于隐含 MSL=30s）；部分 BSD/Windows 实现为 120s 或 240s。

### 常见线上故障：`CLOSE_WAIT` 泄漏 vs `TIME_WAIT` 过多

| 现象 | 发生在哪一端 | 本质原因 | 排查与调优方案 |
| :--- | :--- | :--- | :--- |
| **大量 `CLOSE_WAIT`** | **被动关闭方**（通常是服务端代码 Bug） | 收到对方 `FIN` 后，应用层**忘记调用 `close()`** 释放 Socket（如异常分支未关闭、连接池归还漏关、处理线程卡死） | 排查业务代码与连接泄露堆栈，修复资源释放逻辑；**改内核参数治标不治本** |
| **大量 `TIME_WAIT`** | **主动关闭方**（如反向代理、频繁调外部接口的客户端） | 高并发短连接频繁主动断开，耗尽临时端口（`ip_local_port_range`） | ① 优先改用**长连接/连接池**；② 服务端开启 **`SO_REUSEADDR`**；③ 扩充临时端口范围；④ 作为客户端场景可谨慎开启 `net.ipv4.tcp_tw_reuse=1`（**切勿启用 `tcp_tw_recycle`**，NAT 下会导致丢包且已在 Linux 4.12 移除） |

### 时序图 2：TCP 四次挥手与半关闭 / 2MSL 状态迁移

```mermaid
sequenceDiagram
    autonumber
    participant A as 主动关闭方 (Active)
    participant B as 被动关闭方 (Passive)

    Note over A,B: 双方均处于 ESTABLISHED 状态
    A->>B: FIN=1, ACK=1, seq=u, ack=v
    Note left of A: 进入 FIN_WAIT_1
    Note right of B: 进入 CLOSE_WAIT (通知应用 read 返回 EOF)
    B-->>A: ACK=1, seq=v, ack=u+1
    Note left of A: 进入 FIN_WAIT_2 (半关闭状态)
    B-->>A: 剩余未完数据 (若有，seq=v..w-1)
    Note right of B: 应用处理完毕调用 close()，进入 LAST_ACK
    B-->>A: FIN=1, ACK=1, seq=w, ack=u+1
    Note left of A: 进入 TIME_WAIT (Linux 固定等待 60s)
    A->>B: ACK=1, seq=u+1, ack=w+1
    Note right of B: 收到 ACK，立即进入 CLOSED
    Note left of A: 60s 计时结束，释放 TCB 进入 CLOSED
```

---

## 五、可靠传输、流量控制与拥塞控制全景

> **重大纠错：TCP 不是“停等协议”，而且流控 ≠ 拥塞控制！**
> 早年初学者常误以为“TCP 每发一个包就停下来等对方 ACK”。事实上，TCP 使用**滑动窗口（Sliding Window）流水线机制**，在收到 ACK 之前可以连续发送多个报文段，从而把链路带宽跑满。

### 1. 两个窗口决定真实发送能力

- **接收窗口 `rwnd`（流量控制，端到端）**：由**接收端**通过 TCP 报头的 `Window Size`（+ Window Scale）通告，解决的是“**发送端别把接收端内存撑爆**”的问题。
- **拥塞窗口 `cwnd`（拥塞控制，端到网）**：由**发送端**根据丢包/RTT/ECN 信号自行估算并维护，解决的是“**别把中间路由器链路挤爆**”的问题。
- **实际有效发送窗口**：`Effective Window = min(rwnd, cwnd)`。

### 2. 拥塞控制完整演进

1. **慢启动（Slow Start）**：连接建立之初，`cwnd` 从初始值（现代 Linux 通常为 **10 MSS**）开始；每收到 1 个新 ACK，窗口按**指数级**增长（每经过 1 RTT 翻倍）。
2. **拥塞避免（Congestion Avoidance）**：当 `cwnd >= ssthresh`（慢启动阈值，Slow Start Threshold）时，切换为**线性增长**（每 1 RTT 仅增约 1 MSS），谨慎试探带宽上限。
3. **快重传与快恢复（Fast Retransmit & Fast Recovery）**：
   - **情况 A（轻度丢包——收到 3 个重复 ACK）**：说明后续报文仍能顺利到达，网络未彻底瘫痪。发送端不等超时计时器响起，立即**重传缺失报文段**，将 `ssthresh` 降为当前 `cwnd / 2`，`cwnd` 也随之减半并进入**快恢复**（不摔回慢启动起点）。
   - **情况 B（重度拥塞——RTO 超时重传）**：长时间等不到任何确认，判定网络严重拥塞。立即将 `ssthresh = max(cwnd / 2, 2 MSS)`，并将 `cwnd` **骤降重置为 1 MSS**，重新进入慢启动。
4. **现代拥塞控制算法**：
   - **CUBIC**（Linux 默认经典算法）：基于丢包反馈，用三次函数平滑逼近上次丢包前的最大窗口，在高带宽长延迟链路上表现稳定。
   - **BBR（Bottleneck Bandwidth and RTT）**：Google 提出，不再把“丢包”简单等同于拥塞，而是主动探测路径的**瓶颈带宽**与**最小 RTT**，在有随机丢包的跨洋/移动弱网下吞吐提升显著且排队延迟更低。

### 3. SACK 与 RTO 计算

- **SACK（Selective Acknowledgment，选择性确认，RFC 2018）**：传统累积 ACK 只能告知“我缺的第一个字节”，一旦窗口内同时丢了多个不连续的包，发送端可能被迫盲目重传很多已经收到的数据。开启 **SACK** 后，接收端可在 TCP Options 中精确列出已收到的乱序数据块范围，发送端只需**精准补发真正丢失的空洞**。
- **RTO（Retransmission Timeout，重传超时时间）**：内核利用每次往返测得的实时 RTT 样本，通过 **Jacobson/Karels（EWMA 指数加权移动平均 + 偏差估算）** 动态算出平滑 RTT（`SRTT`）与抖动方差（`RTTVAR`），从而设置合理的超时阈值：`RTO = SRTT + max(G, 4 × RTTVAR)`（Linux 默认最小 RTO 约 200ms）。

### 4. Nagle 算法与 Delayed ACK 的经典冲突

- **Nagle 算法**：为了减少满屏“1 字节载荷 + 40 字节包头”的微小包，当连接上仍有未被确认的数据时，发送端会暂存后续小数据，直到攒够一个 MSS 或收到前序 ACK 才发出。
- **Delayed ACK（延迟确认）**：接收端收到数据后不立刻回空 ACK，而是等约 **40~200 ms**，试图搭便车（把 ACK 顺带放进回包响应里）。
- **冲突后果**：如果双方同时开启这两项机制，发一个请求若拆成两次小 `write()`，第二次写入会被 Nagle 扣留等 ACK，而对端又在等后续数据而延迟 ACK，凭空多出 **40ms~200ms 的额外卡顿**！
- **解决方案**：对实时性敏感的 RPC、HTTP、数据库、游戏或交互式服务，在 Socket 上设置 **`TCP_NODELAY`** 禁用 Nagle 算法，并在业务层合并写入（如 `writev()` 或用户态缓冲）。

### 时序图 3：滑动窗口流水线与 3 次重复 ACK 快速重传（SACK）

```mermaid
sequenceDiagram
    autonumber
    participant S as 发送端 (Sender)
    participant R as 接收端 (Receiver)

    Note over S,R: 连续发送 4 个 1000B 数据段，无需发一个停一个
    S->>R: seq=1001..2000 (1000B)
    S--xR: seq=2001..3000 (网络丢包)
    S->>R: seq=3001..4000 (1000B 乱序到达)
    S->>R: seq=4001..5000 (1000B 乱序到达)

    R-->>S: ACK=2001 (SACK=[3001..4001]) 第 1 次重复 ACK
    R-->>S: ACK=2001 (SACK=[3001..5001]) 第 2 次重复 ACK
    Note right of R: 若再收到后续乱序段，触发第 3 次重复 ACK
    S->>R: seq=5001..6000 (1000B)
    R-->>S: ACK=2001 (SACK=[3001..6001]) 第 3 次重复 ACK

    Note left of S: 触发快重传 + 快恢复，无需等 RTO 超时
    S->>R: 仅精准重传 seq=2001..3000 (不重传 3001..6000)
    Note right of R: 空洞填补完成，连续数据一次交付应用层
    R-->>S: 累积 ACK=6001
```

---

## 六、TCP 与 UDP 安全误区纠错：SYN Flood 与反射放大

### 1. TCP SYN Flood（同步泛洪攻击）

攻击者伪造大量源 IP 发送 `SYN` 报文，服务端回复 `SYN+ACK` 后收不到第三次 `ACK`，导致**半连接队列（SYN Queue）**被塞满，正常用户无法建连。

> **常见误区纠错**：
> - 半连接队列是由 **OS 内核**（而非应用层代码）管理的，且**绝不是永久驻留**！内核会对未完成的 `SYN_RCVD` 连接进行有限次数的 `SYN+ACK` 重传（Linux `net.ipv4.tcp_synack_retries` 默认 **5 次**，按指数退避 `1+2+4+8+16+32 ≈ 63 秒` 超时后自动销毁回收）。
> - 防御的核心是**不让半连接消耗服务端内存/队列**：
>   - **SYN Cookies（Linux 内核 `tcp_syncookies`）**：当半连接队列接近满载时，服务端不再分配内存记录状态，而是把连接摘要（四元组、时间戳、MSS 等）用密钥哈希计算出一个编码值作为自己的 `seq=y` 放入 `SYN+ACK` 发回。只有真正完成第三次握手、带回合法 `ack=y+1` 的客户端，服务端才反解验证并建立真正的 Socket。
>   - **SYN Proxy（防火墙/抗 DDoS 设备代理）**：由前置网关代服务端完成三次握手，验证是真实客户端后再向后端真实服务器发起建连，彻底隔离攻击流量。

### 2. UDP 安全误区纠错

原文常有人误解“UDP 难以攻击，攻击包都靠 Kali Linux 产生，靠指纹特征就能干掉”。这是完全错误的认知：

- 恰恰相反，因为 UDP **无连接、不校验源 IP**，**UDP 反射放大攻击（Reflection & Amplification DDoS）**反而是现代互联网规模最大的 DDoS 主力！攻击者伪造受害者 IP 向开放的 DNS、NTP、SSDP、Memcached 服务器发送小查询包，诱导它们向受害者倾泻数十倍乃至上千倍体积的 UDP 响应洪峰。
- 现代防御依赖**入口源地址验证（BCP 38）**、**限速与协议加固**、**Anycast 流量清洗**及状态校验，而非简单识别“Kali 指纹”。

### 时序图 4：SYN Flood 攻击 vs SYN Cookies 防御对比

```mermaid
sequenceDiagram
    autonumber
    participant A as 攻击者 (伪造源 IP)
    participant C as 正常客户端
    participant S as 服务端内核 (Server)

    Note over A,S: 场景一：无防护下的 SYN Flood
    A->>S: 海量 SYN (伪造随机源 IP)
    Note right of S: 分配内存写入 SYN 半连接队列，回 SYN+ACK 无响应
    Note right of S: 队列打满（每项默认约 63s 后才超时清理）
    C->>S: 正常用户 SYN
    S--xC: 队列已满，直接丢弃，正常业务拒绝服务

    Note over A,S: 场景二：开启 SYN Cookies 防御
    A->>S: 海量 SYN (伪造随机源 IP)
    Note right of S: 不分配状态内存，用密钥哈希四元组算出 Cookie 作为 seq=y
    S-->>A: SYN+ACK (seq=y=Cookie)
    Note over A: 伪造 IP 收不到回包，也不会回第三次 ACK，服务端零内存损耗

    C->>S: 正常用户 SYN (seq=x)
    S-->>C: SYN+ACK (seq=y=Cookie, ack=x+1)
    C->>S: ACK (ack=y+1)
    Note right of S: 反解校验 ack-1 合法，此刻才正式分配 Socket 进入 ESTABLISHED
```

---

## 七、TCP Keepalive（保活）与 HTTP Keep-Alive 的彻底区分

### 1. TCP Keepalive（传输层死链探活）

当连接长期没有数据交互时，内核可以启用**保活计时器（Keepalive Timer）**检测对端是否已崩溃、断电或彻底断网：

- **Linux 默认参数**（注意修正“默认 10 次”的常见误传）：
  - `net.ipv4.tcp_keepalive_time = 7200`（空闲 **7200 秒 / 2 小时**后开始探测）；
  - `net.ipv4.tcp_keepalive_intvl = 75`（每隔 **75 秒**发送一次探测报文）；
  - `net.ipv4.tcp_keepalive_probes = 9`（连续 **9 次**无响应后才判定死链并关闭连接）。

### 2. 切勿与 HTTP Keep-Alive 混淆！

- **TCP Keepalive** 位于 L4 传输层，目的是**探测死链并回收资源**，默认周期长达两小时，并不负责决定 HTTP 请求结束后是否复用连接。
- **HTTP Keep-Alive** 位于 L7 应用层（HTTP/1.1 默认开启），目的是**连接复用**——告诉双方“这次 HTTP 响应发完别关 TCP 连接，下个请求继续用”。
- **应用层自定义心跳**（IM/RPC/移动端）则是业务层每隔几十秒互发 `PING/PONG`，既检测进程真实存活，又防止中间 NAT 网关静默删表。

关于三者对比、HTTP/1.0→3 演进、NAT 老化与心跳设计最佳实践，详见专题文档：[`LongLink.md`](LongLink.md)。

---

## 八、MTU、PPPoE 与 MSS 的简要关系

以太网帧最大数据载荷（MTU）通常为 **1500 字节**；宽带拨号采用的 **PPPoE（Point-to-Point Protocol over Ethernet）** 协议在以太网载荷**头部**额外占用 **8 字节**（**PPPoE 头 6 字节 + PPP 头 2 字节，全部位于头部，没有包尾**），因此 PPPoE 常见 MTU 为 **1492 字节**：

- **TCP MSS（IPv4 无选项）**：`1492 - 20(IP头) - 20(TCP头) = 1452` 字节（标准以太网 MTU 1500 时为 `1460` 字节）。
- **UDP 建议单包载荷上限（IPv4 不分片）**：`1492 - 20(IP头) - 8(UDP头) = 1464` 字节（标准以太网 MTU 1500 时为 `1472` 字节）。

> 完整的以太网帧结构、路径 MTU 发现（PMTUD）及 TCP MSS 钳制（MSS Clamping）机制详见 [`../L3-网络层/MTU.md`](../L3-网络层/MTU.md)。

---

## 九、延伸辨析：为什么 UDP SPA（单包授权）比 TCP 端口更容易“隐藏”？

在零信任 **SDP（Software Defined Perimeter，软件定义边界）** 架构中，常使用基于 UDP 的 **SPA（Single Packet Authorization，单包授权）** 技术隐藏网关端口。这里对流传较广的三种技术误区进行精准纠偏：

1. **纠错一：TCP `LISTEN` 状态并不持续占用 CPU**
   - 无论是 TCP `listen()` 还是 UDP `bind()`，进程在没有报文到达时都处于**事件驱动的休眠状态**（依赖 `epoll`/`kqueue` 等机制按需唤醒），平时均不消耗 CPU。
   - 两者真正的差异在于**协议栈对外行为**：TCP 收到针对已监听端口的 `SYN` 会自动回 **`SYN+ACK`**，收到未监听端口的 `SYN` 会回 **`RST`**，扫描器据此即可明确判断端口状态（`open` / `closed`）。
2. **纠错二：网卡工作在 L1 + L2，而非仅 L1 物理层**
   - 网卡同时负责 **L1 物理层**（光电信号转换）与 **L2 数据链路层**（帧校验、MAC 过滤）。在非混杂模式下，网卡会直接丢弃目的 MAC 不匹配本机（且非广播/多播）的以太网帧，只有合法帧才会经驱动送入内核协议栈。
3. **纠错三：标准内核 UDP 栈既不“默认静默丢弃”也不“解密 SPA”**
   - 若某个 UDP 端口**未绑定**任何进程，Linux/Unix 内核默认会向发送方回复 **`ICMP Port Unreachable`（端口不可达）**！要做到对扫描器完全无响应，必须依赖**前置防火墙（如 `iptables`/`nftables`）配置默认 `DROP` 规则**。
   - **内核标准 UDP 协议栈本身不会解密任何应用层 SPA 载荷**。真正的 SPA 架构通常是：防火墙默认丢弃所有入站连接，同时通过旁路抓包（如 `libpcap`、`NFQUEUE` 或 **eBPF/XDP**）或放行特定 UDP 端口给**用户态 SPA 守护进程**；只有该进程成功解密并验签了合法的 SPA 单包后，才动态在防火墙里为该源 IP 临时放行极短时间的业务端口访问权限。

### 总结

- **TCP 的强项**是可靠、有序与自适应拥塞控制，但默认协议栈必须显式响应握手/复位报文，难以隐藏端口存在；
- **UDP 配合防火墙 `DROP` + 用户态鉴权**可以实现“默认静默不回应、验证通过再开门”的敲门隐藏效果，这也是现代 SDP 零信任网关普遍选择 UDP SPA 的根本原因。
