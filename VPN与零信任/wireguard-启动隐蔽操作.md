# WireGuard 启动时的“隐蔽操作”：路由注入与 Fwmark 防环路机制

配置 WireGuard 时，很多人会以为“只要在配置文件里写了 `AllowedIPs = 10.213.148.0/24`，WireGuard 引擎启动后就会自动改写操作系统路由表”。**这是一个非常普遍的误解，必须明确区分核心协议栈与上层辅助工具的职责边界。**

---

## 1. 核心纠错：谁真正修改了操作系统路由表？

> [!IMPORTANT]
> **WireGuard 本身（Linux 内核模块、`wireguard-go` 用户态进程、以及底层配置工具 `wg setconf`）绝不会自动修改操作系统的路由表！**

真正帮你把 `AllowedIPs` 翻译成 `ip route add ... dev wg0`、以及在 `0.0.0.0/0` 下自动配置策略路由与防火墙标记的，是**上层辅助工具 `wg-quick`**（或在 SDP / 零信任组网体系中，由**控制面客户端**如 Tailscale、NetBird、自研 SDP Agent 显式调用 OS 路由 API 完成）。

### `wg` 与 `wg-quick` 职责对比表

| 对比维度 | `wg`（底层配置工具） | `wg-quick`（上层快捷脚本/封装工具） |
| :--- | :--- | :--- |
| **定位** | 直接与内核模块 / `wireguard-go` 的 Netlink/UAPI 通信 | 读取 `.conf` 配置并编排全套 OS 网络状态 |
| **创建虚拟接口** | ❌ 不会（需手动 `ip link add`） | ✅ 自动创建（Linux：`ip link add wg0 type wireguard`） |
| **配置 IP / MTU / DNS** | ❌ 不支持 `Address`、`MTU`、`DNS` 字段 | ✅ 自动执行 `ip addr add`、设置 MTU 与 `resolvconf` |
| **配置密钥与 AllowedIPs** | ✅ 通过 `wg set` / `wg setconf` 下发 Cryptokey Routing 表 | ✅ 剥离非 WG 字段后内部调用 `wg setconf` |
| **自动注入 OS 路由表** | ❌ **绝不修改系统路由表** | ✅ 遍历 `AllowedIPs` 自动添加路由 |
| **`0.0.0.0/0` 防环路** | ❌ 不自动配置策略路由（仅可设 `fwmark` 值） | ✅ 自动配置 `Fwmark` + 独立路由表 + `ip rule` + `iptables` |
| **钩子脚本** | ❌ 不支持 | ✅ 支持 `PreUp` / `PostUp` / `PreDown` / `PostDown` |

> [!NOTE]
> Linux 原生内核态的 `wg0` 是通过 `ip link add wg0 type wireguard` 创建的**专用虚拟网卡驱动接口**，并不是 `/dev/net/tun` 字符设备（只有用户态 `wireguard-go` 才走 `/dev/net/tun` 或 macOS `utun`）。

---

## 2. `AllowedIPs` 的三重语义（Cryptokey Routing）

WireGuard 的核心设计叫 **Cryptokey Routing（密码学密钥路由）**，把路由选择与访问控制绑定在“Peer 公钥 ↔ `AllowedIPs`”映射上。同一个 `AllowedIPs` 同时承担三件事：

1. **出方向路由辅助（配合 `wg-quick` / 客户端）**：决定哪些目的 IP 的流量应被 OS 路由表送入 `wg0`。
2. **出方向 Peer 选择（WireGuard 内部）**：报文进入 `wg0` 后，WireGuard 根据**目的 IP** 在 Cryptokey Routing 表中做**最长前缀匹配（LPM，Longest Prefix Match，优先选择掩码更长、更精确的网段）**，找到对应的目标 Peer 公钥与 Endpoint 进行加密。
3. **入方向源 IP 校验（WireGuard 内部）**：解密对端发来的密文包后，WireGuard 根据**源 IP** 查表，验证该源 IP 是否映射回**当前发送此包的那个 Peer 公钥**；若不匹配则直接静默丢弃，防止 IP 欺骗。

---

## 3. `wg-quick up wg0` 的完整启动流程

```mermaid
sequenceDiagram
    autonumber
    participant Admin as 管理员/SDP客户端
    participant WGQ as wg-quick 脚本
    participant WGTool as wg 工具(Netlink/UAPI)
    participant Kernel as Linux 内核网络栈
    participant WGDrv as wg0(type wireguard 驱动)

    Admin->>WGQ: 1. 执行 wg-quick up wg0
    WGQ->>WGQ: 2. 解析 /etc/wireguard/wg0.conf(拆分 OS 字段与 WG 字段)
    WGQ->>Kernel: 3. 执行 PreUp 钩子，ip link add wg0 type wireguard
    Kernel-->>WGDrv: 4. 注册专用内核网卡驱动(非 /dev/net/tun)
    WGQ->>WGTool: 5. 调用 wg setconf wg0 下发私钥、ListenPort、Peer 与 AllowedIPs
    WGTool->>WGDrv: 6. 写入内核态 Cryptokey Routing 映射表
    WGQ->>Kernel: 7. ip addr add 分配接口 IP，设置 MTU(默认 1420)，ip link set up
    alt AllowedIPs 为普通子网(如 10.213.148.0/24)
        WGQ->>Kernel: 8a. ip route replace 10.213.148.0/24 dev wg0
    else AllowedIPs 包含默认路由(0.0.0.0/0 或 ::/0)
        WGQ->>WGTool: 8b. 自动分配 Fwmark(如 0xca6c) 标记 WG 外层 UDP Socket
        WGQ->>Kernel: 8c. 创建独立路由表 table 51820 并写入 default dev wg0
        WGQ->>Kernel: 8d. ip rule add not fwmark 51820 table 51820
        WGQ->>Kernel: 8e. ip rule add table main suppress_prefixlength 0(保留局域网直连路由)
        WGQ->>Kernel: 8f. 可选写入防火墙规则防止意外泄漏/回环
    end
    WGQ->>Kernel: 9. 配置 DNS 与执行 PostUp 钩子，启动完成
```

### 验证：如果不使用 `wg-quick` 会怎样？

如果你手动执行以下四行命令：

```bash
ip link add wg0 type wireguard
ip addr add 10.0.0.2/32 dev wg0
wg set wg0 peer <peer-pubkey> allowed-ips 10.213.148.0/24 endpoint 203.0.113.5:51820
ip link set wg0 up
```

此时执行 `ip route show`，**系统路由表中不会出现 `10.213.148.0/24 dev wg0`！** 访问 `10.213.148.96` 依然走默认网关，只有你再手动执行 `ip route add 10.213.148.0/24 dev wg0`，数据包才会进入 `wg0`。

---

## 4. `0.0.0.0/0` 全局模式下的 Fwmark 防环路机制

当配置 `AllowedIPs = 0.0.0.0/0` 时，如果不做特殊处理，WireGuard 加密后发往 PE 公网 Endpoint（如 `203.0.113.5:51820`）的**外层 UDP 包**也会匹配默认路由 `0.0.0.0/0 → wg0`，导致无限套娃死循环。

`wg-quick` 通过 **Linux 策略路由（Policy Routing）+ Fwmark（Firewall Mark，内核给特定数据包或 Socket 打上的 32 位整型标记）** 解决该问题：

1. **给外层 Socket 打标**：`wg-quick` 通过 `wg set wg0 fwmark 51820`（`0xca6c`）通知 WireGuard，给所有发出的外层加密 UDP 包打上 `fwmark = 51820`。
2. **创建独立策略路由表**：将 `default dev wg0` 放入独立的 `table 51820`，**不直接覆盖 `main` 主路由表的默认网关**。
3. **配置两条 `ip rule` 规则**：
   - `not fwmark 51820 lookup 51820`：普通应用流量没有 `51820` 标记，被送进 `table 51820` 并走 `wg0` 隧道；而 **WireGuard 自己发出的外层 UDP 包带有 `51820` 标记，直接跳过 `table 51820`**，回落到 `main` 主路由表经物理网卡默认网关发出。
   - `table main suppress_prefixlength 0`：让更具体的局域网直连路由（如 `/24`、`/16`）仍然优先生效，只抑制前缀长度为 `0` 的默认路由。

---

## 5. 同接口多 Peer `AllowedIPs` 冲突与覆盖规则

在同一个 `wg0` 接口上配置多个 Peer 时，WireGuard 的 Cryptokey Routing 表遵循两条铁律：

1. **不同前缀长度 → 最长前缀匹配（LPM）**：
   - 若 Peer A 配置 `10.213.0.0/16`，Peer B 配置 `10.213.148.0/24`，则访问 `10.213.148.96` 匹配更精确的 `/24`（发往 Peer B）；访问 `10.213.1.10` 匹配 `/16`（发往 Peer A）。
   - 入方向校验同样按最长前缀匹配反查：**若解密包源 IP 为 `10.213.148.96`，却来自 Peer A，也会被丢弃**（因为 LPM 把该源 IP 唯一归属给了 Peer B）。
2. **完全相同前缀 → 后配置者接管（Last Writer Wins）**：
   - 同一个接口内**不能同时把相同的前缀（如两个 Peer 都写 `10.0.0.2/32`）归属于两个 Peer**；后来通过 `wg set` 下发的 Peer 会**抢走/剥离**前一个 Peer 上对应的该前缀。
   - 排查时可通过 `wg show wg0 allowed-ips` 确认最终生效的归属表。

---

## 6. 排查清单与 SDP 架构最佳实践

### 常见排错现象

- **现象 1：隧道显示 UP，但 `curl` 超时、`tcpdump -i wg0` 抓不到任何包**
  - 原因：没有往 OS 路由表注入目标网段路由（例如只用了 `wg set` 未加 `ip route`），或 `AllowedIPs` 未涵盖目标 IP。
- **现象 2：开启 `AllowedIPs = 0.0.0.0/0` 后 SSH、DNS、PD 控制面全部断开**
  - 原因：所有流量被卷入隧道，甚至包含本应直连 PD 控制器或管理跳板机的流量。

### SDP 架构下的最佳实践

在 SDP 中，**PD 控制器本质上是在按最小权限原则动态下发 Client 的 `AllowedIPs` 与路由**，切勿随意放宽为 `0.0.0.0/0`。若确需全局接管流量，必须为 PD 控制器 IP 及基础设施网关配置排除路由（Bypass Route），例如：

```bash
# 例：强制让访问 PD 控制器的流量经由本机物理网关直连，不进入 wg0
ip route add <PD_CONTROL_IP>/32 via <LOCAL_PHYS_GW> dev eth0
```
