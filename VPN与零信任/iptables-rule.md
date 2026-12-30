# NAT 节点 B 的 iptables 规则与 WireGuard 转发解析

本文记录公网节点 A（`10.211.55.25`）如何穿过具备 **NAT（Network Address Translation，网络地址转换）** 功能的节点 B，与位于私网中的节点 C（`10.37.129.24`）建立 **WireGuard（一种现代、精简、高性能的内核级三层 VPN 隧道协议）** 加密通信。

> **安全提醒**：文中所有私钥均已替换为 `<PLACEHOLDER>` 占位符。在真实 Linux 服务器上存放 WireGuard 私钥或包含私钥的 `wg0.conf` 时，务必执行 `chmod 600 /etc/wireguard/wg0.conf`（或对应配置文件路径），防止其他非特权用户读取泄露。

---

## 网络拓扑

```mermaid
flowchart TB
    subgraph PublicZone["公网侧"]
        NodeA(["公网节点 A (Client)<br/>外网: 10.211.55.25<br/>VPN: 10.0.0.2/24"])
    end

    subgraph NATZone["NAT 节点 B (网关 / net.ipv4.ip_forward = 1)"]
        ExtNIC["外网口 enp0s5<br/>10.211.55.26/24"]
        DNAT["PREROUTING DNAT<br/>改写目的 IP 为 10.37.129.24:51820"]
        IntNIC["内网口 enp0s6<br/>10.37.129.26/24"]
        ExtNIC --> DNAT
        DNAT --> IntNIC
    end

    subgraph PrivateZone["私网侧"]
        NodeC["内网节点 C (Server)<br/>内网: 10.37.129.24 / 网关: 10.37.129.26<br/>VPN: 10.0.0.1/24"]
    end

    NodeA -->|"UDP 目标: 10.211.55.26:51820"| ExtNIC
    IntNIC -->|"转发至 10.37.129.24:51820"| NodeC
```

---

## 节点 B 的网络与内核参数配置

### 1. 开启 IPv4 路由转发（必需）

Linux 主机默认**不转发**不属于本机的数据包。作为 NAT 网关的节点 B 必须开启内核转发开关，否则 `FORWARD` 链永远不会收到任何过路报文：

```bash
# 临时生效
sudo sysctl -w net.ipv4.ip_forward=1

# 永久生效（写入 /etc/sysctl.d/99-ip-forward.conf）
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-ip-forward.conf
sudo sysctl --system
```

### 2. Netplan 网卡配置

内网网卡 `enp0s6` 配置（`/etc/netplan/00-enps06-config.yaml`）：

```yaml
network:
  version: 2
  ethernets:
    enp0s6:
      dhcp4: false
      addresses:
        - 10.37.129.26/24
      nameservers:
        addresses:
          - 8.8.8.8
          - 114.114.114.114
          - 127.0.0.53
      optional: true
```

外网网卡 `enp0s5` 配置（`/etc/netplan/00-installer-config.yaml`）：

```yaml
network:
  version: 2
  ethernets:
    enp0s5:
      dhcp4: true
```

### 3. 理解直连路由（`scope link`）

在节点 B 上执行 `ip route show`，可以看到类似输出：

```bash
10.37.129.0/24 dev enp0s6 proto kernel scope link src 10.37.129.26
```

**原理纠正**：很多初学者误以为看到 `scope link` 就意味着“不经过路由”。实际上，**所有三层转发的报文依然必须经过路由表查找**；`scope link` 的真正含义是该网段为**直连网段**，查表命中后无需把包交给某个“下一跳网关 IP”，节点 B 直接通过 `enp0s6` 发送 **ARP（Address Resolution Protocol，地址解析协议）** 请求获取 `10.37.129.24` 的 MAC（Media Access Control，物理网卡）地址，即可封装以太网帧发出。

---

## iptables 四表五链执行顺序

编写规则前，先理清 Netfilter（Linux 内核网络包过滤框架）中报文经过**四张表**与**五条链**的标准顺序：

```mermaid
flowchart LR
    NICIn["入站网卡<br/>enp0s5"]
    Pre["PREROUTING 链<br/>raw -> mangle -> nat(DNAT)"]
    InRoute{"入站路由决策<br/>ip_route_input()"}

    subgraph LocalPath["本机收发路径（路径 A / C）"]
        direction LR
        Input["INPUT 链<br/>mangle -> filter"]
        App(["用户态 App<br/>SSH / Nginx / curl<br/>Socket 收包 & 主动发包"])
        OutRoute{"出站路由<br/>ip_route_output()"}
        Output["OUTPUT 链<br/>raw -> mangle -> nat -> filter"]
        Input -->|"交付本机"| App
        App -->|"主动发包 / 回包"| OutRoute
        OutRoute --> Output
    end

    Fwd["FORWARD 链 · 节点 B 核心<br/>mangle -> filter<br/>(需 ip_forward=1)"]
    Post["POSTROUTING 链<br/>mangle -> nat(SNAT / 还原)"]
    NICOut["出站网卡<br/>enp0s6 / enp0s5"]

    NICIn --> Pre --> InRoute
    InRoute -->|"A: 目标本机"| Input
    InRoute -->|"B: 跨网段转发"| Fwd
    Output --> Post
    Fwd --> Post
    Post --> NICOut
```

> [!TIP]
> **四表五链速记顺口溜**（表优先级口诀：**生 `raw` → 改 `mangle` → 转 `nat` → 滤 `filter`**）
>
> **按“链”查表（实战最常用）**：
> - **路由前（`PREROUTING`）**：**生、改、转**（`raw → mangle → nat`，只改目的不做滤）
> - **入与转（`INPUT` / `FORWARD`）**：**只改、滤**（`mangle → filter`，安心拦截不转生）
> - **本机出（`OUTPUT`）**：**四表全**（`raw → mangle → nat → filter`，唯一四表齐上阵）
> - **路由后（`POSTROUTING`）**：**只改、转**（`mangle → nat`，出门前夕只换源）
>
> **按“表”记链（四句反推，永不记混）**：
> - **改头 `mangle` 最勤快**，五条链上全都在；
> - **过滤 `filter` 守中间**，入（`INPUT`）转（`FORWARD`）出（`OUTPUT`）里把关严；
> - **转换 `nat` 管前后出**，路由前（DNAT）后（SNAT）加本出；
> - **原始 `raw` 抢两源头**，只在刚进（`PREROUTING`）和刚出（`OUTPUT`）——进 Conntrack 前先截胡。

| 表（优先级高 → 低） | 挂载的链（Chain） | 核心职责 |
| :--- | :--- | :--- |
| **`raw`**（最高） | `PREROUTING`、`OUTPUT` | 决定数据包是否跳过 Conntrack 连接跟踪（`NOTRACK`） |
| **`mangle`** | 全部 5 条链 | 修改报文头标记（TOS/DSCP、TTL、Fwmark 等） |
| **`nat`** | `PREROUTING`、`OUTPUT`、`POSTROUTING` | 执行地址与端口转换（DNAT / SNAT / MASQUERADE） |
| **`filter`**（默认表） | `INPUT`、`FORWARD`、`OUTPUT` | 执行包过滤决策（`ACCEPT` / `DROP` / `REJECT`） |

> 注：现代 Linux 内核还支持在 `INPUT` 链上使用 `nat` 表（较罕见），并可选第 5 张 `security` 表用于 SELinux / AppArmor 强制访问控制。

> **关键认知**：**DNAT（Destination NAT，目的地址转换）** 必须写在 `nat` 表的 `PREROUTING` 链，因为内核必须在**路由决策之前**把目的 IP 改写成内网地址 `10.37.129.24`，这样路由表才能正确决定把包从内网口 `enp0s6` 转发出去。

---

## 节点 B 的 iptables 规则（修正版）

### 原配置的三个典型问题排查

1. **规则遮蔽冲突**：原配置先写了一条不限协议/端口的宽泛规则 `-s 10.211.55.25 -d 10.211.55.26 -j DNAT --to-destination 10.37.129.24`，而紧接着又写了 `-p udp --dport 51820 -j DNAT --to-destination 10.37.129.24:51820`。由于 iptables 按**从上到下首条匹配即返回**的原则执行，来自节点 A 的 WireGuard 流量会被第一条全流量规则直接匹配并跳出链，导致第二条专门针对 UDP 51820 的规则永远不会被命中。
2. **Conntrack（Connection Tracking，连接跟踪）机制误解**：经由 `PREROUTING` 执行 **DNAT** 建立的转发连接，**其回包由 Netfilter Conntrack 自动执行反向地址还原**（将源 IP 自动从 `10.37.129.24` 改回 `10.211.55.26`），**根本不需要**再额外写一条 `POSTROUTING SNAT` 规则！`POSTROUTING SNAT` 仅用于**内网节点 C 主动向外网节点 A 发起连接**的场景。
3. **废弃模块参数**：旧版 `-m state --state RELATED,ESTABLISHED` 已被现代 Linux 内核与 iptables 弃用，应统一替换为 `-m conntrack --ctstate ESTABLISHED,RELATED`。

### 推荐规则（精确暴露 WireGuard UDP 51820）

```bash
# 清空现有规则（操作生产机前请先确认 SSH 不会断开）
sudo iptables -F
sudo iptables -t nat -F

# 1. DNAT：将从外网口 enp0s5 进入、发往节点 B 的 UDP 51820 流量转发至内网节点 C:51820
#    说明：如果节点 B 还有其他服务，建议同时加上 -d 10.211.55.26 限制目的 IP
sudo iptables -t nat -A PREROUTING -i enp0s5 -d 10.211.55.26 -p udp --dport 51820 \
  -j DNAT --to-destination 10.37.129.24:51820

# 2. FORWARD 放行：允许外网到内网的 WireGuard 入站转发（匹配 DNAT 后的新目的 IP/端口）
sudo iptables -A FORWARD -i enp0s5 -o enp0s6 -d 10.37.129.24 -p udp --dport 51820 -j ACCEPT

# 3. FORWARD 放行：允许已建立/相关联连接的双向回包（含节点 C 返回的 WireGuard UDP 回包）
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# 4. （可选）仅当需要“内网节点 C 主动访问外网/节点 A”时，才需要下面这条 SNAT 规则
#    注意：不要同时给“节点 A 直 ping 节点 C 内网 IP”的拓扑加此规则，原因见下文排查
sudo iptables -t nat -A POSTROUTING -o enp0s5 -s 10.37.129.24 -d 10.211.55.25 \
  -j SNAT --to-source 10.211.55.26
```

> **提示**：如果你确实希望把节点 A 发往节点 B 的**全部其他端口**也映射给节点 C，可以只保留一条按目的地址匹配的规则，**不要**再在下面重复写永远命中不到的 UDP 51820 规则；若要精细控制，则应将特定端口规则放在全流量规则**之前**。

---

## 时序图：WireGuard UDP 流量经 NAT 节点 B 转发流程

以下时序图清晰展示一次完整的 WireGuard 握手/数据包往返，以及 Conntrack 如何自动完成回包源地址还原：

```mermaid
sequenceDiagram
    autonumber
    participant A as 公网节点 A (10.211.55.25)
    participant B_Pre as 节点 B PREROUTING (nat)
    participant B_Fwd as 节点 B 路由与 FORWARD (filter)
    participant C as 内网节点 C (10.37.129.24:51820)

    Note over A,C: 正向请求 (节点 A 发起 WireGuard UDP 流量)
    A->>B_Pre: 源 10.211.55.25:51820 -> 目的 10.211.55.26:51820
    Note over B_Pre: 命中 DNAT 规则, 改写目的为 10.37.129.24:51820<br/>Conntrack 记录正向与逆向预期映射
    B_Pre->>B_Fwd: 查路由命中 10.37.129.0/24 dev enp0s6 (scope link)
    Note over B_Fwd: 命中 FORWARD 放行规则 (udp dport 51820)
    B_Fwd->>C: ARP 解析后经 enp0s6 发出 (源 10.211.55.25:51820 -> 目的 10.37.129.24:51820)

    Note over A,C: 反向响应 (节点 C 回复 WireGuard UDP 流量)
    C->>B_Fwd: 源 10.37.129.24:51820 -> 目的 10.211.55.25:51820 (走默认网关 10.37.129.26)
    Note over B_Fwd: 查路由走外网口 enp0s5<br/>命中 conntrack ESTABLISHED 规则放行
    B_Fwd->>B_Pre: 进入 POSTROUTING 阶段 (Conntrack 自动逆向还原)
    Note over B_Pre: 无需手动写 SNAT 规则!<br/>Conntrack 自动将源地址还原为 10.211.55.26:51820
    B_Pre->>A: 经 enp0s5 发回 (源 10.211.55.26:51820 -> 目的 10.211.55.25:51820)
```

---

## 节点 A 与节点 C 的 WireGuard 配置

> **配置语法警示**：WireGuard 的 `wg setconf` / `wg-quick` 解析器**不支持行尾 `#` 内联注释**（注释只能独占一行）。如果在 `Endpoint = ...` 行尾直接跟 `# 说明`，会导致 `wg` 命令直接解析报错！

### 1. 节点 A 的 WireGuard 配置（`/etc/wireguard/wg0.conf`）

```ini
[Interface]
PrivateKey = <NODE_A_PRIVATE_KEY>
Address = 10.0.0.2/24
ListenPort = 51820

[Peer]
PublicKey = <NODE_C_PUBLIC_KEY>
AllowedIPs = 10.0.0.1/32
# 重点：节点 C 在 NAT 后面，因此 Endpoint 必须填 NAT 节点 B 的公网 IP 与映射端口
Endpoint = 10.211.55.26:51820
PersistentKeepalive = 25
```

> **提示**：上述 `Address = 10.0.0.2/24` 字段属于 `wg-quick` 专用语法；如果使用底层的 `wg setconf wg0 wg0.conf` 加载，需要提前从配置文件中去掉 `Address` 行，并手动执行 `sudo ip addr add 10.0.0.2/24 dev wg0`。

### 2. 节点 C 的 WireGuard 配置（`/etc/wireguard/wg0.conf`）

```ini
[Interface]
PrivateKey = <NODE_C_PRIVATE_KEY>
Address = 10.0.0.1/24
ListenPort = 51820

[Peer]
PublicKey = <NODE_A_PUBLIC_KEY>
AllowedIPs = 10.0.0.2/32
```

### 3. 节点 C 的 Netplan 网络配置（`/etc/netplan/00-enps06-config.yaml`）

将节点 C 的默认网关指向 **节点 B**（`10.37.129.26`），确保节点 C 的回包一定会经过节点 B 返回：

```yaml
network:
  version: 2
  ethernets:
    enp0s6:
      dhcp4: false
      addresses:
        - 10.37.129.24/24
      nameservers:
        addresses:
          - 127.0.0.53
      optional: true
      routes:
        - to: default
          via: 10.37.129.26
          metric: 100
```

> **笔误修正**：`10.37.129.26` 是 **NAT 节点 B** 的内网 IP，并非节点 C 自身的 IP（节点 C 是 `10.37.129.24`）。

---

## 拓扑设计勘误：为什么节点 A 不能直接 ping 通节点 C 内网 IP

在原笔记中，节点 A 的 Netplan 配置了一张静态路由：

```yaml
network:
  version: 2
  ethernets:
    enp0s5:
      dhcp4: true
      routes:
        - to: 10.37.129.0/24
          via: 10.211.55.26
```

并声称“因此在节点 A 直接 `ping 10.37.129.24` 也是可以通的”。**这是一个严重错误！**

在节点 B 存在宽泛 SNAT 规则（`POSTROUTING -o enp0s5 -s 10.37.129.24 -d 10.211.55.25 -j SNAT --to-source 10.211.55.26`）的前提下，实际过程如下：

1. 节点 A 发出 ICMP 请求：`源 10.211.55.25 -> 目的 10.37.129.24`。
2. 节点 B 查路由直接转给节点 C；节点 C 收到后回复：`源 10.37.129.24 -> 目的 10.211.55.25`。
3. **关键故障点**：节点 C 的回包经过节点 B 的 `POSTROUTING` 时，命中了那条无端口限制的 SNAT 规则，源 IP 被强行改写成了 **`10.211.55.26`**！
4. 节点 A 等的是来自 `10.37.129.24` 的回包，结果收到了来自 `10.211.55.26` 的异常响应，内核协议栈判定不匹配并**直接丢弃**——因此 `ping 10.37.129.24` **必然失败**。

**正确的拓扑设计方案（二选一）**：

- **方案 A（推荐，符合真实公网 NAT 场景）**：删除节点 A 上去往私网段 `10.37.129.0/24` 的静态路由，节点 A **只访问节点 B 的公网 IP `10.211.55.26:51820`** 建立 WireGuard 隧道，建立后再通过隧道虚拟 IP `10.0.0.1` 互访。
- **方案 B（纯三层路由互联，不做 NAT）**：如果节点 A 和节点 B 处于同一可控专网且不需要隐藏私网地址，则在节点 B 上**移除 `POSTROUTING SNAT` 规则**，仅保留双向 `FORWARD` 放行，即可直接路由互通。
