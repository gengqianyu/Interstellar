# HTTP 数据包封装过程与软硬件分工

当你在浏览器中发起一次 HTTP 请求时，数据并不是由某一个程序一口气“打包发送”的，而是遵循 **TCP/IP 分层模型**，依次经过**用户态应用程序**、**Linux 内核协议栈**、**网卡驱动程序**和**网卡硬件**协同完成封装、发送与接收解封装。

> **核心分工速览（最容易混淆的边界）**
> - **HTTP 报文头 / TLS 记录头**：由**用户态应用程序或加密库**封装。
> - **TCP/UDP 头与 IP 头**：由**操作系统内核协议栈（传输层、网络层）**封装。
> - **ARP（地址解析）与 14 字节以太网帧头**：由**内核协议栈通用层（邻居子系统 + `eth_header()`）**完成，**不是**具体厂商的网卡驱动添加。
> - **7 字节前导码 + 1 字节帧起始定界符 + 4 字节 FCS（帧校验序列）**：由**网卡硬件（MAC 芯片）**自动计算并追加，**不是**内核或驱动程序添加。

---

## 一、发送端逐层封装过程与职责分工

下面以经典 `HTTP/1.1`（基于 `TCP` + `IPv4` + 以太网）为主线拆解，并补充 `HTTPS`（TLS）与 `HTTP/3`（QUIC/UDP）的差异。

### 1. 应用层：HTTP 报文封装（用户态应用程序）

**HTTP（HyperText Transfer Protocol，超文本传输协议）** 属于应用层协议，其报文头由**应用程序或应用层库**（如浏览器、curl、Nginx、Go `net/http`）直接生成。例如：

```text
GET /index.html HTTP/1.1\r\n
Host: example.com\r\n
User-Agent: curl/8.0\r\n
\r\n
```

- 运行空间：**用户态（User Space，普通应用程序运行的受限内存与权限空间）**，完全不涉及操作系统内核。
- 如果使用 **HTTPS（HTTP Secure，安全超文本传输协议）**，则在这一步之后、交给内核之前，还会由用户态加密库（如 OpenSSL、BoringSSL）执行 **TLS（Transport Layer Security，传输层安全协议）** 加密与记录层封装——也就是把明文 HTTP 报文加密成密文并加上 5 字节 TLS Record Header（记录头）以及认证标签（如 AES-GCM 下的 16 字节 Tag，再加上传输时可能存在的显式随机数等开销）。对于内核而言，TLS 密文只是普通的 TCP 载荷。

### 2. 传输层：TCP 分段与头部封装（内核 TCP 协议栈）

应用程序通过 **Socket API（套接字编程接口）**（如 `send()`、`write()`、`sendmsg()`）发起系统调用，把应用层数据从用户态拷贝到内核态，交给内核中的 **TCP（Transmission Control Protocol，传输控制协议）** 协议栈。

- **按 MSS 分段**：内核会根据 **MSS（Maximum Segment Size，最大报文段长度，指单个 TCP 段能携带的最大应用层载荷字节数）** 将过大的数据流拆分成多个 TCP **段（Segment，传输层协议数据单元）**。
  - 计算公式通常为：`MSS = MTU - IP 头部长度 - TCP 头部长度`。
  - 在标准以太网 **MTU（Maximum Transmission Unit，最大传输单元，指链路层单帧能承载的最大网络层数据包字节数，通常为 1500 字节）** 下：
    - IPv4（20B）+ TCP（20B）无选项时：`MSS = 1500 - 20 - 20 = 1460` 字节（若开启常见的 12 字节 TCP 时间戳选项，则实际可用载荷为 1448 字节）。
    - IPv6（40B）+ TCP（20B）无选项时：`MSS = 1500 - 40 - 20 = 1440` 字节。
- **添加 TCP 头部**：通常为 20 字节（含选项最长 60 字节），包含源端口、目的端口、序列号（Sequence Number）、确认号（ACK Number）、标志位（SYN/ACK/FIN/PSH/RST）、窗口大小、校验和等。
- **HTTP/3 路径差异**：**HTTP/3** 不再基于 TCP，而是运行在 **UDP（User Datagram Protocol，用户数据报协议）** 之上，由用户态协议栈实现 **QUIC（Quick UDP Internet Connections，基于 UDP 的快速可靠加密传输协议）**。此时用户态库直接完成多路复用、加密与按 MTU 大小打包（通常建议控制在约 1200～1252 字节以内以避免路径分片），内核传输层仅添加 **8 字节 UDP 头部**，不再做基于 MSS 的字节流分段。
- 运行空间：**内核态（Kernel Space，操作系统内核运行的高特权空间）**。

### 3. 网络层：路由查找、IP 头部封装与分片策略（内核 IP 协议栈）

TCP 段（或 UDP 数据报）交给内核网络层的 **IP（Internet Protocol，网际协议）** 协议栈处理：

1. **路由查找**：查询内核路由表（**FIB，Forwarding Information Base，转发信息库**），确定出口网卡、源 IP 地址和**下一跳（Next Hop，数据包离开本机后第一个要送往的路由器接口 IP，或直连目标主机本身）**。
2. **添加 IP 头部**：IPv4 头部通常为 20 字节（含选项最长 60 字节），包含版本、头部长度、总长度、**TTL（Time To Live，生存时间，每经过一台路由器减 1，防止路由环路）**、上层协议号（TCP 为 `6`，UDP 为 `17`，ICMP 为 `1`）、源 IP、目的 IP、头部校验和以及分片控制字段。IPv6 头部固定 40 字节。
3. **IP 分片取决于 `DF` 标志位与 PMTUD**：
   - 在 IPv4 头部中有一个 **`DF`（Don't Fragment，禁止分片）** 标志位。
   - **TCP 默认置位 `DF = 1`**：这意味着如果路径中某段链路 MTU 更小，中间路由器**不会**帮它分片，而是直接丢弃并返回 ICMP（Internet Control Message Protocol，互联网控制消息协议）“需要分片但设置了 DF”（Type 3, Code 4，携带下一跳 MTU），触发发送端执行 **PMTUD（Path MTU Discovery，路径最大传输单元发现）**，从而自动下调后续 TCP 段的 MSS，从源头避免性能极差的 IP 分片。
   - 当 **`DF = 0`** 且数据包超过出口 MTU 时（常见于某些未启用 DF 的 UDP 大包、ICMP 大包），内核才会执行 IP 分片。
   - **IPv6** 规定中间路由器**一律不允许**执行 IPv6 分片，只能由发送端根据 ICMPv6 Packet Too Big 执行 PMTUD 或源端分片。
- 运行空间：**内核态**。

### 4. 链路层通用层：ARP 解析与 14 字节以太网头封装（内核通用协议栈）

> **重要纠错**：很多资料误以为“ARP 解析和添加以太网头是网卡驱动的工作”。实际上在 Linux 内核中，它们是由**内核网络协议栈的通用层**完成的，与具体网卡硬件型号无关（无论是 Intel、Broadcom 还是虚拟网卡 `veth`，共用同一套代码）。

在 `ip_finish_output2()` 之后的流程中：

1. **邻居子系统与 ARP 解析**：内核根据下一跳 IP（同网段为目的 IP，跨网段为默认网关 IP）查询邻居缓存表（ARP Table）。若未命中，则将待发送包暂存，通过 **ARP（Address Resolution Protocol，地址解析协议）** 在局域网广播询问下一跳的 **MAC 地址（Media Access Control Address，介质访问控制地址，用于链路层单跳寻址的 48 位物理地址）**，收到应答后再继续发送。
   - IPv6 使用 **NDP（Neighbor Discovery Protocol，邻居发现协议，基于 ICMPv6）** 替代 ARP。
2. **添加 14 字节以太网帧头（`eth_header()`）**：由内核通用以太网模块（`net/ethernet/eth.c` 中的 `eth_header()`）调用 `skb_push()` 在数据包前端压入 14 字节头部：
   - **目的 MAC（6 字节）**：下一跳设备（目标主机或网关路由器接口）的 MAC。
   - **源 MAC（6 字节）**：本机出口网卡的 MAC。
   - **EtherType（2 字节，以太网类型字段）**：标识上层网络协议：
     - **`0x0800`**：特指 **IPv4**（并非泛指所有 IP）。
     - **`0x86DD`**：**IPv6**。
     - **`0x0806`**：**ARP**。
     - **`0x8100`**：IEEE 802.1Q VLAN（虚拟局域网）标签。
3. **排队规则与驱动交接**：封装好以太网头的数据帧通过 `dev_queue_xmit()` 进入 **QDisc（Queueing Discipline，排队规则）** 进行流控/排队，最后才交给具体**网卡驱动程序**的 `ndo_start_xmit()` 函数。
- **网卡驱动程序真正做什么？** 它不改写协议头（除硬件卸载标志设置外），主要负责：**DMA（Direct Memory Access，直接内存访问）地址映射**、将描述符写入 **Tx Ring Buffer（发送环形缓冲区）**，并写寄存器（Doorbell，“敲门”）通知网卡硬件来取数据。

### 5. 物理发送与帧边界封装（网卡硬件）

网卡硬件（MAC 芯片 + PHY 物理层芯片）通过 DMA 把主机内存中的以太网帧数据读取到网卡内部缓存后，**由硬件自动完成**：

- **追加 4 字节 FCS（Frame Check Sequence，帧校验序列）**：网卡 MAC 芯片对帧内容自动计算 **CRC-32（32 位循环冗余校验码）** 并附加到帧尾，用于链路层差错检测。
- **前置 7 字节 Preamble（前导码）+ 1 字节 SFD（Start Frame Delimiter，帧起始定界符）**：用于接收端物理时钟同步并标示帧的正式开始（严格意义上属于物理层封装开销，软件和抓包工具 `tcpdump` 均看不到它们）。
- **物理信号调制**：PHY 芯片将比特流编码为电信号（双绞线）、光信号（光纤）或无线射频信号（Wi-Fi，遵循 802.11 帧格式而非以太网 II 帧）发送到传输介质。此外，每两个帧之间还会留出相当于 **12 字节传输时间的 IFG（Inter-Frame Gap，帧间距）**。

---

## 二、完整的以太网封装字节布局

```text
+---------------+---------+--------------+--------------+-----------+-------------+------------+---------+---------+
| Preamble (7B) | SFD(1B) | Dst MAC (6B) | Src MAC (6B) | Type (2B) | IP Hdr(20B) | TCPHdr(20B)| Payload | FCS(4B) |
+---------------+---------+--------------+--------------+-----------+-------------+------------+---------+---------+
|<---- 网卡硬件生成 ----->|<--- 内核通用层 eth_header() --->|<--- IP --->|<--- TCP --->|<- TLS/HTTP->|<- 硬件 ->|
```

> **提示**：我们常说的“以太网帧最大 1518 字节”是指 `14B 帧头 + 1500B MTU + 4B FCS`（带 VLAN 标签时为 1522 字节），不包含物理层的 8 字节 Preamble/SFD 和 12 字节帧间距。

---

## 三、接收端逐层解封装分工

接收端的处理恰好是发送端的逆过程，各层职责对称：

1. **网卡硬件（L1/L2 硬件层）**：
   - 接收光电信号并还原为比特流，利用 Preamble/SFD 同步并剥离它们。
   - **校验 4 字节 FCS（CRC-32）**：校验失败直接硬件丢弃并计数；校验通过后剥离 FCS。
   - 检查目的 MAC（是否为本机 MAC、广播 MAC 或已加入的组播 MAC，混杂模式除外），通过 DMA 将帧写入主机内存预分配的 Rx Ring Buffer。
2. **网卡驱动与 NAPI（内核驱动层）**：
   - 触发硬中断后屏蔽该队列中断，由 **NAPI（New API，中断与轮询结合的收包机制）** 批量取出数据帧并构造内核包元数据 `sk_buff`。
   - 调用通用函数 **`eth_type_trans()`** 记录以太网头位置、读取 `EtherType` 存入 `skb->protocol`，并剥离 14 字节以太网头。
3. **内核 IP 协议栈（L3 网络层）**：
   - 根据 `skb->protocol`（如 `0x0800`）进入 `ip_rcv()`，校验 IPv4 版本、长度和头部校验和，查路由确认目标 IP 属于本机后，在 `ip_local_deliver_finish()` 剥离 IP 头部，按协议号分发给上层。
4. **内核 TCP/UDP 协议栈（L4 传输层）**：
   - 进入 `tcp_v4_rcv()`（或 `udp_rcv()`），校验传输层校验和，根据四元组（源 IP、源端口、目的 IP、目的端口）找到目标 Socket，处理 TCP 序列号/乱序重排/确认号后，把有效载荷放入 Socket 接收队列并唤醒用户态进程。
5. **用户态应用程序（L7/TLS 应用层）**：
   - 进程通过 `read()` / `recv()` 把字节流从内核拷贝到用户态缓冲区（如果是 HTTPS 则先经 TLS 解密），最后由 HTTP 解析器还原请求/响应头与正文（Body）。

---

## 四、跨路由器转发：逐跳改 MAC、端到端 IP 不变

假设客户端主机 A（`192.168.1.10`，`MAC_A`）访问远端服务器 B（`203.0.113.20`，`MAC_B`），中间经过路由器 R（LAN 口 `192.168.1.1`/`MAC_R1`，WAN 口 `198.51.100.1`/`MAC_R2`）。在**没有 NAT（Network Address Translation，网络地址转换）**的前提下：

| 链路跳段 | 源 IP | 目的 IP | 源 MAC | 目的 MAC |
| --- | --- | --- | --- | --- |
| **主机 A → 路由器 R** | `192.168.1.10` | `203.0.113.20` | `MAC_A` | **`MAC_R1`（网关）** |
| **路由器 R → 服务器 B** | `192.168.1.10` | `203.0.113.20` | **`MAC_R2`** | **`MAC_B`**（或下一跳路由器） |

- **IP 地址端到端不变**（仅当经过 NAT/SNAT/DNAT 设备时才会被改写）：负责标识通信双方主机。
- **MAC 地址逐跳重写**：路由器收到帧后剥离旧以太网头、将 IP 头部 TTL 减 1 并重算 IP 校验和，查询下一跳路由和 ARP 后**重新封装全新的源/目的 MAC**。
- **二层交换机（Switch）**只根据目的 MAC 在同网段内转发帧，**不会**修改源/目的 MAC，也不会修改 IP 或 TTL。

---

## 五、各层开销汇总与协议对比

### 1. 典型协议栈头部开销汇总表（以太网 IPv4 场景）

| 层级 | 协议 / 字段 | 常见字节开销 | 负责组件 | 说明 |
| --- | --- | --- | --- | --- |
| 物理层 | Preamble + SFD（+ IFG） | 8 B（+12 B 间距） | 网卡硬件（MAC/PHY） | 仅线缆传输时存在，抓包不可见 |
| 链路层 | 以太网帧头（II 型） | 14 B | 内核通用层 `eth_header()` | 若带 802.1Q VLAN 标签则为 18 B |
| 链路层 | FCS（CRC-32 帧尾） | 4 B | 网卡硬件（MAC 芯片） | 硬件自动计算/校验，软件不可见 |
| 网络层 | IPv4 头 / IPv6 头 | 20 B / 40 B | 内核 IP 协议栈 | IPv4 带选项时最长 60 B |
| 传输层 | TCP 头 / UDP 头 | 20 B / 8 B | 内核 TCP/UDP 协议栈 | TCP 含时间戳选项时常见 32 B |
| 安全层 | TLS 1.3 记录开销 | 约 22 B / 记录 | 用户态 TLS 库 | 5B Record Header + 1B ContentType + 16B AEAD Tag |
| 应用层 | HTTP/1.1 文本头 | 数十至数千 B | 用户态应用程序 | HTTP/2、HTTP/3 采用二进制帧与头部压缩 |

> 以普通 **IPv4 + TCP（无选项）** 为例，单帧最大有效载荷率为：`1460 / (1518 + 8 + 12) ≈ 94.9%`。

### 2. TCP 分段 vs IP 分片对比

| 对比维度 | TCP 分段（Segmentation） | IP 分片（Fragmentation） |
| --- | --- | --- |
| **执行层级** | 传输层（L4） | 网络层（L3） |
| **触发依据** | **MSS**（通常由三次握手协商 + 路径 MTU 限制） | **MTU** 且 IPv4 **`DF = 0`**（IPv6 中间路由器禁止分片） |
| **执行节点** | 仅**源主机**（或开启 TSO 时由源端网卡硬件执行） | 源主机或**中间路由器**（仅 IPv4 且 `DF=0`） |
| **重组节点** | 仅**目的主机** TCP 协议栈 | 目的主机 IP 协议栈（NAT/防火墙有时需提前重组） |
| **丢包影响** | 只需**重传丢失的那个 TCP 段** | 任意一个分片丢失，**整个 IP 包都要全部重传** |
| **推荐实践** | TCP 默认置 `DF=1` 配合 PMTUD，尽量只分段不分片 | 尽量避免（易引发丢包放大与防火墙丢弃） |

---

## 六、HTTP/HTTPS 端到端封装与解封装时序图

```mermaid
sequenceDiagram
    autonumber
    participant CApp as 客户端应用(用户态)
    participant CStack as 客户端内核协议栈
    participant CDrv as 客户端网卡驱动
    participant CNIC as 客户端网卡硬件
    participant Rtr as 路由器(L3)
    participant SNIC as 服务端网卡硬件
    participant SDrv as 服务端网卡驱动
    participant SStack as 服务端内核协议栈
    participant SApp as 服务端应用(用户态)

    Note over CApp: 构造 HTTP 报文(HTTPS 先由用户态 TLS 加密)
    CApp->>CStack: 系统调用 send() 将应用数据拷贝至内核
    Note over CStack: TCP 按 MSS 分段并封装 20B TCP 头
    Note over CStack: IP 查 FIB 路由,封装 20B IP 头(DF=1)
    Note over CStack: 邻居子系统查 ARP/NDP 获取网关 MAC
    Note over CStack: eth_header() 封装 14B 以太网头(0x0800 IPv4)
    CStack->>CDrv: dev_queue_xmit() 经 QDisc 交由 ndo_start_xmit()
    Note over CDrv: DMA 映射并写入 Tx Ring,敲 Doorbell
    CDrv->>CNIC: 通知网卡取包发送
    Note over CNIC: 硬件 DMA 读包,自动追加 4B FCS 与 8B Preamble/SFD
    CNIC->>Rtr: 物理信号传输以太网帧(Dst MAC = 网关)
    Note over Rtr: 剥帧头,TTL 减 1 并重算校验和,IP 端到端不变
    Note over Rtr: 重查路由与下一跳 ARP,封装新源目 MAC
    Rtr->>SNIC: 转发新以太网帧(Dst MAC = 服务端)
    Note over SNIC: 剥 Preamble/SFD,校验并剥离 4B FCS
    SNIC->>SDrv: DMA 写入预分配 Rx Ring 页并触发中断/NAPI
    SDrv->>SStack: 构造 skb,调 eth_type_trans() 剥 14B 帧头
    Note over SStack: ip_rcv() 校验 IP 头,本地接收并剥 IP 头
    Note over SStack: tcp_v4_rcv() 校验/重组,入 Socket 接收队列
    SStack->>SApp: 唤醒进程,read()/recv() 拷贝载荷至用户态
    Note over SApp: HTTPS 执行 TLS 解密,最后解析 HTTP 请求
```
