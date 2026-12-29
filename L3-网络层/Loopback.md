# Loopback（回环接口）

**Loopback（回环接口）**是一种纯软件实现的**虚拟三层网络接口**。它不对应任何物理网卡或网线，但在操作系统的 TCP/IP（Transmission Control Protocol / Internet Protocol，传输控制协议/网际协议）协议栈中，行为与常规网络接口完全一致，用于本机进程间通信、协议栈自检以及网络设备稳定性标识。

---

## 一、主机回环地址与 `lo` 接口

### 1. 回环地址范围

* **IPv4 回环网段：** 整个 **`127.0.0.0/8`** 网段（`127.0.0.0` ~ `127.255.255.255`，RFC 1122 / RFC 6890）都预留给主机回环使用，而**不仅仅是 `127.0.0.1`**。例如 `127.0.0.2`、`127.10.20.30` 同样指向本机，常用于本地测试多个相互隔离的服务实例（如同时在 `127.0.0.1:80` 和 `127.0.0.2:80` 绑定不同应用）。其中 `127.0.0.1` 是最常用的默认地址。
* **IPv6 回环地址：** 只有一个单一地址 **`::1/128`**（等价于 `0000:0000:0000:0000:0000:0000:0000:0001`），没有像 IPv4 那样的整个 `/8` 地址块。

> **注意：** 回环接口由操作系统内核的 TCP/IP 协议栈直接提供，与物理网卡是否存在、网线是否插好、网卡驱动是否正常无关。只要内核网络子系统正常工作，即便机器拔掉网线且禁用全部物理网卡，`ping 127.0.0.1` 依然可以通畅。

### 2. `lo` 接口的内核工作机制

在 Linux 系统中，回环接口通常命名为 **`lo`**。它与物理网卡（如 `eth0`、`ens33`）有几个关键差异：

| 对比项 | 物理网卡（如 `eth0`） | 回环接口（`lo`） |
| :--- | :--- | :--- |
| **物理硬件** | 有真实网卡芯片、PHY 与线缆 | 纯内核虚拟接口，无硬件 |
| **MAC（Media Access Control，媒体访问控制）地址** | 全球唯一的 48 bit 物理地址 | 全零 `00:00:00:00:00:00` |
| **ARP（Address Resolution Protocol，地址解析协议）解析** | 需要发送 ARP 广播解析下一跳 MAC | 标志位含 `NOARP`，**不发 ARP 请求** |
| **MTU（Maximum Transmission Unit，最大传输单元，单帧承载的最大 IP 包大小）** | 以太网通常为 `1500` 字节 | Linux 默认通常为 **`65536` 字节**（减少内存分片开销） |
| **数据流向** | 经 DMA 拷贝至网卡硬件队列并发送到物理链路 | 在内核内存中直接回投给本机接收队列，**绝不出物理网卡** |

当本机进程向 `127.0.0.1`（或 `127.0.0.0/8` 中任意地址）发包时，Linux 内核查 `local` 路由表发现目标属于本机，便将 `sk_buff`（Socket Buffer，内核网络数据包结构体）交给 `lo` 驱动的发送函数 **`loopback_xmit()`**；该函数直接剥离或跳过物理硬件发送逻辑，转而调用 **`netif_rx()`** 将数据包重新注入本机协议栈的接收队列，随后由 IP 层 → 传输层（TCP/UDP）→ 目标进程 Socket 接收缓冲完成闭环。

> **关键冷知识：** 当本机进程访问**本机物理网卡配置的 IP**（例如在本机上 `curl http://192.168.1.105:8080`）时，内核查 `local` 路由表会发现该 IP 属于本机，因此数据包**同样走 `lo` 接口在内核内存中直投**，不会真的发送到物理网卡或局域网交换机上！

### 3. 本地进程经 `lo` 通信内核流转时序图

```mermaid
sequenceDiagram
    autonumber
    participant Client as 客户端进程 (如 curl)
    participant SockC as Socket 发送缓冲
    participant StackTX as 内核协议栈 TX (TCP/IP)
    participant Route as 路由子系统 (table local)
    participant Lo as 回环驱动 (lo: loopback_xmit)
    participant StackRX as 内核协议栈 RX (netif_rx)
    participant Server as 服务端进程 (如 Nginx)

    Client->>SockC: 调用 write/send 发往 127.0.0.1:8080
    SockC->>StackTX: 封装 TCP 段与 IPv4 包 (MTU 65536)
    StackTX->>Route: 查询路由表 (优先查 table local 255)
    Route-->>StackTX: 命中 local 127.0.0.1 dev lo scope host
    Note over StackTX,Lo: 跳过 ARP 解析，不经过物理网卡，MAC 保持全零
    StackTX->>Lo: 调用 loopback_xmit() 提交 sk_buff
    Lo->>StackRX: 在内核内存中直接调用 netif_rx() 回注接收队列
    StackRX->>StackRX: IP 校验 → 根据目标端口 8080 解复用至 TCP
    StackRX->>Server: 唤醒阻塞在 accept/read 的服务端进程
    Server-->>Client: 响应包沿相同 lo 路径在内核内存直接返回
```

---

## 二、本地域名解析、虚拟主机与监听机制

### 1. 本地域名解析：`/etc/hosts` 与本地 DNS

原文常把“修改本地域名映射”误称为“设置 127.0.0.1 的 DNS”。实际上，将自定义测试域名（如 `api.local.test`、`web.local.test`）解析到 `127.0.0.1`，通常有两种机制：

1. **修改本地 Hosts 文件（最常用）：**
   * Linux / macOS：`/etc/hosts`
   * Windows：`C:\Windows\System32\drivers\etc\hosts`
   * 示例条目：
     ```text
     127.0.0.1  localhost api.local.test web.local.test
     ::1        localhost
     ```
   * 操作系统在发起 DNS（Domain Name System，域名系统）查询前，默认会优先读取 `hosts` 文件（由 Linux 的 `/etc/nsswitch.conf` 中 `hosts: files dns` 控制）。
2. **搭建本地轻量级 DNS 服务（适合泛域名）：**
   * 若需要让 `*.local.test` 全部解析到 `127.0.0.1`，由于 `hosts` 文件不支持通配符，则可在本地部署 `dnsmasq` 或 `CoreDNS`（监听 `127.0.0.1:53`），并将系统 DNS 指向 `127.0.0.1`。

### 2. Nginx 虚拟主机分流：依赖 HTTP `Host` 请求头

一台主机可以通过 Nginx（高性能 Web 与反向代理服务器）在同一个 `127.0.0.1:80` 上托管任意多个测试站点。其分流依据并非不同的 IP，而是应用层 HTTP（HyperText Transfer Protocol，超文本传输协议）请求报文中的 **`Host` 请求头**与 Nginx 配置的 **`server_name`** 指令：

```nginx
# 站点 A：处理 Host: api.local.test 的请求
server {
    listen 127.0.0.1:80;
    server_name api.local.test;

    location / {
        proxy_pass http://127.0.0.1:8081;
    }
}

# 站点 B：处理 Host: web.local.test 的请求
server {
    listen 127.0.0.1:80;
    server_name web.local.test;

    location / {
        proxy_pass http://127.0.0.1:8082;
    }
}
```

### 3. `/etc/hosts` + `lo` + Nginx 虚拟主机反向代理时序图

```mermaid
sequenceDiagram
    autonumber
    participant Browser as 浏览器
    participant Hosts as 系统解析器 (/etc/hosts)
    participant Lo as 回环接口 (lo 127.0.0.1)
    participant Nginx as Nginx (监听 127.0.0.1:80)
    participant API as 后端 API (监听 127.0.0.1:8081)
    participant Web as 后端 Web (监听 127.0.0.1:8082)

    Browser->>Hosts: 解析域名 api.local.test
    Hosts-->>Browser: 命中本地映射，返回 127.0.0.1
    Browser->>Lo: 发起 TCP 连接 127.0.0.1:80 并发送 HTTP 请求
    Note over Browser,Lo: 请求头包含 Host: api.local.test
    Lo->>Nginx: 内核直投至 Nginx 监听 Socket
    Nginx->>Nginx: 读取 HTTP Host 头，匹配 server_name api.local.test
    Nginx->>Lo: 反向代理请求至 127.0.0.1:8081
    Lo->>API: 内核直投至 API 服务
    API-->>Nginx: 返回 JSON 业务响应
    Nginx-->>Browser: 经 lo 返回 HTTP 响应

    Note over Browser,Web: 若请求 web.local.test，Nginx 匹配另一个 server 块转发至 8082
```

### 4. Socket 监听的本质：绑定 `IP:Port`，而非“绑定网卡”

严格来说，在 OSI（Open Systems Interconnection，开放系统互连）七层模型中：

* **网络层（L3）：** IP 地址（区分主机或接口）。
* **传输层（L4）：** TCP / UDP（User Datagram Protocol，用户数据报协议）端口号（区分同一主机上的不同服务进程）。
* **应用层（L7）：** HTTP、Redis、MySQL 等具体业务协议（注：不要与会话层 L5 混淆；在 TCP/IP 四层/五层模型中应用层有时标作最高层，本文统一采用 OSI 七层编号：**L7 应用层**）。

服务程序通过系统调用 `bind()` + `listen()` 申请一个 **`IP:Port`** 套接字二元组（Socket）。例如：

* **监听 `127.0.0.1:6379`（安全隔离）：** 内核只将目的 IP 属于回环地址的流量交给该服务。即使服务器没有配置防火墙，局域网或公网上的其他主机也**绝对无法访问**该端口。这非常适合 Redis、MySQL、内部管理后台等仅限本机访问的服务。
* **监听 `0.0.0.0:8080`（通配全部 IPv4 接口）：** `0.0.0.0` 在 `bind()` 语义中表示 `INADDR_ANY`（任意本地 IPv4 地址），即接收从 `lo`、物理网卡 `eth0`、VPN 网卡等**所有本地 IPv4 地址**进入 `8080` 端口的流量。**特别注意：在 Docker 容器中运行服务时，若想通过 `-p 8080:8080` 从宿主机或外部访问，容器内服务必须监听 `0.0.0.0:8080` 而非 `127.0.0.1:8080`！**

### 5. 监听 `127.0.0.1` vs `0.0.0.0` 外部访问对比时序图

```mermaid
sequenceDiagram
    autonumber
    participant Ext as 外部主机 (192.168.1.50)
    participant Eth0 as 服务器 eth0 (192.168.1.105)
    participant Kernel as 服务器内核 L3/L4 协议栈
    participant AppLocal as 服务 A (仅监听 127.0.0.1:6379)
    participant AppAll as 服务 B (监听 0.0.0.0:8080)

    rect rgb(255, 240, 240)
        Note over Ext,AppLocal: 场景 1：访问仅监听 127.0.0.1 的服务（如 Redis）
        Ext->>Eth0: TCP SYN 发往 192.168.1.105:6379
        Eth0->>Kernel: 交付传输层查监听 Socket 表
        Kernel->>Kernel: 查无匹配 192.168.1.105:6379 或 *:6379 的 Socket
        Kernel-->>Ext: 直接回复 TCP RST (Connection refused)
        Note over AppLocal: 服务 A 完全感知不到外部连接请求
    end

    rect rgb(235, 250, 240)
        Note over Ext,AppAll: 场景 2：访问监听 0.0.0.0 的服务（如 Web 或容器应用）
        Ext->>Eth0: TCP SYN 发往 192.168.1.105:8080
        Eth0->>Kernel: 交付传输层查监听 Socket 表
        Kernel->>Kernel: 匹配通配 Socket 0.0.0.0:8080
        Kernel->>AppAll: 交付连接并完成 TCP 三次握手
        AppAll-->>Ext: 正常返回 TCP SYN+ACK 与业务响应
    end
```

---

## 三、`localhost`、`127.0.0.1`、`0.0.0.0` 与物理 IP 对比

| 标识 | 本质 | 适用场景 | 外部主机能否直连 | 特殊注意事项 |
| :--- | :--- | :--- | :--- | :--- |
| **`localhost`** | **域名**（主机名），默认解析到 `127.0.0.1` / `::1` | 本地开发、客户端连接本机服务 | 不能 | 部分软件（如 MySQL 客户端）看到 `localhost` 会优先走 **Unix Domain Socket** 而非 TCP；且 IPv4/IPv6 双栈下可能先尝试 `::1` |
| **`127.0.0.1`** | IPv4 回环地址（`127.0.0.0/8` 代表） | 本机服务安全隔离、本机协议栈自检 | 不能 | 流量只走内核 `lo`，不出物理网卡；容器内监听它会导致宿主机端口转发失效 |
| **`0.0.0.0`** | 未指定地址 / `INADDR_ANY`（非真实可连接目标 IP） | 服务端 `bind()` 通配监听所有 IPv4 地址；路由表中表示默认路由 `0.0.0.0/0` | 能（前提是防火墙放行） | 仅用于“监听/路由通配”，Linux 下若作为客户端 `connect()` 目标，内核会等价回落到 `127.0.0.1`（不推荐依赖此行为） |
| **物理网卡 IP**（如 `192.168.1.105`） | 分配给特定网络接口的 IPv4 地址 | 仅对外暴露给指定网段或特定网卡 | 能（仅限匹配该 IP 的流量） | 本机访问自己物理网卡 IP 仍走 `lo`；网卡掉线或 IP 变更时绑定可能失败 |

---

## 四、Linux 实操排查命令

```bash
# 1. 查看 lo 回环接口详情（关注 LOOPBACK、NOARP、mtu 65536、全零 MAC 与 127.0.0.1/8）
ip addr show lo

# 2. 查看内核 local 路由表（验证本机回环和物理 IP 都标记为 local / scope host）
ip route show table local

# 3. 查看当前系统所有 TCP/UDP 监听地址与对应进程（区分 127.0.0.1 vs 0.0.0.0 vs [::]）
ss -tulnp

# 4. 在回环接口上抓取 8080 端口的本地通信报文（需要 root/sudo 权限）
sudo tcpdump -i lo -nn port 8080
```

**典型输出解读：**

```text
# ip addr show lo
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever

# ip route show table local（节选）
local 127.0.0.0/8 dev lo proto kernel scope host src 127.0.0.1
local 127.0.0.1 dev lo proto kernel scope host src 127.0.0.1
local 192.168.1.105 dev eth0 proto kernel scope host src 192.168.1.105
```

注意最后一行：即使 `192.168.1.105` 配置在 `eth0` 上，它在 `table local` 中的类型也是 **`local`**、作用域是 **`scope host`**。因此本机访问 `192.168.1.105` 时不会发往局域网，而是留在内核中通过回环路径处理。

---

## 五、专题：路由器上的 `Loopback0` 接口

在网络设备（Cisco、Huawei、H3C、Juniper、Linux 路由器 FRR）中，`Loopback` 还有极其重要的另一层含义——管理员手动创建的逻辑三层接口（常见命名为 **`Loopback0`**，一般配置 `/32` 主机地址，如 `10.255.255.1/32`）。

### 为什么路由器极其依赖 `Loopback0`？

与物理接口（如 `GigabitEthernet0/0/1`）不同：**只要路由器本身不宕机，且管理员未手动 `shutdown`，`Loopback0` 永远处于 `UP / UP` 状态！** 物理链路中断、光模块松动、对端重启都不会导致 `Loopback0` 掉线。

### 核心生产用途

1. **动态路由协议的 Router-ID（路由器标识符）：**
   * OSPF（Open Shortest Path First，开放式最短路径优先）、BGP（Border Gateway Protocol，边界网关协议）通常以 `Loopback0` IP 作为唯一的 Router-ID，避免物理接口震荡引发协议重算。
2. **iBGP（Internal BGP，内部边界网关协议）邻居源地址：**
   * 两台路由器之间若存在多条物理链路，用物理接口 IP 建立 iBGP 邻居一旦某条线断了就会断连；改用 `Loopback0` 配合 `update-source Loopback0` 建邻，只要底层 IGP（Interior Gateway Protocol，内部网关协议）仍可达，BGP 会话就能无缝切换链路、永不断开。
3. **带内管理与日志统一源地址：**
   * 作为 SSH（Secure Shell，安全外壳协议）、SNMP（Simple Network Management Protocol，简单网络管理协议）、Syslog、NTP（Network Time Protocol，网络时间协议）和 TACACS+/RADIUS 认证的稳定源/目的地址，方便防火墙放行策略与运维监控。
4. **MPLS（Multiprotocol Label Switching，多协议标签交换）LSR-ID 与 VPN 端点：**
   * 常作为 LDP（Label Distribution Protocol，标签分发协议）的 LSR-ID 或隧道端点地址。

**配置示例（Cisco IOS 风格）：**

```text
interface Loopback0
 description Router-ID & Management & iBGP Source
 ip address 10.255.255.1 255.255.255.255
```

> **提示：** 路由器 `Loopback0` 的地址通常是全网规划的专用私网 `/32` 段（如 `10.255.255.0/24` 中按设备逐个分配），**不要**使用 `127.0.0.1`——因为 `127.0.0.0/8` 不可跨设备路由！
