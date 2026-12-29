# AAA（认证、授权与计费）

**AAA** 是 **Authentication（认证）**、**Authorization（授权）** 和 **Accounting（计费）** 的简称，是一套面向网络接入与设备运维的经典安全控制框架：

- **认证（Authentication）**：解决“你是谁”，验证用户或终端的身份是否合法。
- **授权（Authorization）**：解决“你能做什么”，规定已认证用户可以访问哪些网络资源、拥有哪些操作权限。
- **计费（Accounting）**：解决“你用了多少、做了什么”，记录用户上下线时间、会话时长、流量消耗以及执行过的命令等审计信息（既可用于商业计费，也用于安全审计）。

AAA 是架构模型，具体落地依赖底层通信协议。业界最常用的三大协议是：

- **RADIUS**（Remote Authentication Dial-In User Service，远程身份验证拨入用户服务，RFC 2865/2866 定义的标准协议）
- **TACACS+**（Terminal Access Controller Access-Control System Plus，增强型终端访问控制器访问控制系统，Cisco 提出并形成 RFC 8907 规范）及华为的兼容演进实现 **HWTACACS**（Huawei Terminal Access Controller Access Control System，华为终端访问控制器访问控制系统）
- **Diameter**（RFC 6733，RADIUS 的下一代演进协议，主要用于 4G/5G 核心网等电信级场景）

---

## 一、AAA 典型架构与角色

无论是企业园区网准入、VPN 拨入，还是管理员远程登录交换机/路由器，AAA 架构都包含三个核心角色：

```mermaid
flowchart LR
    Supplicant(["Supplicant 客户端 / 终端<br/>[PC / 手机 / 运维端]<br/>发起网络接入或管理访问"])

    subgraph AAAZone["企业网络接入与安全控制边界"]
        NAS["NAS 网络接入服务器<br/>[交换机 / 路由器 / AC]<br/>策略执行点：拦截接入与执行策略"]
        AAAServer[("AAA Server 服务器<br/>[账号库 / 策略 / 审计日志]<br/>集中认证、授权与计费决策")]
        Resource["业务资源 / 服务器<br/>[Public / Private 资源区]"]
    end

    Supplicant <-->|"接入协议<br/>802.1X / PPPoE / SSH / HTTPS"| NAS
    NAS <-->|"AAA 协议<br/>RADIUS / TACACS+ / HWTACACS / Diameter"| AAAServer
    NAS -->|"认证授权通过后放行"| Resource
```

| 角色 | 说明 | 常见设备/组件 |
| :--- | :--- | :--- |
| **Supplicant（请求者/客户端）** | 发起网络接入或设备登录请求的一方（终端或运维人员使用的客户端）。 | PC、手机、物联网终端、SSH 客户端 |
| **NAS（Network Access Server，网络接入服务器）** | 也称 AAA 客户端（Authenticator，认证者）。它是网络边界的“门卫”：拦截用户请求，代理转发凭证到 AAA 服务器，并强制执行 AAA 服务器返回的放行、拦截、限速或权限策略。 | 交换机、路由器、WLAN 无线控制器（AC）、VPN 网关 |
| **AAA Server（AAA 服务器）** | 集中维护用户账号、密码/证书、授权策略和审计日志的后端服务器，可进一步对接 LDAP（轻量级目录访问协议）/AD（Active Directory，活动目录）等企业目录。 | FreeRADIUS、华为 iMaster NCE-Campus、Cisco ISE、TACACS+ Daemon |

> **关键理解**：在 AAA 通信中，**用户终端一般不直接联系 AAA 服务器**，而是由 **NAS** 作为 AAA 客户端去和 **AAA 服务器** 通信。因此，在企业部署时需要在 NAS 上配置共享密钥（Shared Secret）来建立与 AAA 服务器的信任。

---

## 二、认证、授权与计费详解

### 1. 认证（Authentication）

认证用于验证用户是否合法，判断是否允许其接入网络或登录设备。AAA 支持三种认证方式：

| 认证方式 | 机制说明 | 适用场景与风险 |
| :--- | :--- | :--- |
| **不认证（None）** | **单向跳过身份校验，直接放行用户请求**（注意：这并非“双方互信”，服务器并没有验证用户身份，用户也未必验证服务器）。 | 极少使用，仅限于完全受控的隔离测试环境或不需要身份校验的开放入口。 |
| **本地认证（Local）** | 将用户名、密码和权限直接配置在 NAS 本地数据库中，认证速度快、无网络开销、不依赖外部服务器。 | 小型网络、设备应急逃生账号；缺点是存储容量受硬件限制，多设备间账号难以统一同步。 |
| **远程认证（Remote）** | NAS 将用户凭证转发至远端 AAA 服务器，由后者对接统一账号库完成校验。 | 中大型企业网、校园网、运营商宽带与集中运维平台，便于统一管理与审计。 |

```mermaid
flowchart LR
    HostA(["主机 A<br/>[终端 / 客户端]<br/>发起认证请求"])
    NAS["NAS<br/>[路由器 / SW]<br/>代理转发凭证并执行放行"]
    AAAServer[("AAA 服务器<br/>[统一账号库]<br/>校验凭证并返回结果")]
    Resource["受保护资源<br/>[服务器 A / B]"]

    HostA -->|"1. 用户名/密码或凭证"| NAS
    NAS -->|"2. 转发认证请求"| AAAServer
    AAAServer -->|"3. 认证结果返回"| NAS
    NAS -->|"4. 认证成功/失败"| HostA
    NAS -->|"认证通过后放行"| Resource
```

#### 常见网络接入认证协议

在终端到 NAS 这段链路（前端接入侧），常见认证协议包括：

- **IEEE 802.1X**：局域网基于端口的网络接入控制标准。终端通过认证前，交换机端口仅放行 EAPOL（EAP over LAN，局域网上的可扩展认证协议）帧，阻止业务流量。
- **EAP（Extensible Authentication Protocol，可扩展认证协议）**：灵活的认证框架，本身不绑定具体校验算法，可承载多种认证方法（如基于数字证书双向认证的 **EAP-TLS**、仅服务端证书+用户名密码隧道的 **PEAP / EAP-TTLS**）。NAS 通常作为透传者，通过 RADIUS 封装将 EAP 报文转发给 AAA 服务器。
- **PAP（Password Authentication Protocol，密码认证协议）**：二次握手明文认证，安全性极低，已不推荐在非加密链路使用。
- **CHAP（Challenge-Handshake Authentication Protocol，质询握手认证协议）**：三次握手挑战-响应认证。服务器下发随机质询值（Challenge），客户端对 `ID + 密码 + Challenge` 计算 **MD5（Message-Digest Algorithm 5，消息摘要算法第 5 版）** 摘要回传，不在链路上直接传明文密码（但服务端需存可逆密码，且 MD5 抗碰撞能力已过时）。

---

### 2. 授权（Authorization）

授权决定用户通过认证后，能够访问哪些业务资源或执行哪些设备命令。AAA 支持三种授权方式：

| 授权方式 | 机制说明 |
| :--- | :--- |
| **不授权（None）** | 不执行额外的权限限制，仅按默认权限放行。 |
| **本地授权（Local）** | 根据 NAS 本地配置的策略或用户级别（如华为设备级别 `0~15`，`15` 级为最高管理权限）进行授权。 |
| **远程授权（Remote）** | 由远端 AAA 服务器下发授权策略。**注意：并非只有 HWTACACS/TACACS+ 支持远程授权，RADIUS 同样支持远程授权**，只是粒度与时机不同。 |

**常见授权策略维度示例**：

| 设备组 | 用户组 | 允许时段 | 权限级别 |
| :--- | :--- | :--- | :--- |
| `Private`（核心内网） | `admin` | `09:00-12:00` | `15`（管理级） |
| `Public`（公共服务） | `admin` | `09:00-18:00` | `15`（管理级） |
| `Public`（公共服务） | `staff` | `09:00-18:00` | `2`（监控/受限级） |

**RADIUS 与 TACACS+/HWTACACS 远程授权的核心差异**：

- **RADIUS 的授权**：与认证**绑定在一起（认证授权合一）**。AAA 服务器在返回 `Access-Accept`（认证接受）报文时，顺带通过 AVP（Attribute-Value Pair，属性值对，如 `Filter-ID`、VLAN ID、ACL 编号、上下行带宽限速）下发授权属性。如果会话中途需要动态变更权限或踢下线，可通过 **CoA（Change of Authorization，授权变更）** 或 **DM（Disconnect-Message，断连消息，又称 PoD，Packet of Disconnect）**（默认 **UDP 3799** 端口）主动通知 NAS。
- **TACACS+/HWTACACS 的授权**：与认证**彻底解耦（AAA 三分离）**。管理员每次在设备命令行（CLI，Command-Line Interface）敲下命令时，NAS 都可以单独向服务器发起一次 Authorization 请求，实现**逐条命令级授权**（例如允许 `display current-configuration` 但禁止 `undo interface` 或 `delete`）。

---

### 3. 计费（Accounting）

计费用于记录用户使用网络资源或操作设备的全过程日志。AAA 支持两种计费方式：

- **不计费（None）**：仅做访问控制，不记录会话计费与审计日志。
- **远端计费（Remote）**：将计费/审计日志实时上报给远端 AAA 服务器，突破 NAS 本地存储空间限制，实现集中审计、时长/流量统计与安全溯源。

**远端计费日志示例**：

| 登录时间 | 用户名 | 上线时长 | 流量（上行/下行） | 备注 |
| :--- | :--- | :--- | :--- | :--- |
| `2026-05-01 09:12:05` | `alice@partner` | `01:22:15` | `496 KB / 21 MB` | 活动会话日志 |
| `2026-05-01 10:30:00` | `bob@huawei` | `00:30:12` | `123 KB / 1 MB` | 正常下线 |

> **纠偏**：**并非只有 RADIUS 支持远端计费**。TACACS+/HWTACACS 同样完整支持远端计费与安全审计，不仅能记录会话开始（Start）和结束（Stop），还能记录管理员执行的**每一条操作命令**（Command Accounting），且基于 TCP 49 传输比 RADIUS 的 UDP 更加可靠。

---

## 三、AAA 域（Domain）与默认域

在企业多租户或多业务场景中，NAS 可以通过 **AAA 域** 对不同来源的用户分组管理。每个域可以独立绑定一套认证、授权和计费方案（例如：合作伙伴走外部 RADIUS，内部运维走 HWTACACS）。

用户通常通过 **NAI（Network Access Identifier，网络接入标识符）** 格式 `username@domain` 来指定所属域（如 `alice@partner` 命中 `partner` 域，`bob@huawei` 命中 `huawei` 域）：

```mermaid
flowchart LR
    subgraph Users["多域接入终端（NAI: user@domain）"]
        Alice(["alice@partner<br/>[合作伙伴用户]"])
        Bob(["bob@huawei<br/>[内部运维用户]"])
    end

    NAS["NAS<br/>[按域分流策略执行点]"]

    subgraph AAACenter["AAA 服务器（分策略校验）"]
        PartnerDomain["partner 域策略<br/>RADIUS 认证 / 授权 / 计费"]
        HuaweiDomain["huawei 域策略<br/>HWTACACS 认证 / 授权 / 计费"]
    end

    Alice -->|"接入请求（partner 域）"| NAS
    Bob -->|"接入请求（huawei 域）"| NAS
    NAS <-->|"RADIUS 策略校验"| PartnerDomain
    NAS <-->|"HWTACACS 策略校验"| HuaweiDomain
```

以华为 VRP（Versatile Routing Platform，通用路由平台）设备为例，系统内置两个**默认域**（名称严格小写且带下划线）：

- **`default`**：用于普通网络接入用户（如 PPPoE、802.1X、Portal 等）的默认域；当用户登录名未携带 `@domain` 后缀时归入此域。
- **`default_admin`**：用于设备管理员（如 SSH、Telnet、Console 登录 VTY/管理界面）的默认域。

---

## 四、RADIUS 核心报文与通信流程

### 1. 常用报文与端口

RADIUS 基于 **UDP（User Datagram Protocol，用户数据报协议）** 传输：

- **UDP 1812**：认证与授权端口（历史遗留旧端口为 1645）。
- **UDP 1813**：计费端口（历史遗留旧端口为 1646）。
- **UDP 3799**：动态授权（CoA / DM）端口（RFC 5176），允许 AAA 服务器**主动**向 NAS 下发变更或踢线指令。

| 报文名称 | 方向 | 端口 | 核心作用 |
| :--- | :--- | :--- | :--- |
| `Access-Request` | NAS → AAA Server | UDP 1812 | 携带用户名、加密密码/EAP 载荷、NAS 信息发起认证请求。 |
| `Access-Challenge` | AAA Server → NAS | UDP 1812 | 多轮交互认证时下发质询（如 EAP 握手、动态令牌 OTP 提示）。 |
| `Access-Accept` | AAA Server → NAS | UDP 1812 | 认证通过，**同时携带授权属性**（VLAN、ACL、限速、会话超时等）。 |
| `Access-Reject` | AAA Server → NAS | UDP 1812 | 认证失败，拒绝接入。 |
| `Accounting-Request` | NAS → AAA Server | UDP 1813 | 上报计费事件，通过 `Acct-Status-Type` 区分 `Start` / `Interim-Update` / `Stop`。 |
| `Accounting-Response` | AAA Server → NAS | UDP 1813 | 确认收到计费报文（UDP 无连接，必须靠应用层 ACK 保证不丢单）。 |
| `CoA-Request` / `CoA-ACK` | AAA Server → NAS | UDP 3799 | 动态修改在线用户的授权属性（如带宽提速、切换隔离 VLAN）。 |
| `Disconnect-Request` / `ACK` | AAA Server → NAS | UDP 3799 | 强制将异常或欠费在线用户踢下线。 |

### 2. RADIUS 时序图（认证/授权合一 + 计费 + 动态授权）

```mermaid
sequenceDiagram
    participant Client as 终端(Supplicant)
    participant NAS as 网络接入服务器(NAS)
    participant AAA as RADIUS服务器

    Note over Client,AAA: 阶段1：认证与授权合一 (UDP 1812)
    Client->>NAS: 发起接入请求 (802.1X / PPPoE / Portal)
    NAS->>AAA: Access-Request (用户名, 加密凭证或EAP载荷)
    opt 多轮交互 (如EAP-TLS / PEAP / OTP)
        AAA-->>NAS: Access-Challenge (质询/TLS握手数据)
        NAS-->>Client: 转发质询
        Client->>NAS: 响应质询
        NAS->>AAA: Access-Request (携带响应)
    end
    alt 认证成功
        AAA-->>NAS: Access-Accept (同时下发授权属性: VLAN/ACL/限速)
        NAS-->>Client: 允许接入并应用授权策略
    else 认证失败
        AAA-->>NAS: Access-Reject
        NAS-->>Client: 拒绝接入
    end

    Note over Client,AAA: 阶段2：远端计费全周期 (UDP 1813)
    NAS->>AAA: Accounting-Request (Start: 用户上线)
    AAA-->>NAS: Accounting-Response
    loop 会话保持期间 (按配置周期上报)
        NAS->>AAA: Accounting-Request (Interim-Update: 当前流量/时长)
        AAA-->>NAS: Accounting-Response
    end

    opt 阶段3：管理员策略变更或强制踢线 (CoA/DM, UDP 3799)
        AAA->>NAS: CoA-Request (变更ACL/限速) 或 Disconnect-Request
        NAS-->>AAA: CoA-ACK 或 Disconnect-ACK
    end

    Note over Client,AAA: 阶段4：会话结束
    Client->>NAS: 断开连接 / 超时下线
    NAS->>AAA: Accounting-Request (Stop: 总时长/总流量/下线原因)
    AAA-->>NAS: Accounting-Response
```

---

## 五、TACACS+/HWTACACS 逐条命令授权流程

TACACS+ 和 HWTACACS 使用 **TCP（Transmission Control Protocol，传输控制协议）49 端口**，天然具备可靠传输、重传和有序性。最大的特点是 **AAA 三阶段彻底分离**，并且对报文主体（Body，包含用户名、密码、命令参数、响应消息等）进行**全载荷加密**，非常适合路由器、交换机、防火墙等网络设备的运维管理。

```mermaid
sequenceDiagram
    participant Admin as 运维管理员(SSH)
    participant Device as 网络设备(NAS/VTY)
    participant AAA as TACACS+/HWTACACS服务器

    Note over Admin,AAA: 阶段1：独立认证 (TCP 49, 全Body加密)
    Admin->>Device: SSH 登录设备
    Device->>AAA: Authentication START (请求登录认证)
    AAA-->>Device: Authentication REPLY (GETUSER)
    Device-->>Admin: 提示输入 Username
    Admin->>Device: 提交用户名
    Device->>AAA: Authentication CONTINUE (用户名)
    AAA-->>Device: Authentication REPLY (GETPASS)
    Device-->>Admin: 提示输入 Password
    Admin->>Device: 提交密码
    Device->>AAA: Authentication CONTINUE (密码)
    alt 校验通过
        AAA-->>Device: Authentication REPLY (PASS)
    else 校验失败
        AAA-->>Device: Authentication REPLY (FAIL)
        Device-->>Admin: 断开登录
    end

    Note over Admin,AAA: 阶段2：独立会话授权 (TCP 49)
    Device->>AAA: Authorization REQUEST (service=shell, 请求进入CLI)
    AAA-->>Device: Authorization RESPONSE (PASS_ADD, 下发初始权限级别)
    Device-->>Admin: 进入命令行界面

    Note over Admin,AAA: 阶段3：命令级逐条授权与审计 (TCP 49)
    Admin->>Device: 输入命令: display current-configuration
    Device->>AAA: Authorization REQUEST (cmd=display current-configuration)
    AAA-->>Device: Authorization RESPONSE (PASS_ADD: 允许执行)
    Device-->>Admin: 回显配置内容
    Device->>AAA: Accounting REQUEST (记录已执行命令与时间戳)
    AAA-->>Device: Accounting REPLY (SUCCESS)

    Admin->>Device: 输入高危命令: delete flash:/config.cfg
    Device->>AAA: Authorization REQUEST (cmd=delete flash:/config.cfg)
    AAA-->>Device: Authorization RESPONSE (FAIL: 拒绝执行)
    Device-->>Admin: Error: Command not authorized
    Device->>AAA: Accounting REQUEST (审计记录越权尝试)
    AAA-->>Device: Accounting REPLY (SUCCESS)

    Note over Admin,AAA: 阶段4：会话结束
    Admin->>Device: quit 退出 SSH
    Device->>AAA: Accounting REQUEST (STOP: 会话结束时间与退出原因)
    AAA-->>Device: Accounting REPLY (SUCCESS)
```

---

## 六、RADIUS vs TACACS+/HWTACACS vs Diameter 全面对比

| 对比维度 | RADIUS | TACACS+ / HWTACACS | Diameter |
| :--- | :--- | :--- | :--- |
| **标准规范** | IETF RFC 2865 / 2866 | RFC 8907（TACACS+）/ 华为私有扩展（HWTACACS） | IETF RFC 6733 |
| **传输层协议与端口** | **UDP** 1812（认证授权）/ 1813（计费）/ 3799（CoA/DM） | **TCP** 49（可靠传输） | **TCP** 或 **SCTP**（流控制传输协议）3868 |
| **加密范围** | 仅加密 **密码字段**（User-Password），报文其余属性明文传输 | 加密 **整个报文体（Body）**（仅 12 字节头部明文） | 原生强制支持 **TLS（传输层安全协议）** 或 IPsec 端到端加密 |
| **AAA 耦合度** | **认证与授权合一**，计费独立 | **认证、授权、计费三分离**，可按需独立启用 | 支持分离及灵活会话状态机 |
| **命令级授权与审计** | 支持较弱，不适合逐条命令行控制 | **原生强支持**，可精确控制与审计每一条 CLI 命令及参数 | 面向电信信令策略，非设备 CLI 场景 |
| **可扩展性** | 基于 AVP（VSA 厂商私有属性），上限受单 UDP 包及 1 字节长度约束 | 可扩展性强，支持复杂命令行参数 | 32 位 AVP 代码、4 字节长度，支持能力协商与对等发现 |
| **可靠性与容灾** | UDP 无确认，需应用层超时重传 | TCP 保证传输可靠性与顺序 | 原生支持故障切换、Watchdog 心跳探测与路由代理 |
| **典型适用场景** | 企业园区 802.1X/Wi-Fi 接入、宽带 PPPoE/IPoE 拨号、VPN 接入 | 网络设备（交换机/路由器/防火墙）管理员运维登录与命令审计 | 4G EPC（S6a/Gx/Gy 接口）、IMS、5G 演进兼容及电信漫游结算 |

---

## 七、现代安全加固与高可用实践

### 1. Blast-RADIUS 漏洞（CVE-2024-3596）与 RadSec

传统 RADIUS（UDP 1812）在 2024 年曝光了严重协议级漏洞 **Blast-RADIUS（CVE-2024-3596）**：由于历史 RFC 未强制要求所有 RADIUS 响应报文携带基于 MD5 的 `Message-Authenticator` 属性，处于中间人位置（MitM）的攻击者可以通过 MD5 碰撞伪造 `Access-Accept` 响应，将拒绝认证篡改为通过认证。

**防御与演进方案**：

1. **短期必做（兼容旧 UDP）**：升级 NAS 与 RADIUS 服务端固件/软件，强制发送并严格校验 `Message-Authenticator` 属性（作为响应报文的第一个属性），并要求 `Limit-Proxy-State` 防护。
2. **长期根治（升级 RadSec）**：部署 **RadSec（RADIUS over TLS，RFC 6614）**，将 RADIUS 封装在 **TLS** 隧道中运行（默认 **TCP 2083** 端口），利用 X.509 数字证书双向认证并加密整个报文，彻底告别弱 MD5 与明文属性泄露。
3. **TACACS+ 安全建议**：经典 TACACS+ 使用基于 MD5 的流加密混淆 Body，虽优于明文但已不满足现代高安全要求；RFC 9105/后续草案推荐升级至 **TACACS+ over TLS**（端口 **TCP 300**）。

### 2. 高可用与本地逃生（Failover / Fallback）

如果所有 AAA 服务器宕机或广域网链路中断，绝不能把管理员锁在设备门外，也不能让企业内网大面积断网。生产环境必须配置：

- **多节点主备/集群**：至少部署 2 台异地/异机架 AAA 服务器，配置合理超时时间（如 3~5 秒）与重试次数（2~3 次）。
- **认证链回退（本地逃生）**：按顺序配置认证方法，例如华为/思科设备上先走远端 `hwtacacs` / `radius`，**仅当远端服务器全部无响应（Dead）时**才自动回退到 `local` 本地应急账号（注意：**远端明确返回认证失败/密码错误时不会触发回退**，防止暴力破解绕过）。
- **接入逃生 VLAN（Critical VLAN）**：对于 802.1X 园区交换机，当 RADIUS 不可达时可将新接入终端临时放行到受限的 Critical VLAN（仅允许访问基础办公业务或内网关键系统），并开启定时重认证，待服务器恢复后无缝回归正常策略。

---

## 八、总结

- **核心定位**：AAA 解决的是“身份验证（Authentication）→ 权限控制（Authorization）→ 行为与资源记录（Accounting）”的闭环安全问题。
- **选型口诀**：**终端上网用 RADIUS（推荐升级 RadSec），设备运维用 TACACS+/HWTACACS，电信核心网用 Diameter**。
- **运维底线**：做好主备冗余与远端不可达时的本地逃生，杜绝使用“不认证”与弱共享密钥，及时修补 Blast-RADIUS（CVE-2024-3596）。
