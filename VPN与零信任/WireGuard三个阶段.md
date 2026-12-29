# WireGuard 三个阶段：身份准备、1-RTT 握手与数据传输

WireGuard 协议的设计极其精简，整个生命周期可清晰划分为三个阶段：**① 配置与静态身份准备**、**② 基于 `Noise_IKpsk2` 的 1-RTT 握手**、**③ 加密数据传输与活跃期密钥轮换（Rekey）**。

---

## 1. 第一阶段：配置与静态身份准备

在发起任何网络交互之前，通信双方必须离线完成静态身份与策略配置（**WireGuard 协议本身不包含中心化的证书签发或密钥分发流程**，通常由管理员手动配置，或由 Tailscale / Headscale / SDP 控制面自动同步）：

1. **生成静态密钥对（Static Key Pair）**：每个节点生成一对 **Curve25519**（基于椭圆曲线 Diffie-Hellman 的高性能密钥交换曲线）静态公私钥。
   - **私钥（PrivateKey）**：严格保存在本机，绝不对外传输（文件权限应设为 `0600`）。
   - **公钥（PublicKey）**：作为节点在 WireGuard 世界里的唯一身份标识，提前交换并配置给对端。
2. **可选预共享密钥（PSK，Pre-Shared Key）**：可为每一对 Peer 额外配置一个 256 位对称预共享密钥，用于在量子计算威胁等极端场景下提供额外的**后量子对称抗性**。
3. **建立 Cryptokey Routing 映射（`AllowedIPs`）**：为每个 Peer 公钥绑定其允许通过的 IP 网段（`AllowedIPs`）以及可选的初始公网 `Endpoint`（IP:Port）。
4. **启动接口与绑定端口**：创建虚拟网卡（Linux 内核态 `type wireguard` 或用户态 TUN/utun），并在物理网络栈上绑定 UDP 监听端口（默认 `51820`，未配置则使用随机临时端口）。

> [!NOTE]
> 在 WireGuard 中，**没有“主动连接后长期保持长连接”的概念**。只要双方没有业务数据需要发送，隧道在网络上完全静默（Silence is Golden）。

---

## 2. 第二阶段：1-RTT 握手建立会话密钥（`Noise_IKpsk2`）

WireGuard 并非“固定 3 次握手”，而是基于 **Noise 协议框架的 `Noise_IKpsk2` 模式** 实现的 **1-RTT（Round-Trip Time，往返时延）握手**：**全程只有 2 条握手消息（Type 1 Initiation 148 字节 + Type 2 Response 92 字节）**！

- 发起方收到 Response 后，**直接计算会话密钥并开始发送加密的业务数据包（Type 4 Transport Data）**，从而隐式确认握手成功。
- **仅当发起方此时刚好没有任何业务数据包要发送时**，才会补发一个 **0 字节载荷的 Keepalive 空包（总长 32 字节）**，让响应方也确认会话可用。

### 关键密码学真相（纠正三大常见误解）

1. **并非“直接用长期公钥加密”**：WireGuard **从不使用 RSA 或长期公钥直接加密业务或握手消息**，而是通过多次 **Curve25519 ECDH（Elliptic Curve Diffie-Hellman，椭圆曲线迪菲-赫尔曼密钥交换）** 计算共享秘密（依次为 `es`、`ss`、`ee`、`se`），再混入可选 **PSK**，经 **BLAKE2s HKDF（Hash-based Key Derivation Function，基于哈希的密钥派生函数）** 连续派生出对称密钥，用 **ChaCha20-Poly1305 AEAD（带关联数据的认证加密）** 对握手字段进行加密与认证。
2. **只有 Type 1 含时间戳，Type 2 不含时间戳**：发起包（Type 1）携带经 AEAD 加密的 **TAI64N（12 字节高精度国际原子时时间戳）**，响应方要求新收到的时间戳严格大于该 Peer 的历史最大值，从而**防止重放攻击**。**响应包（Type 2）不包含任何时间戳**，因为响应方靠校验本次握手绑定的临时公钥与 `receiver_index` 来防重放。
3. **派生一对方向独立的会话密钥**：握手完成时，融合了 **`ee`（双方临时密钥 ECDH，提供前向保密 PFS，Perfect Forward Secrecy，即使长期私钥日后泄露，历史会话也无法解密）**、`es`、`se`、`ss` 以及可选 `PSK`，最终派生出**收、发两个独立方向的对称密钥（`T_send` 与 `T_recv`）**。Initiator 的 `T_send` 恰好等于 Responder 的 `T_recv`，反之亦然。

### 1-RTT 握手、Type 3 Cookie 抗 DoS 与 Rekey 时序图

```mermaid
sequenceDiagram
    autonumber
    participant A as 节点 A(发起方 Initiator)
    participant B as 节点 B(响应方 Responder)

    Note over A,B: 正常 1-RTT 握手（仅 2 条握手包）
    A->>B: 1. Type 1 Initiation (148B): sender_idx, e_A, AEAD(s_A), AEAD(TAI64N时间戳), mac1, mac2
    Note right of B: 校验 mac1 / 校验 TAI64N 单调递增 / 计算 es, ss
    alt 节点 B 处于高负载(疑似 DoS 攻击)且 mac2 无效
        B-->>A: 2a. Type 3 Cookie Reply (64B): receiver_idx, 24B nonce, XChaCha20-Poly1305(cookie)
        A->>B: 2b. 携带有效 mac2(由 cookie 计算) 重发 Type 1 Initiation
    end
    Note right of B: 生成临时密钥 e_B，计算 ee, se, psk，派生收发密钥(T_recv_B / T_send_B)
    B->>A: 3. Type 2 Response (92B): sender_idx, receiver_idx, e_B, AEAD(empty), mac1, mac2
    Note left of A: 计算 ee, se, psk，派生独立方向密钥(T_send_A / T_recv_A)
    alt A 有待发送业务数据(如 Staged Packet Queue 暂存包)
        A->>B: 4a. Type 4 Transport Data (加密业务包，隐式确认握手完成)
    else A 当前无业务数据
        A->>B: 4b. Type 4 Keepalive (0B 明文载荷，整包 32B，用于向 B 确认会话已激活)
    end

    Note over A,B: 活跃期密钥轮换 (Rekey)
    alt 仍在活跃发包且满足 REKEY_AFTER_TIME(120s) 或 2^60 包
        A->>B: 5. 主动发起新一轮 Type 1 Initiation(平滑切换新会话密钥)
    else 无流量静默
        Note over A,B: 不主动 Rekey！满 REJECT_AFTER_TIME(180s) 后密钥作废，下次发包重新握手
    end
```

### Type 3 Cookie Reply 抗 DoS 机制

为了防止攻击者伪造大量 Type 1 包耗尽服务端 CPU（ECDH 运算开销远高于对称哈希）：
- 任何发起包与响应包尾部都带有 **`mac1`**（证明发起方知道响应方公钥）和 **`mac2`**（基于服务端下发的短期 Cookie 计算）。
- 平时负载低时，服务端忽略 `mac2` 直接处理 `Type 1`。
- 一旦服务端检测到大流量高负载，便要求新来的 `Type 1` 必须附带有效 `mac2`；若缺失或过期，服务端不执行昂贵的 ECDH 运算，直接回复一个轻量级的 **Type 3 Cookie Reply（64 字节，使用 XChaCha20-Poly1305 与 24 字节随机数加密 16 字节 Cookie）**，将压力挡在握手门外，同时也能筛选掉伪造源 IP 的攻击者。

---

## 3. 第三阶段：数据传输与密钥轮换

握手完成后，节点进入数据传输阶段，将内层明文 IP 包（零填充至 16 字节倍数）加密封装为 **Type 4 Transport Data**，通过外层 UDP（默认端口 `51820`）发送：

```text
+------------------------------------------------------------------------+
| 外层 IP Header (20B IPv4 / 40B IPv6) | 外层 UDP Header (8B)            |
+------------------------------------------------------------------------+
| Type=4 (1B) | Reserved (3B) | Receiver Index (4B) | Counter (8B, LE)   |
+------------------------------------------------------------------------+
| ChaCha20 加密后的内层 IP 包 (含零填充)                                  |
+------------------------------------------------------------------------+
| Poly1305 Auth Tag (16B)                                                |
+------------------------------------------------------------------------+
```

### 传输层核心机制

- **AEAD 加密与认证**：使用 **ChaCha20-Poly1305** 同时提供机密性和完整性保护，任何 1 bit 的篡改都会导致 Poly1305 验签失败而直接丢弃。
- **防重放计数器（Counter）**：`Transport Data` 头部自带 64 位单调递增 `Counter`（作为 AEAD Nonce 的组成部分），接收端维护滑动窗口（Sliding Window），丢弃重复或过旧的数据包。
- **密钥轮换（Rekey）规则（重要纠正）**：
  - `REKEY_AFTER_TIME = 120s` 与 `REKEY_AFTER_MESSAGES = 2^60`：**仅在发送方活跃发送数据时触发**（通常由 Initiator 在发包瞬间检测到密钥寿命达到 120s 时异步发起新握手）。
  - 如果隧道处于**静默无流量状态**，双方**不会**每 120 秒醒来握手！
  - `REJECT_AFTER_TIME = 180s`：任何会话密钥满 180 秒（或消息数达 `2^64 - 2^13 - 1`）后强制彻底作废，拒绝继续加解密，直至下次有业务流量时重新发起 1-RTT 握手。

---

## 4. 四种消息类型与密码学原语总表

### 四种 WireGuard 消息类型

| Type | 名称 | 报文大小（不含外层 IP/UDP） | 核心用途 |
| :---: | :--- | :---: | :--- |
| `1` | `Handshake Initiation` | **148 B** | 发起 1-RTT 握手，携带临时公钥、加密的静态公钥与 **TAI64N 时间戳** |
| `2` | `Handshake Response` | **92 B** | 响应握手，携带响应方临时公钥（**不含时间戳**），用于完成 `ee`/`se`/`psk` 协商 |
| `3` | `Cookie Reply` | **64 B** | 高负载抗 DoS（Denial of Service，拒绝服务攻击），用 XChaCha20-Poly1305 下发 Cookie |
| `4` | `Transport Data` | **32 B + 加密载荷** | 传输加密后的内层 IP 包；当载荷为 0 字节时即为 Keepalive 空包（总长 32 B） |

### 密码学原语清单

| 用途 | 算法 / 规范 |
| :--- | :--- |
| 密钥交换（ECDH） | **Curve25519**（X25519） |
| 加密与消息认证（AEAD） | **ChaCha20-Poly1305**（RFC 7539 / RFC 8439） |
| 抗 DoS Cookie 加密 | **XChaCha20-Poly1305**（24 字节随机 Nonce） |
| 哈希与密钥派生（KDF） | **BLAKE2s**（HKDF-BLAKE2s） |
| 防重放时间戳 | **TAI64N**（12 字节，仅 Type 1 携带） |
| 握手模式 | **`Noise_IKpsk2`**（1-RTT，含可选 256-bit PSK） |

---

## 5. `wireguard-go` 模块关系与双向数据流转

在用户态实现 `wireguard-go` 中，核心职责被拆分为三个清晰模块：

- **`tun` 模块**：对接操作系统虚拟网卡（Linux `/dev/net/tun` 或 macOS `utun`），负责读写明文 IP 包。
- **`device` 模块**：WireGuard 协议引擎核心，维护 Peer 状态机、Cryptokey Routing（`AllowedIPs`）、握手/密钥轮换与加解密。
- **`conn` 模块**：对接物理 UDP Socket，负责实际收发密文数据报并支持漫游（动态更新 Peer `Endpoint`）。

```mermaid
sequenceDiagram
    autonumber
    participant App as 本地应用(APP)
    participant OS as 操作系统协议栈与路由
    participant Tun as wg tun 模块
    participant Dev as wg device 模块
    participant Conn as wg conn 模块(UDP Socket)
    participant NIC as 物理网卡/对端 Peer

    Note over App,NIC: 请求出站流程（目的 IP 匹配 wg 路由）
    App->>OS: 1. 发起业务请求(目的 IP 如 10.0.0.3)
    OS->>OS: 2. 路由查表匹配「目的 IP」出口为 wg0/utun
    OS->>Tun: 3. 将明文 IP 包写入 TUN 队列
    Tun->>Dev: 4. 读取明文 IP 包交由 device
    Dev->>Dev: 5. 查 AllowedIPs 选定 Peer 公钥，ChaCha20-Poly1305 加密
    Dev->>Conn: 6. 提交 Type 4 密文包及目标 Endpoint
    Conn->>NIC: 7. 经物理 UDP Socket 发往对端 Peer

    Note over App,NIC: 响应入站流程（本地递交，绝非转发到 eth0）
    NIC->>Conn: 8. 物理网卡收到对端发来的 UDP 密文包
    Conn->>Dev: 9. 递交密文包与外层源 IP:Port(用于 Roaming 更新)
    Dev->>Dev: 10. 验签防重放解密，校验内层源 IP 属于该 Peer 的 AllowedIPs
    Dev->>Tun: 11. 递交明文 IP 包(Keepalive 空包在此直接消费，不写 TUN)
    Tun->>OS: 12. 写回 TUN 虚拟接口
    OS->>App: 13. 路由确认目的 IP 为本机，经本地递交(INPUT/Local Delivery)交付 APP
```

> [!WARNING]
> **常见表述纠错**：  
> - 出站时 OS 路由查找匹配的是**目的 IP**（不是“检查出口 IP 是否为 wg 段”）。  
> - 入站响应包解密写回 OS 后，如果是给本机 APP 的数据，内核执行的是**本地协议栈递交（Local Delivery / `INPUT`）**，**绝不会“转发到 `eth0`”**！只有目的 IP 不属于本机、需要充当网关时才会经路由转发到 `eth0`。
