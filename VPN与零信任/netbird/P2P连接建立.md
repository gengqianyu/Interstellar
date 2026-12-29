# NetBird P2P 连接建立原理

NetBird 基于 **WireGuard（一种现代、轻量、高性能的内核/用户态三层加密隧道协议）** 构建虚拟组网。要让分布在不同内网、甚至位于多层 **NAT（Network Address Translation，网络地址转换）** 之后的两台设备（Peer）直接通信，NetBird 并非简单地“把 IP 存数据库再查出来”，而是协同组合了四大核心组件：

1. **Management（管理服务）**：控制平面大脑，通过长连接流 **`Sync`** 下发网络拓扑、对端公钥、访问规则以及 STUN / TURN / Relay 服务器信息（**不参与业务数据转发**）。
2. **Signal（信令服务）**：轻量级“交换机”，仅负责在两台准备建连的 Peer 之间**端到端加密**地转发连接协商消息（ICE Offer/Answer，信令服务自身看不到明文内容）。
3. **ICE（Interactive Connectivity Establishment，交互式连接建立，RFC 8445）**：基于 Go 生态的 **`pion/ice`** 库实现，自动收集候选地址、并发执行 STUN 双向打洞探测、评估延迟与连通性并选出最优路径（直连失败则无缝降级到中继）。
4. **WireGuard**：底层加密数据平面，建立在 ICE 选出的最优 UDP 路径（或中继通道）之上，负责加密传输实际业务 IP 流量。

> **源码目录参考**（对应 NetBird 开源仓库真实结构）：
> - 客户端建连、ICE 状态机与 WireGuard 驱动：`client/internal/peer/`、`client/internal/engine.go`
> - 管理服务与拓扑下发：`management/server/`
> - 信令转发服务：`signal/server/`

---

## 核心流程步骤

### 1. 通过 Management `Sync` 流获取对端信息与中继凭证

NetBird 早期与现行架构均**不存在**“按需调用 `ListPeers` API 查地址”的设计。客户端注册成功后，会与 Management 保持一条双向加密的 gRPC 长连接流 **`Sync`**。每当有新设备上线、规则变更或配置更新时，Management 会通过 `Sync` 主动推送最新的 **NetworkMap（网络拓扑映射表）**，其中包含：

- 允许通信的对端 Peer 列表及其 **WireGuard 公钥**、虚拟 IP 与访问控制规则（ACL）；
- 分配给该网络的 **STUN（Session Traversal Utilities for NAT，NAT 会话穿透实用工具）**、**TURN（Traversal Using Relays around NAT，基于中继的 NAT 穿透）** 或新版 **NetBird 自研 Relay（基于 WebSocket/QUIC 协议、支持更友好穿越严格防火墙的中继）** 服务器地址与临时认证凭证。

> **注意**：客户端的 WireGuard **私钥始终保存在本地**，Management 仅分发公钥。

### 2. 本地收集 ICE 候选地址（Candidates）

当需要与某台 Peer 建立连接时，客户端（调用 `client/internal/peer/` 中基于 `pion/ice` 的连接控制器）会并发收集三类 **ICE 候选地址（Candidates）**：

- **Host（主机候选地址）**：本机所有物理网卡与局域网 IP 及监听端口（如 `192.168.1.10:51820`），适用于同局域网高速直连。
- **Srflx（Server Reflexive，服务端反射候选地址）**：向 **STUN 服务器**发送探测请求后，由 STUN 返回的经过 NAT 映射后的公网 IP 与端口。**重要细节**：在普遍存在 **PAT（Port Address Translation，端口地址转换）** 的路由器环境中，外网映射端口通常会被路由器随机改写（例如内网 `51820` → 外网 `41283`），绝不能假设公网端口仍是 `51820`。
- **Relay（中继候选地址）**：提前向 Management 下发的 **TURN 服务器**（或 NetBird Relay）申请分配的中继转发地址，作为严格对称 NAT（Symmetric NAT）打洞失败时的兜底保障。

### 3. 通过 Signal 服务端到端加密交换 Offer / Answer

由于两台 Peer 在建连前彼此不知道对方刚刚收集到的动态候选地址，双方会通过 **Signal 服务**交换各自的 **Offer / Answer（含 ICE `ufrag`/`pwd` 凭证与候选地址列表）**：

- **安全保障**：Signal 消息体在离开客户端之前，会使用**对端的 WireGuard 公钥**与**本机的 WireGuard 私钥**进行 **NaCl Box（Curve25519 + XSalsa20 + Poly1305）端到端加密**，Signal 服务本身只做盲转，无法窃听或篡改任何地址信息。

### 4. ICE 双向打洞探测与最优路径选路

双方拿到对方的候选地址后，进入 **ICE Connectivity Checks（连通性检查）** 阶段：

- 客户端 A 和 B 会把候选地址两两配对，**并发向对方发起 STUN Binding Request 探测**，在各自的 NAT 网关上“由内向外”打开临时映射洞口（双向 UDP 打洞）。
- 按照 ICE 优先级策略，系统会优先选用 **Host（局域网直连）** → **Srflx（公网 P2P 直连）** → **Relay（TURN / NetBird Relay 中继）**。
- 一旦某对候选地址双向探测成功，ICE 就将其选定为当前通信通道。

> **关于中继降级的纠偏**：并非“等全部直连失败后才临时找 Management 要 TURN 服务器”。实际上 **TURN / Relay 服务器地址与凭证早已在 `Sync` 阶段下发完毕**，Relay 候选与 Host/Srflx 是**并行参与 ICE 评估**的；若直连打洞超时失败，ICE 会直接无缝切换至中继候选。此外，如果原本走了中继，当网络环境变化或定时重连探测发现 P2P 打洞可行时，NetBird 也能自动切回更快的直连路径。

### 5. 挂载 WireGuard 加密隧道

路径选定后，NetBird 引擎（`client/internal/engine.go`）将 WireGuard 对端（Peer）的 `Endpoint` 更新为获胜的本地代理/直连 UDP 地址，随即发起标准的 WireGuard **Noise 协议 1-RTT 握手**，建立端到端加密的数据隧道。

---

## 时序图：NetBird P2P 建连与中继降级全流程

```mermaid
sequenceDiagram
    autonumber
    participant PeerA as 客户端 A (NAT 后)
    participant Mgmt as Management 服务
    participant Sig as Signal 信令服务
    participant STUN as STUN / TURN / Relay 服务
    participant PeerB as 客户端 B (NAT 后)

    Note over PeerA,PeerB: 阶段一: 控制面长连接 Sync 同步拓扑与凭证
    Mgmt-->>PeerA: Sync 流下发 NetworkMap (含 B 公钥、ACL、STUN/TURN/Relay 凭证)
    Mgmt-->>PeerB: Sync 流下发 NetworkMap (含 A 公钥、ACL、STUN/TURN/Relay 凭证)

    Note over PeerA,PeerB: 阶段二: ICE 收集候选地址 (Host / Srflx / Relay)
    PeerA->>STUN: 请求 STUN 探测与 Relay 分配 (可能经 PAT 改写端口)
    STUN-->>PeerA: 返回 A 的 Srflx 公网映射地址与 Relay 地址
    PeerB->>STUN: 请求 STUN 探测与 Relay 分配
    STUN-->>PeerB: 返回 B 的 Srflx 公网映射地址与 Relay 地址

    Note over PeerA,PeerB: 阶段三: Signal 端到端加密中转 Offer / Answer
    PeerA->>Sig: 发送 Offer (含 A 候选地址/ICE 凭证, NaCl Box 加密)
    Sig->>PeerB: 盲转 Offer 给 B
    PeerB-->>Sig: 回复 Answer (含 B 候选地址/ICE 凭证, NaCl Box 加密)
    Sig-->>PeerA: 盲转 Answer 给 A

    Note over PeerA,PeerB: 阶段四: ICE 并发双向 STUN 打洞探测与选路
    par 并发尝试直连打洞
        PeerA->>PeerB: STUN Binding Request (Host / Srflx)
        PeerB->>PeerA: STUN Binding Request (Host / Srflx)
    end

    alt P2P 直连打洞成功 (同局域网或锥形 NAT)
        Note over PeerA,PeerB: 选定直连候选路径 (延迟最低, 吞吐最高)
        PeerA->>PeerB: WireGuard Noise 握手与端到端加密数据直连
    else 直连失败 (如双方均为严格对称 NAT)
        Note over PeerA,PeerB: 无缝切换至已预备的 TURN 或 NetBird Relay 候选
        PeerA->>STUN: 经 Relay/TURN 转发 WireGuard 加密包
        STUN->>PeerB: 盲转加密包 (中继无法解密载荷)
    end
```

---

## 小结：三种路径的优缺点对比

| 路径类型 | 典型场景 | 安全性 | 延迟与带宽 |
| :--- | :--- | :--- | :--- |
| **Host（局域网直连）** | 两台设备位于同一办公网或内网 VLAN | WireGuard 端到端加密 | 最低延迟、接近物理网卡线速 |
| **Srflx（公网 P2P 打洞）** | 跨地域家庭宽带、普通锥形 NAT、云主机 | WireGuard 端到端加密 | 取决于双端 ISP 互联质量，无中继瓶颈 |
| **Relay（TURN / NetBird Relay）** | 严格对称 NAT、企业防火墙封禁直连 UDP | 仍为 WireGuard **端到端加密**（中继仅转发密文） | 延迟略高，受中继服务器带宽限制 |
