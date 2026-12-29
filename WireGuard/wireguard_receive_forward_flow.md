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
    participant WG as 服务端 wireguard-go
    participant TUN as TUN 接口(wg0/utun)
    participant Kernel as 服务端内核协议栈(Netfilter/路由)
    participant Pub as 公网目标(8.8.8.8)

    Note over Client,Pub: 去程：接收密文 → 解密与多层校验 → 写 TUN → 正确内核转发顺序
    Client->>WG: 1. 外层 UDP 密文包(目标 UDP :51820)
    WG->>WG: 2. Poly1305 验签 + Counter 防重放窗口 + 180s 有效期检查
    WG->>WG: 3. ChaCha20 解密得内层明文包(SRC=10.0.0.2, DST=8.8.8.8)
    WG->>WG: 4. 非 Keepalive 空包，且 SRC(10.0.0.2) 匹配该 Peer 的 AllowedIPs
    WG->>TUN: 5. write(tun_fd) 写入明文包(macOS 需加 4B 协议族头)
    TUN->>Kernel: 6. 内核收包：PREROUTING(Conntrack) → 路由决策(ip_route_input)
    Note right of Kernel: 反向路径检查(rp_filter)需能匹配 10.0.0.2/32 dev wg0！
    Kernel->>Kernel: 7. ip_forward(): 检 net.ipv4.ip_forward==1，TTL 减 1
    Kernel->>Kernel: 8. FORWARD 链放行 → POSTROUTING(SNAT/MASQUERADE) 改 SRC=203.0.113.1
    Kernel->>Pub: 9. 经物理网卡 eth0 发往公网 8.8.8.8

    Note over Client,Pub: 回程：Conntrack 逆向还原 → 路由回 wg0 → 加密回客户端
    Pub-->>Kernel: 10. 响应包返回(SRC=8.8.8.8, DST=203.0.113.1)
    Kernel->>Kernel: 11. PREROUTING 命中 Conntrack，逆向还原 DST=10.0.0.2
    Kernel->>Kernel: 12. 路由查找命中 10.0.0.2/32 dev wg0，经 FORWARD 链进入 wg0
    Kernel->>TUN: 13. 推送响应明文包(8.8.8.8 → 10.0.0.2)至 TUN
    TUN->>WG: 14. read(tun_fd) 读取明文包，按目的 IP 10.0.0.2 查 AllowedIPs
    WG->>Client: 15. ChaCha20-Poly1305 加密并经外层 UDP 发回客户端
```

---

## 三、 各阶段关键细节与易错点排查

### 阶段 1：写入 TUN 前的所有丢包 / 直接消费原因

除了“源 IP 不在 `AllowedIPs` 中”之外，以下任何一条都会让数据包在**进入 TUN 之前**就被丢弃或直接消费掉（这是排错时极易漏掉的清单）：

1. **Receiver Index 未知或密钥已过期（180 秒）**：报文携带的密钥索引不存在，或对应会话密钥已超过 `REJECT_AFTER_TIME = 180s`（或消息数超限）被作废。
2. **Poly1305 验签失败**：密文或 16 字节关联报头在传输中被篡改、损坏或密钥不匹配，认证失败直接丢弃。
3. **重放窗口拦截（Replay Protection）**：报头中的 64 位 `Counter` 重复或落后于接收端滑动窗口（Sliding Window），直接丢弃。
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
    subgraph Netfilter["Linux 内核 Netfilter 与路由转发管线"]
        PreRouting["PREROUTING 链<br/>含 Conntrack 与 DNAT"]
        RouteDec{"路由决策<br/>ip_route_input()"}
        LocalIn["本地递交 (INPUT 链)<br/>交付本机 Socket"]
        IpFwd["ip_forward()<br/>检查 net.ipv4.ip_forward == 1，TTL - 1"]
        FwdChain["FORWARD 链<br/>防火墙过滤规则检查"]
        PostRoute["POSTROUTING 链<br/>执行 SNAT / MASQUERADE<br/>源 IP 改为出口网卡 IP"]
        Eth0Out["物理网卡 eth0<br/>发送至公网"]

        PreRouting --> RouteDec
        RouteDec -->|"目的 IP 属于本机"| LocalIn
        RouteDec -->|"目的 IP 非本机"| IpFwd
        IpFwd --> FwdChain --> PostRoute --> Eth0Out
    end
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
