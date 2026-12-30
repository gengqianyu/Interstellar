# WireGuard 接收端（服务端）解密、转发与回程闭环解析

本文详细解析 WireGuard（以 `wireguard-go` 用户态实现为主，Linux 内核态机制同理但无跨态拷贝）在作为 VPN 网关/服务端时，如何接收密文、执行多层校验、写入虚拟网卡，以及**操作系统内核如何按正确顺序完成路由决策、转发与 NAT（网络地址转换）回程闭环**。

---

## 一、 常见误区与正确机制对比

### ❌ 常见误区

> 当 `wireguard-go` 收到外层 UDP 包并解密后，如果发现目的 IP（如公网 `8.8.8.8`）不在服务端本地 TUN 网卡的网段内，`wireguard-go` 不会将其写入 TUN 设备，而是自己在用户态悄悄转发出去。

### ✅ 正确机制

> **`wireguard-go` 对所有“通过验签、防重放与源 IP 校验且非 Keepalive 空包”的解密报文，一律原样写入 TUN 设备。**  
> WireGuard 的职责极其单一：加解密与源 IP 访问控制（Cryptokey Routing）。它**完全不关心目的 IP 是本机还是公网**——目的 IP 的路由决策、TTL 递减、防火墙过滤与 SNAT/MASQUERADE 转换，**100% 由操作系统内核网络协议栈接管**。

---

## 二、 完整接收、转发与公网回程闭环图

假设教学拓扑如下：

- **客户端虚拟 IP**：`10.0.0.2`（配置在服务端对该 Peer 的 `AllowedIPs = 10.0.0.2/32` 中）
- **服务端虚拟接口 IP**：`192.168.1.1`（刻意选用与客户端**异网段**的地址以说明常见坑）
- **服务端物理网卡 `eth0`**：内网/公网出口 IP（示例记为 `203.0.113.1`）
- **目标公网地址**：`8.8.8.8`

```mermaid
sequenceDiagram
    autonumber
    participant Client as 客户端(10.0.0.2)
    participant Kernel as 服务端内核协议栈(eth0/Netfilter/路由)
    participant WG as 服务端 wireguard-go
    participant TUN as TUN 接口(wg0/utun)
    participant Pub as 公网目标(8.8.8.8)

    Note over Kernel,WG: 注：Linux 内核原生 wg0 逻辑完全一致，仅省去用户态 read/write 拷贝
    Note over Client,Pub: 去程阶段一：外层 UDP 密文入站与多层校验
    Client->>Kernel: 外层 UDP 密文包 (Client 公网 IP -> 203.0.113.1:51820)
    Kernel->>WG: 经物理网卡 eth0 与本机 UDP :51820 Socket 交付 wireguard-go

    alt Type 1/2/3 控制包、校验失败 或 0B Keepalive 空包
        Note over WG: Type 1/2/3 交握手与 Cookie 控制面处理；任一校验失败静默丢弃；0B Keepalive 直接消费刷新会话（均不写入 TUN）
    else 合法 Type 4 业务数据包
        WG->>WG: 查 Receiver Index 与 180s 有效期，执行 ChaCha20-Poly1305 AEAD 验签与解密
        WG->>WG: 验签通过后：校验并更新 Counter 防重放窗口 + 更新漫游 Endpoint
        WG->>WG: 非 0B Keepalive，且内层 SRC(10.0.0.2) 匹配该 Peer 的 AllowedIPs
        WG->>TUN: write(tun_fd) 写入内层明文包 (SRC=10.0.0.2, DST=8.8.8.8；macOS 需加 4B 协议族头)

        Note over TUN,Pub: 去程阶段二：内核接管明文包，按正确顺序执行路由、转发与 SNAT
        TUN->>Kernel: 内核收包：PREROUTING(Conntrack 建表) → 路由决策 ip_route_input()
        Note right of Kernel: 严格 rp_filter=1 在此反查 10.0.0.2/32 dev wg0，缺路由直接静默丢弃
        Kernel->>Kernel: ip_forward(): 检 net.ipv4.ip_forward==1 且 TTL>1，执行 TTL 减 1
        Kernel->>Kernel: FORWARD 链放行 → POSTROUTING(SNAT/MASQUERADE) 改 SRC=203.0.113.1
        Kernel->>Pub: 经物理网卡 eth0 发往公网 (SRC=203.0.113.1, DST=8.8.8.8)

        Note over Client,Pub: 回程：公网响应 → Conntrack 逆向还原 → 路由回 wg0 → 加密回客户端
        Pub-->>Kernel: 公网响应包返回 eth0 (SRC=8.8.8.8, DST=203.0.113.1)
        Kernel->>Kernel: PREROUTING 命中 Conntrack，逆向还原 DST=10.0.0.2
        Kernel->>Kernel: 路由查找命中 10.0.0.2/32 dev wg0 → ip_forward() → FORWARD 链(ESTABLISHED 放行)
        Kernel->>TUN: 推送响应明文包 (SRC=8.8.8.8, DST=10.0.0.2) 至 TUN
        TUN->>WG: read(tun_fd) 读取明文包，按目的 IP 10.0.0.2 查 AllowedIPs 定位 Peer
        WG->>Kernel: ChaCha20-Poly1305 加密封装 Type 4，经物理 UDP Socket 发送
        Kernel->>Client: 经物理网卡 eth0 发回外层 UDP 密文包 (203.0.113.1:51820 -> Client 公网 IP)
    end
```

---

## 三、 各阶段关键细节与易错点排查

### 阶段 1：写入 TUN 前的所有丢包 / 直接消费原因

```mermaid
flowchart TB
    subgraph WGIngress["服务端 WireGuard 入站解密与校验管线"]
        UdpIn["外层 UDP 包抵达 :51820"]
        TypeDec{"1. 解析报文 Type"}
        CtrlPath["Type 1 / 2 / 3 握手与 Cookie<br/>交由控制面处理，不写入 TUN"]
        IdxCheck{"2. 查 Receiver Index<br/>密钥存在且未满 180s？"}
        AeadCheck{"3. ChaCha20-Poly1305<br/>AEAD 验签与解密通过？"}
        ReplayCheck{"4. 64 位 Counter<br/>通过防重放滑动窗口？"}
        UpdateState["更新防重放窗口与漫游 Endpoint<br/>(必须在验签通过后执行)"]
        KeepaliveDec{"5. 明文载荷长度 == 0B？"}
        ConsumeKA["Keepalive / 握手确认空包<br/>直接消费，不写入 TUN"]
        SrcCheck{"6. 内层源 IP 匹配该 Peer<br/>的 AllowedIPs？"}
        DropPkt["静默丢弃<br/>(不写入 TUN，不回报错)"]
        WriteTun["write(tun_fd) 写入 TUN/utun<br/>(交由 OS 内核协议栈处理)"]

        UdpIn --> TypeDec
        TypeDec -->|"Type 1/2/3"| CtrlPath
        TypeDec -->|"Type 4 (Transport Data)"| IdxCheck
        IdxCheck -->|"否"| DropPkt
        IdxCheck -->|"是"| AeadCheck
        AeadCheck -->|"否"| DropPkt
        AeadCheck -->|"是"| ReplayCheck
        ReplayCheck -->|"否"| DropPkt
        ReplayCheck -->|"是"| UpdateState
        UpdateState --> KeepaliveDec
        KeepaliveDec -->|"是"| ConsumeKA
        KeepaliveDec -->|"否"| SrcCheck
        SrcCheck -->|"否"| DropPkt
        SrcCheck -->|"是"| WriteTun
    end
```

除了“源 IP 不在 `AllowedIPs` 中”之外，以下任何一条都会让数据包在**进入 TUN 之前**就被丢弃或直接消费掉（这是排错时极易漏掉的清单）：

1. **Receiver Index 未知或密钥已过期（180 秒）**：报文携带的密钥索引不存在，或对应会话密钥已超过 `REJECT_AFTER_TIME = 180s`（或消息数超限）被作废。
2. **Poly1305 验签失败**：密文或 16 字节关联报头在传输中被篡改、损坏或密钥不匹配，认证失败直接丢弃。**注意：防重放窗口更新与漫游 Endpoint 更新都必须在 Poly1305 AEAD 验签通过之后执行**，否则伪造包会毒化滑动窗口或劫持 Peer 的公网地址。
3. **重放窗口拦截（Replay Protection）**：验签通过后检查报头中的 64 位 `Counter`；若重复或落后于接收端滑动窗口（Sliding Window），直接丢弃且不更新状态。
4. **Keepalive 空包直接消费**：解密后如果明文载荷长度为 **0 字节**（整包 32 字节），说明它是保活/握手确认空包；此时协议栈已完成会话刷新与漫游 Endpoint 更新，**直接消费掉，不会写入 TUN 设备**。
5. **Cryptokey Routing 源 IP 校验失败**：解密出的明文包源 IP（如 `10.0.0.2`）未出现在发送方 Peer 的 `AllowedIPs` 中（或被最长前缀匹配归属给了另一个 Peer），静默丢弃以防 IP 欺骗。

### 阶段 2：写入 TUN 时的平台格式差异

- **Linux（`IFF_NO_PI` 模式）**：直接向 `/dev/net/tun` 的 `fd` 写入裸 IP 数据包（无额外前缀头）。
- **macOS（`utun` 控制套接字）**：每次 `write()` 必须在明文 IP 包前面附带 **4 字节大端序协议族头**（IPv4 为 `0x00 0x00 0x00 0x02`，IPv6 为 `0x00 0x00 0x00 0x1e`），否则内核会拒绝接收或返回错误。

### 阶段 3：内核真实转发执行顺序（重要纠错）

> [!IMPORTANT]
> **纠正原笔记中的顺序错误**：Linux 内核在收到非本机包时，**并不是**“先检查 `ip_forward==1` 再做路由查找”，而是**先经 `PREROUTING` 与路由决策确定该包是“本地递交”还是“转发”**，只有决定走转发分支后才会调用 `ip_forward()` 检查开关并递减 TTL（Time To Live，生存时间，每经过一跳路由器减 1 防止环路）。

完整真实顺序如下：

```mermaid
flowchart TB
    subgraph OutboundNF["去程：TUN 明文包注入内核 → 路由转发与 SNAT"]
        TunIn["TUN 接口 (wg0/utun) 注入明文包<br/>SRC=10.0.0.2, DST=8.8.8.8"]
        PreRouting["1. PREROUTING 链<br/>Conntrack 跟踪与 DNAT"]
        RouteDec{"2. 路由决策 ip_route_input()<br/>含反向路径检查 rp_filter"}
        DropRp["静默丢弃<br/>rp_filter=1 且缺 10.0.0.2/32 dev wg0<br/>(连 FORWARD 链都进不去)"]
        LocalIn["本地递交 (INPUT 链)<br/>交付本机 Socket"]
        FwdCheck{"3. ip_forward()<br/>ip_forward==1 且 TTL>1？"}
        DropFwd["丢弃转发包<br/>开关关闭直接丢弃 / TTL<=1 回 ICMP 超时"]
        FwdChain["4. FORWARD 链<br/>减 TTL 后执行防火墙规则检查"]
        PostRoute["5. POSTROUTING 链<br/>SNAT / MASQUERADE：SRC 改为 203.0.113.1"]
        Eth0Out["6. 物理网卡 eth0 发往公网<br/>SRC=203.0.113.1, DST=8.8.8.8"]

        TunIn --> PreRouting --> RouteDec
        RouteDec -->|"rp_filter 校验失败"| DropRp
        RouteDec -->|"目的 IP 属于本机"| LocalIn
        RouteDec -->|"目的 IP 非本机"| FwdCheck
        FwdCheck -->|"否"| DropFwd
        FwdCheck -->|"是"| FwdChain --> PostRoute --> Eth0Out
    end

    subgraph ReturnNF["回程：公网响应包 → Conntrack 逆向还原 → 路由回 wg0"]
        Eth0In["1. eth0 收到公网回包<br/>SRC=8.8.8.8, DST=203.0.113.1"]
        RetPre["2. PREROUTING 链<br/>命中 Conntrack，逆向还原 DST=10.0.0.2"]
        RetRoute{"3. 路由查找 ip_route_input()<br/>存在 10.0.0.2/32 dev wg0？"}
        DropRet["回程不可达并丢弃<br/>找不到发往客户端的隧道入口"]
        RetFwd["4. ip_forward() + FORWARD 链<br/>RELATED,ESTABLISHED 规则放行"]
        TunOut["5. 推送回 TUN 接口 (wg0)<br/>交 wireguard-go 加密发回客户端"]

        Eth0In --> RetPre --> RetRoute
        RetRoute -->|"否"| DropRet
        RetRoute -->|"是"| RetFwd --> TunOut
    end

    Eth0Out -.->|"公网 8.8.8.8 返回响应"| Eth0In
```

### 阶段 4：异网段场景必须添加返回路由（防 `rp_filter=1` 静默丢包！）

> [!CAUTION]
> **本例中的隐形杀手**：客户端 IP 是 `10.0.0.2`，而服务端 TUN 接口 IP 是异网段的 `192.168.1.1`。  
> 如果服务端**没有**显式配置路由 `ip route add 10.0.0.2/32 dev wg0`，会同时引发两个致命故障：
> 1. **去程被严格反向路径过滤静默丢弃**：许多 Linux 发行版默认开启严格模式 **`rp_filter = 1`**（Reverse Path Filtering，内核收到包时反查“如果我要回包给源 IP `10.0.0.2`，出口是不是进来的这张网卡 `wg0`”）。缺少路由会导致内核认为 `10.0.0.2` 应从默认网关 `eth0` 出去而非 `wg0`，于是**在路由决策阶段直接静默丢弃去程包**（连 `FORWARD` 链都进不去，极难排查）！
> 2. **回程不可达**：即使关闭了 `rp_filter`，当 `8.8.8.8` 的响应包返回并在 `PREROUTING` 被 Conntrack 逆向还原目的 IP 为 `10.0.0.2` 后，内核查不到 `10.0.0.2/32 dev wg0` 路由，同样无法把回程包送回 `wg0`。

```bash
ip route add 10.0.0.2/32 dev wg0
```

### 阶段 5：公网回程闭环配置清单

要让上述转发完整跑通，服务端除 WireGuard 配置外至少需满足三项条件：

```bash
# 1. 开启内核 IPv4 转发
sysctl -w net.ipv4.ip_forward=1

# 2. 确保服务端路由表存在指向客户端虚拟 IP 的路由（使用 wg-quick 时会自动添加）
ip route add 10.0.0.2/32 dev wg0

# 3. 放行 FORWARD 链并对出口流量执行 MASQUERADE（SNAT）
iptables -A FORWARD -i wg0 -o eth0 -j ACCEPT
iptables -A FORWARD -i eth0 -o wg0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
iptables -t nat -A POSTROUTING -s 10.0.0.2/32 -o eth0 -j MASQUERADE
```

---

## 四、 核心总结

1. **WireGuard 职责极简**：解密 → 多层安全校验（索引/180s/Poly1305/防重放/`AllowedIPs` 源 IP）→ 丢弃 0B Keepalive → 其余全部 `write()` 进 TUN/utun（注意 macOS 的 4B 协议族头）。
2. **内核转发顺序固定**：`PREROUTING` → **路由决策 (`ip_route_input`)** → `ip_forward()`（查开关、TTL-1）→ `FORWARD` → `POSTROUTING`（SNAT/MASQUERADE）→ 物理网卡。
3. **异网段必备回程路由**：务必确保 `10.0.0.2/32 dev wg0` 存在，否则严格 `rp_filter=1` 会静默丢弃去程包且回程包找不到隧道入口。
