# OSI 七层模型与 TCP/IP 参考模型详解

## 一、基本概念

- **协议（Protocol）**：数据在网络中传输时双方共同遵守的规则（如 Ethernet、ARP、IPv4/IPv6、ICMP、TCP、UDP、HTTP、DHCP、NAPT）。**协议本身不产生数据**，产生数据的是遵循协议的应用程序。
- **协议栈（Protocol Stack）**：按分层协作原则组织起来的一组协议集合（例如操作系统内核中的 TCP/IP 协议栈）。
- **ISO 与 IETF**：
  - **ISO（International Organization for Standardization，国际标准化组织）** 制定了著名的 **OSI（Open Systems Interconnection，开放式系统互连）七层参考模型**。
  - **TCP/IP 模型**由美国国防部 **DARPA** 与 **IETF（Internet Engineering Task Force，互联网工程任务组）** 在工程实践中发展演进，**并非由 IETF “接管”了 OSI**——两者是并行的标准体系，TCP/IP 因实现简洁高效而成为事实上的互联网标准。

---

## 二、OSI 七层模型与 TCP/IP 模型全景对照

### 1. 各层分工纠偏

> **重要纠错**：很多旧笔记会把 L5～L7 误称为“操作系统层”，把 L1～L4 误称为“数据转发层”。更准确的现代系统视角是：
> - **L5～L7（会话、表示、应用层）**：属于**面向应用的高层**，绝大多数逻辑在**用户态应用程序或应用层库**（如浏览器、Nginx、OpenSSL）中实现。
> - **L2～L4（链路、网络、传输层）**：主要在**操作系统内核网络协议栈**中实现（网络设备如交换机工作在 L2，路由器工作在 L3）。
> - **L1（物理层）与 L2 底层**：由**网卡硬件（MAC/PHY 芯片）**与物理介质实现。

### 2. OSI 七层 vs TCP/IP 四层 vs 五层教学模型对照表

| OSI 七层 | TCP/IP 四层（RFC 1122 标准名） | 五层教学模型 | 标准 PDU（协议数据单元） | 常见协议 | 典型设备 / 实现位置 |
| --- | --- | --- | --- | --- | --- |
| **7 应用层（Application）** | **应用层（Application）** | 应用层 | **Message / Data（报文/数据）** | HTTP/1.1/2/3、DNS、SMTP、SSH、FTP、DHCP | 用户态应用程序 |
| **6 表示层（Presentation）** | 应用层 | 应用层 | Data | TLS/SSL、UTF-8、JSON、Gzip、JPEG | 用户态库/应用程序 |
| **5 会话层（Session）** | 应用层 | 应用层 | Data | HTTP Cookie/Session、RPC 会话、NetBIOS | 用户态应用程序 |
| **4 传输层（Transport）** | **传输层（Transport）**（旧称主机到主机层） | 传输层 | **Segment（TCP 段）/ Datagram（UDP 数据报）** | TCP、UDP、QUIC（用户态基于 UDP） | 操作系统内核 / 防火墙 |
| **3 网络层（Network）** | **互联网层（Internet）** | 网络层 | **Packet（分组 / IP 数据包）** | IPv4、IPv6、ICMP、IGMP、IPsec、OSPF、BGP | 路由器（Router）/ 三层交换机 |
| **2 数据链路层（Data Link）** | **网络接口层（Link / Network Access）** | 数据链路层 | **Frame（数据帧）** | Ethernet II、802.11 Wi-Fi、PPP、HDLC、ARP（2.5 层） | 交换机（Switch）/ 网桥 / 网卡 MAC |
| **1 物理层（Physical）** | 网络接口层 | 物理层 | **Bit（比特流）** | 1000BASE-T、光纤、RJ45、无线电波 | 集线器（Hub）/ 中继器 / 网卡 PHY |

### 3. 厘清 PDU 与 SDU

- **SDU（Service Data Unit，服务数据单元）**：第 N 层从上层（第 N+1 层）**接收过来、尚未加上本层头部**的原始数据。
- **PDU（Protocol Data Unit，协议数据单元）**：第 N 层给 SDU **加上本层协议头部（以及可能的尾部）后**形成的完整数据单位。
- 简记关系：**`第 N 层 PDU = 第 N 层头 + 第 N 层 SDU（即第 N+1 层 PDU）`**。

---

## 三、高层（L5～L7）：面向应用的服务

### 1. 应用层

为具体应用程序提供网络通信规则和语义。常见应用与传输层协议、端口对应关系：

- **基于 TCP 的经典协议**：HTTP（80）、HTTPS（443）、SSH（22）、Telnet（23）、SMTP（25）、FTP（控制连接 21、数据连接 20）。
- **基于 UDP 的经典协议**：TFTP（69）、DHCP（服务端 67 / 客户端 68）、NTP（123）、**HTTP/3**（基于 **QUIC / UDP 443**）。
- **同时使用 UDP 与 TCP 的协议**：**DNS（Domain Name System，域名系统）** 默认查询使用 **UDP 53**；当响应超过报文上限被截断（TC 标志置 1）或执行区域传送（AXFR）时，会切换使用 **TCP 53**（另有 DNS-over-TLS 使用 TCP 853）。

#### IANA 端口号三段标准划分（共 16 位，`0～65535`）

| 端口范围 | 官方名称 | 说明与用途 |
| --- | --- | --- |
| **`0～1023`** | **知名端口 / 系统端口（Well-Known / System Ports）** | 分配给核心系统与公共服务（如 22 SSH、53 DNS、80 HTTP、443 HTTPS；`0` 为保留端口） |
| **`1024～49151`** | **注册端口（Registered Ports）** | 由 **IANA（互联网号码分配机构）** 登记给厂商与常见应用（如 3306 MySQL、6379 Redis、8080 代理） |
| **`49152～65535`** | **动态端口 / 临时端口（Dynamic / Ephemeral Ports）** | 供客户端发起连接时由操作系统临时分配（Linux 默认常见为 `32768～60999`） |

### 2. 表示层

解决通信双方“**是否看得懂彼此的数据**”的问题，涵盖字符集编码（UTF-8/ASCII）、序列化格式（JSON/Protobuf）、数据压缩（Gzip/Brotli）、加密解密（TLS/SSL）以及字节序（大端/小端）。

### 3. 会话层

负责在客户端与服务端应用程序之间建立、维护和管理**应用级会话状态**。

- **类比纠错**：如果把打电话作比喻，**电话号码**更像是 **IP 地址 + 端口号**（用来寻址和连接对端）；而 HTTP 中的 **Cookie / Session** 则像是接通电话后用来确认对方身份和上次聊到哪里的**暗号或预约编号**。
- **HTTP 请求/响应模型与 TCP 连接不是一回事**：一次 TCP 长连接上可以承载多次 HTTP 请求（HTTP/1.1 Keep-Alive 或 HTTP/2 多路复用）；反过来，一次完整的会话也可以跨越多次 TCP 断线重连，靠 Cookie/Token 保持身份连续。

---

## 四、下层（L1～L4）：内核协议栈与网络转发

### 1. 传输层（Layer 4）

> 注意标准名称为**传输层**（不是“传输控制层”）。

使用 **TCP（Transmission Control Protocol，传输控制协议）** 和 **UDP（User Datagram Protocol，用户数据报协议）**，通过 **源端口（Src Port）/ 目的端口（Dst Port）** 实现**端到端（进程到进程）**的通信复用。

- **MSS（Maximum Segment Size，最大报文段长度）仅属于 TCP**：TCP 是字节流协议，发送方根据以太网 **MTU（最大传输单元，通常 1500B）** 推导出的 MSS（IPv4 无选项时通常 1460B）把数据流切成多个 **Segment**，接收方再重组。
- **UDP 不按 MSS 分段**：UDP 保留应用层消息边界，一次发送就是一个 **Datagram（数据报）**。如果 UDP 数据报大于 MTU，在 IPv4 `DF=0` 时会触发网络层 **IP 分片**，在 `DF=1` 时则直接失败（返回 `EMSGSIZE`）。

### 2. 网络层（Layer 3）

使用 **IPv4 / IPv6 / ICMP** 等协议，格式为 `IP Header | L4 Header | Payload`，通过 **源 IP / 目的 IP** 标识端到端通信主机。**路由器（Router）** 工作在这一层，依据路由表实现跨网段的数据转发。

- **IP 地址端到端不变**（前提是不经过 NAT 网络地址转换设备）。

### 3. 数据链路层（Layer 2）

常用协议有 **Ethernet II（以太网）**、**802.11（Wi-Fi）**、**PPP（点到点协议）** 和 **HDLC（高级数据链路控制）**。数据帧结构为：`L2 Header | L3 Packet | FCS`。

- **以太网 MAC 地址仅单跳有效，跨路由器逐跳重写**：

```mermaid
flowchart LR
    subgraph SameNet["场景一：同网段直连"]
        PCA1(["PC-A"]) <-->|"SIP=A, DIP=B<br/>SMAC=A, DMAC=B"| PCB1(["PC-B"])
    end

    subgraph CrossNet["场景二：跨网段通信（IP 不变，MAC 逐跳重写）"]
        PCA2(["PC-A"]) -->|"跳段 1 (PC-A -> R1)<br/>SIP=A, DIP=B / SMAC=A, DMAC=R1_left_MAC (网关)"| SW1["交换机 SW1<br/>[L2 透传不改 MAC]"]
        SW1 --> R1["路由器 R1<br/>[L3 网关重写 MAC]"]
        R1 -->|"跳段 2 (R1 -> PC-B)<br/>SIP=A, DIP=B / SMAC=R1_right_MAC, DMAC=B"| PCB2(["PC-B"])
    end
```

  - **二层交换机（Switch）** 查询 MAC/CAM 转发表在同网段转发，**不会**修改源/目的 MAC。
  - **路由器（Router）** 仅在收到目的 MAC 指向自己接口（或广播）的帧时拆掉二层头，TTL 减 1、重查下一跳路由后**重新封装全新的源/目的 MAC**。
- **PPP / HDLC 的地址字段**：点到点链路上只有唯一对端，不使用 48 位 MAC 地址。**PPP 协议的 Address（地址）字段固定填充为 `0xFF`**（表示所有站点的广播地址），Control 字段固定为 `0x03`。

### 4. TCP/IP 常见封装格式示例与纠错

```text
Ethernet II | IPv4 | TCP | HTTP | FCS           应用层协议 HTTP
Ethernet II | IPv4 | OSPF | FCS                 网络层路由协议(协议号 89, 公有)
Ethernet II | IPv4 | EIGRP | FCS                网络层路由协议(协议号 88, 思科提出/已公开部分规范)
Ethernet II | ARP (28B) | Padding (18B) | FCS   2.5 层地址解析协议(无 IP 头,需补齐至最小 60B)
Ethernet II | IPv4 | UDP | RTP | 语音载荷 | FCS  VoIP 网络电话(VoIP 为应用层语音载荷,由 RTP 承载)
```

> **说明**：
> - **ARP** 常被称为 **2.5 层协议**——它不经过 IP 头封装，直接封装在以太网 II 帧内（`EtherType = 0x0806`）。因为 14B 帧头 + 28B ARP 报文 = 42B，小于以太网最小帧长 64B（去 4B FCS 为 60B），所以硬件/发送端会自动补充 **18B Padding（填充字节）**。
> - **TCP/IP 可以“越层封装”**（注意不是“跃层”）：例如 OSPF 直接封装在 IP 上而不经过 TCP/UDP，ARP 直接封装在以太网上而不经过 IP，不像 OSI 理论模型那样强调严格逐层包覆。

---

## 五、广播域、冲突域与设备转发差异

| 对比维度 | 集线器（Hub，L1） | 二层交换机（Switch，L2） | 路由器（Router，L3） |
| --- | --- | --- | --- |
| **工作层级** | 物理层（L1） | 数据链路层（L2） | 网络层（L3） |
| **转发依据** | 无（全端口广播比特流） | **目的 MAC 地址**（查 MAC/CAM 表） | **目的 IP 地址**（查路由表 FIB） |
| **冲突域（Collision Domain）** | 所有端口**共享 1 个**冲突域 | **每个端口独立 1 个**冲突域（隔离冲突） | 每个接口独立 1 个冲突域 |
| **广播域（Broadcast Domain）** | 所有端口同属 1 个广播域 | 默认所有端口**同属 1 个**广播域（需靠 VLAN 隔离） | **每个接口独立 1 个**广播域（**隔离广播**） |
| **修改 MAC / IP / TTL？** | 均不修改 | 均不修改 | **重写源/目 MAC、TTL 减 1**（无 NAT 时 IP 不变） |

### 什么是网关（Gateway）？

**默认网关（Default Gateway）** 就是连接本局域网、负责把数据转发到其他网段的**路由器接口**（即本网段的“出口”）。例如拓扑 `PC-A — SW1 — R1 — PC-B` 中，`R1` 连接 `SW1` 的左侧接口 IP 就是 `PC-A` 的网关。

![TCP-IP.gif](TCP-IP.gif)

---

## 六、跨网段通信各层封装与逐跳 MAC/IP 变化时序图

```mermaid
sequenceDiagram
    autonumber
    participant PCA as PC-A(10.0.1.10 / MAC_A)
    participant SW1 as 交换机 SW1(L2)
    participant R1 as 路由器 R1(左10.0.1.1/MAC_R1, 右10.0.2.1/MAC_R2)
    participant PCB as PC-B(10.0.2.20 / MAC_B)

    Note over PCA: 用户态封装 HTTP → 内核封装 TCP(MSS分段) → 封装 IP(SIP=10.0.1.10, DIP=10.0.2.20)
    Note over PCA: 判定目标跨网段,ARP 获取网关 R1 左侧 MAC_R1
    PCA->>SW1: 以太网帧 [SMAC=MAC_A, DMAC=MAC_R1 | SIP=10.0.1.10, DIP=10.0.2.20 | TCP | HTTP]
    Note over SW1: 查 CAM 表按 DMAC=MAC_R1 转发(不改 MAC、IP 或 TTL)
    SW1->>R1: 原样转发帧 [SMAC=MAC_A, DMAC=MAC_R1 | SIP=10.0.1.10, DIP=10.0.2.20]
    Note over R1: DMAC 命中自己，剥离旧以太网头并将 IP TTL 减 1 重算 IP 校验和
    Note over R1: 查路由表确认直连 10.0.2.0/24,ARP 获取 PC-B 的 MAC_B
    Note over R1: 重封装新以太网头 [SMAC=MAC_R2, DMAC=MAC_B] (无 NAT 时 IP 不变!)
    R1->>PCB: 新帧 [SMAC=MAC_R2, DMAC=MAC_B | SIP=10.0.1.10, DIP=10.0.2.20 | TCP | HTTP]
    Note over PCB: 逐层解封装: 校验 FCS → 剥 ETH → 剥 IP → TCP 重组 → 用户态解析 HTTP
```
