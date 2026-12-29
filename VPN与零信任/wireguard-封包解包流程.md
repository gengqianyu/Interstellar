# WireGuard 封包与解包流程：内外层 IP 演变与 SDP SNAT 闭环

在 SDP（Software-Defined Perimeter，软件定义边界，一种按身份与策略动态隐藏受保护资源、先认证再连接的零信任安全架构）结合 WireGuard 的组网场景中，正确理解**外层 IP/UDP 报头**与**隧道内层 IP 报头**的演变过程，是排查路由、防火墙与 NAT（Network Address Translation，网络地址转换）规则的前提。

## 1. 角色与示例拓扑定义

本文涉及三个常见 SDP 角色：

- **PD（Policy Decision Point，策略决策点）**：即控制器（Controller），负责身份认证、授权计算，并向客户端与网关下发 WireGuard 公钥、`AllowedIPs` 与路由策略。
- **PE（Policy Enforcement Point，策略执行点）**：即数据面网关（Gateway），负责终止客户端的 WireGuard 加密隧道、校验源地址权限，并对访问后端内网服务的流量执行转发与源地址转换（SNAT，Source NAT，将报文源 IP 改写为出口网卡地址以便回程包能原路返回）。
- **VIP（Virtual IP，虚拟 IP）**：一期“真实地址直通”模式下暂不使用 VIP 与 DNAT（Destination NAT，目的地址转换），客户端直接访问后端服务的真实内网 IP。

教学示例地址规划（均为文档示例内网地址，非真实生产密钥或公网凭证）：

| 节点 / 资源 | 物理网卡 IP | WireGuard 虚拟接口 IP（`wg0`） |
| :--- | :--- | :--- |
| **Client（客户端）** | `10.248.10.1` | `10.0.0.2` |
| **PE（网关）** | `10.248.10.254`（示例） | `10.0.0.3` |
| **目标后端服务** | `10.213.148.96:8080` | —（无 WireGuard，仅在内网可达） |

---

## 2. 核心结论：内层 IP 包里装的到底是谁的源 IP？

常见错误猜想如下（认为把“物理网卡 IP”原样塞进了隧道）：

```text
[外层 UDP: sip=10.0.0.2, dip=10.0.0.3]   <-- 错误：外层 IP 不可能是虚拟网卡 IP
  [加密载荷: sip=10.248.10.1, dip=10.213.148.96]  <-- 默认情况下也并非物理网卡 IP
```

正确的常规报文形态（Client 本机默认发起连接时）：

```text
[外层 IP Header:  SRC = 10.248.10.1 (Client 物理 IP), DST = 10.248.10.254 (PE 物理 IP)]
[外层 UDP Header: SRC Port = 随机/51820, DST Port = 51820]
[WG Transport Data Header (16B): Type=4 | Reserved | Receiver Index | Counter(64-bit)]
[ChaCha20 加密的内层载荷:
    内层 IP Header: SRC = 10.0.0.2 (Client wg0 IP), DST = 10.213.148.96 (目标服务 IP)
    内层 TCP/载荷:  HTTP 请求 (目标端口 8080)
]
[Poly1305 Auth Tag (16B): 消息认证标签，防篡改]
```

> [!IMPORTANT]
> **必须纠正一个常见误区——“内层源 IP 一定是 `wg0` IP”并非绝对！**  
> 上述 `SRC = 10.0.0.2` 仅适用于**“Client 本机应用程序未显式指定源 IP，且路由未覆盖 `src` 参数”**的默认出站连接。存在以下 **3 种常见例外**：
> 1. **子网路由转发后端主机流量**：当 Client 本身充当路由器（Subnet Router），帮其局域网内另一台主机（如 `192.168.100.5`）转发流量进 `wg0` 时，内核保留原始转发包的源 IP `192.168.100.5`（除非在 Client 上额外做了 SNAT）。此时对端 PE 的 `AllowedIPs` 必须同时包含 `192.168.100.0/24`，否则会被校验丢弃。
> 2. **应用程序显式 `bind()` 源 IP**：若应用调用 `bind(10.248.10.1)` 强制绑定了物理网卡 IP 后再连接目标服务，内层源 IP 将是 `10.248.10.1`（若 PE 侧 `AllowedIPs` 不含该 IP，包会被 PE 丢弃）。
> 3. **路由条目显式指定 `src`**：若管理员配置了类似 `ip route add 10.213.148.0/24 dev wg0 src 10.0.0.99`（或指定本机其他接口地址），内核将优先选用路由条目中的 `src` 地址作为内层源 IP。

---

## 3. 逐层拆解：内核何时选定内层源 IP？

另一个容易讲错的细节是**源 IP 的选择时机**：

- ❌ **错误理解**：内核先按物理网卡 IP `10.248.10.1` 构造好 IP 包，等包进了 `wg0` 后再把源 IP “改成” `10.0.0.2`。
- ✅ **正确机制**：内核在**路由查找阶段（Routing Lookup）**就已确定出口网卡是 `wg0`，随后直接选定 `wg0` 的地址 `10.0.0.2`（按 Linux 源地址选择规则，如未显式 `bind` 且路由未指定 `src`）再构造明文 IP 头。**整个过程不是 NAT 改写，而是“选定出口后再决定源地址”。**

### 逐层封装流程

1. **应用层发起连接**：`curl http://10.213.148.96:8080`，应用层对 WireGuard 无感知，也未显式 `bind()` 源 IP。
2. **路由查找与源 IP 选定**：内核查表命中 `10.213.148.96/32 dev wg0`，确定出口接口为 `wg0`，随后选定 `10.0.0.2` 作为内层源 IP，构建 TCP SYN 与明文 IP 头（`SRC=10.0.0.2, DST=10.213.148.96`）。
3. **WireGuard 封装与加密**：
   - 按 `AllowedIPs` 查出负责 `10.213.148.96` 的 Peer（即 PE 公钥与 Endpoint `10.248.10.254:51820`）。
   - 用会话密钥通过 ChaCha20-Poly1305 AEAD（带关联数据的认证加密）加密明文 IP 包，附加 **16 字节 `Transport Data` 头部**（含 1 字节 `Type=4`、3 字节保留位、4 字节 `Receiver Index`、8 字节单调递增 `Counter`）以及 **16 字节 Poly1305 Auth Tag**。
4. **外层 UDP/IP 封装**：交由内核传输层添加外层 UDP 头，经路由查找确定走物理网卡 `eth0`，添加外层 IP 头（`SRC=10.248.10.1, DST=10.248.10.254`）发出。

---

## 4. PE 侧解密校验与 NAT 转发规则

PE 收到外层 UDP 包后，按以下顺序处理：

1. **验签与解密**：验证 16 字节 Poly1305 标签及防重放 `Counter`，还原出内层明文 IP 包：`SRC = 10.0.0.2, DST = 10.213.148.96, IN = wg0`。
2. **`AllowedIPs` Cryptokey Routing 源 IP 校验（极关键）**：PE 检查解密包的**源 IP `10.0.0.2`** 是否属于发送方（该 Client 公钥）在 PE 上配置的 `AllowedIPs`。
   - 若匹配：校验通过，交给 PE 内核协议栈。
   - 若不匹配（例如未配置、或 Client 强行 `bind()` 了未授权的源 IP）：**直接静默丢弃**，防止 IP 欺骗（IP Spoofing，伪造源地址的攻击行为）。
3. **路由决策与 `ip_forward` 转发**：PE 内核确认 `10.213.148.96` 不是本机 IP，路由查找命中内网物理网卡，且 `net.ipv4.ip_forward = 1`，于是进入 `FORWARD` 链与 `POSTROUTING` 链。
4. **POSTROUTING 执行 SNAT / MASQUERADE**：

```bash
iptables -t nat -A POSTROUTING \
  -s 10.0.0.0/24 \
  -d 10.213.148.0/24 \
  -j MASQUERADE
```

由于解密后的内层源 IP 是 `10.0.0.2`，正好命中 `-s 10.0.0.0/24`。PE 的 Conntrack（Connection Tracking，内核连接追踪子系统，记录五元组与 NAT 映射状态）会记录映射关系，并将源 IP 改为 PE 的内网出口 IP 后发往后端服务 `10.213.148.96:8080`。

> [!TIP]
> 后端服务看到的请求源 IP 是 PE 网关的内网 IP，因此它无需配置任何返回 `10.0.0.0/24` 的静态路由，响应包会自然回到 PE。

---

## 5. 完整往返闭环时序图（去程 + 回程）

```mermaid
sequenceDiagram
    autonumber
    participant App as Client应用(curl)
    participant CK as Client内核与wg0
    participant PE as PE网关(wg0+Conntrack/NAT)
    participant Svc as 目标服务(10.213.148.96:8080)

    Note over App,Svc: 去程：路由先选 wg0 与 10.0.0.2 → 加密加外层头 → PE 校验 → SNAT
    App->>CK: 1. 发起连接至 10.213.148.96:8080(未显式 bind 源 IP)
    CK->>CK: 2. 路由查找命中 wg0，直接选定源 IP=10.0.0.2 再构造明文 IP 头
    CK->>CK: 3. WG 加密(ChaCha20-Poly1305)+16B WG头+16B Tag，内核加外层 UDP 与物理源 IP(10.248.10.1)
    CK->>PE: 4. 发送外层 UDP(10.248.10.1 → 10.248.10.254:51820)
    PE->>PE: 5. 验签解密得内层包(SRC=10.0.0.2, DST=10.213.148.96)
    PE->>PE: 6. Cryptokey 校验: 10.0.0.2 属于 Client 的 AllowedIPs
    PE->>PE: 7. 路由查找走内网网卡，Conntrack 记录状态并执行 SNAT/MASQUERADE
    PE->>Svc: 8. 发出内网请求(SRC=PE 内网 IP, DST=10.213.148.96:8080)

    Note over App,Svc: 回程：Conntrack 逆向还原 DNAT → 进 wg0 → 加密回 Client
    Svc->>PE: 9. 响应返回(SRC=10.213.148.96:8080, DST=PE 内网 IP)
    PE->>PE: 10. PREROUTING 命中 Conntrack，逆向还原 DST=10.0.0.2
    PE->>PE: 11. 路由查找命中 10.0.0.2/32 dev wg0，按 AllowedIPs 选 Client 公钥加密
    PE->>CK: 12. 发送外层 UDP(10.248.10.254:51820 → 10.248.10.1)
    CK->>CK: 13. 验签解密并校验 SRC=10.213.148.96 在 PE 的 AllowedIPs 内
    CK->>App: 14. 内核本地递交(INPUT)还原响应数据给 curl
```

---

## 6. 报文各层字段与字节开销速查

| 层次 | 关键字段 | 固定长度（IPv4 外层） | 作用 |
| :--- | :--- | :---: | :--- |
| **外层 IP 头** | `SRC` = 本机物理 IP，`DST` = 对端 Endpoint IP | 20 B | 在物理网络/公网中路由外层密文包 |
| **外层 UDP 头** | `SRC Port`，`DST Port`（默认 `51820`） | 8 B | 复用端口、穿越 NAT，交付 WireGuard 进程/内核模块 |
| **WG Transport Data 头** | `Type(1B)=4`、`Reserved(3B)`、`Receiver Index(4B)`、`Counter(8B)` | 16 B | 标识报文类型、定位接收方会话密钥、防重放计数 |
| **加密内层 IP 包** | 明文 IP 包（含内层 `SRC`/`DST` 与 TCP/UDP 载荷），零填充至 16B 倍数 | 变长 | 承载真实业务流量 |
| **Poly1305 Auth Tag** | AEAD 消息认证标签 | 16 B | 保护密文完整性与关联头防篡改 |
