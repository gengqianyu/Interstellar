# Linux 内核网络协议栈出站（Egress）发包全链路详解

与入站（Ingress）的“硬件中断驱动 + 轮询拉取”不同，出站（Egress）本质上是**由用户态系统调用主动驱动、自顶向下层层封装**的过程。数据包从应用程序下沉，依次经过 Socket 缓存、传输层、网络层（路由 + Netfilter）、链路层（邻居/ARP + `eth_header()`）、TC Egress 与 QDisc 排队规则，最终经网卡驱动 DMA 映射后发送至物理介质。

---

## 一、Linux 内核出站（Egress）完整架构流程图

```mermaid
flowchart TB
    subgraph UserZone["用户态进程 (User Space App)"]
        AppSend(["用户态应用<br/>write() / send() / sendto() / sendmsg()"])
    end

    subgraph L4Out["1. Socket 与传输层 (Layer 4 - TCP / UDP)"]
        SysSend["sys_sendmsg() / inet_sendmsg()"]
        UdpSend["UDP: udp_sendmsg()<br/>先查路由 -> ip_make_skb() -> udp_send_skb()<br/>常使用 sock_alloc_send_skb()"]
        TcpSend["TCP: tcp_sendmsg()<br/>sk_stream_alloc_skb() / sk_page_frag<br/>入 sk_write_queue -> tcp_write_xmit() (滑动窗口/拥塞控制/TSO)<br/>原 skb 留 tcp_rtx_queue，skb_clone() 副本下发"]

        SysSend --> UdpSend
        SysSend --> TcpSend
    end

    subgraph L3Out["2. 网络层 (Layer 3 - IPv4)"]
        TcpIpOut["TCP: __ip_queue_xmit()<br/>查路由 -> 立即构建 IP 头"]
        UdpIpOut["UDP: ip_send_skb()<br/>路由与 IP 头已在 ip_make_skb() 完成"]
        IpLocalOut["ip_local_out()<br/>计算 IPv4 头校验和 -> 触发 NF_INET_LOCAL_OUT (OUTPUT)<br/>若 DNAT 改了目的 IP，重查路由"]
        IpOutput["ip_output()<br/>触发 NF_INET_POST_ROUTING (mangle -> nat / SNAT)"]
        IpFinish["ip_finish_output()<br/>仅超 MTU 的 UDP/ICMP (DF=0) 走 ip_fragment()"]

        TcpIpOut --> IpLocalOut
        UdpIpOut --> IpLocalOut
        IpLocalOut --> IpOutput
        IpOutput --> IpFinish
    end

    subgraph L2Out["3. 链路层通用层、TC Egress 与 QDisc"]
        ArpLookup["ip_finish_output2()<br/>邻居子系统查 ARP 表获取下一跳 MAC"]
        EthHdr["eth_header()<br/>skb_push(14B) 压入以太网帧头 (Src/Dst MAC + EtherType)"]
        DevXmit["__dev_queue_xmit()"]
        TCEgress["TC Egress Hook / eBPF (sch_handle_egress)<br/>位于 QDisc 之前"]
        QDisc[("QDisc 排队规则<br/>如 fq_codel / pfifo_fast 整形/限速")]

        ArpLookup --> EthHdr
        EthHdr --> DevXmit
        DevXmit --> TCEgress
        TCEgress --> QDisc
    end

    subgraph L1Out["4. 驱动与网卡硬件发送层 (Driver & NIC Hardware)"]
        ValidateSkb["validate_xmit_skb()<br/>GSO 纯软件延迟分段 (CPU 切片) / 校验和检查"]
        StartXmit["ndo_start_xmit()<br/>DMA 映射 -> 填 Tx Ring -> 敲 Doorbell 寄存器"]
        NicTx["物理网卡 NIC<br/>DMA 读帧 -> 硬件算 L4 校验和 (CHECKSUM_PARTIAL)<br/>追加 4B FCS 与 8B Preamble/SFD -> 发送光电信号"]
        TxDone["Tx 完成中断 / NAPI<br/>解 DMA 映射 -> napi_consume_skb() 释放克隆 skb"]
        AckFree["后续收到对端 ACK<br/>tcp_clean_rtx_queue() 释放重传队列原 skb 与数据页"]

        ValidateSkb --> StartXmit
        StartXmit --> NicTx
        NicTx --> TxDone
        NicTx --> AckFree
    end

    AppSend -->|"系统调用陷入内核 + copy_from_user"| SysSend
    TcpSend --> TcpIpOut
    UdpSend --> UdpIpOut
    IpFinish --> ArpLookup
    QDisc --> ValidateSkb
```

---

## 二、出站五大核心阶段深度拆解

### 阶段一：系统调用与内存分配（区分 TCP 与 UDP）

应用程序调用 `write()` / `send()` / `sendto()` / `sendmsg()` 陷入内核，经 `inet_sendmsg()` 分发至对应协议栈：

- **TCP 分配方式**：主要使用 **`sk_stream_alloc_skb()`** 创建 `sk_buff` 元数据，并利用 Socket 缓存的 **`sk_page_frag`（页分片分配器）** 把多次小写入聚合成连续的物理页片段，避免频繁向内核伙伴系统申请内存。
- **UDP / RAW 分配方式**：主要使用 **`sock_alloc_send_skb()`** 分配 `sk_buff` 与线性数据缓冲区（或配合 `ip_append_data()` 构建）。
- **用户态数据拷贝**：调用 `copy_from_user()` 把用户缓冲区的字节拷贝到内核缓冲区（若是 `sendfile()` 零拷贝，则直接把 Page Cache 物理页挂载到 `skb_shared_info->frags[]`）。

### 阶段二：传输层封装（L4 - TCP vs UDP）

#### 1. UDP 路径（`udp_sendmsg()`）

UDP 是无连接的，**先查路由再封装发送**：

1. **路由查找**：调用 `ip_route_output_flow()` 查路由表，确定出口网卡、源 IP 和下一跳。
2. **构建 `skb`（必要时分片）**：调用 **`ip_make_skb()`** 把用户数据装配成 `skb` 链（若未启用 `DF` 且总长大于出口 MTU，直接按 IP 分片大小切开）。
3. **填充 UDP 头与校验和**：调用 **`udp_send_skb()`** 压入 8 字节 UDP 头部并计算校验和（若开启硬件校验和卸载，则先计算伪首部校验和）。
4. **交付网络层**：直接调用 **`ip_local_out()`**。

#### 2. TCP 路径（`tcp_sendmsg()` → `tcp_write_xmit()`）

TCP 必须保障可靠传输、有序性与拥塞控制：

1. 数据先追加到 Socket 发送/写队列 **`sk_write_queue`**（并受发送缓冲区 **`sk_sndbuf`** 上限约束）。
2. **`tcp_write_xmit()`** 结合 Nagle 算法、对端接收窗口（rwnd）与本端拥塞窗口（cwnd）判断是否发送以及一次发多少字节（开启 TSO/GSO 时可一次发出最大 64KB 巨型段）。
3. **发送前执行 `skb_clone()`（关键机制）**：
   - 在真正把报文下发给 IP 层之前（`__tcp_transmit_skb()`），TCP **克隆一份 `skb`**。
   - **原始 `skb`** 留在重传队列 **`tcp_rtx_queue`** 中，等待对端 ACK（确认报文）到来；如果丢包超时，随时可以再次克隆重传。
   - **克隆 `skb`** 填充 TCP 头部（源/目的端口、Seq、Ack、标志位、窗口、时间戳选项）后，交付网络层的 `__ip_queue_xmit()`。

### 阶段三：网络层路由、IP 头构建与 Netfilter（纠正核心顺序）

> **重大内核顺序纠错**：很多文章误以为“TCP 在 `OUTPUT` 链之后才在 `ip_output()` 里构建 IP 头”。实际上在 Linux 内核中：
> - **`__ip_queue_xmit()` 查完路由后立刻就构建了 IPv4 头部**；
> - **`ip_local_out()` 负责计算 IPv4 头部校验和，然后再触发 `NF_INET_LOCAL_OUT`（`OUTPUT` 链）**；
> - 若 `OUTPUT` 链发生 DNAT 修改了目的 IP，才调用 `ip_route_me_harder()` 重新查路由；
> - 最后进入 `ip_output()` 触发 `NF_INET_POST_ROUTING`（`POSTROUTING` 链）。

1. **路由查找与 IP 头构建（TCP：`__ip_queue_xmit()`）**：
   - 优先复用 Socket 缓存的路由（`sk_dst_check()`），失效则调 `ip_route_output_ports()` 查询 **FIB（Forwarding Information Base，转发信息库）**。
   - 查得出口网卡与源 IP 后，**立即**在 `skb` 前端压入 20 字节 IPv4 头部（版本、TTL、协议号 `6`、源/目的 IP、`DF=1` 等）。
2. **`ip_local_out()` 与 `NF_INET_LOCAL_OUT`（`OUTPUT` 链）**：
   - 先调用 `ip_send_check()` 由 **CPU 自行计算 IPv4 头部校验和**（IPv4 头仅 20B，开销极低且后续防火墙/路由可能改写字段）。
   - 然后依次穿过 iptables 的 `raw` → `mangle` → `nat (OUTPUT)` → `filter` → `security` 表。若发生了 DNAT 改动目的 IP，内核立即重查路由。
3. **`ip_output()` 与 `NF_INET_POST_ROUTING`（`POSTROUTING` 链）**：
   - 依次穿过 `mangle` → `nat (POSTROUTING)` 表，常见用途为 **SNAT（源地址转换）/ Masquerade**。
4. **分片检查（`ip_finish_output()`）**：
   - **TCP 绝不走 `ip_fragment()`**（TCP 基于 MSS 分段并默认置位 `DF=1`；超 MTU 的大包属于 TSO/GSO 巨型段，交由后续 `validate_xmit_skb()` 或网卡硬件切片）。
   - **仅超出 MTU 且 `DF=0` 的 UDP / ICMP 大包**才会调用 **`ip_fragment()`** 进行 IP 层分片。

### 阶段四：ARP 邻居状态机、`eth_header()`、TC Egress 与 QDisc

1. **邻居子系统查找（`ip_finish_output2()`）**：
   - 根据下一跳 IP 查询邻居表（ARP Cache）。Linux 邻居状态机核心流转如下：
     - **`INCOMPLETE`**：表项刚创建，正在广播发送 ARP Request 并暂存待发包。
     - **`REACHABLE`**：确认可达（有效期内直接命中发送）。
     - **`STALE`**：已过期但未确认失效；有新包发送时先照常发出并切入 **`DELAY`** 状态。
     - **`DELAY`**：等待上层（如 TCP ACK）确认可达；若超时未确认则进入 **`PROBE`** 状态主动单播探测。
     - **`FAILED`**：多次重试无应答，丢弃挂起报文并向源返回主机不可达。
2. **封装 14B 以太网头（`eth_header()`）**：
   - 由内核通用以太网层调用 `skb_push(skb, ETH_HLEN)` 压入目的 MAC、源 MAC 和 `EtherType`（IPv4 为 `0x0800`，IPv6 为 `0x86DD`）。
3. **TC Egress 与 QDisc 严格顺序（`__dev_queue_xmit()`）**：
   - **先执行 TC Egress Hook（`sch_handle_egress()`）**：挂载于此的 eBPF 程序（如 Cilium）可在报文入队前拦截、改写或直接重定向。
   - **再进入 QDisc（Queueing Discipline，排队规则）**：如 `pfifo_fast`、`fq_codel`、`htb`，负责流量整形、优先级调度、限速和公平队列（FQ）。

### 阶段五：软件 GSO 切片、DMA 发包与双阶段释放

1. **`validate_xmit_skb()`（软件 GSO 发生地）**：
   - 报文从 QDisc 出队、准备交给驱动 `ndo_start_xmit()` **之前**，内核会检查目标网卡硬件能力。
   - **如果网卡不支持 TSO**，内核就在这里调用 **GSO（Generic Segmentation Offload，通用分段卸载——纯软件延迟分段）**，由 CPU 把巨型 `skb` 切成多个 MTU 大小的小包再依次送入驱动。
2. **调用驱动 `ndo_start_xmit()`**：
   - 将 `skb` 线性区及 `frags[]` 页面通过 `dma_map_single()` / `dma_map_page()` 映射为网卡可读的 **DMA（Direct Memory Access，直接内存访问）** 地址。
   - 写入 **Tx Ring Buffer（发送环形缓冲区）** 描述符，并写寄存器（Doorbell，“敲门”）通知网卡取包。
3. **网卡硬件发送与帧边界补充**：
   - 网卡通过 DMA 读取数据，在硬件层完成 L4 校验和（若标记为 `CHECKSUM_PARTIAL`），并**自动计算追加 4B FCS（CRC-32 帧校验序列）及前置 7B Preamble + 1B SFD**，随后调制为光电信号发出。
4. **Tx 完成与 TCP ACK 双阶段释放（核心修正）**：
   - **第一阶段（Tx 完成中断 / NAPI 清理）**：驱动解除 DMA 映射，优先调用 **`napi_consume_skb()`**（或非 NAPI 上下文下 `dev_consume_skb_any()`）释放发送出去的**克隆 `skb`**。此时底层数据页因仍被 `tcp_rtx_queue` 中的**原始 `skb`** 引用（`dataref` 从 2 降为 1），**并不会被释放**！
   - **第二阶段（收到对端 ACK）**：直到收到对端确认该段序列号的 TCP ACK 后，内核在 **`tcp_clean_rtx_queue()`** 中移除并释放重传队列里的**原始 `skb`**，此时 `dataref` 归 0，数据页才真正释放回内存！

---

## 三、硬件卸载（Offload）与软件机制纠错

| 技术 | 属于硬件还是软件 | 精确工作机制 |
| --- | --- | --- |
| **TSO**（TCP Segmentation Offload） | **网卡硬件** | TCP 构造最大 64KB 巨型段穿透协议栈，由**网卡 MAC 芯片**在发送时切分为 MTU 大小并生成独立 TCP/IP 头 |
| **GSO**（Generic Segmentation Offload） | **纯内核软件（CPU）** | 网卡不支持 TSO 时的软件兜底。**同样延迟到 `validate_xmit_skb()` 最后一刻才由 CPU 切片**，让大包只走一遍路由/Netfilter/QDisc |
| **L4 Checksum Offload**（`CHECKSUM_PARTIAL`） | **软硬件协同** | **内核绝不是填 `0`**！内核会预先计算好 **TCP/UDP 伪首部（源/目 IP、协议号、长度）的校验和**填入字段，再由网卡硬件补算完整首部与载荷的校验和 |
| **IPv4 头校验和** | **内核软件（CPU）** | 在 `ip_local_out()` 调用 `ip_send_check()` 由内核自行计算（IPv4 头仅 20B，且 IPv6 已彻底取消网络层校验和） |

---

## 四、发包反压（Backpressure）机制

当应用程序发包速度远超网卡物理发送能力时，Linux 通过三层反压机制防止内存耗尽：

1. **Socket 发送缓冲区限制（`sk_sndbuf`）**：若写队列占用达到 `sk_sndbuf`（受 `net.core.wmem_max` 与 `net.ipv4.tcp_wmem` 限制），阻塞式 Socket 会挂起进程等待，非阻塞 Socket 立即返回 **`EAGAIN` / `EWOULDBLOCK`**。
2. **QDisc 队列拥塞与丢包**：如 `fq_codel` / `pfifo` 队列满时，会返回 `NET_XMIT_DROP` 或触发早期的拥塞丢弃/ECN 标记，抑制发送端 TCP 窗口。
3. **Tx Ring 满队列流控（`netif_stop_queue()` & `NET_TX_SOFTIRQ`）**：
   - 当驱动发现 Tx Ring 空位不足时，调用 **`netif_stop_queue()`** 暂停该 Tx 队列，停止从 QDisc 继续拉包。
   - 当网卡完成一批发送、Tx 完成中断清理出足够空位后，驱动调用 **`netif_wake_queue()`** 重新唤醒队列，并触发 **`NET_TX_SOFTIRQ`** 软中断（`net_tx_action()`），继续调度 QDisc 中积压的数据包发送。

---

## 五、入站（Ingress）vs 出站（Egress）核心对比

| 维度 | 收包（Ingress） | 发包（Egress） |
| --- | --- | --- |
| **驱动力** | 外部网络信号 + 硬件中断驱动 | 用户态系统调用主动驱动 |
| **内存分配** | 驱动预分配裸页挂 Rx Ring，DMA 后 `poll()` 建 `skb` | TCP 用 `sk_stream_alloc_skb`；UDP 用 `sock_alloc_send_skb` |
| **Netfilter 顺序** | `PREROUTING` → `INPUT`（或 `ip_forward` → `FORWARD` → `POSTROUTING`） | `OUTPUT`（IP 头构建与校验后）→ `POSTROUTING` |
| **流量控制顺序** | XDP（无 `skb`）→ TC Ingress | **TC Egress** → **QDisc** → `validate_xmit_skb`（GSO） |
| **`skb` 最终释放** | UDP 读后即放；TCP 整段字节读完调 `sk_eat_skb()` | **双阶段**：Tx 完成释克隆 `skb`；收到 ACK 后 `tcp_clean_rtx_queue()` 释原 `skb` |

---

## 六、Linux 内核出站（Egress）发包全链路时序图

```mermaid
sequenceDiagram
    autonumber
    participant App as 用户态应用
    participant L4 as 传输层(TCP/UDP)
    participant RTX as tcp_rtx_queue
    participant L3 as 网络层(IPv4)
    participant NF as Netfilter
    participant L2 as 邻居/eth_header/TC/QDisc
    participant Drv as 驱动(validate/ndo_start_xmit)
    participant NIC as 网卡硬件(NIC)

    App->>L4: write()/send() 系统调用(copy_from_user)
    alt TCP 路径
        Note over L4: sk_stream_alloc_skb() + sk_page_frag 入写队列
        L4->>RTX: 原 skb 留重传队列(dataref=1)
        L4->>L3: skb_clone() 克隆副本(dataref=2),填 TCP 头进 __ip_queue_xmit()
        Note over L3: 查路由(FIB)后立即构建 IPv4 头部
    else UDP 路径
        Note over L4: sock_alloc_send_skb(),先查路由再 ip_make_skb()(超MTU且DF=0分片)
        L4->>L3: udp_send_skb() 填 UDP 头后直接调 ip_local_out()
    end
    Note over L3: ip_local_out() 由内核计算 IPv4 头部校验和
    L3->>NF: 触发 NF_INET_LOCAL_OUT (OUTPUT 链,若 DNAT 则重查路由)
    NF-->>L3: 放行
    L3->>NF: ip_output() 触发 NF_INET_POST_ROUTING (SNAT/Masquerade)
    NF-->>L3: 放行并进入 ip_finish_output()
    L3->>L2: 查 ARP 邻居状态机,eth_header() 压入 14B 以太网头
    Note over L2: 先过 TC Egress (sch_handle_egress),再入 QDisc 队列排队
    L2->>Drv: 出队进 validate_xmit_skb()(无 TSO 则 CPU 软件 GSO 切片)
    Note over Drv: CHECKSUM_PARTIAL 预填伪首部校验和
    Note over Drv: ndo_start_xmit() DMA 映射,填 Tx Ring(满则 netif_stop_queue)
    Drv->>NIC: 敲 Doorbell 寄存器通知网卡
    Note over NIC: DMA 读包,硬件补算 L4 校验和,追加 4B FCS 与 8B Preamble/SFD
    NIC-->>Drv: 发送完成触发 Tx 中断/NAPI 清理
    Note over Drv: 阶段 1: napi_consume_skb() 释放克隆 skb(dataref 降为 1)
    Note over Drv: 若队列曾满则 netif_wake_queue() + NET_TX_SOFTIRQ
    NIC-->>L4: 后续收到对端 TCP ACK
    L4->>RTX: tcp_clean_rtx_queue() 移除并释放原 skb(dataref 归 0)
```
