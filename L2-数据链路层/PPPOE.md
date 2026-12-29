# PPP 与 PPPoE 协议原理

在企业与家庭宽带接入演进过程中，广域网点对点协议 **PPP（Point-to-Point Protocol，点到点协议）** 与承载在以太网之上的 **PPPoE（PPP over Ethernet，以太网上的点到点协议）** 扮演了至关重要的角色。本文系统梳理从传统串口广域网到现代光纤宽带拨号的完整原理与报文流程。

## 局域网与广域网的历史演进

早期网络按部署范围与介质协议划分为两大类：

- **局域网（LAN）典型协议**：Ethernet（以太网）、Token Ring（令牌环）、FDDI（Fiber Distributed Data Interface，光纤分布式数据接口）。通常部署在企业园区内部。
- **广域网（WAN）典型协议**：HDLC（High-Level Data Link Control，高级数据链路控制）、PPP、Frame Relay（帧中继）。通常用于企业边界路由器连接运营商骨干网。

早期企业边界常用**路由器**连接两端：内网侧接局域网双绞线/同轴电缆（仅支持短距离传输），外网侧接运营商提供的 **Serial（串行）线缆** 与广域网接口，以支持更长距离的跨区域互联。

随着光纤以太网技术成熟，Ethernet 具备了碾压传统串口线缆的带宽（千兆/万兆/百G）和传输距离：

- **多模光纤（MMF）**：典型园区互联距离 **300 ~ 550 米**；
- **单模光纤（SMF）**：标准以太网光模块可达 **10 ~ 40 公里**，长距增强模块可达 **40 ~ 80 公里**（相干/超长距约 **100 ~ 120 公里**）；
- **1000 公里级跨城骨干**：需依赖运营商 **DWDM（密集波分复用）+ 光放大器 + 中继再生**系统。

如今无论内网还是企业出口互联，绝大多数场景已统一采用光纤以太网接口。边界设备也越来越多地由安全能力更强的**防火墙**担任；路由器则按需部署在广域网核心、分支汇聚或 DMZ（Demilitarized Zone，非军事区）承担 **IPsec VPN** 等业务。

---

## 纠正误区：光纤上能不能跑 FDDI、PPP 和 HDLC？

**完全可以！** 这是一个常见误解：把**物理层传输介质（光纤、双绞线）**和**数据链路层封装协议（Ethernet、FDDI、PPP、HDLC）**混为一谈了。

- **FDDI 天生就是为光纤设计的**（双环多模/单模光纤传输，速率 100 Mbps），并非只支持双绞线。
- **POS（Packet over SONET/SDH，在同步光网络/同步数字体系上承载数据包）** 技术，就是**直接利用光纤物理链路运行 PPP 或 HDLC 协议**，曾广泛用于运营商核心路由器之间。

因此，决定某条链路运行什么协议的，不是线缆材质本身，而是**两端设备接口的成帧控制器与协议栈实现**。

---

## PPP 协议的核心优势

在传统串口点到点（P2P）链路上，运营商首选公有标准 **PPP** 协议（相比之下，标准 HDLC 缺乏协议复用和认证等能力，各厂商扩展私有 HDLC 互不兼容），原因在于它提供了三大核心能力：

1. **链路参数协商（LCP）**：两端自动协商最大接收单元（MRU）、认证方式、链路质量检测等参数。
2. **内建链路级身份认证**：运营商可要求客户端在建链阶段出示用户名和密码，认证通过才允许链路进入通信阶段，否则直接断开。
   > **准确性补充**：并不是“PPP 是全世界唯一支持二层认证的协议”。准确的说法是：**早期原生有线以太网缺乏内建接入认证机制**；而在现代网络中，有线局域网已拥有 **IEEE 802.1X** 和 **MACsec（IEEE 802.1AE）**，无线局域网则拥有 **IEEE 802.11i（WPA2/WPA3）**。
3. **结合 AAA 实现商用运营**：将 PPP 认证与后端 **AAA（Authentication, Authorization, Accounting，认证、授权、计费）** 服务器（常用 **RADIUS** 协议）联动后，运营商可以轻松完成：
   - **认证**：校验账号密码与欠费状态，决定是否准入；
   - **授权**：按套餐动态下发限速带宽、IP 地址池与 QoS 策略；
   - **审计/计费**：记录用户上线时长、流量消耗与账单信息。

### 关于 IPCP 与默认路由的常见误区

PPP 第三阶段通过 **IPCP（IP Control Protocol，IP 控制协议）** 为客户端自动分配 IPv4 地址和 DNS 服务器地址，同时两端会各自生成一条指向对端 IP 的 **`/32` 对等体邻居主机路由（Peer-neighbor Route）**。因此广域网点到点链路**不要求两端 IP 位于同一网段**（例如一端 `10.0.0.1`，另一端 `20.0.0.1`，依靠互指 `/32` 主机路由即可通信）。

> **重点勘误**：**IPCP 协议报文自身并不下发默认路由（`0.0.0.0/0`）！** 客户端之所以拨号成功后能自动生成指向运营商的默认路由，是因为**本地拨号客户端软件或路由器配置**主动添加了该选项（例如 Linux `pppd` 的 `defaultroute` 参数、路由器上的拨号口默认路由配置或 Windows 拨号连接的“使用远程网络上的默认网关”选项）。

---

## PPP 帧格式与五态状态机

标准 PPP 帧格式如下（在 PPPoE 中，为了节省开销，会省略外层的 `Flag`、`Address`、`Control` 和 `FCS` 字段，直接从 `Protocol` 字段开始封装）：

```text
  1 B      1 B       1 B       2 B       可变长度 (默认 ≤1500B)   2/4 B   1 B
+------+---------+---------+----------+-------------------------+-------+------+
| Flag | Address | Control | Protocol |       Information       |  FCS  | Flag |
| 0x7E |  0xFF   |  0x03   |  见下表   |   LCP / 认证 / NCP / IP |  CRC  | 0x7E |
+------+---------+---------+----------+-------------------------+-------+------+
```

常见 PPP `Protocol` 协议号字段：

- `0xC021`：**LCP**（Link Control Protocol，链路控制协议）
- `0xC023`：**PAP**（Password Authentication Protocol，密码认证协议）
- `0xC223`：**CHAP**（Challenge Handshake Authentication Protocol，挑战握手认证协议）
- `0x8021`：**IPCP**（IPv4 网络控制协议）
- `0x8057`：**IPv6CP**（IPv6 网络控制协议）
- `0x0021`：IPv4 用户数据包
- `0x0057`：IPv6 用户数据包

### PPP 五个状态阶段

1. **Dead（链路不可用/静止）**：物理层未就绪或连接已断开。
2. **Establish（链路建立，LCP 阶段）**：通过 LCP 协商 MRU、认证协议类型（PAP/CHAP）、魔术字（Magic Number，用于防环）等参数。
3. **Authenticate（身份认证，可选）**：运行 PAP 或 CHAP 完成接入认证，失败则直接跳往 Terminate 拆除链路。
4. **Network（网络层协商，NCP 阶段）**：分别运行 IPCP/IPv6CP 协商 IP 地址、DNS 并生成对端 `/32` 主机路由；协商完成后链路进入 `Open` 状态，开始转发业务数据。
5. **Terminate（链路拆除）**：任何一方主动断开、认证失败、保活超时或物理故障时，发送 `Terminate-Request/Ack` 回归 Dead 状态。

---

## PPP 认证协议：PAP 与 CHAP 详解

### PAP（密码认证协议）

- **两次握手**：被认证方主动将**明文用户名和明文密码**打包发送给主认证方；主认证方校验后回复 `Authenticate-Ack` 或 `Authenticate-Nak`。
- **风险**：密码全程明文传输，一旦链路被抓包监听即完全泄露，安全性极低，仅适用于老旧受控专线环境或配合加密隧道使用。

### CHAP（挑战握手认证协议，RFC 1994）

- **三次握手**（且支持在会话过程中周期性发起重复挑战，防止会话劫持后长期滥用）：
  1. **Challenge（挑战）**：主认证方（如 BRAS）发送 `ID（会话标识符，1B，每次递增变化）` + `Challenge Value（随机数）` + `Name（主认证方标识，思科默认带主机名，华为可选配置）`。
  2. **Response（响应）**：被认证方收到挑战后，根据本地配置或挑战名从本地认证数据库中查找对应的**共享密码（Secret）**，使用标准 **MD5** 算法计算摘要：
     ```text
     Response Hash = MD5(Identifier || Shared_Secret || Challenge_Value)
     ```
     注意：这里发送的是 **MD5 哈希值 + 用户名（明文）+ ID**，**绝对不直接发送密码明文**！同时标准 CHAP 采用的是普通 MD5 串联计算，**既不是 HMAC 算法，也不存在“对称加密时间戳 3 秒防重放”机制**。
  3. **Success / Failure（结果）**：主认证方（或经由 RADIUS 后端）查出同一共享密码，按相同公式重新计算 `MD5(Identifier || Secret || Challenge)` 并与收到的哈希比对，一致则回复 `Success`，否则回复 `Failure` 并断链。

> **关于 CHAP 安全性的客观勘误**：
> 1. **无法防中间人攻击（MITM）**：标准 CHAP 默认只是**单向认证**（仅验证客户端身份，若要双向认证必须双方各自发起一套独立挑战流程）；此外它使用的是**弱哈希算法 MD5**（易受针对弱密码的离线字典攻击），并且**完全不加密后续的业务数据帧**，无法防止篡改或中间人劫持。
> 2. **防重放原理**：依靠每次挑战随机生成的 `Challenge Value` 和变化的 `ID`，使攻击者抓包旧的 Response 在新一轮挑战中失效。
> 3. **国内外支持情况**：并不是“国内都是 PAP、国外都用 CHAP”。国内三大运营商的宽带 BRAS 同样**广泛支持并优先协商 CHAP**，仅在部分老旧设备或特殊兼容性场景下退回 PAP。

---

## PPPoE：承载在以太网之上的 PPP 协议

现代宽带普遍使用以太网光纤接入，但原生以太网缺乏**基于账号的商用准入认证、精细化计费和动态地址协商**机制。于是业界制定了 **PPPoE（RFC 2516）**：在以太网物理链路之上虚拟出一段点对点 PPP 会话，同时保留光纤的高带宽优势和 PPP/AAA 的可运营能力。

### 真实家庭/企业宽带链路拓扑

```mermaid
flowchart LR
    subgraph UserSide["用户侧网络"]
        CPE(["终端 / 家用路由器<br/>[用户终端设备]"])
        ONT["光猫 ONT<br/>[光电转换]<br/>桥接/路由"]
        CPE -->|"网线"| ONT
    end

    subgraph ISPAccess["运营商接入与汇聚网"]
        OLT["OLT<br/>[光线路终端]<br/>接入汇聚"]
        BRAS["BRAS / BNG<br/>[宽带远程接入服务器]<br/>拨号终结/网关"]
        OLT -->|"汇聚网"| BRAS
    end

    subgraph ISPCore["运营商认证计费中心"]
        RADIUS[("RADIUS 服务器<br/>[AAA 后端]<br/>认证授权计费")]
    end

    ONT -->|"光纤"| OLT
    BRAS <-->|"AAA"| RADIUS
```

- **ONT（Optical Network Terminal，光猫）**：
  - **桥接模式（Bridge）**：光猫仅做光电转换与透传，由下联的路由器或电脑发起 PPPoE 拨号并获得公网/CGNAT 地址。
  - **路由模式（Router）**：光猫自身发起 PPPoE 拨号，并向内网提供 DHCP 和 NAT。
- **OLT（Optical Line Terminal，光线路终端）**：运营商接入机房汇聚成百上千户光纤信号的设备（通常处于二层透传/VLAN 隔离状态）。
- **BRAS / BNG（Broadband Remote Access Server / Broadband Network Gateway，宽带远程接入服务器）**：PPPoE 协议的真正终结点，负责回应发现报文、终结 PPP 会话、分配 IP 地址、限速并联动 RADIUS 计费。

### PPPoE 报文封装格式与 1492 字节 MTU

PPPoE 直接封装在 **Ethernet II** 帧内，使用两个专属 `EtherType`：
- **`0x8863`**：PPPoE **Discovery（发现阶段）**
- **`0x8864`**：PPPoE **Session（会话阶段）**

```text
|<--- Ethernet II 头 (14B) --->|<------------- PPPoE 头 (6B) ------------->|<-- PPP头 (2B) ->|<-- 载荷 (最大 1492B) -->|<-- 4B -->|
+-------+-------+--------------+---------+------+------+------------+------+-----------------+------------------------+----------+
| D.MAC | S.MAC |  EtherType   | Version | Type | Code | Session-ID | Len  |   PPP Protocol  | IP Packet / LCP / NCP  |   FCS    |
|  6 B  |  6 B  | 0x8863/8864  |  4 bit  | 4bit | 1 B  |    2 B     | 2 B  |       2 B       |       ≤ 1492 B         |   4 B    |
+-------+-------+--------------+---------+------+------+------------+------+-----------------+------------------------+----------+
                                                                            \________________  _______________________/
                                                                                             \/
                                                                          标准以太网 MTU 1500B - 6B(PPPoE头) - 2B(PPP协议号) = 1492B
```

- `Version` 与 `Type`：在 RFC 2516 中固定为 `0x1` 和 `0x1`（合起来 1 字节 `0x11`）。
- `Code`：标识报文类型（见下表）。
- `Session-ID`：发现阶段为 `0x0000`；由 BRAS 在 `PADS` 中分配唯一非零会话号（`0x0001 ~ 0xFFFF`），用于区分同一以太网口上的多条拨号会话。
- `Length`：PPPoE 头部**之后**的载荷总字节数（含 2B PPP 协议号 + 用户数据，不含以太网头和 FCS）。

> **MTU 1492B 与 TCP MSS Clamping（1452B）实战要点**：
> 标准以太网 MTU 为 `1500B`，扣除 `6B PPPoE 头 + 2B PPP 协议号 = 8B` 封装开销后，**PPPoE 逻辑接口 MTU 只剩 `1492 字节`**。
> 因此在 TCP 三次握手（SYN/SYN-ACK）阶段，路由器或防火墙必须开启 **TCP MSS（Maximum Segment Size，最大分段大小）钳制**：
> - **IPv4 场景**：`MSS = 1492 - 20(IPv4 头) - 20(TCP 头) = 1452 字节`；
> - **IPv6 场景**：`MSS = 1492 - 40(IPv6 头) - 20(TCP 头) = 1432 字节`。
> 如果未做 MSS Clamping 且中间链路屏蔽了 ICMP“需要分片（Fragmentation Needed）”报文，就会出现经典的**PMTUD 黑洞**现象：能正常 `ping` 通、能打开小页面（如百度首页），但一访问大网页、上传文件或建立 HTTPS 握手就卡死超时！

### PPPoE 发现阶段与终止报文（Discovery & Termination）

| 报文简称 | 英文全称 | EtherType | Code | 发送方向与方式 | 作用说明 |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **PADI** | PPPoE Active Discovery Initiation | `0x8863` | `0x09` | 客户端 → 广播（`FF:FF:FF:FF:FF:FF`） | 发现局域网/接入段中可用的 BRAS（AC） |
| **PADO** | PPPoE Active Discovery Offer | `0x8863` | `0x07` | BRAS → 单播 | 回应自身名称与支持的服务名 |
| **PADR** | PPPoE Active Discovery Request | `0x8863` | `0x19` | 客户端 → 单播 | 选定某一台 BRAS，正式请求建立会话 |
| **PADS** | PPPoE Active Discovery Session-confirmation | `0x8863` | `0x65` | BRAS → 单播 | 确认并分配全局唯一的 **`Session-ID`** |
| **PADT** | PPPoE Active Discovery Terminate | `0x8863` | `0xA7` | 任意一方 → 单播 | 立即终止已建立的 PPPoE 会话 |
| **Session Data** | 会话阶段数据 | `0x8864` | `0x00` | 双方单播交互 | 承载 LCP、PAP/CHAP、IPCP 及用户 IP 流量 |

> **关键设计**：PPPoE 必须在**发现阶段**先通过 PADI/PADO/PADR/PADS 获取对端 BRAS 的 **MAC 地址**和 **`Session-ID`**，随后才能进入 **`0x8864` 会话阶段**运行真正的 PPP 协商（LCP → 认证 → IPCP）。

---

## 核心流程时序图

### ① PPPoE 完整生命周期时序图

```mermaid
sequenceDiagram
    participant Client as 拨号客户端(路由器/PC)
    participant BRAS as 运营商 BRAS/BNG
    participant RADIUS as RADIUS(AAA) 服务器

    Note over Client,BRAS: 阶段一 PPPoE Discovery 发现阶段 (EtherType=0x8863)
    Client->>BRAS: PADI (广播发现可用的 BRAS，Code=0x09)
    BRAS->>Client: PADO (单播回应 AC 名称与服务，Code=0x07)
    Client->>BRAS: PADR (单播选定 BRAS 请求会话，Code=0x19)
    BRAS->>Client: PADS (单播分配唯一 Session-ID，Code=0x65)

    Note over Client,BRAS: 阶段二 PPP LCP 协商阶段 (EtherType=0x8864, Protocol=0xC021)
    Client->>BRAS: LCP Config-Request (协商 MRU=1492，Magic Number)
    BRAS->>Client: LCP Config-Request (要求采用 CHAP 认证，MRU=1492)
    Client->>BRAS: LCP Config-Ack
    BRAS->>Client: LCP Config-Ack

    Note over Client,RADIUS: 阶段三 PPP CHAP 认证与 AAA 联动 (Protocol=0xC223)
    BRAS->>Client: CHAP Challenge (ID, 随机数 Challenge, Name)
    Client->>Client: 查本地密钥计算 MD5(ID 与 Secret 与 Challenge)
    Client->>BRAS: CHAP Response (ID, 用户名, MD5 哈希值)
    BRAS->>RADIUS: RADIUS Access-Request (携带挑战参数与用户哈希)
    RADIUS-->>BRAS: RADIUS Access-Accept (返回授权带宽与地址池策略)
    BRAS->>Client: CHAP Success (认证通过)

    Note over Client,BRAS: 阶段四 PPP IPCP 协商阶段 (Protocol=0x8021)
    Client->>BRAS: IPCP Config-Request (IP=0.0.0.0, DNS=0.0.0.0)
    BRAS->>Client: IPCP Config-Nak (下发分配的公网或私网 IP 与 DNS)
    Client->>BRAS: IPCP Config-Request (携带已获 IP 与 DNS)
    BRAS->>Client: IPCP Config-Ack
    Client->>Client: 生成 /32 对端主机路由，并由本地配置添加默认路由

    Note over Client,BRAS: 阶段五 业务数据传输阶段 (EtherType=0x8864, Protocol=0x0021)
    Client->>BRAS: 封装用户 IP 报文 (MTU=1492B，TCP MSS 钳制 1452B)
    BRAS->>Client: 下行用户 IP 报文

    Note over Client,BRAS: 阶段六 会话拆除阶段 (EtherType=0x8863)
    Client->>BRAS: PADT (单播发送终止报文，携带 Session-ID，Code=0xA7)
    BRAS->>RADIUS: RADIUS Accounting-Request (Stop 停止计费)
```

### ② PAP 明文认证 vs CHAP 挑战握手认证对比时序图

```mermaid
sequenceDiagram
    participant Client as 被认证方(客户端)
    participant Server as 主认证方(BRAS)
    participant Sniffer as 链路抓包攻击者

    Note over Client,Sniffer: 模式一 PAP 两次握手 (全程明文，极不安全)
    Client->>Server: Authenticate-Request (明文用户名 与 明文密码)
    Sniffer-->>Sniffer: 直接截获明文密码
    Server->>Client: Authenticate-Ack (认证成功)

    Note over Client,Sniffer: 模式二 CHAP 三次握手 (不传明文密码，但非加密隧道)
    Server->>Client: Challenge (随机 ID, 随机数 Challenge, Name)
    Sniffer-->>Sniffer: 仅看到 ID 与随机数
    Client->>Client: 查共享密钥计算 MD5(ID 与 Secret 与 Challenge)
    Client->>Server: Response (ID, 明文用户名, MD5 哈希值)
    Sniffer-->>Sniffer: 无法直接看到密码(但弱密码面临离线字典攻击)
    Server->>Server: 用本地/RADIUS 相同密钥独立计算 MD5 并比对
    alt 哈希匹配
        Server->>Client: Success (认证通过，后续业务数据仍为明文)
    else 哈希不匹配
        Server->>Client: Failure (认证失败并断开 LCP)
    end
```
