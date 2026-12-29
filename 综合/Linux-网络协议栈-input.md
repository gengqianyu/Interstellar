# Linux 内核网络协议栈入站（Ingress）收包全链路详解

当一个网络数据包从网线或光纤抵达服务器网卡后，它会依次穿越硬件、中断、驱动、链路层、网络层、Netfilter 防火墙、传输层，最终被用户态应用程序读取（本地接收）或通过另一张网卡转发出站（转发）。

---

## 一、Linux 内核入站（Ingress）完整架构流程图

```mermaid
flowchart TB
    Wire["物理网线 / 光纤"]

    subgraph L1Driver["1. 硬件层 & 网卡驱动层 (NIC & Driver)"]
        NIC["物理网卡 NIC"]
        RxRing[("Rx Ring Buffer<br/>预分配裸内存页")]
        HardIRQ["硬中断 Hard IRQ<br/>仅屏蔽当前 Rx 队列中断，触发 NET_RX_SOFTIRQ"]
        DoSoftIRQ["irq_exit() -> __do_softirq()<br/>中低负载直接执行；超时/重入超限交 ksoftirqd"]
        NapiPoll["net_rx_action() -> 驱动 poll(budget=64)"]
        XDP["eBPF / XDP Hook<br/>尚未分配 skb"]
        AllocSkb["napi_alloc_skb() / eth_type_trans()<br/>记录 mac_header 并剥离 14B 以太网头"]
        GRO["napi_gro_receive()<br/>同流小包合并"]

        NIC -->|"DMA 写入"| RxRing
        NIC --> HardIRQ
        HardIRQ --> DoSoftIRQ
        DoSoftIRQ --> NapiPoll
        NapiPoll --> XDP
        XDP -->|"XDP_PASS"| AllocSkb
        AllocSkb --> GRO
    end

    subgraph L2Link["2. 链路层分发 (Link Layer / Layer 2)"]
        NetifCore["__netif_receive_skb_core()"]
        TCIngress["TC Ingress Hook / eBPF"]
        PtypeAll["ptype_all 遍历<br/>tcpdump / AF_PACKET 抓包点"]
        PtypeBase["查 ptype_base 哈希表<br/>按 skb->protocol 分发"]
        ArpRcv["arp_rcv()"]
        Ipv6Rcv["ipv6_rcv()"]

        NetifCore --> TCIngress
        NetifCore --> PtypeAll
        NetifCore --> PtypeBase
        PtypeBase -->|"0x0806 ARP"| ArpRcv
        PtypeBase -->|"0x86DD IPv6"| Ipv6Rcv
    end

    subgraph L3IP["3. 网络层 (Network Layer / Layer 3 - IPv4)"]
        IpRcv["ip_rcv()"]
        PreRoute["Netfilter: NF_INET_PRE_ROUTING<br/>raw -> mangle -> nat"]
        RouteDec{"路由决策<br/>ip_route_input_noref()<br/>仅查内核 FIB 表"}

        IpLocalDeliver["ip_local_deliver()"]
        LocalIn["Netfilter: NF_INET_LOCAL_IN<br/>mangle -> filter -> security"]
        IpLocalFinish["ip_local_deliver_finish()<br/>剥离 IP 头，查 L4 协议号"]
        IpProtoDeliver["ip_protocol_deliver_rcu()"]

        IpForward["ip_forward()<br/>检 TTL<=1、减 TTL、重算 IP 校验和"]
        NfForward["Netfilter: NF_INET_FORWARD<br/>mangle -> filter"]
        IpOutput["ip_output()"]
        PostRoute["Netfilter: NF_INET_POST_ROUTING<br/>mangle -> nat / SNAT"]
        DevQueueXmit["dev_queue_xmit() -> 出口网卡发送"]

        IpRcv --> PreRoute
        PreRoute --> RouteDec
        RouteDec -->|"目标 IP == 本机"| IpLocalDeliver
        IpLocalDeliver --> LocalIn
        LocalIn --> IpLocalFinish
        IpLocalFinish --> IpProtoDeliver

        RouteDec -->|"目标 IP != 本机且开启转发"| IpForward
        IpForward --> NfForward
        NfForward --> IpOutput
        IpOutput --> PostRoute
        PostRoute --> DevQueueXmit
    end

    subgraph L4Trans["4. 传输层 (Transport Layer / Layer 4 - TCP/UDP)"]
        TcpRcv["tcp_v4_rcv()<br/>首步 __inet_lookup_skb() 查 Socket"]
        UdpRcv["udp_rcv()<br/>__udp4_lib_lookup_skb() 查 Socket"]
        SockBind["已绑定 Socket 处理<br/>可选 Sockmap / SockOps"]
        RecvQ[("入队 Socket 接收队列<br/>sk->sk_data_ready() -> ep_poll_callback()")]

        TcpRcv --> SockBind
        UdpRcv --> SockBind
        SockBind --> RecvQ
    end

    subgraph L5User["5. 应用层 (User Space)"]
        UserApp(["epoll_wait() 被唤醒<br/>read() / recvfrom() 拷贝载荷到用户态并释放 skb"])
    end

    Wire --> NIC
    GRO --> NetifCore
    PtypeBase -->|"0x0800 IPv4"| IpRcv
    IpProtoDeliver --> TcpRcv
    IpProtoDeliver --> UdpRcv
    RecvQ --> UserApp
```

---

## 二、全过程核心阶段深度拆解

### 阶段一：硬件 DMA 接收与硬中断响应

1. **DMA 写入 Rx Ring Buffer**：
   - **NIC（Network Interface Card，网卡）** 收到物理帧、校验 FCS（帧校验序列）通过后，通过 **DMA（Direct Memory Access，直接内存访问）** 把数据帧直接写入主机内存中由驱动预先分配好的 **Rx Ring Buffer（接收环形缓冲区）**，整个过程**不需要 CPU 参与**。
2. **触发硬中断（Hard IRQ）**：
   - 现代多队列网卡通过 **RSS（Receive Side Scaling，接收端扩展）** 对数据包的 IP/端口四元组做哈希，把不同连接分散到多个 Rx 队列，并分别触发对应 CPU 核心的硬中断。
   - 硬中断处理函数只做两件极快的事：
     1. **仅屏蔽（Mask）当前网卡的这一个 Rx 队列中断**（不是关闭全局 CPU 中断，也不会影响同一网卡的其他队列），防止高流量下该 CPU 陷入“中断风暴”。
     2. 调用 `napi_schedule()` 将该队列的 `napi_struct` 加入当前 CPU 的 `softnet_data.poll_list`，并触发 **`NET_RX_SOFTIRQ` 软中断（SoftIRQ，内核延迟下半部处理机制）**，随后立即退出硬中断。

### 阶段二：软中断、NAPI 轮询、XDP 与 GRO

#### 1. 纠正 `ksoftirqd` 经典误区

> **常见误区**：很多人以为“只要收到包，`ksoftirqd` 内核线程就会立刻醒来跑 `net_rx_action()`”。
> **真实机制**：
> - 在**中低负载**下，硬中断退出时调用 **`irq_exit()` → `__do_softirq()`**，会**直接在硬中断退出上下文中**同步执行 `net_rx_action()`，此时 `ksoftirqd/N` **根本不会被唤醒**！
> - 只有当软中断处理**超时**（默认超过 **2 ms**，`MAX_SOFTIRQ_TIME`）、连续循环**重入超过 10 次**（`MAX_SOFTIRQ_RESTART`），或当前 CPU 存在需要调度的任务（`need_resched()`）时，内核为了防止饿死普通用户进程，才会把剩余工作移交给每核的 **`ksoftirqd/N`** 内核线程继续执行。

#### 2. NAPI 轮询、`budget` 与中断重开

- **NAPI（New API，中断与轮询结合机制）** 的 `net_rx_action()` 每次循环调用驱动的 `poll()` 函数，单次拉取上限为 **`budget`（默认每次轮询 64 个包）**。
- 当 Rx Ring 中待处理包已全部取完（返回工作量 `< budget`），驱动调用 **`napi_complete_done()`** 将该队列移出 `poll_list`，并**重新打开该 Rx 队列的硬中断**，等待下一批数据到来。

#### 3. XDP、构造 `skb`、`eth_type_trans()` 与 `napi_gro_receive()` 精确顺序

在驱动 `poll()` 内部处理每一个接收帧的严格顺序如下：

1. **XDP（eXpress Data Path，极速数据路径）Hook**：在**尚未分配 `sk_buff`** 时执行。
   - `XDP_DROP`：直接将原始数据页回收进 `page_pool`/Rx Ring（绝不分配 `skb`，也不调用 `kfree_skb()`）。
   - `XDP_TX`：原网卡反弹发回。
   - `XDP_REDIRECT`：绕过协议栈重定向到其他网卡或 `AF_XDP` 用户态 Socket。
   - `XDP_PASS`：放行进入后续内核协议栈。
2. **分配 `skb`**：调用 `napi_alloc_skb()` 或 `napi_build_skb()` 创建 `struct sk_buff` 并关联已填满的数据页。
3. **剥离以太网头**：调用 **`eth_type_trans()`** 记录 `mac_header`、提取 `EtherType` 填入 `skb->protocol`，并**在此处调用 `skb_pull(skb, ETH_HLEN)` 剥离 14 字节以太网头**（之后 `skb->data` 已指向 L3 IP 头）。
4. **GRO 合并**：调用 **`napi_gro_receive()`**。开启 **GRO（Generic Receive Offload，通用接收卸载）** 后，内核会把同一条 TCP/UDP 流连续到达的小包合并成大包，显著降低后续协议栈处理次数；最终送入 `__netif_receive_skb_core()`。

### 阶段三：链路层分发、`ptype_all` 与 TC Ingress

进入 `__netif_receive_skb_core()` 时，以太网头**已经被剥离**（但可通过 `skb_mac_header(skb)` 读回）：

1. **TC Ingress Hook（eBPF 流量控制入口）**：Cilium 等容器网络插件常挂载于此执行网络策略、负载均衡或容器间直接重定向。
2. **`ptype_all` 抓包链表**：**这就是 `tcpdump` / Wireshark（底层基于 `AF_PACKET` 套接字）的默认抓包点**！内核会克隆一份 `skb` 送给所有注册在 `ptype_all` 的监听者（因此你能抓到进入本机但随后被 iptables `INPUT` 拦截的入站包）。
3. **按 `skb->protocol` 查 `ptype_base` 哈希表分发**：
   - `0x0806`（ARP）→ `arp_rcv()`，更新邻居缓存表。
   - `0x0800`（IPv4）→ `ip_rcv()`。
   - `0x86DD`（IPv6）→ `ipv6_rcv()`。

### 阶段四：三层路由与 Netfilter 防火墙

1. **`ip_rcv()`**：检查 IPv4 版本、头部长度和校验和，记录 `network_header`。
2. **Netfilter Hook 1：`NF_INET_PRE_ROUTING`**：依次经过 iptables 的 `raw` → `mangle` → `nat (PREROUTING)` 表。常用于 **DNAT（Destination NAT，目标地址转换）**，例如 Kubernetes `kube-proxy` 把 ClusterIP 改写为后端 Pod IP。
3. **路由决策：`ip_route_input_noref()`**：
   - 仅查询**内核 FIB（Forwarding Information Base，转发信息库）**，**不会**直接调用用户态的 BGP/OSPF 路由进程（如 FRR、BIRD、GoBGP 等运行在用户态，它们通过 Netlink 套接字把算好的路由写入内核 FIB）。
   - 根据查询结果决定三种去向：
     - **本地接收（Local Deliver）**：目标 IP 属于本机 → `ip_local_deliver()`。
     - **转发（Forward）**：目标 IP 非本机且 `net.ipv4.ip_forward = 1` → `ip_forward()`。
     - **丢弃（Drop）**：非本机且未开启转发，或无路由可达。

### 阶段五（分支 A）：本地接收路径与 `epoll` 唤醒

1. **Netfilter Hook 2：`NF_INET_LOCAL_IN`**：在 `ip_local_deliver()` 中触发，依次经过 `mangle` → `filter (INPUT)` → `security` 表。
2. **剥离 IP 头并分发 L4**：放行后进入 **`ip_local_deliver_finish()`**，剥离 IP 头部，再调用 `ip_protocol_deliver_rcu()` 按 `iph->protocol` 分发（`6` → `tcp_v4_rcv()`、`17` → `udp_rcv()`、`1` → `icmp_rcv()`）。
3. **传输层处理（纠正 Sockmap 位置）**：
   - **TCP 路径**：`tcp_v4_rcv()` **最先执行**的基础步骤之一就是调用 **`__inet_lookup_skb()`** 根据四元组在哈希表中查找匹配的 Socket（`struct sock`），找不到则直接回复 RST 报文。找到后处理 TCP 状态机、序列号、校验和及确认号。
   - **UDP 路径**：`udp_rcv()` 通过 `__udp4_lib_lookup_skb()` 查找 Socket 并校验和，随后 `sock_queue_rcv_skb()` 入队。
   - **Sockmap / SockOps Hook**：挂载在**已经绑定/建立的 Socket 对象上**（用于同主机不同 Socket 之间高效重定向，如服务网格 Sidecar 加速），而**不是**在 `sock_lookup` 之前运行。
4. **`epoll` 唤醒链路**：
   - 数据入队 Socket 接收队列后，内核调用函数指针 **`sk->sk_data_ready(sk)`**（默认指向 `sock_def_readable()`）。
   - 它会遍历 Socket 等待队列 `sk_wq` 中的回调，触发 **`ep_poll_callback()`**，把对应的 `epitem` 挂入 `epoll` 实例的就绪链表 **`rdllist`** 并唤醒阻塞在 `epoll_wait()` 的用户进程。
5. **应用层读取**：进程从 `epoll_wait()` 返回后调用 `read()` / `recvfrom()`，内核将数据从接收队列拷贝到用户态缓冲区。

### 阶段五（分支 B）：转发路径（纠正 `ip_forward()` 与 `NF_INET_FORWARD` 顺序）

> **重大顺序纠错**：数据包进入转发分支时，**先进入 `ip_forward()` 函数完成 TTL 检查与扣减，再在 `ip_forward()` 内部触发 `NF_INET_FORWARD` Hook**（不是先 `FORWARD` 再进 `ip_forward()`）。

1. **`ip_forward()` 前段**：
   - 在递减之前先检查 **`if (iph->ttl <= 1)`**：若为 `0` 或 `1`，直接丢弃数据包并向源 IP 发送 **ICMP Time Exceeded（TTL 超时）**，这就是 `traceroute` 探测路由跳数的底层原理。
   - 否则调用 `ip_decrease_ttl()` 将 **TTL 减 1** 并增量重算 IPv4 头部校验和。
2. **Netfilter Hook 3：`NF_INET_FORWARD`**：在 `ip_forward()` 内部触发，依次经过 `mangle` → `filter (FORWARD)` 表，决定是否允许转发。
3. **`ip_forward_finish()` → `ip_output()` → Netfilter Hook 4：`NF_INET_POST_ROUTING`**：经过 `mangle` → `nat (POSTROUTING)` 表，常用于 **SNAT（Source NAT，源地址转换）/ Masquerade** 把内网源 IP 改为出口公网 IP。
4. **出站发送**：经 `ip_finish_output2()` 查下一跳 ARP、封装全新以太网头，通过 `dev_queue_xmit()` 送入出口网卡队列发送。

---

## 三、多核扩展（RSS / RPS / RFS）与常用 `sysctl` 调优

### 1. 多核收包分发三剑客

| 技术 | 英文全称 | 工作位置 | 核心作用 |
| --- | --- | --- | --- |
| **RSS** | Receive Side Scaling | **网卡硬件** | 基于连接哈希把收包分散到多个硬件 Rx 队列，绑定到不同 CPU 硬中断 |
| **RPS** | Receive Packet Steering | **内核软件** | 网卡不支持多队列（如单队列网卡）时，由软件把收包软中断分散给其他 CPU 处理 |
| **RFS** | Receive Flow Steering | **内核软件** | 在 RPS 基础上结合应用线程所在 CPU，把包的协议栈处理路由到**同一个 CPU**，最大化 CPU Cache 命中率 |

### 2. 入站收包关键 `sysctl` 调优参数

| 参数名 | 常见默认值 | 调优说明 |
| --- | --- | --- |
| `net.core.netdev_budget` | `300` | 单次 `net_rx_action()` 软中断轮询允许处理的**最大总包数** |
| `net.core.netdev_budget_usecs` | `2000`～`8000` | 单次 `net_rx_action()` 软中断允许运行的**最长时间（微秒）** |
| `net.core.netdev_max_backlog` | `1000` | 每个 CPU 的 `input_pkt_queue` 队列上限（影响 RPS 或非 NAPI 驱动突发流量丢包） |
| `net.core.rmem_max` | `212992` | 单个 Socket 接收缓冲区的最大允许值（高吞吐/长肥管道需调大） |
| `net.ipv4.tcp_rmem` | `4096 131072 6291456` | TCP 接收缓冲区自动调节的 `min default max` 三元组（字节） |
| `net.ipv4.ip_forward` | `0` | 是否开启 IPv4 转发（路由器/容器宿主机/NAT 网关需设为 `1`） |

---

## 四、关键节点总结对照表

| 网络层级 | 核心函数 / 节点 | 关键技术 / 协议 | 核心职责 |
| --- | --- | --- | --- |
| **L1/L2 硬件** | NIC / Rx Ring | DMA / RSS / Hard IRQ | 写预分配页，仅屏蔽当前 Rx 队列中断，触发 `NET_RX_SOFTIRQ` |
| **L2 驱动/软中断** | `net_rx_action` / `poll` | NAPI / XDP / GRO | 中低负载在 `irq_exit` 直跑；超时/重入超限交 `ksoftirqd/N`；先 XDP 后建 `skb`、`eth_type_trans()` 剥头再 GRO |
| **L2 分发** | `__netif_receive_skb_core` | TC Ingress / `ptype_all` / `ptype_base` | 执行 TC eBPF 策略、提供 `tcpdump` 抓包点、按 `skb->protocol` 分发至 L3 |
| **L3 入口与路由** | `ip_rcv` / `ip_route_input_noref` | Netfilter `PREROUTING` / FIB | 校验 IP 头、执行 DNAT，查内核 FIB 决定本地接收或转发 |
| **L3 本地分支** | `ip_local_deliver(_finish)` | Netfilter `LOCAL_IN` | 执行 `INPUT` 防火墙，放行后剥离 IP 头分发至 L4 |
| **L3 转发分支** | `ip_forward` → `ip_output` | TTL / `FORWARD` / `POSTROUTING` | **先**检 `ttl<=1` 并减 TTL，**再**触发 `FORWARD` 链，后 `POSTROUTING` 做 SNAT |
| **L4 传输层** | `tcp_v4_rcv` / `udp_rcv` | `__inet_lookup_skb` / Sockmap | 首步查 Socket；Sockmap 挂在已绑定 Socket；处理协议并入队 |
| **L7 唤醒与读取** | `ep_poll_callback` / `read` | `epoll` / 系统调用 | `sk_data_ready` 唤醒进程，拷贝载荷到用户态 |

---

## 五、Linux 内核入站（Ingress）收包全链路时序图

```mermaid
sequenceDiagram
    autonumber
    participant NIC as 网卡硬件(NIC)
    participant IRQ as 硬中断/软中断
    participant Drv as 驱动 poll()/XDP
    participant L2 as L2 分发(core)
    participant IP as 网络层(ip_rcv/FIB)
    participant NF as Netfilter(iptables)
    participant L4 as 传输层/Socket
    participant App as 用户态(epoll)

    NIC->>Drv: DMA 写入预分配 Rx Ring 页
    NIC->>IRQ: 触发硬中断(仅屏蔽当前 Rx 队列中断)
    IRQ->>Drv: 挂 NET_RX_SOFTIRQ(中低负载 irq_exit 直跑,超限交 ksoftirqd/N)
    Note over Drv: budget=64 轮询,先跑 XDP(XDP_PASS 放行)
    Drv->>L2: napi_alloc_skb → eth_type_trans(剥14B头) → napi_gro_receive
    Note over L2: 执行 TC Ingress Hook 与 ptype_all(tcpdump 抓包点)
    L2->>IP: 查 ptype_base(0x0800) → ip_rcv()
    IP->>NF: 触发 NF_INET_PRE_ROUTING(可做 DNAT)
    NF-->>IP: 放行并返回
    IP->>IP: ip_route_input_noref() 仅查内核 FIB 表

    alt 本地接收分支(目标 IP 为本机)
        IP->>NF: ip_local_deliver() → NF_INET_LOCAL_IN
        NF-->>IP: 放行
        IP->>L4: ip_local_deliver_finish()(剥 IP 头) → tcp_v4_rcv()/udp_rcv()
        Note over L4: 首步 __inet_lookup_skb() 查 Socket(Sockmap 挂已绑 Socket)
        L4->>App: 入接收队列 → sk_data_ready → ep_poll_callback 唤醒 epoll_wait
        App->>L4: read()/recv() 拷贝载荷至用户态
    else 转发分支(目标 IP 非本机且 ip_forward=1)
        Note over IP: 先入 ip_forward(): 检 ttl<=1(否则丢包发 ICMP),减 TTL 并重算校验和
        IP->>NF: 在 ip_forward() 内触发 NF_INET_FORWARD
        NF-->>IP: 放行
        IP->>NF: ip_output() → NF_INET_POST_ROUTING(可做 SNAT/Masquerade)
        NF-->>IP: 放行并进入出口 dev_queue_xmit()
        IP->>NIC: 查 ARP 封装新 MAC 并经出口网卡 DMA 发送
    end
```
