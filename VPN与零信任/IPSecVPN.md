# IPSec VPN

## 前言

随着企业跨地域办公与分支互联需求不断增长，传统 TCP/IP（Transmission Control Protocol / Internet Protocol，传输控制协议/网际协议）协议栈在设计之初并未内置加密与身份认证机制，数据包在公网传输时容易面临窃听、篡改与伪造风险。

**IPSec（Internet Protocol Security，互联网协议安全）** 是一套由 IETF（Internet Engineering Task Force，互联网工程任务组）制定的开放标准安全协议框架。它在**网络层**为 IP 数据包提供以下核心安全能力：

- **机密性（Confidentiality）**：通过对称加密算法（如 AES）对载荷加密，防止数据在传输途中被窃听。
- **数据完整性（Integrity）**：通过消息认证码（如 HMAC）或 AEAD（Authenticated Encryption with Associated Data，带关联数据的认证加密，如 AES-GCM）校验，确保数据包未被篡改。
- **数据源认证（Data Origin Authentication）**：确认数据包确实来自合法的对等体。
- **防重放攻击（Anti-Replay）**：利用递增的**序列号（Sequence Number）**配合接收端的**滑动窗口（Sliding Window）**机制，自动丢弃重复或过旧的数据包，防止攻击者截获合法报文后重复发送。

---

## IPSec VPN 应用场景

```mermaid
flowchart LR
    Branch["企业分支内网"]
    RTA["边界网关 RTA"]
    subgraph InternetTunnel["公网 Internet / IPSec 加密隧道"]
        InternetNode["INTERNET<br/>IPSec 加密隧道"]
    end
    RTB["边界网关 RTB"]
    HQ["企业总部内网"]

    Branch <-->|"私网流量"| RTA
    RTA <-->|"加密封装流量"| InternetNode
    InternetNode <-->|"加密封装流量"| RTB
    RTB <-->|"私网流量"| HQ
```

- 企业分支机构可以通过 **IPSec VPN（Virtual Private Network，虚拟专用网络）** 经由公共互联网安全接入企业总部内网。
- 边界路由器（RTA 与 RTB）之间建立一条逻辑上的加密隧道，原始私网报文在出公网前被加密封装，到达对端后再解密还原，使跨公网通信具备接近专线的安全性。

---

## IPSec 协议架构

IPSec 并非单个协议，而是由**数据平面安全协议**与**控制平面协商协议**协同工作的一组协议套件。AH 与 ESP 直接运行在**网络层**（紧跟在 IP 报头之后，通过 IP 报头的 Protocol 字段区分），而 IKE 运行在应用层（基于 UDP）。

```mermaid
flowchart TB
    subgraph RTAStack["RTA (边界路由器)"]
        RTA_IKE["IKEv2<br/>[控制平面]<br/>UDP 500 / NAT-T 为 UDP 4500"]
        RTA_L4["TCP / UDP"]
        RTA_Sec["AH (51) / ESP (50)<br/>[数据平面]<br/>位于网络层"]
        RTA_IP["IP 协议栈"]
        RTA_IKE -.->|"基于 UDP"| RTA_L4
        RTA_L4 --> RTA_Sec
        RTA_Sec --> RTA_IP
    end

    subgraph RTBStack["RTB (边界路由器)"]
        RTB_IKE["IKEv2<br/>[控制平面]<br/>UDP 500 / NAT-T 为 UDP 4500"]
        RTB_L4["TCP / UDP"]
        RTB_Sec["AH (51) / ESP (50)<br/>[数据平面]<br/>位于网络层"]
        RTB_IP["IP 协议栈"]
        RTB_IKE -.->|"基于 UDP"| RTB_L4
        RTB_L4 --> RTB_Sec
        RTB_Sec --> RTB_IP
    end

    RTA_IKE <-->|"SA 与密钥协商"| RTB_IKE
    RTA_IP <-->|"加密/认证后的 IP 报文"| RTB_IP
```

核心协议组件职责如下：

- **AH（Authentication Header，认证头协议，IP 协议号 `51`）**：提供无连接的数据完整性校验、数据源认证和防重放保护，**不提供加密**。其认证覆盖范围包括**外层 IP 报头中的不可变字段**及后续载荷。
- **ESP（Encapsulating Security Payload，封装安全负载协议，IP 协议号 `50`）**：既能提供**机密性**（通过对称加密算法如 AES-CBC 或 AES-GCM），也能提供数据完整性、数据源认证（通过 HMAC-SHA256 等独立认证算法，或由 AES-GCM 这类 AEAD 算法一体化提供）和防重放保护（基于序列号与滑动窗口）。**注意**：ESP 的认证范围**不包含外层 IP 报头**，因此 ESP 天然更适合穿越 NAT（Network Address Translation，网络地址转换）设备。
- **IKE（Internet Key Exchange，互联网密钥交换协议，UDP 端口 `500`，开启 NAT-T 后切换至 UDP `4500`）**：属于控制平面协议，负责在通信双方之间进行身份认证、动态协商加密/认证算法、交换密钥材料，以及自动建立和维护安全联盟（SA）。

> **提示**：由于 ESP 在提供加密的同时已经能够独立提供完整性和认证能力，现网部署中绝大多数场景只使用 **ESP**（或仅在有特殊合规要求时使用 AH），极少再将 AH 与 ESP 嵌套叠加使用。

---

## 安全联盟 SA 与数据库（SPD / SAD）

### 什么是安全联盟（SA）

**SA（Security Association，安全联盟）** 是 IPSec 对等体之间关于“如何保护流量”的一份单向约定，定义了数据封装模式、加密/认证算法、密钥、生存周期（Lifetime）以及防重放序列号等参数。

SA 的核心特点是**严格单向**的。接收端通过一个**三元组**唯一标识一条 SA：

`SA = (SPI, 目的 IP 地址, 安全协议 [AH 或 ESP])`

其中 **SPI（Security Parameters Index，安全参数索引）** 是一个 32 位随机数，由**接收端**在协商时生成并告知发送端；发送端封装报文时将该 SPI 填入 AH 或 ESP 报头，以便接收端查表快速找到对应的解密密钥和参数。

```mermaid
flowchart LR
    subgraph RTASA["RTA 边界网关（发送端 / 接收端）"]
        RTA_Out["出方向 SA (Outbound)<br/>协议: ESP (50)<br/>目的 IP: RTB 公网 IP<br/>SPI: SPI_1 / 加密/认证密钥: K_1"]
        RTA_In["入方向 SA (Inbound)<br/>协议: ESP (50)<br/>目的 IP: RTA 公网 IP<br/>SPI: SPI_2 / 加密/认证密钥: K_2"]
    end

    subgraph RTBSA["RTB 边界网关（接收端 / 发送端）"]
        RTB_In["入方向 SA (Inbound)<br/>协议: ESP (50)<br/>目的 IP: RTB 公网 IP<br/>SPI: SPI_1 / 加密/认证密钥: K_1"]
        RTB_Out["出方向 SA (Outbound)<br/>协议: ESP (50)<br/>目的 IP: RTA 公网 IP<br/>SPI: SPI_2 / 加密/认证密钥: K_2"]
    end

    RTA_Out -->|"ESP 报头 (SPI_1)"| RTB_In
    RTB_Out -->|"ESP 报头 (SPI_2)"| RTA_In
```

- 一条单向 SA 只有 **1 个** SPI。
- 建立双向单协议（例如仅 ESP）通信时，需要 **2 个**单向的 IPSec SA（即 Child SA，一个用于入方向，一个用于出方向），外加 **1 个**双向的 IKE SA（控制平面管理通道）。
- 如果同时启用 AH 和 ESP 两个协议进行双向通信，则需要 **4 个**单向的 Child SA（AH 入/出各 1 个，ESP 入/出各 1 个），外加 1 个双向 IKE SA。

### 核心数据库：SPD 与 SAD

IPSec 内核协议栈依赖两张核心数据库来决定报文如何处理：

1. **SPD（Security Policy Database，安全策略数据库）**：定义“哪些流量需要保护，以及如何保护”。通常按源/目的 IP 网段、协议和端口（称为**感兴趣流 / Traffic Selector**）匹配规则，动作分为三类：
   - `PROTECT`（保护）：命中后查 SAD 进行 IPSec 加密/认证。
   - `BYPASS`（放行）：不走 IPSec，直接明文转发。
   - `DISCARD`（丢弃）：直接丢弃该报文。
2. **SAD（Security Association Database，安全联盟数据库）**：存放所有已生效的单向 SA 详细参数（SPI、目的 IP、协议、算法、密钥、序列号计数器、生存期等）。发送报文时由 SPD 策略指向对应的出方向 SA；接收报文时根据报文中的 `(SPI, 目的 IP, 协议)` 直接查 SAD 获取入方向 SA。

---

## IPSec 传输模式与隧道模式

### 1. 传输模式（Transport Mode）

在**传输模式**下，不额外添加新的 IP 报头，AH 或 ESP 报头直接插入在**原始 IP 报头**和**传输层报头（TCP/UDP）**之间。传输模式主要用于两台主机之间的端到端通信，或者与 GRE（Generic Routing Encapsulation，通用路由封装）配合使用。

```text
AH 传输模式:
+---------------+---------------+---------------+---------------+
|   IP Header   |   AH Header   |   TCP Header  |     Data      |
+---------------+---------------+---------------+---------------+
|<-------------------------- 认证范围 ------------------------->|
  (注: 仅覆盖外层 IP 头的不可变字段)

ESP 传输模式:
+---------------+---------------+---------------+---------------+---------------+-----------------------+
|   IP Header   |   ESP Header  |   TCP Header  |     Data      |  ESP Trailer  |  ESP Auth Data (ICV)  |
+---------------+---------------+---------------+---------------+---------------+-----------------------+
                |               |<------------------ 加密范围 ----------------->|
                |<-------------------------- 认证范围 ------------------------->|

AH + ESP 传输模式 (嵌套，现网罕见):
+---------------+---------------+---------------+---------------+---------------+---------------+-----------------------+
|   IP Header   |   AH Header   |   ESP Header  |   TCP Header  |     Data      |  ESP Trailer  |  ESP Auth Data (ICV)  |
+---------------+---------------+---------------+---------------+---------------+---------------+-----------------------+
|               |               |               |<------------------ 加密范围 ----------------->|                       |
|               |               |<----------------------- ESP 认证范围 ------------------------>|                       |
|<----------------------------------------- AH 认证范围 --------------------------------------------------------------->|
  (注: AH 仅覆盖外层 IP 头的不可变字段)
```

> **关键细节**：上图中 AH 认证外层 IP 报头时，并非对整个 IP 报头做哈希。报文在路由转发途中，某些字段（称为**可变字段**）必然会被沿途路由器修改，例如 `TTL`（Time To Live，生存时间）、`TOS`/`DSCP`（服务类型/差分服务代码点）、`Header Checksum`（首部校验和）、`Flags` 和 `Fragment Offset`（分片标志与偏移）。计算 **ICV（Integrity Check Value，完整性校验值）** 时，发送端和接收端都会将这些可变字段临时置零跳过，**仅保护源/目的 IP 等不可变字段**。

> **关于 ESP Auth Data (ICV)**：如果选用的是 **AEAD** 算法（如 AES-GCM），完整性认证标签直接由加密算法一体化生成并存放在该字段中，无需再单独配置 HMAC 认证算法。

### 2. 隧道模式（Tunnel Mode）

在**隧道模式**下，IPSec 会将**完整的原始 IP 报文**（包含内网源/目的 IP、传输层头部及数据）当作载荷保护起来，并在最外层生成一个**全新的 IP 报头**。外层 IP 报头的源/目的地址是**两个隧道端点（VPN 网关）的 IP 地址**——在互联网互联场景下通常是公网 IP，而在企业专网/内网加密场景下也可以是可达的私网 IP。

```text
AH 隧道模式:
  (外层: 隧道端点 IP)             (内层: 原始私网 IP)
+-------------------+---------------+---------------+---------------+---------------+
|   New IP Header   |   AH Header   |   IP Header   |   TCP Header  |     Data      |
+-------------------+---------------+---------------+---------------+---------------+
|<----------------------------------- 认证范围 ------------------------------------>|
  (注: 仅覆盖外层 New IP 头的不可变字段)

ESP 隧道模式 (现网最常用):
  (外层: 隧道端点 IP)             (内层: 原始私网 IP)
+-------------------+---------------+---------------+---------------+---------------+---------------+-----------------------+
|   New IP Header   |   ESP Header  |   IP Header   |   TCP Header  |     Data      |  ESP Trailer  |  ESP Auth Data (ICV)  |
+-------------------+---------------+---------------+---------------+---------------+---------------+-----------------------+
                    |               |<------------------------ 加密范围 --------------------------->|
                    |<-------------------------------- 认证范围 ----------------------------------->|

AH + ESP 隧道模式 (嵌套，现网罕见):
  (外层: 隧道端点 IP)                             (内层: 原始私网 IP)
+-------------------+---------------+---------------+---------------+---------------+---------------+---------------+-----------------------+
|   New IP Header   |   AH Header   |   ESP Header  |   IP Header   |   TCP Header  |     Data      |  ESP Trailer  |  ESP Auth Data (ICV)  |
+-------------------+---------------+---------------+---------------+---------------+---------------+---------------+-----------------------+
|                   |               |               |<------------------------ 加密范围 --------------------------->|                       |
|                   |               |<----------------------------- ESP 认证范围 ---------------------------------->|                       |
|<----------------------------------------------------- AH 认证范围 ----------------------------------------------------------------------->|
  (注: AH 仅覆盖外层 New IP 头的不可变字段)
```

- 沿途的公网路由器只需查看最外层的 `New IP Header` 即可完成正常转发，完全无需感知内层被加密的私网地址。
- 当报文抵达对端 VPN 网关后，网关根据外层目的 IP 和 ESP 报头中的 `SPI` 查 SAD，完成认证、防重放检查和解密，剥离外层封装，再将还原出的原始私网 IP 报文转发进目标内网。

---

## IKE 协商机制：IKEv1 vs IKEv2

**IKE** 负责自动协商 IPSec 参数与密钥。目前主要有两个版本，新部署应优先选择 **IKEv2**（RFC 7296）。

| 对比维度 | IKEv1（已逐步淘汰） | IKEv2（现行推荐标准） |
| :--- | :--- | :--- |
| **交互轮次** | 阶段 1 主模式 **6 条消息**（或野蛮模式 3 条）+ 阶段 2 快速模式 **3 条消息**，总计 **9 条**（约 4.5 个 RTT） | `IKE_SA_INIT`（2 条）+ `IKE_AUTH`（2 条），总计 **4 条消息（2-RTT）**即可同时建立 IKE SA 与第一对 Child SA |
| **可靠性机制** | 依赖非标准的重传机制 | 内置请求/响应严格配对与消息 ID 确认机制 |
| **保活机制** | 需额外扩展 DPD（RFC 3706） | 原生内置基于 `INFORMATIONAL` 消息的活性检测 |
| **NAT-T 支持** | 需额外扩展协商（RFC 3947） | 原生集成 `NAT_DETECTION_*_IP` 载荷检测 |
| **EAP 认证** | 不支持标准 EAP（需 XAuth 扩展） | 原生支持 EAP（Extensible Authentication Protocol，可扩展认证协议） |
| **带宽与移动性** | 安全性弱、不支持 MOBIKE | 支持 MOBIKE（移动与多宿协议，IP 切换时不断连） |

> **PFS（Perfect Forward Secrecy，完全前向保密）**：如果在协商 Child SA 或密钥重协商（Rekey）时启用了 PFS，双方会**重新执行一次 DH（Diffie-Hellman，迪菲-赫尔曼）密钥交换**来生成全新的独立密钥，而不是从旧密钥或 IKE 共享密钥派生。这样即使未来某个长期密钥或当前会话密钥不幸泄露，攻击者也无法反推出历史或后续其他 Child SA 的加密密钥。

---

## NAT-T（NAT 穿越）与 AH 的局限

当 IPSec 网关位于 NAT 设备之后时，传统 IPSec 会面临两个致命问题：

1. **AH 彻底无法穿越 NAT**：NAT 设备必须修改外层 IP 报头的源/目的 IP 地址并重算校验和，而这些字段恰好属于 AH 认证范围中的“不可变字段”。接收端校验 ICV 时必然失败，直接丢弃报文。
2. **ESP 缺乏传输层端口**：ESP 是独立的 IP 协议（协议号 `50`），没有 TCP/UDP 端口号，普通 PAT/NAPT（Port Address Translation，端口地址转换）设备无法同时为内网多台设备映射同一公网 IP 下的 ESP 流量；此外，如果使用传输模式，TCP/UDP 校验和中包含的伪首部 IP 地址被 NAT 改写后也会失效（且加密后 NAT 无法修正该校验和）。

**解决方案：NAT-T（NAT Traversal，NAT 穿越，UDP 4500）**

- 在 IKEv2 的 `IKE_SA_INIT` 阶段，双方互发源/目的 IP 和端口的哈希值（`NAT_DETECTION_SOURCE_IP` 和 `NAT_DETECTION_DESTINATION_IP`）。
- 收到后如果发现本地计算值与对方发来的不一致，说明中间存在 NAT 设备。
- 双方立即将后续的 `IKE_AUTH` 控制消息以及所有的 **ESP 数据报文**，统一封装进 **UDP 4500** 端口中（格式：`外层 IP | UDP 4500 | ESP Header | ...`）。由于有了 UDP 头部和端口号，NAT 设备即可像转发普通 UDP 流量一样正常维护映射表。

---

## 策略型 IPSec 与路由型 IPSec（VTI）

传统的**策略型 IPSec（Policy-based IPSec）**没有对应的逻辑网络接口，完全靠拦截匹配 SPD 感兴趣流规则的数据包来决定是否加密。这带来了显著缺点：**无法基于路由协议（如 OSPF、BGP）选路，也无法直接转发组播报文**（很多人误以为 IPSec 协议本身不能加密组播，实际上真正的限制源于策略型 IPSec 缺乏虚拟三层接口，路由协议无法通过它收发组播 Hello 报文）。

| 对比维度 | 策略型 IPSec（Policy-based） | 路由型 IPSec / VTI（Route-based） |
| :--- | :--- | :--- |
| **虚拟接口** | 无虚拟接口，依赖 SPD/ACL 匹配感兴趣流 | 创建虚拟隧道接口 **VTI（Virtual Tunnel Interface）** |
| **选路方式** | 强制拦截符合 ACL 的流量 | 直接查**普通路由表**，指向 `vti` 接口的流量即被加密 |
| **动态路由与组播** | 不支持（需叠加 GRE 隧道解决） | 原生支持单播与组播（可直接运行 OSPF/BGP） |
| **运维复杂度** | 新增网段需两端同步修改 ACL/感兴趣流 | 只需调整路由（或通过动态路由自动学习） |

---

## 时序图：IKEv2 协商、NAT-T 切换与 DPD 保活

以下时序图展示分支网关（位于 NAT 后）与总部网关之间完整的 IKEv2 协商、自动检测 NAT 并切换至 UDP 4500、ESP 加密数据传输，以及使用 **DPD（Dead Peer Detection，对端存活检测）** 保活的过程：

```mermaid
sequenceDiagram
    autonumber
    participant Br as 分支网关 RTA (内网)
    participant NAT as NAT 设备
    participant HQ as 总部网关 RTB (公网)

    Note over Br,HQ: 阶段一: IKE_SA_INIT (UDP 500, 明文协商算法与 DH 密钥)
    Br->>NAT: IKE_SA_INIT 请求 (SA提案, DH公钥, Nonce, NAT检测哈希)
    NAT->>HQ: 转换源 IP/端口后转发 (UDP 500)
    HQ-->>NAT: IKE_SA_INIT 响应 (选定算法, DH公钥, Nonce, NAT检测哈希)
    NAT-->>Br: 还原目的地址并转发 (UDP 500)
    Note over Br,HQ: 双方发现 NAT 检测哈希不匹配, 确认路径存在 NAT, 切换至 UDP 4500

    Note over Br,HQ: 阶段二: IKE_AUTH (UDP 4500, 加密认证并建首对 Child SA)
    Br->>NAT: UDP 4500 IKE_AUTH 请求 (身份ID, 证书/PSK认证, TS, ESP SPI_2)
    NAT->>HQ: 转发 (UDP 4500)
    HQ-->>NAT: UDP 4500 IKE_AUTH 响应 (身份ID, 认证载荷, 确认TS, ESP SPI_1)
    NAT-->>Br: 转发 (UDP 4500)
    Note over Br,HQ: 双向 IKE SA 与 2 条单向 ESP Child SA 建立完成 (4 消息 2-RTT)

    Note over Br,HQ: 阶段三: ESP 隧道模式加密数据传输 (UDP 4500)
    Br->>HQ: OuterIP | UDP 4500 | ESP(SPI_1, Seq=1) | 加密内层 IP 报文 | ICV
    HQ-->>Br: OuterIP | UDP 4500 | ESP(SPI_2, Seq=1) | 加密内层 IP 报文 | ICV

    Note over Br,HQ: 阶段四: NAT-T 保活与 IKEv2 DPD 存活检测
    opt 空闲超过 20 秒防止 NAT 映射老化
        Br->>NAT: UDP 4500 单字节 0xFF (NAT Keepalive)
    end
    HQ->>Br: UDP 4500 INFORMATIONAL (空请求, DPD 探测)
    Br-->>HQ: UDP 4500 INFORMATIONAL (空响应, 确认存活)
```

---

## GRE 原理与 GRE over IPSec

### 为什么需要 GRE

当两端网关仅支持策略型 IPSec 时，无法直接跑动态路由协议（如 OSPF、EIGRP、RIP）或转发组播音视频业务。此时可以借助 **GRE（Generic Routing Encapsulation，通用路由封装，IP 协议号 `47`）** 来补足能力。

GRE 是一种无加密的通用三层隧道封装协议，能够把一种协议的报文（甚至 IPX、组播 IP 等异种网络报文）封装进另一种 IP 报文中传输，并生成一个逻辑点对点隧道接口。

- **GRE 解决什么问题**：提供虚拟三层接口，支持组播、异种网络封装以及动态路由协议穿透（扩展受跳数限制的路由协议范围）。
- **IPSec 解决什么问题**：弥补 GRE 明文传输缺乏安全性的短板，为其提供加密、完整性与防重放保护。

```mermaid
flowchart LR
    Branch["企业分支"]
    RTA["RTA"]
    subgraph IPSecOuter["IPSec 隧道 (外层 ESP 加密保护)"]
        subgraph GREInner["GRE 隧道 (内层逻辑通道，支持组播/动态路由)"]
            InternetGRE["INTERNET"]
        end
    end
    RTB["RTB"]
    HQ["企业总部"]

    Branch <-->|"私网流量"| RTA
    RTA <-->|"GRE over IPSec 封装"| InternetGRE
    InternetGRE <-->|"GRE over IPSec 封装"| RTB
    RTB <-->|"私网流量"| HQ
```

> **常见组合模式（GRE over IPSec）**：先由 GRE 封装内层单播/组播报文，再加上一层 GRE 隧道端点 IP 头，最后由 IPSec 对整个 GRE 报文执行保护（因为 GRE 封装后的外层 IP 头固定为两端网关 IP，此时 IPSec 甚至可以使用开销更小的**传输模式**来减少冗余头部）。

### GRE 报文与头部结构（RFC 2784 / RFC 2890）

以太网链路上的 GRE 封装报文整体结构如下：

```text
+---------------+---------------+---------------+---------------+---------------+
|  Ethernet II  |  New IP (47)  |  GRE Header   | 内层 IP / 组播|    Payload    |
+---------------+---------------+---------------+---------------+---------------+
```

按现行标准 **RFC 2784** 与扩展 **RFC 2890**（注意：早期 RFC 1701 中的 `Recursion` 字段已被废弃），GRE 头部前 16 位及可选字段布局如下：

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|C|0|K|S|     Reserved0 (9 bits)      |  Ver  |  Protocol Type  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|       Checksum (optional, 16b)      |   Reserved1 (16 bits)   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Key (optional, 32b)                    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                  Sequence Number (optional, 32b)              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

字段说明：

- **`C`（1 bit，Checksum Present）**：为 `1` 时表示包含 `Checksum` 和 `Reserved1` 字段（共 4 字节），用于对 GRE 头部及载荷做简单校验。
- **`0`（1 bit，原 Routing 位）**：RFC 2784 已废弃源路由扩展，固定置 `0`。
- **`K`（1 bit，Key Present）**：由 RFC 2890 恢复，为 `1` 时表示包含 32 位 `Key`（关键字）字段，两端设备可用于简单区分多条隧道或做轻量级身份匹配（**注意**：`Key` 明文传输，不能替代 IPSec 认证）。
- **`S`（1 bit，Sequence Number Present）**：由 RFC 2890 恢复，为 `1` 时表示包含 32 位 `Sequence Number`（序列号）字段，用于按序重组报文。
- **`Reserved0`（9 bits）**：保留位，固定置 `0`。
- **`Ver`（3 bits，Version）**：GRE 版本号，通常固定为 `0`。
- **`Protocol Type`（16 bits）**：标明被封装载荷的协议类型（以太网类型值），例如 `0x0800` 代表 IPv4，`0x86DD` 代表 IPv6。

### 时序图：GRE over IPSec 跨公网封装传输

```mermaid
sequenceDiagram
    autonumber
    participant HostA as 分支主机/路由 (192.168.1.10)
    participant RTA as 分支网关 (Tunnel1 / 公网A)
    participant RTB as 总部网关 (Tunnel1 / 公网B)
    participant HostB as 总部主机/路由 (192.168.2.20)

    HostA->>RTA: 发送原始 IP 报文或 OSPF 组播 (224.0.0.5)
    Note over RTA: 步骤 1: 查路由命中 Tunnel1 接口, 交由 GRE 封装
    Note over RTA: 添加 GRE 头 (4B) 与外层公网 IP 头 (协议号 47)
    Note over RTA: 步骤 2: 匹配 IPSec 感兴趣流, 执行 ESP 传输模式加密
    Note over RTA: 在外层 IP 与 GRE 之间插入 ESP 头, 加密 GRE+内层报文, 追加 ICV
    RTA->>RTB: Ethernet II | 外层 IP(50) | ESP 头 | 加密[GRE | 内层 IP | 数据] | ICV
    Note over RTB: 步骤 3: 根据 SPI 查 SAD, 校验 ICV 与序列号并解密还原 GRE 报文
    Note over RTB: 步骤 4: 识别协议号 47 交给 Tunnel1, 剥离 GRE 头还原原始报文
    RTB->>HostB: 转发原始 IP 报文或处理 OSPF 组播 Hello
```

---

## 隧道存活检测：GRE Keepalive vs IPSec DPD

两类隧道都有自己的故障检测机制，注意不要混淆它们的适用层级与触发方式：

| 对比维度 | GRE Keepalive | IPSec DPD（Dead Peer Detection） |
| :--- | :--- | :--- |
| **所属协议** | GRE 隧道协议 | IPSec / IKE 协议（RFC 3706 / RFC 7296） |
| **主要作用** | 检测 GRE 虚拟隧道是否单通或不可达 | 检测 IPSec 对等体是否崩溃、重启或链路中断 |
| **检测机制** | 发送端定期把一个**双重封装的 GRE 探测包**发给对端，对端解封装一层后按内层目的 IP（发送端自己）直接原路回送 | 发送端在无业务流量时发送 IKE `INFORMATIONAL`（`R-U-THERE` / 空请求），对端必须回复应答（`R-U-THERE-ACK` / 空响应） |
| **触发效果** | 连续超时未收到回复后，将 `Tunnel` 接口置为 `down`，触发路由切换 | 连续重试失败后，**立即清除对应的 IKE SA 与 Child SA**，触发备线路切换或重新协商 |

> **小贴士**：GRE Keepalive 的巧妙之处在于它**不要求对端开启 Keepalive 功能**，因为探测包的内层目的地址就是发送端自己，对端只要正常解开外层 GRE 封装，就会按常规 IP 路由把内层探测包弹回发送端。
