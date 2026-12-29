# DHCP 与 DHCPv6 动态主机配置协议详解

在大型企业网络中，如果依靠管理员手工为每台终端配置 IP 地址、子网掩码、默认网关和 **DNS（Domain Name System，域名系统）** 服务器等参数，不仅工作量巨大，而且一旦有人私自修改配置，极易引发 IP 地址冲突与网络故障。

**DHCP（Dynamic Host Configuration Protocol，动态主机配置协议，RFC 2131）** 是一个基于客户端/服务器（C/S）架构的应用层协议，用于自动、集中、动态地为终端分配 IP 地址及其他网络参数。**DHCPv6（RFC 8415）** 则是专为 IPv6 网络设计的对应协议。

---

## 一、DHCPv4 核心基础

### 1. 角色、端口与传输方向

> **端口纠偏**：
> - **DHCPv4 服务器 / 中继代理**：监听 **UDP 67** 端口。
> - **DHCPv4 客户端**：监听 **UDP 68** 端口。
> - 通信方向：客户端 → 服务器为 **`UDP 68 → 67`**；服务器 → 客户端为 **`UDP 67 → 68`**。

```mermaid
flowchart LR
    subgraph Clients["客户端终端"]
        HostA(["主机 A<br/>[DHCP 客户端]<br/>UDP 68"])
        HostB(["主机 B<br/>[DHCP 客户端]<br/>UDP 68"])
    end

    Switch["二层交换机（Switch）<br/>[广播域转发]"]
    DHCPServer["DHCP 服务器<br/>[UDP 67]"]

    HostA -->|"请求报文 (UDP 68 -> 67)"| Switch
    Switch -->|"响应报文 (UDP 67 -> 68)"| HostA
    HostB -->|"请求报文 (UDP 68 -> 67)"| Switch
    Switch <-->|"转发/单播/广播"| DHCPServer
```

### 2. 协议封装格式

DHCP 运行在 **UDP（User Datagram Protocol，用户数据报协议）** 之上，完整的二/三/四层封装如下：

```text
+----------+----------+---------+----------+----------+
| Ethernet |   IPv4   |   UDP   |   DHCP   |   FCS    |
|  (L2 帧) | (L3 包)  | (L4 段) | (L7 载荷)| (帧校验) |
+----------+----------+---------+----------+----------+
```

### 3. DHCPv4 全部 8 种核心报文类型

| 报文类型 | 方向 | 核心作用 |
| :--- | :--- | :--- |
| **`DHCP DISCOVER`** | 客户端 → 服务器（广播） | 发现局域网内可用的 DHCP 服务器。 |
| **`DHCP OFFER`** | 服务器 → 客户端（单播/广播） | 响应 Discover，提供一个预选 IP 地址及租期、网关等配置参数。 |
| **`DHCP REQUEST`** | 客户端 → 服务器（初次广播 / 续约单播） | ① 初次获取时广播确认选中哪台服务器（同时通知其他服务器回收预选 IP）；② 续约时单播请求延长租期；③ 重绑定时广播续约。 |
| **`DHCP ACK`** | 服务器 → 客户端（单播/广播） | 对 Request 报文的正式确认，携带最终生效的 IP 与各项网络参数。 |
| **`DHCP NAK`** | 服务器 → 客户端（通常广播） | 拒绝客户端的 Request（如租约无效、客户端迁至新网段），要求客户端立即停用旧 IP 并重新发起 DORA。 |
| **`DHCP DECLINE`** | 客户端 → 服务器（广播） | 客户端通过冲突检测发现拟分配的 IP 已被占用，通知服务器标记冲突并重新分配。 |
| **`DHCP RELEASE`** | 客户端 → 服务器（单播） | 客户端**主动**放弃已分配的 IP 地址（如关机、手工执行 `dhclient -r` / `ipconfig /release`）。 |
| **`DHCP INFORM`** | 客户端 → 服务器（单播/广播） | 客户端已有固定 IP（如手工配置静态 IP），仅向 DHCP 服务器请求 DNS、NTP、域名等额外配置参数（服务器回 `ACK`，不分配 IP）。 |

### 4. DHCP 核心字段与常用 Options

DHCP 报文中除了 `op`、`xid`（事务 ID，用于关联同一轮请求与响应）、`chaddr`（客户端 MAC 地址）、`yiaddr`（*Your IP Address*，服务器准备分配给客户端的 IP）、`siaddr`、`giaddr`（中继代理 IP）和 **`flags`（其中最高位 `B` 位为 Broadcast 广播标志）** 之外，还通过可扩展的 **Options（选项，TLV 格式）** 携带丰富参数：

| Option 编号 | 名称 | 作用说明 |
| :--- | :--- | :--- |
| `Option 1` | Subnet Mask | 子网掩码 |
| `Option 3` | Router | 默认网关 IP 地址 |
| `Option 6` | Domain Name Server | DNS 服务器列表 |
| `Option 15` | Domain Name | 默认搜索域名 |
| `Option 42` | NTP Servers | 网络时间协议（NTP）服务器 |
| `Option 50` | Requested IP Address | 客户端期望申请或确认的 IP |
| `Option 51` | IP Address Lease Time | IP 地址租期（秒） |
| `Option 53` | DHCP Message Type | 标识当前是 8 种报文中的哪一种 |
| `Option 54` | Server Identifier | 选中的 DHCP 服务器标识 IP |
| `Option 58 / 59` | T1 / T2 Timer | 续约定时器（默认 50%）/ 重绑定定时器（默认 87.5%） |
| `Option 82` | Relay Agent Information | 交换机/中继添加的电路 ID 与远程 ID（用于精准定位端口与安全审计） |

### 5. 地址池类型（以企业路由器为例）

路由器上通常支持两种 DHCP 地址池：

```mermaid
flowchart TB
    HostA(["主机 A<br/>[DHCP 客户端]"])

    subgraph RouterDHCP["DHCP 服务器（路由器）"]
        Core["DHCP 服务进程<br/>[地址分配与策略调度]"]
        Pool1[("Pool 1 接口地址池<br/>绑定 GE0/0/1 接口<br/>192.168.1.0/24")]
        Pool2[("Pool 2 全局地址池<br/>面向全设备 / 跨网段分配<br/>10.10.0.0/16 等")]
    end

    HostA <-->|"192.168.1.0/24<br/>网关: 192.168.1.1"| Core
    Pool1 <-->|"直连优先分配"| Core
    Pool2 <-->|"共享 / 中继分配"| Core
```

- **接口地址池**：直接在路由器某个三层接口上启用，仅服务于该接口直连的网段，**优先级高于全局地址池**。
- **全局地址池**：独立定义、可被多个接口或经过 DHCP Relay 的跨网段客户端共享使用。

---

## 二、DHCPv4 首次获取与冲突检测（DORA + ARP Probe）

客户端从无 IP 状态首次获取 IP 地址，会经历经典的四步交互 **DORA（Discover → Offer → Request → Ack）**，随后必须执行 **ARP 冲突检测** 才能正式启用该地址。

```mermaid
sequenceDiagram
    participant C as 主机 A (客户端 UDP 68)
    participant S1 as DHCP 服务器 1 (UDP 67)
    participant S2 as DHCP 服务器 2 (UDP 67)
    participant LAN as 同网段其他主机

    Note over C,S2: 1. DORA 四步首次获取
    C->>S1: DHCP DISCOVER (广播: Src 0.0.0.0 -> Dst 255.255.255.255, B标志位)
    C->>S2: DHCP DISCOVER (广播)
    Note over S1,S2: 各服务器预选空闲 IP (可选 ping 探测)
    S1-->>C: DHCP OFFER (若 B=1 则广播, 若 B=0 默认单播至 yiaddr/客户端MAC)
    S2-->>C: DHCP OFFER (携各自的 yiaddr、掩码、网关、DNS、租期)
    Note over C: 通常选择最先到达的 Offer (如服务器 1)
    C->>S1: DHCP REQUEST (必须广播: 携 Option 50 与 Option 54=S1)
    C->>S2: DHCP REQUEST (广播: S2 得知未被选中, 释放预留 IP)
    S1-->>C: DHCP ACK (若 B=1 则广播, 若 B=0 单播至 yiaddr/客户端MAC)

    Note over C,LAN: 2. 地址冲突检测 (RFC 5227 ARP Probe)
    C->>LAN: ARP Probe 广播 (Sender IP=0.0.0.0, Target IP=拟分配IP)
    alt 收到其他主机 ARP Reply (检测到 IP 冲突)
        LAN-->>C: ARP Reply (该 IP 已被占用)
        C->>S1: DHCP DECLINE (必须广播: Src 0.0.0.0 -> Dst 255.255.255.255)
        Note over C: 等待至少 10s (RFC 2131 建议) 后回到 INIT 重启 DORA
    else 超时无响应 (IP 无人使用)
        Note over C: 正式绑定 IP 并启动 T1 / T2 / 租期定时器
        C->>LAN: ARP Announcement 免费ARP广播 (Sender IP=Target IP=已获IP)
        Note over LAN: 邻近主机更新 ARP 缓存表
    end
```

### 关键细节纠偏

1. **三层封包术语**：`0.0.0.0` 和 `255.255.255.255` 是 **IP 数据包（三层）** 的源/目的地址，不能说成“数据帧（二层）的三层地址”。二层目的 MAC 为广播地址 `ff:ff:ff:ff:ff:ff`。
2. **`Flags` 的 `B`（Broadcast）位**：如果客户端 IP 协议栈在配置 IP 之前不能接收单播数据包，会将 Discover 中的 `B` 位置 `1`，要求服务器必须用**广播**回复 Offer/ACK；现代操作系统一般置 `0`，此时服务器直接以**单播**发往客户端 MAC 与预分配的 `yiaddr`（目的 IP 为分配的 IP）。
3. **初次 `REQUEST` 为什么必须广播？** 因为客户端需要同时做两件事：① 通知选中的服务器（Option 54）正式确认租约；② 通知落选的其他 DHCP 服务器立即回收各自 Offer 出去的临时预留 IP。
4. **`ARP Probe` vs 免费 ARP（`ARP Announcement`）精确区分**：
   - **冲突探测阶段用的是 ARP Probe（RFC 5227）**：广播发送，**Sender IP 必须为 `0.0.0.0`**，Target IP 为拟分配的 IP，Target MAC 为 `00:00:00:00:00:00`。之所以源 IP 填 `0.0.0.0`，是为了**在确认没有冲突前不污染同网段其他主机的 ARP 缓存**。
   - **确认无冲突后才发 ARP Announcement（免费 ARP / Gratuitous ARP）**：Sender IP 与 Target IP **都是刚拿到的新 IP**，广播告知邻近主机更新 ARP 表。
   - **发生冲突时，`DHCP DECLINE` 必须广播发送**（源 IP `0.0.0.0` → 目的 IP `255.255.255.255`）。

---

## 三、DHCPv4 租期管理与客户端状态机

获得 IP 后，客户端并非永久持有，而是维护 3 个关键时间节点：**T1（续约，默认租期的 50%）**、**T2（重绑定，默认租期的 87.5%，即剩余 12.5%）** 和 **100% 租期到期**。

> **重大纠偏**：**不存在“释放定时器触发 `DHCP RELEASE`”！**
> - 当租期到达 **100%（彻底到期）** 且仍未收到任何服务器应答时，客户端会**直接停用该 IP 地址**，静默回到 `INIT` 状态重新发起 DORA，**不会发送 `DHCP RELEASE`**。
> - **`DHCP RELEASE`** 仅在用户或操作系统**主动放弃地址**（如执行释放命令或正常关机）时，才会**单播**发送给服务器。
> - 任何时候只要客户端收到 **`DHCP NAK`**，必须**立即停用当前 IP** 并回到 `INIT` 状态重新发起 DORA。

```mermaid
sequenceDiagram
    participant C as 主机 A (客户端)
    participant S1 as 原 DHCP 服务器
    participant S2 as 其他 DHCP 服务器

    Note over C: BOUND 状态: 正常使用已获 IP (租期 0% -> 50%)

    Note over C,S1: T1 到达 (已过 50% / 剩余 50%) -> 进入 RENEWING 状态
    C->>S1: DHCP REQUEST (单播至原服务器 IP)
    alt 收到 DHCP ACK
        S1-->>C: DHCP ACK (单播: 重置租期并更新 T1/T2)
        Note over C: 返回 BOUND 状态
    else 收到 DHCP NAK
        S1-->>C: DHCP NAK (通常广播)
        Note over C: 立即停用当前 IP, 回到 INIT 重启 DORA
    else 无响应, 持续等待至 T2

        Note over C,S2: T2 到达 (已过 87.5% / 剩余 12.5%) -> 进入 REBINDING 状态
        C->>S1: DHCP REQUEST (广播: 任何服务器均可应答)
        C->>S2: DHCP REQUEST (广播)
        alt 某台服务器应答 ACK
            S2-->>C: DHCP ACK (单播/广播: 续约成功并重置定时器)
            Note over C: 返回 BOUND 状态
        else 某台服务器应答 NAK
            S2-->>C: DHCP NAK
            Note over C: 立即停用当前 IP, 回到 INIT 重启 DORA
        else 到达 100% 租期到期仍无响应
            Note over C: 直接停用该 IP (不发 DHCP RELEASE), 回到 INIT 重启 DORA
        end
    end

    opt 任意时刻: 用户或系统主动释放 IP (如 dhclient -r)
        C->>S1: DHCP RELEASE (单播至服务器 IP)
        Note over C: 本地释放 IP 并返回 INIT
    end
```

### DHCPv4 客户端完整状态机速查

| 状态 | 触发进入条件 | 主要动作 |
| :--- | :--- | :--- |
| **`INIT`** | 开机无 IP、租期到期、主动释放或收到 NAK | 广播 `DHCP DISCOVER`。 |
| **`SELECTING`** | 发送 Discover 后 | 收集一个或多个 `DHCP OFFER`，选定其一并广播 `DHCP REQUEST`。 |
| **`REQUESTING`** | 发送初次 Request 后 | 等待选中服务器的 `DHCP ACK`（收到后做 ARP Probe，无冲突进 `BOUND`，冲突发 `DECLINE` 回 `INIT`）。 |
| **`BOUND`** | 冲突检测通过，正式绑定 IP | 正常通信，等待 **T1（50%）** 到期。 |
| **`RENEWING`** | T1 到期 | **单播**向原服务器发 `DHCP REQUEST`；收到 ACK 回 `BOUND`，NAK 回 `INIT`，等到 T2 无果进 `REBINDING`。 |
| **`REBINDING`** | T2（87.5%）到期 | **广播**发 `DHCP REQUEST`；收到 ACK 回 `BOUND`，NAK 或 100% 到期回 `INIT`。 |
| **`INIT-REBOOT` / `REBOOTING`** | 主机重启但本地缓存了未过期旧 IP | 广播发 `DHCP REQUEST`（含 Option 50）确认旧 IP 是否仍适用于当前网络；收 ACK 进 `BOUND`，收 NAK 回 `INIT`。 |

---

## 四、跨网段分配：DHCP Relay（中继代理）

由于二层广播无法穿越路由器，企业不可能为每个 **VLAN（Virtual Local Area Network，虚拟局域网）** 或子网都单独部署一台 DHCP 服务器。解决方案是在子网网关（三层交换机或路由器）上启用 **DHCP Relay（DHCP 中继代理，RFC 3046）**。

核心机制：**`giaddr`（Gateway IP Address，中继接口 IP）**：
- 中继收到客户端的广播 Discover/Request 后，把自己的**面向客户端所在子网的接口 IP** 填入报文头部的 **`giaddr`** 字段，再以**单播（UDP 67 → 67）**转发给远端集中的 DHCP 服务器。
- DHCP 服务器根据 **`giaddr` 所属网段** 从对应地址池挑选 IP，并将 Offer/ACK **单播发回给 `giaddr`**，由中继代理再转交给客户端。
- 接入层交换机或中继还常插入 **Option 82**（携带接入端口、VLAN ID、交换机 MAC），辅助精确分配和溯源审计。

```mermaid
sequenceDiagram
    participant C as 客户端 (VLAN 10, 无IP)
    participant R as DHCP Relay 中继 (网关 giaddr=10.0.10.1)
    participant S as 集中 DHCP 服务器 (10.0.99.10)

    C->>R: DHCP DISCOVER (广播: 0.0.0.0:68 -> 255.255.255.255:67)
    Note over R: 填充 giaddr=10.0.10.1, 可选插入 Option 82
    R->>S: DHCP DISCOVER (单播: 10.0.10.1:67 -> 10.0.99.10:67)
    Note over S: 依据 giaddr 匹配 10.0.10.0/24 地址池
    S-->>R: DHCP OFFER (单播: 10.0.99.10:67 -> 10.0.10.1:67)
    R-->>C: DHCP OFFER (转发至 VLAN 10 客户端 UDP 68)
    C->>R: DHCP REQUEST (广播)
    R->>S: DHCP REQUEST (单播, giaddr=10.0.10.1)
    S-->>R: DHCP ACK (单播至 10.0.10.1:67)
    R-->>C: DHCP ACK (转发至 VLAN 10 客户端 UDP 68)
```

---

## 五、DHCP 安全防御：DHCP Snooping

DHCP 本身**没有身份认证机制**，局域网内极易遭受两类经典攻击：

1. **仿冒 DHCP 服务器攻击（Rogue DHCP）**：攻击者在局域网私接路由器或起恶意 DHCP 服务，抢先响应假网关/假 DNS，实施流量劫持与中间人攻击。
2. **DHCP 耗竭攻击（Starvation）**：攻击者伪造海量随机 MAC 地址发送 Discover，迅速耗尽整个地址池，导致正常主机无法上网。

**企业级标准防御：DHCP Snooping（DHCP 监听）**

- **信任/非信任端口划分**：在接入交换机上，仅把连接合法 DHCP 服务器/上联网关的端口设为 **Trusted（信任端口）**，其余接终端的端口全为 **Untrusted（非信任端口）**；非信任端口上收到的 `OFFER`、`ACK`、`NAK` 报文会被直接丢弃，彻底阻断私接路由与伪造服务器。
- **MAC 一致性校验与限速**：检查 DHCP 报文内的 `chaddr` 与以太网帧源 MAC 是否一致，并对非信任端口限制每秒 Discover 速率，防止地址池耗竭。
- **生成 DHCP Snooping 绑定表**：记录 `IP ↔ MAC ↔ VLAN ↔ 物理端口 ↔ 租期` 对应关系，进一步联动 **DAI（Dynamic ARP Inspection，动态 ARP 检测）** 和 **IPSG（IP Source Guard，IP 源防护）**，防范 ARP 欺骗与 IP 伪造。

---

## 六、DHCPv6 与 SLAAC 自动配置

> **IPv6 核心概念全面纠偏**：
> 1. **端口**：DHCPv6 客户端监听 **UDP 546**，服务器和中继监听 **UDP 547**（请求 `546 → 547`，响应 `547 → 546`）。
> 2. **组播地址**：**`ff02::1:2`** 的规范名称是 **`All_DHCP_Relay_Agents_and_Servers`（所有 DHCPv6 中继与服务器链路本地组播地址）**，**绝不是“被请求节点组播地址”**（被请求节点组播地址格式是 `ff02::1:ffxx:xxxx`，用于 NDP 的地址解析与 DAD 冲突检测）。站点本地所有服务器组播地址为 `ff05::1:3`。
> 3. **彻底告别广播**：**IPv6 中不存在“广播（Broadcast）”概念**，所有一对多发现报文全部采用**组播（Multicast）**，后续交互可采用组播或单播。
> 4. **DUID（DHCP Unique Identifier，DHCP 唯一标识符）**：用于全局唯一标识一台 DHCPv6 客户端或服务器（如 `DUID-LLT`、`DUID-LL`、`DUID-UUID`），配合 **IAID（Identity Association ID，身份关联 ID）** 标识具体网卡接口。

### 1. NDP 与 RA 中的 `M` / `O` / `A` 标志位决策

IPv6 主机接入链路后，**必须先独立生成链路本地地址 LLA（Link-Local Address，`fe80::/10`）并通过 DAD（Duplicate Address Detection，重复地址检测）**，随后通过 **NDP（Neighbor Discovery Protocol，邻居发现协议，基于 ICMPv6）** 发送 **RS（Router Solicitation，路由器请求，目的 `ff02::2`）** 获取网关回复的 **RA（Router Advertisement，路由器通告）**。

RA 中的三个标志位决定了主机如何获取 **GUA（Global Unicast Address，全球单播地址）** 和 DNS 等参数：

| `M` 位（Managed） | `O` 位（Other） | 前缀 `A` 位（Autonomous） | 配置模式 | GUA 获取方式 | DNS/NTP 等其他参数获取方式 |
| :---: | :---: | :---: | :--- | :--- | :--- |
| **`0`** | **`0`** | **`1`** | 纯 **SLAAC**（无状态自动配置） | 根据 RA 前缀自主生成 + DAD | 由 RA 中的 RDNSS/DNSSL 选项（RFC 8106）直接下发 |
| **`0`** | **`1`** | **`1`** | **无状态 DHCPv6**（SLAAC + DHCPv6） | 根据 RA 前缀自主生成 + DAD | 发 **`Information-Request → Reply`** 给 DHCPv6 服务器 |
| **`1`** | `0/1` | `0`（通常） | **有状态 DHCPv6** | 走 **SARR 四步** 由 DHCPv6 服务器分配 | 同一步 `Reply` 中一并下发 |

> **现代接口 ID 演进提示**：早期教材常写“用 **EUI-64** 把 MAC 地址改造成 64 位接口 ID”，但由于直接暴露 MAC 地址存在严重隐私追踪风险，**现代操作系统（Windows、macOS、Linux、Android/iOS）已默认不再用 EUI-64**，而是采用 **RFC 7217（不透明稳定接口 ID）** 与 **RFC 8981（临时隐私随机地址）**。

### 2. 有状态 DHCPv6（SARR）vs 无状态 DHCPv6 完整时序图

```mermaid
sequenceDiagram
    participant C as 主机 A (UDP 546)
    participant R as 默认网关路由器 (NDP)
    participant S as DHCPv6 服务器 (UDP 547)

    Note over C,R: 公共前置步骤: 先独立生成 LLA 并执行 DAD, 再发现网关
    Note over C: 1. 独立生成 LLA (fe80::/10)
    C->>C: 2. 对 LLA 执行 DAD (NS 发往被请求节点组播 ff02::1:ffxx:xxxx)
    C->>R: 3. RS (组播至 ff02::2 所有路由器)
    R-->>C: 4. RA (通告链路前缀、网关及 M/O/A 标志位)

    alt 分支 A: 有状态 DHCPv6 (M=1) -> SARR 四步交互
        C->>S: Solicit (组播至 ff02::1:2 All_DHCP_Relay_Agents_and_Servers)
        S-->>C: Advertise (单播: 通告可用 IPv6 地址、DUID 与参数)
        C->>S: Request (组播至 ff02::1:2, 指定选中服务器 DUID)
        S-->>C: Reply (单播: 正式分配 GUA 及 DNS/域名等参数)
        C->>C: 对获配 GUA 执行 DAD 检测 (无冲突则启用)
    else 分支 B: 无状态 DHCPv6 (M=0, A=1, O=1) -> SLAAC + Info-Request
        Note over C: 根据 RA 前缀 + RFC 7217/8981 接口 ID 生成 GUA
        C->>C: 对 GUA 执行 DAD 检测 (无冲突则启用)
        C->>S: Information-Request (组播至 ff02::1:2, 仅请求 DNS 等其他配置)
        S-->>C: Reply (单播: 下发 DNS、搜索域、NTP 等参数)
    end
```

### 3. DHCPv6 两个重要扩展特性

- **Rapid Commit（快速提交，2 步交互）**：如果网络中只有一台 DHCPv6 服务器且管理员启用了 Rapid Commit 选项，客户端在 `Solicit` 中附带 Rapid Commit 标志，服务器可直接跳过 `Advertise` 和 `Request`，直接回 `Reply` 完成地址与参数分配（`Solicit → Reply`）。
- **DHCPv6-PD（Prefix Delegation，前缀委派）**：运营商宽带接入（如家庭光猫/企业出口路由器）最常用的机制。由运营商 DHCPv6 服务器通过 `IA_PD` 选项**一整段 IPv6 前缀**（如 `/56` 或 `/60`）下发给用户路由器，路由器再把这段前缀切分成多个 `/64` 子网分配给内网各 VLAN。

---

## 七、DHCPv4 vs DHCPv6 快速对比

| 对比项 | DHCPv4 | DHCPv6 |
| :--- | :--- | :--- |
| **监听端口** | 客户端 **UDP 68** / 服务器 **UDP 67** | 客户端 **UDP 546** / 服务器 **UDP 547** |
| **一对多目标地址** | 广播 `255.255.255.255` | 链路本地组播 **`ff02::1:2`**（无广播） |
| **客户端标识** | 主要依赖 MAC 地址（`chaddr`）/ Client-ID | **DUID + IAID** |
| **核心分配流程** | **DORA**（`Discover → Offer → Request → Ack`） | 有状态 **SARR**（`Solicit → Advertise → Request → Reply`）；无状态 `Information-Request → Reply` |
| **网关分配** | DHCP `Option 3` 直接下发 | 通常由 **NDP RA** 报文通告（而非 DHCPv6） |
| **冲突检测** | **ARP Probe**（源 IP `0.0.0.0`）+ `DHCP DECLINE` | **ICMPv6 DAD**（`NS`/`NA`）+ `DHCPv6 Decline` |
