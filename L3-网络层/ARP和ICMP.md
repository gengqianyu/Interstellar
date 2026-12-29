# ARP 和 ICMP 协议

---

## 一、网络内通信、网络间通信与网关

在深入协议细节之前，先明确两个最基础的概念：

* **网络内通信（同广播域）：** 通信的源主机与目的主机位于同一个子网/广播域（Broadcast Domain，指二层广播帧能够直接到达的范围）内。例如 `PCA — SW1 — PCB`。此时主机无需配置网关即可直接完成通信，由 Hub（集线器）或 Switch（交换机）负责局域网内的数据帧转发。
* **网络间通信（跨广播域）：** 数据需要跨越三层网络设备，如 Router（路由器）、MLS（Multi-Layer Switch，多层交换机）或 Firewall（防火墙）。路由器隔离广播域，专门负责不同网络之间的数据包转发。
* **网关（Gateway）：** 路由器连接某一个局域网的三层接口，也就是该网络通往外部网络的“出口”。例如在 `PCA — SW1 — R1 — PCB` 中，R1 左侧连接 `PCA` 所在网段的接口就是 `PCA` 的默认网关。

---

## 二、ARP（地址解析协议）

**ARP（Address Resolution Protocol，地址解析协议）**用于将已知的目标 **IPv4（Internet Protocol version 4，网际协议第 4 版）**地址解析为对应的二层 **MAC（Media Access Control，媒体访问控制）**地址。

### 1. 协议定位与适用范围

* **并非仅限以太网：** ARP 不仅用于以太网（Ethernet），也广泛用于 Wi-Fi（IEEE 802.11）、FDDI（光纤分布式数据接口）等需要地址解析的多路访问链路。点对点链路（如 PPP、HDLC）没有 MAC 地址，因此不需要 ARP。
* **层次定位：** ARP 是**工作在 L2（数据链路层）与 L3（网络层）之间的桥梁协议**。在以太网帧中，它直接封装在以太网帧头之后，其 **`EtherType` 字段值为 `0x0806`**（区别于 IPv4 的 `0x0800`）。
* **为何不能跨路由器：** ARP 请求封装在目的 MAC 为 `FF:FF:FF:FF:FF:FF` 的二层广播帧中，而路由器默认隔离二层广播域，不会将广播帧转发到其他网段。

### 2. 为什么需要 ARP？

两台主机通信时，应用层和用户通常只关心对方的三层 IP 地址（按拓扑规划分配），但数据要在以太网上传输，必须封装成二层数据帧并填入源 MAC 和目的 MAC（网卡出厂烧录或软件虚拟）。发送方无法凭空猜出对方的 MAC 地址，因此需要 ARP 动态查询“某个 IP 对应的 MAC 是多少”。

### 3. ARP 封装格式与 28 字节报文结构

**以太网帧封装格式：**

```text
+------------------+------------------+-----------+-------------------+-----------+
|   目的 MAC (6B)  |   源 MAC (6B)    | Type (2B) |   ARP 报文 (28B)  |  FCS (4B) |
| FF:FF:FF:FF:FF:FF|   发送方 MAC     |  0x0806   | (以太网最小需填0)  | 帧校验序列 |
+------------------+------------------+-----------+-------------------+-----------+
```

> **提示：** 以太网规定最短帧长为 64 字节（含 14B 帧头 + 46B 载荷 + 4B FCS），因此 28 字节的 ARP 报文在发送时会自动在末尾填充 18 字节的 `0x00`（Padding）。

**ARP 报文内部格式（针对 IPv4 over Ethernet，固定 28 字节）：**

```text
 0                   7 8                  15 16                                31
+---------------------+---------------------+-----------------------------------+
|      Hardware Type (HTYPE, 16 bit)        |     Protocol Type (PTYPE, 16 bit) |
|         以太网为 1 (0x0001)               |       IPv4 为 0x0800              |
+---------------------+---------------------+-----------------------------------+
|  HLEN (8 bit) = 6   |  PLEN (8 bit) = 4   |    Operation Code (Opcode, 16 bit)|
|    MAC 地址长度      |    IPv4 地址长度     |   1 = Request, 2 = Reply          |
+---------------------+---------------------+-----------------------------------+
|           Sender Hardware Address (SHA, 48 bit / 6B，发送端 MAC)              |
|                                           +-----------------------------------+
|                                           | Sender Protocol Address (SPA 前2B)|
+-------------------------------------------+-----------------------------------+
|      SPA 后 2B (合计 4B，发送端 IPv4)      | Target Hardware Address (THA 前2B)|
+-------------------------------------------+-----------------------------------+
|           THA 后 4B (合计 6B，目标端 MAC；Request 时填全 0)                    |
+-------------------------------------------------------------------------------+
|           Target Protocol Address (TPA, 32 bit / 4B，目标端 IPv4)              |
+-------------------------------------------------------------------------------+
```

**关键字段说明：**

* **Hardware Type（HTYPE）：** 硬件地址类型，以太网为 `1`。
* **Protocol Type（PTYPE）：** 上层协议地址类型，IPv4 为 `0x0800`。
* **HLEN / PLEN：** 硬件地址与协议地址的字节长度，以太网 MAC 为 `6`，IPv4 为 `4`。
* **Operation Code（Opcode，ARP 操作码）：** 标识 ARP 报文类型（**注意不是 IP 报文类型**）：`1` 表示 **ARP Request（请求）**，`2` 表示 **ARP Reply（应答）**。
* **Sender Hardware Address（SHA）：** 发送方 MAC 地址。
* **Sender Protocol Address（SPA）：** 发送方 IPv4 地址。
* **Target Hardware Address（THA）：** 目标方 MAC 地址。**注意：发送 ARP Request 时由于尚不知道对方 MAC，此字段填 `00:00:00:00:00:00`**（它属于 ARP 载荷的一部分，与以太网帧头中表示广播的目的 MAC `FF:FF:FF:FF:FF:FF` 是两回事）。
* **Target Protocol Address（TPA）：** 目标方 IPv4 地址。

---

## 三、同网段通信与 ARP 解析过程

拓扑：`PCA (192.168.1.10) — SW1 — PCB (192.168.1.20)`（另有同网段主机 `PCC`）

ARP 解析出的 **IP → MAC 映射结果写入本机的 ARP 缓存表（Linux 中称为邻居表，可通过 `ip neigh` 查看），绝不是写入路由表（`ip route`）！**

### 1. ARP Request 与 Reply 处理规则

1. **广播发送 Request：** 主机 A 查本地 ARP 缓存表未命中主机 B，便构造 ARP Request（`SHA=MAC_A, SPA=IP_A, THA=00:00:00:00:00:00, TPA=IP_B`），封装进目的 MAC 为 `FF:FF:FF:FF:FF:FF` 的以太网广播帧发送。交换机收到广播帧后，会向同一广播域内的除接收口外所有端口泛洪。
2. **其他非目标主机处理（防缓存投毒关键规则）：** 主机 C 收到请求后，对比 `TPA` 与自身 IP 不一致：
   * 现代操作系统（包括 Linux、Windows）**不会无条件为陌生主机新建 ARP 表项**（防止攻击者泛洪伪造请求耗尽缓存或造成投毒/污染）；
   * 仅当本地 ARP 缓存中**已经存在**发送方 `IP_A` 的旧表项时，才会顺便刷新其 MAC 与老化时间，随后丢弃该请求。
3. **目标主机单播回复 Reply：** 主机 B 发现 `TPA` 匹配自身 IP，先将 `IP_A → MAC_A` 记录（或刷新）到本地 ARP 缓存表（因为马上也要回包给 A），再构造 **`Opcode=2` 的 ARP Reply**（`SHA=MAC_B, SPA=IP_B, THA=MAC_A, TPA=IP_A`），以**二层单播**形式发回主机 A。
4. **缓存并通信：** 主机 A 收到 Reply 后，将 `IP_B → MAC_B` 写入 ARP 缓存表，随后即可封装单播帧直接与 B 通信。

### 2. 同网段 ARP 解析时序图

```mermaid
sequenceDiagram
    autonumber
    participant PCA as 主机 A (192.168.1.10)
    participant SW1 as 交换机 SW1
    participant PCC as 主机 C (192.168.1.30)
    participant PCB as 主机 B (192.168.1.20)

    PCA->>PCA: 查本地 ARP 缓存表 (ip neigh)，无 192.168.1.20
    PCA->>SW1: 广播 ARP Request (DMAC FF:FF:FF:FF:FF:FF, Opcode=1, THA=00:00..., TPA=.20)
    SW1->>PCC: 泛洪转发广播帧
    SW1->>PCB: 泛洪转发广播帧
    PCC->>PCC: TPA (.20) ≠ 本机 (.30)，仅在已有 .10 表项时刷新，不新建，直接丢弃
    PCB->>PCB: TPA (.20) == 本机 (.20)，将 .10 → MAC_A 写入 ARP 缓存表
    PCB->>SW1: 单播 ARP Reply (DMAC MAC_A, Opcode=2, SHA=MAC_B, SPA=.20, THA=MAC_A)
    SW1->>PCA: 查 CAM 表精确单播转发至 A
    PCA->>PCA: 将 .20 → MAC_B 写入 ARP 缓存表
    PCA->>PCB: 正常封装二层单播帧开始 IP 通信
```

---

## 四、跨网段通信与逐跳 MAC 改写

拓扑：`PCA (10.1.1.10/24) — SW1 — R1 (左 10.1.1.1 / 右 10.2.2.1) — SW2 — PCC (10.2.2.20/24)`

### 1. 判断同网段还是跨网段

主机 A 将自己的 IP、目标 C 的 IP 分别与**自己的子网掩码**做按位**与运算（AND）**：
* 网络号相同 → 判定为同网段，直接 ARP 解析目标 C 的 MAC。
* 网络号不同 → 判定为跨网段，主机 A 不知道去往 C 的路径有几条、哪条最优，必须把数据包交给**默认网关 R1** 代为转发。

### 2. 为什么数据帧必须填“网关 MAC”而不是“C 的 MAC”？

路由器收到二层帧后，会先核对帧头的**目的 MAC 地址**：
* 只有当目的 MAC 等于路由器接收接口自身的 MAC（或广播/订阅的组播 MAC）时，路由器才会认为“这帧是交给我的”，从而拆掉二层帧头和 FCS 帧尾，取出三层 IPv4 报文查看目的 IP。
* 因此，跨网段通信时，主机 A 需要查 ARP 缓存（没有就发 ARP 广播）获取**网关 R1 左侧接口的 MAC**，并将其填为二层帧的目的 MAC。

### 3. 逐跳转发与地址变化规则

* **无 NAT（Network Address Translation，网络地址转换）情况下，三层源/目的 IP 地址全程保持不变**：`SIP = A`, `DIP = C`。
* **二层源/目的 MAC 地址每经过一台三层设备都会重新封装改写一次！**
* **交换机靠 CAM 表转发：** 交换机内部维护的是 **CAM（Content Addressable Memory，内容可寻址存储器）表**（即 MAC 地址表，记录 `MAC → 端口` 映射），而非 `CAN` 表。
* **路由器 R1 转发时：** R1 查路由表得知 `10.2.2.0/24` 从**右侧接口**直连出去，于是重新封装二层帧：源 MAC 改为 R1 右侧出口 MAC，目的 MAC 则查询 **R1 右边网络（右侧接口）的 ARP 缓存表**获取主机 C 的 MAC（若未缓存，则在右侧接口发起 ARP Request 广播解析）。随后 SW2 查自己的 CAM 表，将帧精确转发给主机 C。

### 4. 跨网段逐跳 MAC 改写时序图

```mermaid
sequenceDiagram
    autonumber
    participant PCA as 主机 A (10.1.1.10 / MAC_A)
    participant SW1 as 交换机 SW1
    participant R1 as 路由器 R1 (左 MAC_R1L / 右 MAC_R1R)
    participant SW2 as 交换机 SW2
    participant PCC as 主机 C (10.2.2.20 / MAC_C)

    PCA->>PCA: 与运算判定 10.2.2.20 跨网段，查 ARP 获取网关 MAC_R1L
    PCA->>SW1: 发送帧 [DMAC=MAC_R1L, SMAC=MAC_A | SIP=10.1.1.10, DIP=10.2.2.20]
    SW1->>R1: 查 CAM 表转发至 R1 左接口
    R1->>R1: 拆帧头，查路由表得知 10.2.2.0/24 从右接口直连
    R1->>R1: TTL 减 1 并重算 IP 报头校验和
    R1->>R1: 查右边网络 ARP 表获取 MAC_C（若无则在右接口广播解析）
    R1->>SW2: 重新封帧 [DMAC=MAC_C, SMAC=MAC_R1R | SIP=10.1.1.10, DIP=10.2.2.20]
    SW2->>PCC: 查 CAM 表精确转发至主机 C
    Note over PCA,PCC: 全程 IP (10.1.1.10 → 10.2.2.20) 不变，MAC 每跨一跳路由器改写一次
```

---

## 五、代理 ARP（Proxy ARP）

**代理 ARP** 允许在主机未配置默认网关（或子网掩码配得过宽、误以为对端在同一网段）时，由处于中间的三层路由器**代为响应 ARP 请求**。

```mermaid
flowchart LR
    subgraph NetA["物理网段 A (10.1.0.0/16)"]
        HostA(["主机 A<br/>[10.1.0.1/8]<br/>未配置默认网关"])
    end

    subgraph RouterR1["路由器 R1 (开启代理 ARP)"]
        If0["G0/0/0<br/>10.1.0.2/16"]
        If1["G0/0/1<br/>10.2.0.2/16"]
        If0 <-->|"内部路由转发"| If1
    end

    subgraph NetB["物理网段 B (10.2.0.0/16)"]
        HostB(["主机 B<br/>[10.2.0.1/8]<br/>未配置默认网关"])
    end

    HostA <-->|"ARP / IP"| If0
    If1 <-->|"ARP / IP"| HostB
```

**核心原理：**
* 主机 A 认为 `10.2.0.1` 和自己在同一个 `/8` 网段内，于是直接发送广播 ARP Request 询问 `10.2.0.1` 的 MAC。
* R1 开启了 Proxy ARP 后，查路由表确认自己确实能到达 `10.2.0.1`（且出接口不是收到请求的接口），便**用自己接收请求接口（`G0/0/0`）的 MAC 地址作为 `Sender MAC` 向主机 A 回复 ARP Reply**。
* 主机 A 将 `10.2.0.1 → MAC(R1_G0/0/0)` 写入 ARP 表，之后把发往 `10.2.0.1` 的数据包直接交给 R1 转发。
* **双向回程注意：** 主机 B 回包给 `10.1.0.1` 时同样需要找到出口——因此 **R1 连接主机 B 的接口（`G0/0/1`）也必须开启 Proxy ARP**（或为主机 B 正确配置网关/路由），否则会出现“去通回不通”的单通故障。

### 代理 ARP 时序图

```mermaid
sequenceDiagram
    autonumber
    participant A as 主机 A (10.1.0.1/8, 无网关)
    participant R1 as 路由器 R1 (左 G0/0/0 / 右 G0/0/1)
    participant B as 主机 B (10.2.0.1/8, 无网关)

    A->>R1: 广播 ARP Request (询问 10.2.0.1 的 MAC)
    R1->>R1: 查路由表可达 10.2.0.1，且已开启 Proxy ARP
    R1-->>A: 单播 ARP Reply (SPA=10.2.0.1, SHA=MAC_R1_G0/0/0)
    Note over A,R1: 核心：R1 用自身面向 A 的接口 MAC 冒充目标 B 回复
    A->>R1: 发送数据包 (DMAC=MAC_R1_G0/0/0, DIP=10.2.0.1)
    R1->>B: 广播 ARP Request 解析 B 的真实 MAC（若未缓存）
    B-->>R1: 单播 ARP Reply (SHA=MAC_B)
    R1->>B: 重新封帧转发给 B (DMAC=MAC_B, DIP=10.2.0.1)
    Note over R1,B: 回程同理：R1 右接口也需开启 Proxy ARP（或 B 配置网关）才能通
```

---

## 六、免费 ARP（Gratuitous ARP）与 VIP 漂移

**免费 ARP（GARP）**是指主机主动发送一条**目的 IP 指向自己（或 Probe 探测）**的广播 ARP 报文。根据 **RFC 5227（IPv4 Address Conflict Detection，IPv4 地址冲突检测）**，必须严格区分两种常见报文：

| 报文类型 | Sender IP (SPA) | Target IP (TPA) | Target MAC (THA) | 核心作用 |
| :--- | :--- | :--- | :--- | :--- |
| **ARP Probe（地址探测）** | **`0.0.0.0`** | 拟使用的 IP | `00:00:00:00:00:00` | 上线/获址前**试探冲突**，SPA 填全 0 可避免在确认无冲突前污染其他主机的 ARP 缓存 |
| **ARP Announcement（地址通告 / 经典 GARP）** | 本机 IP | 本机 IP | `00:00:00:00:00:00`（或 `FF:FF:...`） | 确认无冲突后，或设备故障切换/更换网卡时，**通告全网刷新 IP → MAC 映射** |

**核心应用场景：**

1. **IP 冲突检测：** 新主机配置 IP 或 DHCP 获取地址后，先发 ARP Probe。若收到任何主机的 ARP Reply，说明该 IP 已被占用，立刻告警停用。
2. **Keepalived / VRRP VIP 漂移：** 在高可用集群中，主备节点通过 **VRRP（Virtual Router Redundancy Protocol，虚拟路由冗余协议）** 共享一个 **VIP（Virtual IP，虚拟 IP）**。当主节点（Master）宕机、备节点（Backup）接管 VIP 时，新主节点会立即向局域网连发多帧 **GARP（Announcement）**，通知上游交换机刷新 **CAM 表**、通知同网段主机与路由器刷新 **ARP 缓存表**，将流量秒级切换至新主节点。
3. **Linux 安全默认值：`arp_accept=0`**
   * Linux 内核默认 `net.ipv4.conf.all.arp_accept = 0`，这意味着收到未在本地 ARP 表中缓存过的免费 ARP 时，**默认不会新建表项**（只更新**已经存在**的旧表项），以防止恶意伪造 GARP 投毒污染邻居表。

### 免费 ARP 冲突检测与 VIP 漂移时序图

```mermaid
sequenceDiagram
    autonumber
    participant NewHost as 新主机 / Keepalived Backup
    participant SW as 局域网交换机
    participant OldHost as 冲突主机 / 原 Master
    participant Client as 同网段客户端 / 网关

    rect rgb(240, 248, 255)
        Note over NewHost,OldHost: 阶段 1：IP 地址冲突检测 (RFC 5227 ARP Probe)
        NewHost->>SW: 广播 ARP Probe (SPA=0.0.0.0, TPA=192.168.1.50)
        SW->>OldHost: 泛洪转发
        alt 该 IP 已被占用
            OldHost-->>NewHost: 回复 ARP Reply 宣称拥有 192.168.1.50
            Note over NewHost: 检测到 IP 地址冲突，放弃启用该 IP 并告警
        else 无响应
            NewHost->>SW: 广播 ARP Announcement (SPA=192.168.1.50, TPA=192.168.1.50)
        end
    end

    rect rgb(235, 250, 240)
        Note over NewHost,Client: 阶段 2：Keepalived / VRRP VIP 漂移
        OldHost--xOldHost: 原 Master 故障宕机
        NewHost->>NewHost: Backup 升为新 Master，绑定 VIP 192.168.1.100
        NewHost->>SW: 连续广播 GARP Announcement (SPA=VIP, SHA=MAC_Backup)
        SW->>SW: 刷新 CAM 表：MAC_Backup 关联到新端口
        SW->>Client: 泛洪转发 GARP
        Client->>Client: 刷新已有 VIP 表项：192.168.1.100 → MAC_Backup
        Note over Client: 若 Linux 客户端 arp_accept=0，未缓存过 VIP 时不会新建，只刷新旧项
        Client->>NewHost: 后续发往 VIP 的业务流量毫秒级切至新 Master
    end
```

---

## 七、ARP 欺骗/投毒与安全防御

由于 ARP 协议**无认证、无状态**，攻击者只要不断向主机 A 伪造发送 `SPA=网关IP, SHA=攻击者MAC` 的 ARP Reply，同时向网关伪造发送 `SPA=主机A_IP, SHA=攻击者MAC`，就能把双方流量全部劫持到自己机器上，发起 **MITM（Man-in-the-Middle，中间人攻击）** 或断网攻击。

**常见企业级防御手段：**

1. **静态 ARP 绑定：** 在关键服务器和网关上手工静态绑定 `IP ↔ MAC`（例如 Linux 下 `sudo ip neigh replace 192.168.1.1 lladdr aa:bb:cc:dd:ee:ff nud permanent dev eth0`），拒绝动态 ARP 覆盖。
2. **DHCP Snooping（DHCP 监听）：** 在接入交换机上记录合法端口分配的 `IP ↔ MAC ↔ Port ↔ VLAN` 绑定表，只允许信任端口转发 DHCP 响应。
3. **DAI（Dynamic ARP Inspection，动态 ARP 检测）：** 交换机基于 DHCP Snooping 绑定表逐包校验收到的 ARP 报文，丢弃 `IP/MAC` 不匹配的伪造 ARP 包。
4. **端口安全（Port Security）：** 限制单个交换机端口可学习的最大 MAC 数量，防止 MAC 泛洪与伪装。

---

## 八、Linux `ip neigh` 邻居表与状态机

现代 Linux 查看和管理 ARP 缓存表应使用 **`ip neigh`**（替代旧的 `arp -n`）。

```bash
# 查看当前 ARP 邻居缓存表
ip neigh show

# 删除指定表项（排查 MAC 变更）
sudo ip neigh del 192.168.1.1 dev eth0

# 清空某接口的动态 ARP 缓存
sudo ip neigh flush dev eth0
```

**Linux 邻居表（NUD，Neighbor Unreachability Detection）核心状态机：**

| 状态 | 含义与行为 |
| :--- | :--- |
| **`INCOMPLETE`** | 刚发出 ARP Request 广播，正在等待对方回复 ARP Reply |
| **`REACHABLE`** | 最近刚收到有效应答或上层确认，条目新鲜可信，直接用于发包 |
| **`STALE`** | 超过了可达确认时间（`base_reachable_time`），**暂时仍可直接发包使用**；一旦发包就会转为 `DELAY` |
| **`DELAY`** | 已用 `STALE` 表项发包，短时间内（默认 5s）等待上层（如 TCP ACK）隐式确认可达；无确认则进入 `PROBE` |
| **`PROBE`** | 内核主动发出**单播 ARP Request** 探测对方是否还存活 |
| **`FAILED`** | 多次探测均无响应，标记解析失败，丢弃等待队列中的数据包 |
| **`PERMANENT`** | 管理员静态手工添加，永不老化、不被动态 ARP 覆盖 |
| **`NOARP`** | 无需 ARP 解析（如 `lo` 回环接口或点对点接口） |

### Windows 下查看 ARP 缓存表

以下输出中的用户目录和私网地址已做脱敏处理：

```text
PS C:\Users\<USER>> arp -a

接口: 192.0.2.10 --- 0x10
  Internet 地址         物理地址              类型
  192.0.2.1             d4-83-04-xx-xx-xx     动态
  192.0.2.255           ff-ff-ff-ff-ff-ff     静态
  224.0.0.2             01-00-5e-00-00-02     静态
  224.0.0.22            01-00-5e-00-00-16     静态
  224.0.0.251           01-00-5e-00-00-fb     静态
  239.255.255.250       01-00-5e-7f-ff-fa     静态
  255.255.255.255       ff-ff-ff-ff-ff-ff     静态
```

---

## 九、ICMP（因特网控制消息协议）

**ICMP（Internet Control Message Protocol，因特网控制消息协议）**直接封装在 IPv4 报文之上（IP 报头 `Protocol = 1`），用于传递网络控制、状态查询和错误报告信息。

### 1. ICMP 的三大核心作用

1. **连通性探测：** 如 `ping` 使用 Echo Request / Reply 检测端到端三层是否可达、往返时延与丢包率。
2. **故障差错报告：** 当数据包无法抵达、TTL 耗尽或超过链路 MTU（Maximum Transmission Unit，最大传输单元）且不允许分片时，由中间路由器或目的主机回报原因。
3. **路径优化（重定向）：** 当主机选用了**次优路径**的网关时，网关会发送 ICMP Redirect 通知主机直接把包交给更优的下一跳路由器。

### 2. ICMP 封装与 8 字节通用报头格式

**封装格式：** `Ethernet II (0x0800) | IPv4 (Protocol=1) | ICMP | FCS`

**ICMP 通用报头（固定 8 字节，不同 Type/Code 后 4 字节语义不同）：**

```text
 0                   7 8                  15 16                                31
+---------------------+---------------------+-----------------------------------+
|    Type (8 bit)     |    Code (8 bit)     |          Checksum (16 bit)        |
+---------------------+---------------------+-----------------------------------+
|   Rest of Header (32 bit / 4B)：如 Echo 的 Identifier + Sequence，或 Next-Hop MTU |
+-------------------------------------------------------------------------------+
|                     Data / Payload（变长，如 Echo 数据或原 IP 报头+前 8B）      |
+-------------------------------------------------------------------------------+
```

### 3. 常见 ICMP Type / Code 速查表

| Type | Code | 名称与含义 | 典型触发场景 |
| :---: | :---: | :--- | :--- |
| **`0`** | `0` | Echo Reply（回声应答） | `ping` 收到目标正常响应 |
| **`3`** | `0` | Network Unreachable（网络不可达） | 路由器没有去往目标网段的路由 |
| **`3`** | `1` | Host Unreachable（主机不可达） | 直连网段 ARP 解析失败或目标拒绝 |
| **`3`** | `3` | Port Unreachable（端口不可达） | UDP 探测目标未监听端口（`traceroute` 抵达终点的标志！） |
| **`3`** | **`4`** | **Fragmentation Needed & DF Set（需要分片但 DF 置位）** | **PMTUD（路径 MTU 发现）核心报文，内含下一跳 MTU 值** |
| **`3`** | `13` | Administratively Prohibited（管理策略禁止） | 防火墙 ACL 或 `prohibit` 路由拦截 |
| **`5`** | `0` / `1` | Redirect Network / Host（网络/主机重定向） | 主机走到了次优网关，通知改走更优下一跳 |
| **`8`** | `0` | Echo Request（回声请求） | `ping` 发出的探测请求 |
| **`11`** | **`0`** | **Time Exceeded（TTL 传输超时）** | **`traceroute` 逐跳探测核心报文，或网络发生路由环路** |
| **`11`** | `1` | Fragment Reassembly Time Exceeded（分片重组超时） | 接收端在规定时间内未集齐同一数据包的所有分片 |

### 4. ICMP 重定向（次优路径优化）

拓扑：主机 A（`10.0.0.1/24`，默认网关配为 `RTB 10.0.0.100`）访问服务器 A（`20.0.0.1/24`，挂在 `RTA 10.0.0.200` 下），RTA 与 RTB 同处 `10.0.0.0/24` 网段。

```mermaid
sequenceDiagram
    autonumber
    participant HostA as 主机 A (10.0.0.1 / 网关 RTB)
    participant RTB as 路由器 RTB (10.0.0.100)
    participant RTA as 路由器 RTA (10.0.0.200)
    participant SrvA as 服务器 A (20.0.0.1)

    HostA->>RTB: 1. 发往 20.0.0.1（因默认网关是 RTB，走了次优路径）
    RTB->>RTB: 查路由表发现下一跳 RTA (10.0.0.200) 与入接口在同一网段！
    RTB->>RTA: 2. 依然正常转发该首包给 RTA
    RTB-->>HostA: 3. 同时回复 ICMP Redirect (Type 5 Code 1, 更优网关=10.0.0.200)
    RTA->>SrvA: 转发数据包抵达服务器 A
    Note over HostA: 主机 A 写入临时主机路由：20.0.0.1 → 10.0.0.200
    HostA->>RTA: 4. 后续数据包直接发给 RTA，跳过 RTB，消除次优路径
```

> **安全提示：** 现代生产 Linux 主机与路由器通常默认忽略或禁用 ICMP Redirect（`net.ipv4.conf.all.accept_redirects = 0`、`send_redirects = 0`），因为攻击者可伪造 ICMP Redirect 篡改主机的路由指向以发起中间人攻击。

---

## 十、`ping` 工具详解

`ping` 通过发送 **ICMP Echo Request（Type 8 Code 0）** 并等待 **ICMP Echo Reply（Type 0 Code 0）** 来验证三层连通性、往返时延（RTT，Round-Trip Time）及丢包率。

### 1. 跨平台常用参数对照（务必区分！）

| 功能 | Linux（`iputils-ping`） | Windows（`ping.exe`） | 华为 VRP（路由器/交换机） |
| :--- | :--- | :--- | :--- |
| 指定发包次数 | **`-c <次数>`** | `-n <次数>` | `-c <次数>` |
| 指定 TTL（生存时间） | **`-t <TTL>`** | `-i <TTL>` | `-h <TTL>` |
| 指定源 IP / 出接口 | **`-I <源IP或网卡名>`** | `-S <源IP>` | `-a <源IP>` |
| 指定发包间隔（秒） | **`-i <秒>`** | （无直接参数） | `-m <毫秒>` |
| 指定载荷字节数 | `-s <字节>` | `-l <字节>` | `-s <字节>` |
| 禁止分片（DF=1，测 MTU） | **`-M do`** | `-f` | `-f` |
| 显示帮助 | **`-h`**（注意不是 TTL！） | `/?` | `?` |

### 2. 实操示例（输出已脱敏）

```bash
<USER>@<HOST>:~$ ping -c 5 example.com
PING example.com (93.184.216.34) 56(84) bytes of data.
64 bytes from 93.184.216.34: icmp_seq=1 ttl=54 time=57.1 ms
64 bytes from 93.184.216.34: icmp_seq=2 ttl=54 time=54.4 ms
64 bytes from 93.184.216.34: icmp_seq=3 ttl=54 time=57.6 ms
64 bytes from 93.184.216.34: icmp_seq=4 ttl=54 time=55.3 ms
64 bytes from 93.184.216.34: icmp_seq=5 ttl=54 time=63.9 ms

--- example.com ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4007ms
rtt min/avg/max/mdev = 54.361/57.658/63.872/3.322 ms
```

* `56(84) bytes`：`56` 字节为 ICMP 数据载荷；加 8B ICMP 报头 + 20B IPv4 报头合计 `84` 字节。
* `ttl=54`：若对端是 Linux（初始 TTL 64），则粗略推断经过了 `64 - 54 = 10` 跳路由。

---

## 十一、Traceroute 原理与实操

`traceroute`（Windows 为 `tracert`）利用 IPv4 报头的 **TTL（Time To Live，生存时间）** 字段，从 `TTL = 1` 开始逐步递增（1, 2, 3, ...），每经过一跳路由器 TTL 减 1，减至 `0` 时该路由器丢弃报文并返回 **`ICMP Type 11 Code 0（TTL 超时）`**，从而暴露沿途每一跳路由器的 IP 与往返延迟。

### 1. 跨平台探测协议与常用参数对照

| 对比项 | Linux `traceroute` | Windows `tracert` |
| :--- | :--- | :--- |
| **默认探测协议** | **UDP 高位端口（默认 `33434` 起递增）** | **ICMP Echo Request（Type 8）** |
| **到达终点时的标志** | 目标回 **`ICMP Type 3 Code 3`（端口不可达）** | 目标回 **`ICMP Type 0 Code 0`（Echo Reply）** |
| **改用 ICMP / TCP 模式** | **`-I`（ICMP）** / **`-T -p 443`（TCP SYN）** | （不支持切换协议） |
| **指定源 IP / 出接口** | **`-s <源IP>`** / **`-i <出接口>`** | （无直接参数） |
| **初始 / 最大 TTL** | `-f <初始TTL>` / `-m <最大TTL>` | `-h <最大跳数>` |
| **禁用反向 DNS 解析（提速）** | `-n` | `-d` |

### 2. 实操输出与 `* * *` 常见成因

```bash
<USER>@<HOST>:~$ traceroute -n 93.184.216.34
traceroute to 93.184.216.34 (93.184.216.34), 30 hops max, 60 byte packets
 1  192.168.1.1  0.886 ms  0.849 ms  0.742 ms
 2  100.64.0.1  2.728 ms  2.676 ms  1.820 ms
 3  * * *
 4  203.0.113.1  5.337 ms * *
 5  198.51.100.12  48.916 ms  49.018 ms  48.550 ms
 6  93.184.216.34  55.370 ms  55.855 ms  55.798 ms
```

**为什么某几跳会出现 `* * *`（超时无响应），但后续跳数仍能到达终点？**

1. **中间设备禁用或过滤 ICMP 回复：** 运营商核心路由器/防火墙出于安全策略，丢弃探测包或拒绝返回 `ICMP Time Exceeded`。只要正常转发平面未受影响，后续跳数仍能通畅到达终点。
2. **控制平面 ICMP 限速（CoPP）：** 路由器对生成 ICMP 报错消息做了速率限制，导致偶尔丢一两个 `*`（例如第 4 跳只回了一个延迟）。
3. **非对称路由或回程不通：** 探测包能到该节点，但该节点返回 ICMP 的路径被防火墙拦截或无回程路由。
4. **真正的链路黑洞/故障：** 如果从某一跳开始**后面全部都是 `* * *` 且始终无法抵达终点**，才极可能是该跳之后发生了断链、丢包黑洞或目标主机禁 ping/禁 UDP。

> **排障技巧：** 若默认的 UDP `traceroute` 被防火墙拦在半路，可尝试 **`sudo traceroute -T -p 443 <目标>`**（模拟正常 HTTPS TCP SYN 握手探测）或 **`sudo traceroute -I <目标>`**（ICMP 探测），穿透率往往高得多。

### 3. `ping` 与 `traceroute` 逐跳探测时序图

```mermaid
sequenceDiagram
    autonumber
    participant PC as 源主机 (Linux)
    participant R1 as 第 1 跳路由器
    participant R2 as 第 2 跳路由器 (禁回 ICMP)
    participant Dst as 目标服务器 (未开 UDP 33434+)

    rect rgb(240, 248, 255)
        Note over PC,Dst: ping：端到端可达性测试
        PC->>Dst: ICMP Echo Request (Type 8 Code 0, TTL=64)
        Dst-->>PC: ICMP Echo Reply (Type 0 Code 0)
    end

    rect rgb(245, 245, 245)
        Note over PC,Dst: traceroute (Linux 默认 UDP 33434+)：TTL 从 1 递增
        PC->>R1: UDP:33434 (TTL=1)
        R1-->>PC: TTL 减为 0 → 回 ICMP Time Exceeded (Type 11 Code 0)

        PC->>R2: UDP:33435 (TTL=2)
        R2--xR2: 策略禁止/限速生成 ICMP 报错 → 源主机显示 * * *

        PC->>Dst: UDP:33436 (TTL=3)
        Dst-->>PC: 端口未监听 → 回 ICMP Port Unreachable (Type 3 Code 3) 探测结束
    end
```
