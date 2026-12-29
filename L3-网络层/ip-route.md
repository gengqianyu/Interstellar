# 计算机路由与 Linux 路由规则

## 一、计算机路由核心概念

计算机路由（Routing）是网络世界里的**“导航系统”**。当数据包在复杂的网络中传输时，路由负责决定每一个数据包的**“下一跳（Next Hop）”**方向，确保其安全、高效地抵达目的地。

### 1. 三大基础组件

* **路由器（Router）：** 十字路口的交通指挥官。不关心数据包内部业务载荷，仅根据三层报头中的“目标 IP 地址”查表决定转发出口。
* **路由表（Routing Table）：** 指挥官手中的地图册。每台电脑、手机和路由器内部都维护着路由表，记录去往特定网段应走哪张网卡、交给哪个下一跳网关。
* **默认网关（Default Gateway）：** 地图册里的兜底路线（即 `0.0.0.0/0` 或 `default`）。当目标 IP 不在本地局域网且没有更精确的路由规则匹配时，数据包统一发往默认网关（如家用光猫/路由器）代为转发。

---

## 二、RIB 与 FIB：控制平面 vs 数据平面分工

要彻底理解“最长前缀匹配、管理距离、度量值”各自在什么时候生效，必须先区分两个核心结构：

| 对比维度 | RIB（Routing Information Base，路由信息库） | FIB（Forwarding Information Base，转发信息库） |
| :--- | :--- | :--- |
| **所属平面** | **控制平面（Control Plane）** | **数据平面（Data Plane）** |
| **作用** | 汇总所有来源（直连、静态、OSPF、BGP）的候选路由，比较优劣、选出最佳路径 | 供转发引擎/内核/硬件 ASIC 快速查表转发每一个数据包 |
| **参与裁决的要素** | **管理距离（AD）**与**度量值（Metric/Cost）** | **最长前缀匹配（LPM）**与**等价多路径（ECMP）** |
| **运行位置** | 路由协议守护进程（如 FRR、BIRD）或控制面软件 | Linux 内核路由表 / 交换机 TCAM 硬件转发表 |

> **关键认知纠偏：** 很多人误以为数据包每次转发都会依次比较“掩码长度 → 管理距离 → 度量值”。**实际上并非如此！**
> * **控制平面加表竞争阶段（RIB）：** 只针对**完全相同的目标前缀**（例如两条路由都是 `10.20.0.0/16`），先比管理距离（AD），AD 相同再比度量值（Metric），胜出者才会下发给 FIB。
> * **数据平面转发查表阶段（FIB）：** 数据包到达时，转发引擎**只执行最长前缀匹配（LPM）**，找出掩码最长的那条路由；若该最优前缀存在多条等价路径，则在它们之间做 **ECMP（Equal-Cost Multi-Path，等价多路径）** 哈希负载分担。

### 1. 数据平面核心：最长前缀匹配（LPM）

LPM（Longest Prefix Match，最长前缀匹配）是指：子网掩码（前缀长度）越长，代表目标地址范围越精确，优先级最高。

* **优先级示例：** `192.168.1.10/32`（单台主机） > `192.168.1.0/24`（整个子网） > `192.168.0.0/16` > `0.0.0.0/0`（全网默认路由）。
* **类比：** 寄往“北京市海淀区中关村大街 1 号”的快递，优先交给“中关村大街片区快递员”，而不是“海淀分部”或“北京总仓”。

### 2. 控制平面核心：管理距离（AD）与度量值（Metric）

#### 管理距离（AD，Administrative Distance）

当不同路由来源都学到了**完全相同前缀**的路由时，用管理距离判断“谁的话更可信”（华为/H3C 称为协议优先级 **Preference**），**数值越小越可信**：

| 路由来源 | Cisco 默认 AD | Huawei VRP 默认 Preference | 说明 |
| :--- | :--- | :--- | :--- |
| 直连路由（Connected） | `0` | `0` | 网卡/接口直接连接的网段，最为可信 |
| 静态路由（Static） | `1` | `60` | 管理员手动配置 |
| eBGP（External BGP，外部边界网关协议） | `20` | `255` | 不同自治系统（AS）之间的路由 |
| EIGRP（内部） | `90` | — | 思科主导的增强型内部网关路由协议 |
| OSPF（Open Shortest Path First，开放式最短路径优先） | `110` | `10`（内部）/ `150`（外部） | 企业网最主流的链路状态协议 |
| IS-IS | `115` | `15` | 运营商骨干网常用链路状态协议 |
| RIP（Routing Information Protocol，路由信息协议） | `120` | `100` | 基于跳数的古老距离矢量协议 |
| iBGP（Internal BGP，内部边界网关协议） | `200` | `255` | 同一自治系统内部传递的 BGP 路由 |

> **Linux 内核特别说明：** Linux 内核原生路由表**没有思科式的 AD 字段**！它允许相同前缀的多条路由按不同的 **`metric` 数值同时共存**于内核路由表中（查表时优先选用 `metric` 最小的一条）。如果机器上运行了 FRR 或 BIRD 等路由软件，AD 的竞争发生在 FRR/BIRD 自己的用户态 RIB 中，胜出路由再被安装进 Linux 内核。

#### 度量值（Metric / Cost）

当**前缀完全相同且来源可信度（AD）也相同**时，比较度量值（“路费成本”），**数值越小越优先**：

* **RIP：** 仅看跳数（Hop Count），最大有效跳数为 `15`（`16` 视为不可达）。
* **OSPF：** **默认 Cost 只看带宽，不看延迟！** 计算公式为：
  ```text
  Cost = 参考带宽（Reference Bandwidth） / 接口带宽（Interface Bandwidth）
  ```
  OSPF 默认参考带宽通常为 **`100 Mbps`**，且 Cost 为正整数（最小为 `1`）。这就导致**百兆（100M）、千兆（1G）、万兆（10G）接口的默认 Cost 全部算出来等于 `1`**！在现代高速网络中，管理员必须在所有 OSPF 路由器上统一调大参考带宽（例如设为 `100000` Mbps 即 100 Gbps），才能让 OSPF 正确区分百兆、千兆与万兆链路。
* **EIGRP（Enhanced Interior Gateway Routing Protocol）：** 默认综合考虑**带宽（Bandwidth）与延迟（Delay）**两个指标计算复合度量值（还可选支持负载与可靠性，但不建议默认开启）。

---

## 三、静态路由 vs 动态路由

| 对比维度 | 静态路由（Static Routing） | 动态路由（Dynamic Routing） |
| :--- | :--- | :--- |
| **工作原理** | 管理员手动配置固定路线 | 路由器运行协议算法互相通告链路状态或路由向量、自动计算最优路径 |
| **核心优点** | 稳定可控，不额外消耗 CPU、内存与协议带宽 | 高度自适应，链路故障时自动收敛并切换备用路线（自愈） |
| **主要缺点** | 拓扑变化需人工逐台修改，大型网络维护成本极高 | 配置与排障较复杂，计算和泛洪消耗设备资源 |
| **典型场景** | 家庭网络、小型办公网、固定出口分流、末端单出口分支 | 运营商骨干网、大型企业园区、跨地域云数据中心 |

> **分流本质：** 当终端同时连接本地局域网（`192.168.1.0/24`）、公司 VPN（Virtual Private Network，虚拟专用网络，`10.20.0.0/16`）和公网时，本机路由表在微秒级内通过**最长前缀匹配**与**默认路由**自动将不同目标流量导向不同网卡，实现精准分流。

### 多网段分流时序图

```mermaid
sequenceDiagram
    autonumber
    participant App as 本机应用程序
    participant Kernel as Linux 内核路由 (LPM)
    participant LAN as 物理网卡 eth0 (192.168.1.105)
    participant VPN as 虚拟网卡 tun0 (10.8.0.2)
    participant GW as 家用路由器 (192.168.1.1)
    participant Corp as 公司内网 (10.20.5.8)
    participant Pub as 公网服务器 (93.184.216.34)

    App->>Kernel: 1. 访问本地 NAS (192.168.1.50)
    Kernel->>Kernel: 命中 192.168.1.0/24 (scope link，直连最精确)
    Kernel->>LAN: 不经网关，直接 ARP 解析并发往 NAS

    App->>Kernel: 2. 访问公司 Git (10.20.5.8)
    Kernel->>Kernel: 命中 10.20.0.0/16 via 10.8.0.1 dev tun0
    Kernel->>VPN: 封装进 VPN 隧道送往 tun0
    VPN-->>Corp: 经隧道安全抵达公司内网

    App->>Kernel: 3. 访问公网网站 (93.184.216.34)
    Kernel->>Kernel: 未命中具体网段，兜底匹配 default (0.0.0.0/0)
    Kernel->>LAN: 目的 MAC 填网关 192.168.1.1 的 MAC
    LAN->>GW: 交付默认网关转发至互联网
    GW-->>Pub: 经公网路由抵达目标服务器
```

---

## 四、Linux 三张内置路由表与内核关键参数

### 1. 三张内置路由表

Linux 使用基于规则的策略路由数据库（RPDB，Routing Policy Database），系统默认内置以下三张路由表（编号定义在 `/etc/iproute2/rt_tables`）：

| 表名 | 表编号 | 规则优先级（`pref`） | 作用与内容 |
| :--- | :--- | :--- | :--- |
| **`local`** | `255` | `0`（最先查） | 由内核自动维护，存放本机所有 IP 的 **`local`**（本机接收）、**`broadcast`**（广播）和 `nat` 路由。**禁止手动随意修改**。 |
| **`main`** | `254` | `32766` | `ip route show` 默认查看和修改的就是这张主表，包含直连、DHCP、静态及动态路由。 |
| **`default`** | `253` | `32767`（最后查） | 默认为空，保留给系统兜底或特殊策略后备使用。 |

### 2. 两个最容易踩坑的内核参数

```bash
# 1. IPv4 转发开关（默认 0：普通主机不帮别人转发非本机目标的数据包）
# 作为路由器、NAT 网关、VPN 网关、Docker/K8s 宿主机时必须开启为 1
sysctl -w net.ipv4.ip_forward=1

# 2. 反向路径过滤（rp_filter，Reverse Path Filtering，防范源 IP 伪造攻击）
# 0 = 关闭检查
# 1 = 严格模式（Strict）：回包出接口必须与该源 IP 的最佳路由入接口完全一致，否则静默丢包！
# 2 = 松散模式（Loose）：只要路由表中存在到达该源 IP 的任意可用路由即放行
sysctl -w net.ipv4.conf.all.rp_filter=2
sysctl -w net.ipv4.conf.eth1.rp_filter=2
```

> **提示：** 上述 `sysctl -w` 为临时生效；要永久生效，请写入 `/etc/sysctl.d/99-routing.conf` 后执行 `sudo sysctl --system`。

---

## 五、Linux 路由命令与核心字段解析

现代 Linux 系统使用 `iproute2` 套件中的 `ip route`（简写 `ip r`）和 `ip rule` 管理路由（旧的 `route` / `netstat -rn` 已淘汰，不支持多路由表与策略路由）。

### 1. 路由表输出逐字段拆解

执行查看命令：

```bash
ip route show
```

典型输出：

```text
default via 192.168.1.1 dev eth0 proto dhcp metric 100
10.20.0.0/16 via 10.8.0.1 dev tun0 proto boot
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.105 metric 100
```

记忆口诀：**`to` 去哪里 → `via` 经由谁 → `dev` 走哪扇门 → `src` 写谁的名字**。

* **目标网段（省略了关键字 `to`）：** 如 `default`（兜底全网 `0.0.0.0/0`）或 `192.168.1.0/24`。
* **`via 192.168.1.1`（下一跳网关）：** 英语介词 **via（经由、取道）**，对应路由概念中的 **Gateway（下一跳路由器）**。
  * 目标在远方、无法二层直达时，必须有 `via`。
  * 目标就在本地直连局域网（`scope link`）时，**无需网关中转**，因此没有 `via`。
* **`dev eth0`（出接口）：** 数据包从哪个网络接口发出（VPN 虚拟网卡通常为 `tun0` 或 `wg0`）。
* **`proto`（路由来源协议标记）：** 仅作来源标识与管理工具过滤之用，**不直接参与选路优先级比较**。
  * `kernel`：给网卡配 IP 时内核自动生成。
  * `dhcp`：由 DHCP（Dynamic Host Configuration Protocol，动态主机配置协议）客户端写入。
  * **`boot`：** **手工执行 `ip route add` 且未显式指定 `proto` 时的默认值！**（很多人误以为会标成 `static`，实际上默认是 `boot`；如需标为 `static`，需显式加 `proto static`）。
  * `static` / `ospf` / `bgp` / `bird`：由管理员显式标记或相应守护进程写入。
* **`scope`（作用域 / 目标可达距离）：**
  * `global`（`universe`）：全局有效，目标在远方，一般需要下一跳网关转发（默认路由通常省略显示 `scope global`）。
  * `link`：仅在本链路（二层局域网）内有效，**无需网关**，直接触发 ARP（Address Resolution Protocol，地址解析协议）解析目标 MAC（Media Access Control，媒体访问控制）地址投递。
  * `host`：仅在本机内部有效（如 `127.0.0.1` 或本机网卡 IP），数据包不出物理网卡，直接在内核内存流转（在 `ip route show table local` 中查看）。
  * `nowhere`：表示目标不可达（常见于 `blackhole` / `unreachable` 等特殊路由）。
* **`src 192.168.1.105`（首选源 IP）：** 当单张网卡绑定多个 IP 时，指示本机**主动发起**发包时默认填写哪个源 IP。
* **`metric 100`（度量值）：** 同前缀路由存在多条时，**数值越小越优先**（例如有线网卡通常为 `100`，Wi-Fi 通常为 `600`）。

### 2. 查看 `table local` 本机路由表

```bash
ip route show table local
```

典型输出（节选）：

```text
broadcast 127.0.0.0 dev lo proto kernel scope link src 127.0.0.1
local 127.0.0.0/8 dev lo proto kernel scope host src 127.0.0.1
local 127.0.0.1 dev lo proto kernel scope host src 127.0.0.1
local 192.168.1.105 dev eth0 proto kernel scope host src 192.168.1.105
broadcast 192.168.1.255 dev eth0 proto kernel scope link src 192.168.1.105
```

只要目标 IP 命中了 `local` 类型的条目，内核就会认为“这就是发给本机自己的”，直接在内存投递给本机上层协议栈，不再向外发送。

---

## 六、Linux 路由实操、特殊路由与排障

### 1. 基础增删改（内存临时生效）

```bash
# 1. 查看当前主路由表（main）
ip route show
# 或简写
ip r

# 2. 添加一条静态路由（显式加上 proto static 便于识别运维）
sudo ip route add 10.20.0.0/16 via 192.168.1.254 dev eth0 proto static

# 3. 添加单机精确路由（/32 掩码，验证最长前缀匹配）
sudo ip route add 10.20.30.40/32 via 192.168.1.99 dev eth0 proto static

# 4. 幂等替换路由（生产首选！存在则更新，不存在则创建，避免先 del 再 add 造成业务瞬断）
sudo ip route replace 10.20.0.0/16 via 192.168.1.253 dev eth0 proto static

# 5. 添加备用默认路由（调大 metric 降低优先级）
sudo ip route add default via 192.168.2.1 dev eth1 metric 500

# 6. 删除指定路由（生产防误删：务必写全前缀、via、dev 和 metric，避免删错同前缀其他路由）
sudo ip route del 10.20.30.40/32 via 192.168.1.99 dev eth0
sudo ip route del default via 192.168.2.1 dev eth1 metric 500
```

### 2. 特殊路由类型与 ECMP

```bash
# 1. blackhole（黑洞路由）：静默丢弃匹配数据包，不回任何 ICMP 报错（常用于防 DDoS 或防止路由环路）
sudo ip route add blackhole 203.0.113.50/32

# 2. unreachable（不可达路由）：丢弃数据包，并向源端返回 ICMP Host Unreachable（Type 3 Code 1）
sudo ip route add unreachable 198.51.100.0/24

# 3. prohibit（禁止路由）：丢弃数据包，并返回 ICMP Administratively Prohibited（Type 3 Code 13）
sudo ip route add prohibit 192.0.2.0/24

# 4. throw（跳过路由）：在策略路由的自定义表中，匹配后跳过当前表，继续向下匹配后续 ip rule

# 5. ECMP（等价多路径）：通过多条网关按流哈希分担流量（weight 为相对权重）
sudo ip route replace 10.30.0.0/16 \
    nexthop via 192.168.1.251 dev eth0 weight 1 \
    nexthop via 192.168.1.252 dev eth0 weight 2
```

### 3. `ip route get` 实操排障（最重要排障命令！）

`ip route get <目标IP>` 会让内核真实模拟一次选路（支持加 `from <源IP>`、`iif <入接口>`、`oif <出接口>`、`mark <fwmark>`）：

```bash
# 模拟本机发往 10.20.30.40
ip route get 10.20.30.40
```

典型输出：

```text
10.20.30.40 via 192.168.1.99 dev eth0 src 192.168.1.105 uid 1000
    cache
```

排查策略路由（如双出口）时，带上 `from` 参数尤为关键：

```bash
ip route get 8.8.8.8 from 192.168.2.100
```

典型输出：

```text
8.8.8.8 from 192.168.2.100 via 192.168.2.1 dev eth1 table 100 uid 1000
    cache
```

如果输出末尾显示 `table 100`，说明策略路由规则已成功命中；如果发现返回了错误的 `dev`、`via` 或 `RTNETLINK answers: Network is unreachable`，即可瞬间定位缺路由或规则顺序错误。

---

## 七、进阶：策略路由（`ip rule`）与两大生产大坑

当需要突破“只看目标 IP”的限制，依据**源 IP、入接口、防火墙标记（`fwmark`）**选择不同路由表时（如双公网出口服务器、VPN 分流、透明代理），使用策略路由。

### 1. 查看策略规则与内核完整决策时序

```bash
ip rule show
```

典型输出：

```text
0:      from all lookup local
32766:  from all lookup main
32767:  from all lookup default
```

```mermaid
sequenceDiagram
    autonumber
    participant App as 应用程序 / 上游接口
    participant RPDB as 策略规则引擎 (ip rule)
    participant Local as table local (255)
    participant Custom as 自定义表 table 100
    participant Main as table main (254)
    participant Neigh as 邻居表 (ip neigh / ARP)
    participant NIC as 出接口网卡 (dev)

    App->>RPDB: 提交待发数据包 (含源IP、目的IP、fwmark)
    RPDB->>Local: 规则 pref 0：查 table local
    alt 命中 local (目标是本机自身)
        Local-->>App: 内核直接回投本机协议栈 (走 lo)
    else 未命中 local，继续按 pref 从小到大匹配
        RPDB->>Custom: 规则 pref 1000：若匹配 from 192.168.2.100 则查 table 100
        alt table 100 命中路由
            Custom-->>RPDB: 返回下一跳 via 与出接口 dev
        else 未命中或遇 throw，继续向下查
            RPDB->>Main: 规则 pref 32766：查 table main (执行最长前缀匹配 LPM)
            Main-->>RPDB: 返回最优路由 (via 与 dev)
        end
        RPDB->>Neigh: 根据下一跳 IP (或直连目标 IP) 查 ARP 邻居缓存
        alt 邻居缓存命中 REACHABLE/STALE
            Neigh-->>NIC: 封装二层帧头 (目的 MAC) 发出
        else 缓存未命中
            Neigh->>NIC: 触发 ARP Request 广播解析 MAC，成功后发包
        end
    end
```

### 2. 双出口策略路由配置示例

```bash
# （可选）给路由表起易读名字，写入 /etc/iproute2/rt_tables
echo "100 isp2" | sudo tee -a /etc/iproute2/rt_tables

# 第一步：在 isp2（100 号表）中补全直连网段路由与专属默认网关
sudo ip route add 192.168.2.0/24 dev eth1 proto kernel scope link src 192.168.2.100 table isp2
sudo ip route add default via 192.168.2.1 dev eth1 table isp2

# 第二步：添加优先级 1000 的规则（排在 main 32766 之前）
sudo ip rule add from 192.168.2.100 lookup isp2 pref 1000

# 排障验证：观察是否命中 table isp2
ip route get 8.8.8.8 from 192.168.2.100
```

### 3. 生产环境必须规避的两大坑

#### 坑 1：自定义路由表缺少直连路由，导致同网段通信断连

如果 `table 100` 里**只配了 `default via 192.168.2.1 dev eth1`**，却没有 `192.168.2.0/24 dev eth1`（或其他内网直连段），那么源 IP 为 `192.168.2.100` 的主机去访问同一局域网里的 `192.168.2.50` 时，内核查 `table 100` 会直接命中 `default`，把原本应该二层直连的包强行扔给网关绕圈甚至直接丢弃！

* **解法 A（推荐）：** 在自定义表中补全所有必要的直连路由（如上例所示）。
* **解法 B（极简优雅）：** 在 `table 100` 之前插入一条利用 **`suppress_prefixlength 0`** 的规则，意思是“先去查 `main` 表，但**忽略前缀长度为 `/0` 的默认路由**”——这样直连/内网精确路由全部复用 `main` 表，只有需要走默认出口的公网流量才会落入 `table 100`：
  ```bash
  sudo ip rule add from 192.168.2.100 lookup main suppress_prefixlength 0 pref 900
  sudo ip rule add from 192.168.2.100 lookup isp2 pref 1000
  ```

#### 坑 2：双出口服务器开启严格 `rp_filter=1` 导致非对称静默丢包

在双线（ISP1 `eth0` + ISP2 `eth1`）服务器上，很多发行版默认把 `rp_filter` 设为 **`1`（严格模式）**。当外部客户端访问 ISP2（`eth1`）的公网 IP 时，内核查默认表（`main` 表指向 ISP1 `eth0`）发现“去往该客户端的默认出口是 `eth0` 而非收包的 `eth1`”，便误判其为源 IP 欺骗攻击，**在内核底层静默丢包**（连 `tcpdump` 都能抓到 SYN 进来，却死活不回 SYN+ACK！）。

```mermaid
sequenceDiagram
    autonumber
    participant Client as 外部客户端 (203.0.113.20)
    participant Eth1 as 副出口 eth1 (ISP2 192.168.2.100)
    participant RPF as 内核 rp_filter 检查
    participant Main as 默认路由 (table main → eth0)
    participant T100 as 策略路由 (table 100 → eth1)

    rect rgb(255, 240, 240)
        Note over Client,Main: 故障：rp_filter=1 (严格模式)
        Client->>Eth1: TCP SYN (src 203.0.113.20 → dst 192.168.2.100)
        Eth1->>RPF: 校验反向路径：去往 203.0.113.20 应该从哪出？
        RPF->>Main: 未命中源策略前反查得出最佳出接口为 eth0
        RPF--xRPF: 入接口 eth1 ≠ 反查出接口 eth0，静默丢弃！
    end

    rect rgb(235, 250, 240)
        Note over Client,T100: 修复：rp_filter=2 (松散模式) + 策略路由 table 100
        Client->>Eth1: TCP SYN (src 203.0.113.20 → dst 192.168.2.100)
        Eth1->>RPF: 松散检查：路由表是否存在任意可达路径去往 203.0.113.20？
        RPF-->>T100: 存在可达路由，放行！
        T100->>Eth1: 回包匹配 from 192.168.2.100，查 table 100 从 eth1 原路返回
        Eth1-->>Client: TCP SYN+ACK 正常送达，消除非对称丢包
    end
```

* **解法：** 在双出口服务器上务必将 `all` 与各出口网卡的 `rp_filter` 调为 **`2`（松散模式）**：
  ```bash
  sudo sysctl -w net.ipv4.conf.all.rp_filter=2
  sudo sysctl -w net.ipv4.conf.eth0.rp_filter=2
  sudo sysctl -w net.ipv4.conf.eth1.rp_filter=2
  ```
  同时注意：Linux 最终生效的 `rp_filter` 值取 `max(conf.all.rp_filter, conf.<iface>.rp_filter)`，所以务必确保 `all` 也设为了 `2`（不能保留 `all=1` 只改网卡！）。

---

## 八、持久化保存配置（重启不丢失）

直接执行 `ip route` / `ip rule` 仅在当前运行时有效，重启会失效。生产环境需写入系统网络配置：

* **Ubuntu / Debian（Netplan）：**
  编辑 `/etc/netplan/*.yaml`，在对应网卡下配置 `routes:` 与 `routing-policy:`：
  ```yaml
  network:
    version: 2
    ethernets:
      eth1:
        addresses: [192.168.2.100/24]
        routes:
          - to: 10.20.0.0/16
            via: 192.168.2.254
          - to: default
            via: 192.168.2.1
            table: 100
        routing-policy:
          - from: 192.168.2.100
            table: 100
            priority: 1000
  ```
  应用前先执行 `sudo netplan try`（防止配错失联，自动回滚），确认无误后再 `sudo netplan apply`。

* **RHEL / CentOS / Rocky Linux（NetworkManager）：**
  > **提示：** 如果连接名包含空格（如 `Wired connection 1`），务必用双引号包裹 `"<网卡连接名>"`！

  ```bash
  # 添加静态路由到主表
  sudo nmcli connection modify "<网卡连接名>" +ipv4.routes "10.20.0.0/16 192.168.1.254"

  # 添加策略路由表 100 的默认路由与 ip rule 规则
  sudo nmcli connection modify "<网卡连接名>" +ipv4.routes "0.0.0.0/0 192.168.2.1 table=100"
  sudo nmcli connection modify "<网卡连接名>" +ipv4.routing-rules "priority 1000 from 192.168.2.100 table 100"

  # 重新激活连接使其生效
  sudo nmcli connection up "<网卡连接名>"
  ```
  同时不要忘记将 `rt_tables` 映射写入 `/etc/iproute2/rt_tables`（或者在配置中直接使用数字表号 `100`），避免因缺少名称映射导致规则加载失败。
