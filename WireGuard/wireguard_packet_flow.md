# WireGuard 架构与数据包出站流转全流程解析

本文详细解析 WireGuard（区分 Linux 原生内核态与 `wireguard-go` 用户态实现）在启动初始化、路由配合、懒加载握手、加密封装以及防环路机制中的底层工作原理。

---

## 一、 启动与初始化阶段

先明确一个常被混淆的职责边界：**WireGuard 核心引擎（内核模块、`wireguard-go`、`wg setconf`）本身绝不会自动修改操作系统路由表**；自动注入 OS 路由与策略路由的是上层辅助工具 **`wg-quick`**（或 Tailscale / SDP 等控制面客户端）。

```mermaid
flowchart LR
    subgraph WGCore["WireGuard 核心引擎职责"]
        ParseCfg["解析配置"]
        CreateIF["创建虚拟接口<br/>(wg0 / utunX)"]
        BindUDP["绑定 UDP 监听端口"]
        WriteMap[("写入 Cryptokey 映射")]
        ParseCfg --> CreateIF --> BindUDP --> WriteMap
    end

    subgraph Helper["上层辅助工具 (wg-quick / 客户端)"]
        InjectRoute["注入 OS 路由与防环路规则"]
    end

    WriteMap -->|"由上层工具协同完成"| InjectRoute
```

1. **创建三层（L3）虚拟网络接口**
   - **Linux 5.6+ 原生内核态**：通过 Netlink 创建 `ip link add wg0 type wireguard` 专用虚拟网卡驱动接口，**不经过 `/dev/net/tun`**，收发包全程在内核 `sk_buff` 中零跨态拷贝完成。
   - **Linux 用户态（`wireguard-go`）**：打开 `/dev/net/tun` 字符设备，通过 `ioctl(fd, TUNSETIFF, ...)`（设置 `IFF_TUN | IFF_NO_PI`）创建虚拟网卡。
   - **macOS 用户态（`wireguard-go`）**：**macOS 不存在 `/dev/utunX` 字符设备文件！** 而是创建 `socket(PF_SYSTEM, SOCK_DGRAM, SYSPROTO_CONTROL)` 控制套接字，查询 `com.apple.net.utun_control` 动态 ID 后 `connect()`，由内核分配 `utunX` 接口。每次读写均须在 IP 包前附带 4 字节大端序协议族头（IPv4 为 `2`，IPv6 为 `30`）。
2. **绑定 UDP 监听端口**
   - 在物理网络栈上绑定通配地址 **`0.0.0.0:<port>`**（以及 IPv6 的 **`[::]:<port>`**），这样即可接收来自任意公网 IP 的流量并天然支持 **Roaming（漫游）**。
   - 若配置中显式指定了 `ListenPort = 51820`，则监听 `51820`；**若未配置 `ListenPort`，操作系统会自动分配一个随机临时端口**。
3. **初始化 Cryptokey Routing 映射表**
   - 在内存中维护“Peer 公钥 ↔ `AllowedIPs` ↔ `Endpoint`”的映射表，同时承担出方向 Peer 选择（按目的 IP 最长前缀匹配）与入方向防欺骗校验（按源 IP 校验）。
4. **配置 MTU 与注入系统路由表（由 `wg-quick` 或上层客户端完成）**
   - **MTU（Maximum Transmission Unit，最大传输单元）默认设为 `1420` 字节**：标准以太网 MTU 为 `1500`，IPv6 外层头（`40B`）+ UDP 头（`8B`）+ WireGuard `Transport Data` 头（`16B`）+ Poly1305 标签（`16B`）= `80B`，`1500 - 80 = 1420`（IPv4 外层开销为 `60B`，取 `1420` 可同时兼容双栈避免分片）。
   - 向 OS 主路由表或独立策略路由表添加匹配 `AllowedIPs` 的路由，将目标流量引流至 `wg0` / `utunX`。

---

## 二、 数据包发送全流程（Outbound Lifecycle）

假设场景：

- **本机（Client）**：虚拟接口 `wg0` IP 为 `10.0.0.2`，物理网卡为 `eth0` / `en0`（内网 IP `192.168.1.10`），已配置 `AllowedIPs = 1.2.3.4/32`（或 `0.0.0.0/0`），对端 Peer `Endpoint = 203.0.113.5:51820`。
- **目标应用（App）**：发起请求访问 `1.2.3.4:443`。

### 1. 从应用程序到虚拟接口（注意真实顺序！）

```mermaid
flowchart LR
    App(["1. App 调用 Socket API"]) --> Route["2. 三层路由查找<br/>命中 wg0 并选定源 IP 10.0.0.2"] --> BuildHdr["3. 构造四层 TCP/UDP 头<br/>与明文 IP 头"] --> TxQ[("4. 递交至 wg0/utunX<br/>发送队列")]
```

> [!IMPORTANT]
> **顺序纠错**：内核不是先构造好物理 IP 的数据包再“改源 IP”，而是**在路由查找阶段先确定出口为 `wg0`、按源地址选择规则选定 `10.0.0.2`**（除非应用显式 `bind()` 了源 IP、路由指定了 `src` 或属于子网转发流量），随后才构造 TCP/UDP 校验和与明文 IP 报头，最后交由 `wg0` / `utunX` 发送。

### 2. 从虚拟接口到物理网卡（含懒加载握手与加密）

```mermaid
flowchart TB
    subgraph Inner["内层明文输入"]
        PlainIP["明文业务 IP 包<br/>10.0.0.2 -> 1.2.3.4"]
    end

    subgraph WGEngine["WireGuard 引擎 (内核驱动 / wireguard-go)"]
        Lookup["1. 按目的 IP 查 AllowedIPs<br/>找到 Peer 公钥与 Endpoint"]
        HasKey{"2. 是否有有效会话密钥？<br/>(未握手或满 180s 已过期)"}
        Staged[("2a. Staged Packet Queue<br/>暂存明文业务包，防止首包丢失<br/>(此时不发业务数据)")]
        HsInit["2b. 构造独立握手请求 Type 1 (148B)<br/>纯控制包，不含任何业务数据"]
        DeriveKey["2c. 收到对端 Type 2 (92B) 响应后<br/>派生会话密钥 T_send / T_recv"]
        Encrypt["3. ChaCha20-Poly1305 AEAD 加密明文载荷<br/>封装独立业务包 Type 4 (16B 头 + 16B Tag)"]
        Lookup --> HasKey
        HasKey -->|"是：已有密钥 (快路径)"| Encrypt
        HasKey -->|"否：先暂存业务首包"| Staged
        HasKey -.->|"否：同时触发 1-RTT 握手"| HsInit
        Staged -->|"密钥就绪后取出暂存明文包"| Encrypt
        DeriveKey -.->|"提供发送密钥 T_send"| Encrypt
    end

    subgraph OuterStack["外层物理网络协议栈"]
        UDPSock["物理 UDP Socket<br/>0.0.0.0:51820 或随机端口<br/>已打 Fwmark 或绑定物理接口"]
        OuterEncap["内核加外层 UDP 头<br/>路由选 eth0 + 加外层 IP 头<br/>本机物理内网 IP -> 203.0.113.5"]
        PhyNIC["物理网卡 -> 上级 NAT -> 公网 Peer"]
        UDPSock --> OuterEncap --> PhyNIC
    end

    PlainIP --> Lookup
    HsInit -->|"UDP 包 ①：纯握手包 Type 1 (148B)"| UDPSock
    PhyNIC -.->|"UDP 包 ②：对端回包 Type 2 (92B)"| DeriveKey
    Encrypt -->|"UDP 包 ③：独立业务密文包 Type 4"| UDPSock
```

关键处理步骤：

1. **截取明文 IP 包**：
   - 内核态 WireGuard 直接在驱动回调（`ndo_start_xmit`）中接收 `sk_buff`，零跨态拷贝。
   - 用户态 `wireguard-go` 从 `/dev/net/tun` FD（Linux）或 `utun` 控制套接字（macOS）将明文 IP 包读入用户空间。
2. **Cryptokey Routing 查找**：按**目的 IP `1.2.3.4`** 最长前缀匹配查出对应的 Peer 公钥及 `Endpoint`。
3. **懒加载握手与暂存队列（Staged Packet Queue）**：
   > [!IMPORTANT]
   > **关键区分：握手包（`Type 1` / `Type 2`）与业务首包（`Type 4`）是完全独立的 UDP 报文，绝不会合并发送。** 首次发包（或密钥满 180 秒过期）时，网络上会先后发出 **3 个彼此独立的 UDP 包**：
   - **UDP 包 ①（纯握手请求）**：`Type 1 Handshake Initiation`（固定 **148 字节**）。此时因为还没有会话密钥、无法加密业务包，WireGuard 会先把明文业务包扣留在本地 **Staged Packet Queue（暂存包队列，容量有限，队列满时淘汰旧包）** 中**不发送**，同时单独向 `Endpoint` 发出不含任何业务数据的 `Type 1` 握手包。
   - **UDP 包 ②（纯握手响应）**：对端回复 `Type 2 Handshake Response`（固定 **92 字节**），同样**不含任何业务数据**。客户端校验通过后，派生出双向会话密钥（`T_send` / `T_recv`）。
   - **UDP 包 ③（独立加密业务包）**：密钥就绪后，WireGuard 才从暂存队列中取出刚才扣留的明文业务包，用 `T_send` 加密并封装成独立的 `Type 4 Transport Data` UDP 包发出。**所谓“隐式确认 1-RTT 握手完成”，是指对端成功解密这第 1 个 `Type 4` 数据包后就顺便确认了握手完成**（无需像传统 3 次握手那样额外再发一条纯 ACK 控制包；若极端情况下此时没有业务包可发，客户端才会补发一个空载荷的 `Type 4` Keepalive 包来完成确认）。
4. **AEAD 加密与封装**：
   - 使用协商好的发送方向会话密钥（`T_send`）通过 **ChaCha20-Poly1305** 加密明文 IP 包（先零填充至 16 字节对齐）。
   - 报头使用官方规范字段：**`Type`（1B = `4`）、`Reserved`（3B）、`Receiver Index`（4B）、`Counter`（8B 64 位单调递增防重放计数器）**，密文末尾附带 **16 字节 Poly1305 Auth Tag**。
5. **经物理 Socket 交内核封装外层 UDP/IP**：
   - 内核传输层自动添加外层 UDP 头；内核再次查表（带 Fwmark 绕过 VPN 默认路由）命中物理网卡 `eth0`，添加外层 IP 头（外层源 IP 为**本机物理网卡内网 IP**，经路由器 NAT 后才变成公网 IP）。

---

## 三、 出站与懒加载握手时序图

```mermaid
sequenceDiagram
    autonumber
    participant App as 本地应用
    participant Stack as 内核协议栈(路由/L4/L3)
    participant WG as WireGuard引擎(wg0/wireguard-go)
    participant Q as 暂存队列(Staged Queue)
    participant Peer as 对端 Peer(203.0.113.5:51820)

    Note over App,WG: 阶段一：应用发包进入虚拟接口（内层明文）
    App->>Stack: 发起连接至 1.2.3.4:443
    Stack->>Stack: 路由查表命中 wg0，先选定源 IP=10.0.0.2 再构造 TCP/IP 头
    Stack->>WG: 递交明文业务 IP 包(10.0.0.2 → 1.2.3.4)
    WG->>WG: 查 AllowedIPs 定位目标 Peer 公钥与 Endpoint

    alt 无有效会话密钥（首次发包或满 180s 已过期）
        WG->>Q: 扣留业务首包：存入 Staged Packet Queue（暂不发送）
        Note over WG,Peer: UDP 包 ①：纯握手请求（Type 1，不含任何业务数据）
        WG->>Stack: 发送独立握手包 Type 1 Initiation (148B)，Socket 带 Fwmark/IP_BOUND_IF
        Stack->>Peer: 跳过 wg0 路由，经物理网卡发出 Type 1 UDP 握手包
        Note over WG,Peer: UDP 包 ②：纯握手响应（Type 2，不含任何业务数据）
        Peer-->>Stack: 返回独立握手响应 Type 2 Response (92B)
        Stack-->>WG: 交付 Type 2 响应包
        WG->>WG: 校验响应并派生双向会话密钥 (T_send / T_recv)
        Q-->>WG: 密钥就绪，从暂存队列取出刚才的明文业务首包
    else 已有有效会话密钥（正常快路径）
        Note over WG: 跳过暂存与握手，直接使用现有 T_send 密钥
    end

    Note over WG,Peer: 阶段三 / UDP 包 ③：独立加密业务包（Type 4，与握手包完全分开）
    WG->>WG: 使用 T_send 执行 ChaCha20-Poly1305 加密，封装 Type 4 头(16B) + Tag(16B)
    WG->>Stack: 经物理 UDP Socket 发送独立 Type 4 密文包（带 Fwmark/IP_BOUND_IF 防环路）
    Stack->>Stack: 加外层 UDP 头，查 main 表走 eth0，加外层物理内网 IP 头
    Stack->>Peer: 经物理网卡及 NAT 发往公网 203.0.113.5:51820
    Note right of Peer: 成功解密首个 Type 4 包即隐式确认握手完成，解出内层明文继续转发
```

---

## 四、 数据包封装结构对比

```text
【App 原始数据包（明文）】
+--------------------------------------------------+
| 内层 IP 头 (10.0.0.2 -> 1.2.3.4) | TCP/UDP 载荷   |
+--------------------------------------------------+

           │ (经 WireGuard 加密 + 内核添加外层 UDP/IP 头)
           ▼

【物理网络传输的数据包（外层封装，固定开销 IPv4=60B / IPv6=80B）】
+--------------------------+-----------------------+-------------------------------+------------------+
| 外层 IP 头 (20B/40B)     | WG Transport 头 (16B) | 加密后的内层 IP 包 (含补零)    | Poly1305 Tag     |
| 外层 UDP 头 (8B)         | Type=4|Res|Idx|Counter| (10.0.0.2 -> 1.2.3.4 + 载荷)  | (16B 认证标签)    |
+--------------------------+-----------------------+-------------------------------+------------------+
```

---

## 五、 漫游机制（Roaming）与防环路机制

### 1. 漫游机制（Roaming）

当客户端从 Wi-Fi 切换到 4G/5G，或者家庭 NAT 端口映射超时刷新导致其公网 IP/端口变化时，客户端**无需重建隧道**：只要它发出的下一个**通过 Poly1305 认证解密**的合法数据包（或握手包）到达服务端，服务端就会自动把内存里该 Peer 的 `Endpoint` 更新为最新的外层源 `IP:Port`。这也是 WireGuard 默认绑定 `0.0.0.0:<port>` 的重要原因。

### 2. 防范路由环路机制（Routing Loop Prevention）

当 `AllowedIPs = 0.0.0.0/0`（全局流量接管）时，必须防止 WireGuard 发出的外层 UDP 包再次匹配默认路由掉回 `wg0`：

- **Linux（内核态 / `wg-quick`）**：为外层 UDP Socket 打上防火墙标记 **Fwmark**（如 `0xca6c` / `51820`），并配合策略路由规则 `ip rule add not fwmark 51820 table 51820`（普通流量进 `table 51820` 走 `wg0`，带此标记的外层密文包跳过该表回落到 `main` 主路由表经物理网卡发出）。如需强制锁定出口网卡，也可使用 `SO_BINDTODEVICE` 或 `SO_MARK`。
- **macOS（`wireguard-go` / 客户端）**：**macOS 不存在 `SO_RESTRICT_TO_IFNET` 选项！** 正确机制是在外层物理 UDP Socket 上调用 `setsockopt()` 设置 **`IP_BOUND_IF`（IPv4）** 与 **`IPV6_BOUND_IF`（IPv6）**，将 Socket 显式绑定到具体的物理网卡接口索引（如 `en0`），从而绕过 `utunX` 的全局默认路由拦截。
