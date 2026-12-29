# VLAN（虚拟局域网）

## 为什么需要分割广播域？

在典型园区网中，使用最多的设备是交换机：接入层通常采用纯 **L2（二层）交换机**，汇聚层和核心层采用 **MLS（Multi-Layer Switch，多层/三层交换机）**。

二层交换机将终端接入网络，依赖硬件 **CAM 表（Content Addressable Memory，内容可寻址存储器，即 MAC 地址表）** 进行转发。表项核心为三元组：**`MAC 地址 | Port（接口）| VLAN`**。

- 交换机收到单播帧时，基于**源 MAC 地址**自动学习表项，再根据**目的 MAC 地址**查表做精确单播转发。
- **未划分 VLAN 的传统二层交换机**无法隔离广播域：一旦收到广播帧（如 **ARP 请求**）或未知单播帧，就会向所有端口泛洪。如果一个广播域内主机数量过多（一般建议不超过 200~300 台），大量 ARP 与协议广播报文会持续消耗带宽和主机 CPU，降低整网效率。

---

## 经典网络分割：路由器方案的局限

早期企业通过路由器物理分割广播域：

```mermaid
flowchart LR
    subgraph DomainA["广播域 A"]
        SW1["SW1<br/>[二层交换机]<br/>CAM 表 / ASIC 线速转发"]
    end

    Router["路由器 (Router)<br/>[三层隔离边界]<br/>物理隔离广播域，LPM/TCAM 查表转发"]

    subgraph DomainB["广播域 B"]
        SW2["SW2<br/>[二层交换机]<br/>CAM 表 / ASIC 线速转发"]
    end

    SW1 <-->|"二层接入"| Router
    Router <-->|"二层接入"| SW2
```

- **路由器（Router）**的局限：接口数量少、单端口成本较高；传统上查路由表采用 **LPM（Longest Prefix Match，最长前缀匹配）**——将目的 IP 与每条路由表项的子网掩码做“与”运算后匹配最具体的网络号（现代高端路由器已广泛采用 **TCAM，Ternary Content Addressable Memory，三态内容可寻址存储器** / FIB 硬件线速转发，不再完全依赖软件 CPU 逐包查表，但端口密度和成本仍远高于二层交换机）。
- **交换机（Switch）**的优势：端口密度大、成本低，利用 **ASIC（Application-Specific Integrated Circuit，专用集成电路）** 硬件芯片对 48 位 MAC 地址进行线速精确转发。

---

## VLAN 的概念与作用

**VLAN（Virtual Local Area Network，虚拟局域网）**是一种在二层交换机上实现的逻辑隔离技术。它把一台物理交换机划分为多个相互独立的**虚拟广播域**，**无需借助三层路由器**就能限制广播泛洪范围。

- 划分 VLAN 之后，二层交换机本身依然是二层设备。
- 将不同接口（Port）绑定到不同 VLAN 后，处于 VLAN A 的主机和 VLAN B 的主机在二层彻底隔离，无法直接互访，必须经过三层设备（路由器或三层交换机 SVI）才能跨 VLAN 通信。

---

## 静态 VLAN 与动态 VLAN 部署

### 静态 VLAN（Static VLAN，基于端口，最常用）

管理员手动将交换机的某个物理接口划入指定 VLAN。根据规划范围不同，分为两类：

- **本地 VLAN（Local VLAN）**：以地理区域或楼层/配线间为边界划分 VLAN（例如 1 楼办公网用 VLAN 10、2 楼用 VLAN 20），VLAN **一般不跨越汇聚层核心骨干**。优点是故障域和广播域边界清晰、易于排障和负载均衡，是现代中大型园区网的**推荐设计**。
- **端到端 VLAN（End-to-End VLAN）**：以部门或职能为边界划分 VLAN（例如全公司财务部无论坐在哪栋楼都属于 VLAN 100），需要通过 Trunk 链路跨多台交换机和楼宇延伸。优点是用户搬移工位策略不变，缺点是广播域随跨楼宇扩张而膨胀、排障难度大，现网中已较少在大规模园区使用。

### 动态 VLAN（Dynamic VLAN）

不预先把接口写死在某个 VLAN 中，而是根据接入终端的身份或特征动态分配 VLAN：

- **现代标准方式：IEEE 802.1X + RADIUS（推荐）**：主机接入时先通过 802.1X 提交账号密码或数字证书，RADIUS 认证服务器校验通过后，动态向交换机下发授权 VLAN（例如 RFC 3580 定义的 `Tunnel-Private-Group-ID` 属性）。
- **传统基于 MAC 地址的动态 VLAN**：如 Cisco 早期 VMPS（VLAN Membership Policy Server），交换机提取帧的源 MAC 向服务器查询所属 VLAN。因易受 MAC 欺骗且运维复杂，已逐步被 802.1X 取代。

---

## VLAN 配置基础、编号范围与安全区分

### 基本配置与存储机制（以 Cisco IOS 为例）

```text
Switch(config)# vlan 10
Switch(config-vlan)# name Sales
Switch(config)# interface GigabitEthernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
```

> **命令与文件区分**：
> - **`vlan.dat`**：保存标准 VLAN（1~1005）信息的二进制数据库**文件名**，存储在交换机的 Flash 中。
> - **`vlan database`**：早期老版本 Cisco IOS 的**已废弃配置命令**（现已统一使用全局配置模式下的 `vlan <id>` 命令）。

### VLAN 编号范围与 VTP 规则

| VLAN 编号 | 分类 | 说明与 VTP（VLAN 中继协议）支持规则 |
| :---: | :--- | :--- |
| `0`、`4095` | 保留值 | 不能用于普通业务 VLAN（`0` 仅用于 Priority-tagged 优先级帧） |
| `1` | 默认 VLAN | **Default VLAN**，出厂时所有端口默认属于 VLAN 1 |
| `2 ~ 1001` | 标准 VLAN | 以太网常规业务 VLAN，VTP v1/v2/v3 均支持同步，保存在 `vlan.dat` |
| `1002 ~ 1005` | 保留标准 VLAN | 历史遗留，用于 FDDI / Token Ring，**不可用于以太网** |
| `1006 ~ 4094` | 扩展 VLAN | **VTP v1/v2 不支持传播**（需将 VTP 设为 Transparent 透明模式，保存在 `running-config`/`startup-config`）；**VTP v3 原生支持同步 1~4094 全部范围** |

### 严格区分 Default VLAN 与 Native VLAN（PVID）

这两个概念经常被混淆，务必清晰区分：

- **Default VLAN（默认 VLAN）**：出厂默认所有接口所属的 VLAN 编号（绝大多数厂商默认为 **VLAN 1**），通常是不可删除的默认组。
- **Native VLAN（本征 VLAN，在华为/H3C 中对应概念为 PVID，Port VLAN ID）**：专用于 **Trunk 中继接口**的概念。从 Trunk 发送该 VLAN 的帧时**不打 802.1Q 标签（Untagged）**；收到不带标签的数据帧时，归入该 Native VLAN。

> **安全最佳实践**：出厂默认 `Default VLAN = Native VLAN = VLAN 1`，存在 **VLAN Hopping（双层标签跳跃攻击）** 隐患。生产环境中建议：
> 1. 将所有 Trunk 口的 Native VLAN 修改为一个**未使用且不承载业务**的空闲 VLAN（如 VLAN 999）；
> 2. 避免用 VLAN 1 承载普通终端业务流量；
> 3. 关闭未使用的空闲端口，并将其划入一个黑洞 VLAN。

---

## IEEE 802.1Q 标签封装与接口模式

当多条 VLAN 的流量需要共享同一条交换机级联链路时，接收端交换机仅凭标准以太网帧无法分辨该帧属于哪个 VLAN。为此，需要在帧头中插入 **VLAN 标签（Tag）**。

历史上存在两种打标协议：
- **ISL（Inter-Switch Link，交换机间链路协议）**：Cisco 早期**私有协议**，在原始以太网帧外再完整包一层 26 字节头 + 4 字节尾（共 30 字节开销），已彻底淘汰。
- **IEEE 802.1Q（Dot1Q）**：业界唯一通用的**公有标准协议**，在原始以太网帧头的 `S.MAC` 与 `Type/Length` 字段之间插入 **4 字节（32 bit）** 的 Tag。

### IEEE 802.1Q 4 字节标签结构

```text
标准无标签帧:
+-------+-------+-----------+---------------+-----+
| D.MAC | S.MAC | Len/Type  |     Data      | FCS |   最大 1518 B
+-------+-------+-----------+---------------+-----+

IEEE 802.1Q 带标签帧:
+-------+-------+-----------------+-----------+---------------+-----+
| D.MAC | S.MAC |  802.1Q Tag(4B) | Len/Type  |     Data      | FCS |   最大 1522 B (重新计算!)
+-------+-------+-----------------+-----------+---------------+-----+
                /                 \
               +----------+----+---+-------+
               |   TPID   |PCP |DEI|  VID  |
               |  16 bit  |3bit|1b | 12bit |
               |  0x8100  |QoS |丢弃|1~4094 |
               +----------+----+---+-------+
```

- **TPID（Tag Protocol Identifier，16 bit）**：固定为 **`0x8100`**，用于识别这是一个 802.1Q 帧（若为外层 QinQ `802.1ad` 标签则为 `0x88A8`，双层标签最大帧长 **1526 B**）。
- **PCP（Priority Code Point，3 bit）**：提供 8 个优先级（`0~7`），依据 IEEE 802.1p 实现二层 **QoS** 队列调度（如语音流量设高优先级）。
- **DEI（Drop Eligible Indicator，1 bit，旧称 CFI）**：拥塞时标记该帧是否允许被优先丢弃。
- **VID（VLAN Identifier，12 bit）**：取值范围 `0 ~ 4095`，可用业务 VLAN ID 为 **`1 ~ 4094`**（共计最多 4094 个）。
- **注意 FCS 重算**：插入、剥离或修改 802.1Q 标签后，帧内容发生变化，交换机必须**重新计算 4 字节 FCS（CRC-32）**校验值。

> **重要误区纠正**：**并不是“只有交换机能识别 802.1Q 帧”！**
> 事实上，**路由器（单臂路由子接口）、Linux/Windows 服务器网卡、VMware ESXi 虚拟交换机、Kubernetes 容器网络以及多 SSID 企业级无线 AP**，全部可以原生识别并收发带 802.1Q Tag 的数据帧。只是**普通办公终端（PC、打印机）**默认连接在 Access 接口上，仅收发标准不带标签的以太网帧（Untagged）。

### 三种交换机接口模式收发规则对照表

| 接口模式 | 典型连接对象 | 收到 **Untagged（无标签）** 帧 | 收到 **Tagged（带标签）** 帧 | 发送数据帧规则 |
| :--- | :--- | :--- | :--- | :--- |
| **Access（接入模式）** | PC、打印机、普通终端 | 接受并打上本接口 PVID 标签 | 若 VLAN ID == PVID（部分厂商）或直接丢弃（多数默认丢弃） | 剥离标签，以 **Untagged** 形式发出（仅允许所属单一 VLAN 通过） |
| **Trunk（中继模式）** | 交换机级联、路由器子接口、虚拟化宿主机 | 接受并打上 Native VLAN（PVID）标签 | 若在允许列表（Allowed List）内则保留标签接收，否则丢弃 | 若等于 Native VLAN（PVID）则剥标发出；其余允许 VLAN 保留标签 **Tagged** 发出 |
| **Hybrid（混杂模式）** | 灵活接入（华为/H3C 常见） | 接受并打上接口 PVID 标签 | 若在允许列表内则接收，否则丢弃 | 可针对**多个不同 VLAN** 分别自定义配置为 **Tagged** 或 **Untagged** 发出 |

---

## VLAN 间路由的三种实现方式

由于不同 VLAN 在二层完全隔离，跨 VLAN 通信必须依赖三层路由设备，工程上有三种演进方式：

1. **路由器物理多接口方案**：每个 VLAN 用一根独立网线接入路由器的一个物理接口（Access 口 ↔ 路由器物理口）。缺点是极度浪费路由器物理接口与交换机端口，扩展性差。
2. **单臂路由（Router-on-a-Stick，ROAS）**：交换机与路由器之间只需连接**一条 Trunk 链路**，在路由器物理接口上划分多个**逻辑子接口**（如 `G0/0.10`、`G0/0.20`），分别封装 `dot1Q` VLAN ID 并配置 IP 作为各 VLAN 网关。优点是省接口，缺点是所有跨 VLAN 流量共用一条物理链路往返，易成带宽瓶颈。
3. **三层交换机 SVI（推荐方案）**：在汇聚/核心三层交换机上直接为每个 VLAN 创建 **SVI（Switched Virtual Interface，交换虚拟接口，如 `interface vlan 10` / `Vlanif 10`）** 作为默认网关。内部通过高速 ASIC/TCAM 硬件直接完成跨 VLAN 三层路由转发，无需绕行外部路由器，实现**全线速转发**。
   - 对比：在**纯二层交换机**上创建 SVI 仅用于配置管理 IP，方便 Telnet/SSH/SNMP 远程登录管理。

---

## VXLAN（虚拟扩展局域网）

随着云计算、虚拟化与多租户数据中心的爆发，传统 VLAN 暴露出致命瓶颈：12 位 VLAN ID 最多仅支持 **4094 个逻辑网络**，且二层域无法灵活跨越三层路由网络实现虚拟机热迁移。

**VXLAN（Virtual Extensible LAN，虚拟扩展局域网，RFC 7348）**是一种 **NVO3（Network Virtualization over Layer 3）** Overlay（叠加）隧道技术，核心采用 **MAC-in-UDP** 封装：

```text
+-------------+-------------+--------------+----------------+-------------------------+-----+
| 外层 Eth 头 | 外层 IP 头  | 外层 UDP 头  |  VXLAN 头 (8B) |  原始完整内层以太网帧    | FCS |
|    14 B     |    20 B     | 目的端口 4789 |  含 24-bit VNI |  (含内层 MAC 与载荷)    | 4 B |
+-------------+-------------+--------------+----------------+-------------------------+-----+
```

- **24 位 VNI（VXLAN Network Identifier，VXLAN 网络标识符）**：支持多达 **$2^{24} = 16,777,216$（约 1677 万）** 个逻辑二层隔离网络，彻底突破 4094 上限。
- **VTEP（VXLAN Tunnel Endpoint，VXLAN 隧道端点）**：部署在硬件交换机或服务器虚拟交换机（如 OVS/Linux Bridge）上，负责对原始二层帧执行 VXLAN/UDP 封装与解封装。
- **Overlay 与 Underlay 解耦**：底层（Underlay）只需普通的 IP 三层路由网络（ECMP 负载均衡）；上层（Overlay）可在任意跨机柜、跨机房的 VTEP 之间拉起大二层逻辑网络。
- **控制平面演进**：早期 VXLAN 依赖 IP 组播泛洪处理 BUM（广播/未知单播/组播）流量和“数据平面洪泛学习”，现代数据中心已普遍采用 **MP-BGP EVPN** 作为控制平面，主动同步 MAC/IP 路由并大幅抑制泛洪开销。
- **MTU 提示**：外层封装增加 `14(Eth) + 20(IP) + 8(UDP) + 8(VXLAN) = 50 字节` 开销（含内层 VLAN Tag 时约 54B），因此 Underlay 物理链路通常需要开启 **Jumbo Frame（巨帧，如 MTU ≥ 1600B 或 9000B）**。

---

## 核心流程时序图

### ① 跨交换机同 VLAN 通信（Access + 802.1Q Trunk 打标/转发/剥标）时序图

```mermaid
sequenceDiagram
    participant PCA as PC-A (VLAN 10)
    participant SW1 as 交换机 SW1
    participant SW2 as 交换机 SW2
    participant PCB as PC-B (VLAN 10)

    PCA->>SW1: 发送标准 Untagged 以太网帧
    Note over SW1: 从 Access 口(PVID=10) 收到无标签帧
    SW1->>SW1: 归入 VLAN 10，记录 MAC_A 在 Port1(VLAN 10)
    SW1->>SW1: 查 CAM 表得知 MAC_B 位于 Trunk 方向
    SW1->>SW1: 插入 4B 802.1Q Tag(TPID=0x8100, VID=10) 并重算 FCS
    SW1->>SW2: 通过 Trunk 链路发送 Tagged 帧 (最大 1522B)
    SW2->>SW2: 检查 VID=10 在允许列表，学习 MAC_A 在 Trunk 口(VLAN 10)
    SW2->>SW2: 查 CAM 表得知 MAC_B 位于 Port2(Access, PVID=10)
    SW2->>SW2: 剥离 4B 802.1Q Tag 并重算 FCS
    SW2->>PCB: 以标准 Untagged 以太网帧送达 PC-B
    Note right of PCB: PC-B 无需感知 VLAN 标签存在
```

### ② 三层交换机 SVI 跨 VLAN 路由时序图

```mermaid
sequenceDiagram
    participant PCA as PC-A (192.168.10.10/24, VLAN 10)
    participant MLS as 三层交换机(SVI10/SVI20)
    participant PCB as PC-B (192.168.20.20/24, VLAN 20)

    Note over PCA,PCB: 1. PC-A 发现目标 IP 不在同一网段，将包发往网关 SVI10
    PCA->>MLS: 发送帧 (S.MAC=MAC_A, D.MAC=MAC_SVI10, S.IP=10.10, D.IP=20.20)
    Note over MLS: 2. 交换机接收并剥离二层帧头，触发硬件三层转发引擎
    MLS->>MLS: 查目的 IP=192.168.20.20 匹配直连路由 VLAN 20 (SVI20)
    MLS->>MLS: 查 ARP 表获取 PC-B MAC (若缺失则先在 VLAN 20 发 ARP 解析)
    MLS->>MLS: IP 头 TTL 减 1，重新计算 IP 首部校验和
    MLS->>MLS: 重封装二层帧头 (S.MAC=MAC_SVI20, D.MAC=MAC_B)
    MLS->>PCB: 从 VLAN 20 端口线速转发给 PC-B
    Note right of PCB: 3. 源/目的 IP 全程不变，源/目的 MAC 每跳更新
```
