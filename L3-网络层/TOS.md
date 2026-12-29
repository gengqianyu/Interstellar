# IPv4 TOS（服务类型）与 TSO（TCP 分段卸载）

> [!WARNING]
> **文件名与原内容概念纠偏提示**
>
> 本文档原文件名为 `TOS.md`，但原始笔记内容全部在讲解 **TSO（TCP Segmentation Offload，TCP 分段卸载）**，两者名称极其相似，容易混淆：
>
> - **TOS（Type of Service，服务类型）**：位于 **L3（网络层）IPv4 报头**的第 2 个字节（8 bit），用于标记数据包的 **QoS（Quality of Service，服务质量）** 优先级与拥塞通知，现代标准已演进为 **DSCP（6 bit）+ ECN（2 bit）**。
> - **TSO（TCP Segmentation Offload，TCP 分段卸载）**：位于 **L4（传输层）/ 网卡驱动与硬件层**的性能优化技术，把原本由 CPU 完成的 TCP 大包分段工作卸载给网卡硬件执行。
>
> 为保留现有文件路径并确保知识体系完整准确，本文**第一部分**系统补写真正的 **L3 IPv4 TOS / DSCP / ECN**；**第二部分**全面修正并升级原 **TSO** 笔记（含现代 Linux 内核机制与常见排查方法）。

---

## 第一部分：IPv4 TOS / DSCP / ECN（L3 网络层）

### 1.1 IPv4 报头第 2 字节的演进

在 1981 年的 RFC 791 中，IPv4 报头第 2 个字节被命名为 **TOS（Type of Service，服务类型）**，共 8 bit：

```text
历史定义（RFC 791，已废弃）：
 0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| Precedence| D | T | R | C | 0 |
+---+---+---+---+---+---+---+---+
  3 bit 优先级  延迟/吞吐/可靠/成本

现代定义（RFC 2474 / RFC 3168，当前标准）：
 0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
|         DSCP          |  ECN  |
+---+---+---+---+---+---+---+---+
|<------- 6 bit ------->|<--2b->|
```

- **DSCP（Differentiated Services Code Point，差分服务代码点，RFC 2474）**：占高 **6 bit**，可表达 64 种不同的服务类别（取值 0–63）。在 **IPv6** 报头中，对应的 8 bit 字段叫 **Traffic Class（流量类别）**，同样划分为高 6 bit DSCP 和低 2 bit ECN。
- **ECN（Explicit Congestion Notification，显式拥塞通知，RFC 3168）**：占低 **2 bit**，允许中间路由器在**不丢包**的前提下，直接标记数据包通知端到端主机网络正在发生拥塞。

### 1.2 常见 DSCP 与 PHB（逐跳行为）速查

**PHB（Per-Hop Behavior，逐跳行为）** 定义了路由器对带有特定 DSCP 标记的数据包应采取的队列调度与丢弃优先级策略：

| PHB 名称 | 二进制 DSCP | 十进制值 | 兼容老式 IPP | 典型应用场景 |
| :--- | :---: | :---: | :---: | :--- |
| **DF / Best Effort** | `000000` | `0` | 0 | 默认尽力而为转发（普通网页、下载） |
| **CS1–CS7（Class Selector）** | `xxx000` | `8,16,24,32,40,48,56` | 1–7 | 向下兼容旧版 IP Precedence；如 CS6（48）常用于路由控制协议 |
| **AF（Assured Forwarding，确保转发）** | `xxxyy0` | 如 AF11=`10`、AF21=`18`、AF31=`26`、AF41=`34` | 1–4 | 保证带宽的业务；第 4–5 位为丢弃优先级（低/中/高） |
| **EF（Expedited Forwarding，加速转发）** | `101110` | `46` | 5 | 低延迟、低抖动实时流量（VoIP 语音、视频会议、交易信令） |

> 在 Linux 中可以使用 `ping -Q`、`iperf3 -S`、`iptables -j DSCP` 或 `nftables` 设置和验证 TOS/DSCP 字节（注意：`-Q` / `-S` 通常传入的是整个 8 bit 字节值，例如 `EF = 46` 对应左移 2 位后的 `184` / `0xB8`）。

### 1.3 ECN 显式拥塞通知机制

传统 TCP 依赖**丢包**来感知拥塞，等到包丢了再重传和降速，延迟已经明显上升。ECN 两位比特定义了 4 种状态：

| ECN 位（第 6–7 bit） | 缩写 | 含义 |
| :---: | :---: | :--- |
| `00` | **Not-ECT** | 不支持/未启用 ECN |
| `10` | **ECT(0)** | 发送端支持 ECN（编码 0） |
| `01` | **ECT(1)** | 发送端支持 ECN（编码 1，亦用于 L4S 低延迟队列实验） |
| `11` | **CE** | **Congestion Experienced（遇到拥塞）**，由中间路由器打标 |

端到端 ECN 协同交互需要 IP 层（`ECT`/`CE`）与 TCP 层两个标志位——**ECE（ECN-Echo，回显拥塞）** 和 **CWR（Congestion Window Reduced，拥塞窗口已缩小）**——共同配合：

```mermaid
sequenceDiagram
    participant S as TCP 发送端
    participant R as 中间路由器 (队列快满)
    participant D as TCP 接收端

    Note over S,D: 三次握手协商启用 ECN (SYN 带 ECE+CWR，SYN-ACK 带 ECE)
    S->>R: TCP 数据包 (IPv4 TOS 低2位 = ECT(0) 即 10)
    Note right of R: 检测到队列达到 RED/AQM 阈值，不丢包，直接改写标记
    R->>D: TCP 数据包 (IPv4 TOS 低2位 = CE 即 11)
    Note right of D: 收到 CE 标记，在后续 ACK 中置位 ECE 通知发送端
    D->>S: TCP ACK (TCP 标志位 ECE = 1)
    Note left of S: 收到 ECE=1，主动缩小拥塞窗口 snd_cwnd (不等待丢包重传)
    S->>D: 后续数据包 (TCP 标志位 CWR = 1，告知已降速)
    Note right of D: 收到 CWR=1，停止继续在 ACK 中置位 ECE
```

> 可以通过 `sysctl net.ipv4.tcp_ecn` 查看或调整 Linux ECN 策略：`0` 关闭，`1` 双向主动开启，`2`（许多发行版默认值）被动支持（仅在对端请求时启用）。

---

## 第二部分：TSO（TCP 分段卸载，L4 / 网卡驱动层）

**TSO（TCP Segmentation Offload，TCP 分段卸载）** 是一种利用网卡硬件的少量计算能力、把原本由 CPU 承担的 TCP 大包分段工作转移到网卡，从而显著降低 CPU 开销并提升吞吐量的优化技术（需要网卡硬件与驱动共同支持）。

### 2.1 关闭 TSO vs 开启 TSO 的关键区别

先澄清两个最容易出错的技术点：

1. **MSS 本身已经减去了 IP 头和 TCP 头**！
   **MSS（Maximum Segment Size，最大报文段长度）** 定义为单个 TCP 报文段的最大**有效数据载荷**，在建立连接时根据两端网卡 **MTU（Maximum Transmission Unit，最大传输单元，以太网默认 1500 字节）** 减去 IP 头（IPv4 20 B / IPv6 40 B）和 TCP 头（20 B）计算得出。
   因此，单个发出的 TCP 段载荷上限是 **`min(mss_local, mss_remote)`**（若携带 TCP 选项，例如 12 字节 Timestamps 时间戳选项，再从该值中扣除选项字节数），**绝不能再次重复减去 IP 头和 TCP 头**！

2. **TSO 不会改变 TCP 握手协商出的真实 MSS！**
   对端依然只接受符合真实 MSS（如 `1460` 字节）的以太网帧。TSO 增大的只是**内核单次组装并下发给网卡驱动的“超级数据包（super-packet）”上限**（在内核中体现为 `xmit_size_goal` / `tso_size`，即 `gso_size` 的整数倍），由网卡硬件在真正把帧送上物理线路之前，按真实的 MSS 将其切分为多个合规的小帧，逐个补齐 IP 头、复制 TCP 头、递增序列号（Seq）并重算校验和。

对比如下：

```mermaid
sequenceDiagram
    participant App as 应用程序
    participant Stack as 内核 TCP/IP 协议栈
    participant Drv as 网卡驱动 / 硬件
    participant Wire as 物理链路 (MTU 1500)

    Note over App,Wire: 场景 A：关闭 TSO (纯软件分段，CPU 逐包处理)
    App->>Stack: write(64 KB 大块数据)
    Note over Stack: CPU 按真实 MSS (如 1460 B) 切分成 ~45 个 skb
    loop 每个 1460 B 数据段
        Stack->>Drv: 下发 1 个 skb (含独立 IP/TCP 头 + 软件校验和)
        Drv->>Wire: 发送 1 个标准以太网帧 (≤ 1518 B)
    end

    Note over App,Wire: 场景 B：开启 TSO (硬件分段卸载)
    App->>Stack: write(64 KB 大块数据)
    Note over Stack: CPU 仅组装 1 个超大 skb (gso_size = 1460 B，如 64 KB)，仅计算 1 次协议头框架
    Stack->>Drv: 一次性下发 1 个超大 skb (附带 gso_size/gso_segs 元数据)
    Note right of Drv: 网卡硬件按 gso_size 自动切成 ~45 帧，补齐 IP/TCP 头、递增 Seq、计算校验和
    Drv->>Wire: 连续发出 ~45 个标准以太网帧 (每帧 ≤ 1518 B)
```

> **为什么在服务器上用 `tcpdump` 抓包经常看到远大于 1500 字节（例如 60000 字节）的“超大 TCP 包”？**
>
> 这是**完全正常的现象**！因为 `tcpdump` 通过 `AF_PACKET` 抓包挂钩点位于 **TCP/IP 协议栈之后、网卡硬件分段之前**。在发送方向上，抓到的是尚未被网卡切分的 TSO/GSO“超级 skb”；在接收方向上，如果开启了 GRO/LRO，抓到的同样是已经被内核/网卡合并后的大包。真正出现在物理网线上的帧依然是合规的 ≤ 1518 字节。

### 2.2 Linux 协议栈中的实现演进

#### 旧版 Linux 2.6.x 历史参考

> 以下接口源自早期 **Linux 2.6.x** 内核源码，仅用于帮助理解设计原理；现代内核的函数签名与实现位置已重构。

在早期 Linux 2.6.x 的 `net/ipv4/tcp.c` 中：

- 应用层写入数据最终会进入 `tcp_sendmsg(struct kiocb *iocb, struct sock *sk, struct msghdr *msg, size_t size)`。
- 通过 `tcp_current_mss(struct sock *sk, int large)` 获取当前发送上限：如果网卡支持 TSO 且不是 `MSG_OOB`（带外紧急数据），会返回一个**真实 MSS 整数倍**的较大值（不超过 `65535 - IP头 - TCP头`，同时受 `/proc/sys/net/ipv4/tcp_tso_win_divisor` 与当前拥塞窗口 `snd_cwnd` 的比例约束）。
- 由于 1 个下发的 **skb（`struct sk_buff`，Linux 内核表示网络数据包的核心数据结构）** 最终对应网线上的 `N` 个真实 IP 包，内核在每个 `skb` 末尾的 `struct skb_shared_info`（通过 `skb_shinfo(skb)` 获取）中记录了分片个数与分段大小，供拥塞控制精确统计在途包数：
  - 常见辅助接口：`tcp_skb_pcount`、`tcp_skb_mss`、`tcp_inc_pcount`、`tcp_dec_pcount`、`tcp_packets_out_inc`、`tcp_packets_out_dec`、`tcp_packets_in_flight` 等。
  - 在 `tcp_snd_test` 判断拥塞窗口是否允许继续发送时，会基于上述真实分段计数而非 `skb` 数量做决策。

#### 现代 Linux 5.x / 6.x 的 GSO 框架与自动缩放

现代 Linux 内核已将分段卸载统一抽象进 **GSO（Generic Segmentation Offload，通用分段卸载）** 框架：

- **`tcp_write_xmit()`**：核心发送调度函数，综合拥塞窗口、接收窗口与 Pacing（发包节奏平滑）决定本轮发送量，并调用 **`tcp_tso_autosize()`** 动态计算目标聚合大小 `tso_size`。
  - 依据当前发送速率自适应调整，通常控制单个大包在约 1 ms 内发完（避免突发大包塞满队列造成缓冲区膨胀 Bufferbloat，同时在低速时自动退回小包降低延迟）。
- **GSO / TSO 协同**：若硬件网卡声明支持 TSO，超大 `skb` 直接透传至网卡芯片完成切分；若硬件不支持，则由内核在离开网络设备前的最后一刻（`__dev_queue_xmit()` → `dev_hard_start_xmit()` → `skb_gso_segment()`）用软件兜底切分，依然能让报文在协议栈内部以大包形式少走很多次路由、防火墙（Netfilter）与 qdisc 排队流程。
- **Big TCP（Linux 5.19+ IPv6、Linux 6.3+ IPv4）**：在 25G/100G/400G 数据中心高速网卡上，突破传统 64 KB（65535 B）上限，允许单个 GSO/GRO 超大包达到数百 KB（如 192 KB–512 KB），进一步降低协议栈遍历频率。

### 2.3 相关 Offload（卸载）技术全景对比

| 技术缩写 | 全称 | 方向 | 执行位置 | 作用与特点 |
| :--- | :--- | :---: | :---: | :--- |
| **TSO** | TCP Segmentation Offload | 发送（TX） | 网卡硬件 | 硬件将超大 TCP `skb` 按 `gso_size` 切成标准以太网帧（仅限 TCP） |
| **GSO** | Generic Segmentation Offload | 发送（TX） | 内核软件（可下沉硬件） | TSO 的通用软件化演进，支持 TCP/UDP（USO）/隧道协议，能延迟分段至驱动入口 |
| **UFO** | UDP Fragmentation Offload | 发送（TX） | 网卡硬件（**已废弃**） | 早期用于硬件做 UDP IP 分片；Linux 4.14 已移除，现代由 **USO** 取代 |
| **GRO** | Generic Receive Offload | 接收（RX） | 内核软件 | 将同流的多个连续小包合并成大包再送入协议栈，**无损保留报文边界与语义**，现代服务器默认开启 |
| **LRO** | Large Receive Offload | 接收（RX） | 网卡硬件 | 较早的硬件合包技术，可能破坏部分报头信息，在路由/桥接转发场景有兼容性隐患，多已被 GRO 替代 |
| **Checksum Offload** | 校验和卸载（TX/RX） | 双向 | 网卡硬件 | 将 IP/TCP/UDP 校验和计算从 CPU 转移给网卡芯片 |

### 2.4 常用查看与控制命令

```bash
# 查看网卡当前的 TSO / GSO / GRO / LRO / Checksum 卸载开关状态
ethtool -k eth0 | grep -E "segmentation|receive-offload|checksum"

# 临时关闭/开启 TSO（排查疑难网卡驱动 bug 或需要查看真实 wire 包长时使用）
sudo ethtool -K eth0 tso off
sudo ethtool -K eth0 tso on

# 临时关闭 GRO / GSO
sudo ethtool -K eth0 gro off gso off

# 查看当前内核 TCP ECN 开关配置
sysctl net.ipv4.tcp_ecn
```

### 2.5 附录：Linux 网络设备驱动程序体系结构

![Linux 网络设备驱动程序体系结构.jpg](<Linux 网络设备驱动程序体系结构.jpg>)
