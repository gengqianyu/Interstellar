# DNS 域名系统详解

## 前言

计算机在互联网上相互通信依靠的是 IP（Internet Protocol，网际协议）地址，例如 `13.250.177.223`。机器处理数字非常擅长，但人类大脑却很难记住大量无规则的数字组合——更何况 IPv4（第 4 版网际协议）地址资源早已耗尽，越来越多设备开始使用更长的 IPv6（第 6 版网际协议）地址，例如：

```text
1504:02c9:41a4:85d3:0000:0000:a217:bca6
```

因此，互联网面临的不是“如何寻址”，而是“**如何方便人类记忆**”的命名问题。为此，人们设计了 **DNS（Domain Name System，域名系统，一种将易于记忆的域名与 IP 地址相互映射的分布式层次化数据库）**。

可以把 DNS 想象成互联网世界里的“全球分布式电话簿”：你在浏览器中输入 `math.stackexchange.com`，DNS 会帮你查出它对应的 IP 地址（如 `151.101.129.69`），随后浏览器再使用这个 IP 地址发起连接。

> **常见误区澄清**：DNS 并不是互联网底层通信的绝对必需品——即使没有 DNS，只要你知道目标服务器的 IP 地址，依然可以直接通信（例如 `ping 151.101.129.69` 或 `http://151.101.129.69`）。但没有 DNS，绝大多数依赖域名的现代互联网服务和 HTTPS（Hypertext Transfer Protocol Secure，超文本传输安全协议）证书校验都将无法正常使用。

---

## DNS 报文格式

DNS 请求和响应复用相同的报文结构，由 **5 个部分**组成：**Header（报文头部）**、**Question（查询问题）**、**Answer（回答记录）**、**Authority（授权记录）**、**Additional（附加记录）**。

### 1. Header（报文头部）

报文头部固定为 **12 字节**，其字节布局如下（每行 32 bit / 4 字节）：

```text
 0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                      ID                       |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|QR|   Opcode  |AA|TC|RD|RA| Z|AD|CD|   RCODE   |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                    QDCOUNT                    |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                    ANCOUNT                    |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                    NSCOUNT                    |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|                    ARCOUNT                    |
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
```

各字段含义如下：

| 字段 | 长度 | 说明 |
|------|------|------|
| **ID** | 16 bit | 事务标识，由客户端随机生成，响应会原样带回，用于匹配请求与响应 |
| **QR** | 1 bit | 查询/响应标志（Query/Response）。`0` 表示查询请求，`1` 表示响应 |
| **Opcode** | 4 bit | 操作码。`0` 标准查询（QUERY）；`1` 反向查询（IQUERY，**已由 RFC 3425 废弃**）；`2` 服务器状态请求（STATUS）；`4` 区域变更通知（NOTIFY，RFC 1996）；`5` 动态更新（UPDATE，RFC 2136） |
| **AA** | 1 bit | 授权应答（Authoritative Answer，表示该响应直接来自对该域名拥有最终解释权的权威服务器，而非缓存） |
| **TC** | 1 bit | 截断标志（Truncated，表示响应报文超过当前 UDP 传输长度上限而被截断，客户端通常需改用 TCP 重试） |
| **RD** | 1 bit | 期望递归（Recursion Desired，由客户端设置，表示希望服务器代为完成整个递归查询过程） |
| **RA** | 1 bit | 可用递归（Recursion Available，由服务器设置，表示服务器是否支持递归查询；根服务器与大多数权威服务器均返回 `RA=0`） |
| **Z** | 1 bit | 保留位，必须为 `0` |
| **AD** | 1 bit | 数据可信标志（Authentic Data，RFC 4035 定义，表示响应数据已通过 DNSSEC 签名验证） |
| **CD** | 1 bit | 禁用校验标志（Checking Disabled，RFC 4035 定义，表示客户端请求服务器不要执行 DNSSEC 验证，直接返回原始记录） |
| **RCODE** | 4 bit | 响应码。`0` 无差错（NOERROR）；`1` 格式错误（FORMERR）；`2` 服务器失败（SERVFAIL）；`3` 名称不存在（NXDOMAIN）；`4` 未实现（NOTIMP）；`5` 拒绝查询（REFUSED）。更丰富的扩展错误码通过 EDNS0 机制承载 |
| **QDCOUNT** | 16 bit | Question 部分的记录数 |
| **ANCOUNT** | 16 bit | Answer 部分的记录数 |
| **NSCOUNT** | 16 bit | Authority 部分的记录数 |
| **ARCOUNT** | 16 bit | Additional 部分的记录数 |

> **为什么早期资料把 `Z` 写成 3 bit？**
> 在 1987 年的 RFC 1035 中，这 3 bit 确实全部是保留位 `Z`。后来为了支持 **DNSSEC（DNS Security Extensions，DNS 安全扩展，通过数字签名防止 DNS 数据被篡改）**，RFC 2535 / RFC 4035 将这 3 bit 拆分为 `Z（1 bit）+ AD（1 bit）+ CD（1 bit）`。这也是为什么在 `dig` 命令输出中经常能看到 `ad` 标志位。

### 2. Question（查询问题部分）

每条查询问题包含 3 个字段：

| 字段 | 说明 |
|------|------|
| **QNAME** | 要查询的域名，使用“长度前缀 + 标签内容”序列编码，并以 `0x00` 结束（无点号）。长度前缀是一个 **1 字节无符号整数**（实际标签最长 63 字节，因此高 2 位必为 `00`）。例如 `www.github.com` 编码为 `[3]www[6]github[3]com[0]` |
| **QTYPE** | 查询类型（16 bit），如 `A`（1）、`NS`（2）、`CNAME`（5）、`SOA`（6）、`PTR`（12）、`MX`（15）、`TXT`（16）、`AAAA`（28）、`SRV`（33）、`CAA`（257）等 |
| **QCLASS** | 查询类（16 bit），互联网中几乎恒为 `IN`（1） |

#### 名称压缩指针（Message Compression）

由于 DNS 响应中同一个域名或后缀（如 `math.stackexchange.com` 与 `stackexchange.com`）经常重复出现，为节省宝贵的报文字节，RFC 1035 定义了**名称压缩指针**：

- 如果标签长度字节的高 2 位为 `11`（即十六进制 `0xC0` 开头），那么它与紧随其后的 1 个字节共同组成一个 **14 bit 的报文偏移量**；
- 解析器跳转到该偏移位置继续读取后续标签，从而避免重复写入相同后缀。
- 也正因高 2 位被用作压缩指针标志，单个普通标签的长度上限被限制为 $2^6 - 1 = 63$ 字节。

### 3. Answer / Authority / Additional（资源记录部分）

这三个部分均由若干条 **RR（Resource Record，资源记录，DNS 数据库中存储映射关系的基本单元）** 组成，格式完全一致：

| 字段 | 长度 | 说明 |
|------|------|------|
| **NAME** | 可变 | 该记录对应的域名（支持名称压缩指针） |
| **TYPE** | 16 bit | 记录类型，如 `A`（1）、`NS`（2）、`CNAME`（5）、`AAAA`（28）等 |
| **CLASS** | 16 bit | 记录类，通常为 `IN`（1） |
| **TTL** | 32 bit | 生存时间（Time To Live，单位：秒），表示该记录允许在缓存中保留的剩余时长 |
| **RDLENGTH** | 16 bit | RDATA 字段的字节长度 |
| **RDATA** | 可变 | 资源数据，内容取决于 TYPE。如 `A` 记录为 4 字节 IPv4 地址，`AAAA` 为 16 字节 IPv6 地址，`NS` 为域名服务器域名 |

三段的职责分别为：

- **Answer**：直接回答查询问题的记录（如目标的 `A`/`AAAA` 记录或 `CNAME` 链路）。
- **Authority**：指向负责下一级域的授权域名服务器（`NS` 记录），或否定响应时的 `SOA`（Start of Authority，起始授权机构）记录。
- **Additional**：附加信息。最典型的是 **Glue Record（胶水记录）** 以及 **EDNS0（Extension Mechanisms for DNS，DNS 扩展机制）** 使用的 `OPT` 伪记录。

### 4. UDP 512 字节上限、TCP 53 与 EDNS0

传统 DNS 报文（RFC 1035）默认走 **UDP（User Datagram Protocol，用户数据报协议，一种无连接、低开销的传输层协议）53 端口**，并且规定未经扩展的 UDP 响应报文上限为 **512 字节**（以保证在早期互联网上无需 IP 分片就能安全送达）。

当响应内容较大（例如返回大量 IP、DNSSEC 签名或众多 TXT 记录）时，处理机制如下：

1. **传统截断与 TCP 回退**：服务器将能塞进 512 字节的部分返回，并置位 **`TC=1`**（截断标志）。客户端收到 `TC=1` 后，丢弃不完整响应，改用 **TCP（Transmission Control Protocol，传输控制协议，面向连接的可靠传输层协议）53 端口**重新发起相同查询。
2. **EDNS0（RFC 6891）扩展**：通过在 Additional 段添加一条特殊的 `OPT` 伪记录，客户端可以向服务器声明自己能接收大于 512 字节的 UDP 报文。此外，EDNS0 还用于承载扩展 RCODE 和 DNSSEC 的 `DO`（DNSSEC OK）标志位。
   - 早期常用值为 `4096` 字节，但容易触发 IP 分片与丢包；
   - 自 **DNS Flag Day 2020** 起，业界普遍建议将 EDNS0 UDP 负载上限设为 **1232 字节**，以确保在 IPv4 与 IPv6 网络上都能避开路径 **MTU（Maximum Transmission Unit，最大传输单元，链路层单帧能承载的最大网络层数据包长度，以太网通常为 1500 字节）** 导致的分片。

---

## 用 `dig` 观察一次 DNS 查询

在 Linux/macOS 系统中，最常用的 DNS 诊断工具是 `dig`（Domain Information Groper）：

```bash
dig math.stackexchange.com
```

输出通常分为四段：

**第一段：查询参数与头部信息**

```text
; <<>> DiG 9.16.1-Ubuntu <<>> math.stackexchange.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 54356
;; flags: qr rd ad; QUERY: 1, ANSWER: 4, AUTHORITY: 0, ADDITIONAL: 0
;; WARNING: recursion requested but not available
```

> **WSL2 环境输出特例说明**：上述输出中出现了 `WARNING: recursion requested but not available`（因为响应中没有 `RA` 标志位）且下方所有记录的 TTL 都为 `0`，这是一个经典的 **WSL2（Windows Subsystem for Linux 2）内部 DNS 转发器特例**。WSL2 默认将 `/etc/resolv.conf` 指向虚拟网卡网关（如 `172.17.88.65`），该轻量转发器在转发 Windows 宿主 DNS 结果时会丢失 `RA` 位并将 TTL 归零。在正常公网解析器（如 `8.8.8.8`）上，会正常看到 `ra` 标志位以及不断**倒计时递减**的剩余 TTL 值。

**第二段：查询问题（Question Section）**

```text
;; QUESTION SECTION:
;math.stackexchange.com.                IN      A
```

表示查询 `math.stackexchange.com.` 的 `IN` 类 **`A` 记录**（仅用于查询 **IPv4 地址**）。

**第三段：回答记录（Answer Section）**

```text
;; ANSWER SECTION:
math.stackexchange.com. 0       IN      A       151.101.65.69
math.stackexchange.com. 0       IN      A       151.101.193.69
math.stackexchange.com. 0       IN      A       151.101.129.69
math.stackexchange.com. 0       IN      A       151.101.1.69
```

结果返回了 4 个 IPv4 地址，客户端可按策略选择其一发起连接（实现基本的负载均衡与容灾）。第 2 列为 **TTL 剩余缓存时间**（单位：秒）；若记录刚从权威服务器查出且配置为 `3600`，100 秒后再向同一缓存解析器查询时，TTL 会显示为 `3500`。

**第四段：传输统计信息**

```text
;; Query time: 0 msec
;; SERVER: 172.17.88.65#53(172.17.88.65)
;; WHEN: Fri Feb 26 15:29:59 CST 2021
;; MSG SIZE  rcvd: 126
```

表示响应来自 `172.17.88.65` 的 53 端口，响应报文总长度为 126 字节。

---

## 本机 DNS 配置与公共递归解析器

本机发出 DNS 查询前，必须先知道**本地 DNS 服务器（递归解析器）**的 IP 地址。它通常由网络中的 **DHCP（Dynamic Host Configuration Protocol，动态主机配置协议，用于自动给主机分配 IP、子网掩码、网关和 DNS 的协议）** 动态下发，也可以手动静态配置。

在 Linux 系统中，该配置通常位于 `/etc/resolv.conf`：

```bash
$ cat /etc/resolv.conf
nameserver 172.17.88.65
```

除了运营商或内网提供的 DNS 外，也可以使用公网上的**公共递归 DNS 解析器**，例如：

- **Google**：`8.8.8.8` / `8.8.4.4`
- **Cloudflare**：`1.1.1.1` / `1.0.0.1`
- **阿里云**：`223.5.5.5` / `223.6.6.6`
- **腾讯云（DNSPod）**：`119.29.29.29`

使用 `dig` 的 `@` 参数可以临时指定向哪台服务器查询：

```bash
dig @8.8.8.8 math.stackexchange.com
```

> **严重概念纠偏：`8.8.8.8` 绝对不是根域名服务器！**
> `8.8.8.8` 是 Google 提供的**公共递归 DNS 解析器（Public Recursive Resolver）**，它接受客户端的 `RD=1` 请求并代为完成迭代查询（返回 `RA=1`）。
> 真正的**根域名服务器（Root Name Server）**是 `a.root-servers.net` 到 `m.root-servers.net` 这 13 组逻辑根服务器，它们**不提供递归服务**（返回 `RA=0`），只负责告诉你各个顶级域（如 `.com`、`.cn`）的权威服务器在哪里。

---

## 域名层级与 FQDN

仔细观察 `dig` 的输出，会发现域名末尾多了一个点：`math.stackexchange.com.`。这并不是笔误，而是表示最顶层的 **根域（Root Domain，用单独的 `.` 表示）**。平常输入网址时省略了它，但在配置 DNS 区域文件时，末尾的点至关重要。

> **概念区分**：`.` 是**根域名（Root）**，**不是**顶级域名（TLD）。根域的下一级才是顶级域名。

DNS 的命名空间是一棵倒置的树形结构：

```mermaid
flowchart TB
    subgraph RootTier["根域层"]
        Root["根域 . (Root)"]
    end

    subgraph TLDTier["顶级域层（TLD）"]
        ComTLD["com<br/>[顶级域 TLD]"]
        NetTLD["net<br/>[顶级域 TLD]"]
        CnTLD["cn<br/>[顶级域 TLD]"]
    end

    subgraph SLDTier["二级域层（SLD）"]
        GoogleSLD["google<br/>[二级域 SLD]"]
        GithubSLD["github<br/>[二级域 SLD]"]
        ComCnSLD["com (.cn)<br/>[二级域 SLD]"]
        EduCnSLD["edu (.cn)<br/>[二级域 SLD]"]
    end

    subgraph SubdomainTier["三级域 / 子域层"]
        BaiduSub["baidu<br/>[三级域 / 子域]"]
        TsinghuaSub["tsinghua<br/>[三级域 / 子域]"]
    end

    subgraph HostTier["主机名 / 服务名层"]
        WwwBaidu["www<br/>[主机名 / 服务名]"]
        WwwTsinghua["www<br/>[主机名 / 服务名]"]
    end

    Root --> ComTLD
    Root --> NetTLD
    Root --> CnTLD
    ComTLD --> GoogleSLD
    ComTLD --> GithubSLD
    CnTLD --> ComCnSLD
    CnTLD --> EduCnSLD
    ComCnSLD --> BaiduSub
    EduCnSLD --> TsinghuaSub
    BaiduSub --> WwwBaidu
    TsinghuaSub --> WwwTsinghua
```

### 常见顶级域（TLD，Top-Level Domain）

- **ccTLD（Country Code TLD，国家/地区代码顶级域）**：如 `.cn`（中国大陆）、`.us`（美国）、`.jp`（日本）、`.uk`（英国）、`.de`（德国）、`.eu`（欧盟）。
- **gTLD（Generic TLD，通用顶级域）**：如 `.com`（商业）、`.org`（组织）、`.net`（网络服务）、`.edu`（教育，美国专属）、`.biz`（商业），以及后来新增的 `.io`、`.dev`、`.app` 等。

再往下的层级称为**二级域名 / 次级域名（SLD，Second-Level Domain）**，如 `baidu.com` 中的 `baidu`。注意在某些国家顶级域（如 `.cn`、`.uk`）下，存在 `com.cn`、`edu.cn`、`gov.cn` 等二级类别域，用户实际注册的是三级域（如 `tsinghua.edu.cn`、`baidu.com.cn`）。

最左侧通常是**主机名或服务名（Hostname）**，如 `www.google.cn` 中的 `www` 代表 `google.cn` 域下一台提供 Web（万维网）服务的主机。

### 长度限制与 FQDN

DNS 域名规则（不区分大小写）如下：

- **单个标签**最长 **63 字节**；
- **最大嵌套层级**：最多 127 层（只要总长度不超限）；
- **总长度上限**：点分文本形式最长 **253 字符**，对应 DNS 报文内的线上二进制编码最长 **255 字节**（因为开头的长度前缀字节和末尾的 `0x00` 结束符共多占 2 字节）。

把所有标签从左到右连起来并以根域的点 `.` 结尾，称为 **FQDN（Fully Qualified Domain Name，完全限定域名，在全局 DNS 树中唯一标识某台主机的完整名称）**。严格意义上，`www.github.com.` 是完整的 FQDN，而 `www.github.com` 省略了末尾的根点。

---

## DNS 服务器角色与解析流程

### 1. 递归查询 vs 迭代查询

DNS 域名解析通常由“**递归查询**”和“**迭代查询**”协同完成：

| 对比维度 | 递归查询（Recursive Query） | 迭代查询（Iterative Query） |
|----------|----------------------------|----------------------------|
| **典型发生区间** | 客户端 ↔ 本地递归 DNS 解析器 | 本地递归 DNS 解析器 ↔ 根 / TLD / 权威 DNS 服务器 |
| **报文标志** | 客户端置 `RD=1`，服务器若支持则回 `RA=1` | 解析器置 `RD=0`，权威服务器通常回 `RA=0` |
| **谁负责继续问** | **服务器**负责替客户端问到底，返回最终答案或错误 | 收到请求的一方若不知道最终答案，只返回**下一级服务器的指引（Referral / NS 记录）**，由**查询者**自己继续问 |
| **负载压力** | 集中在递归解析器（因此需大规模缓存） | 分散在分级树各层权威服务器（保护根和 TLD 不被拖垮） |

### 2. 用 `dig +trace` 追踪迭代查询

使用 `dig +trace` 可以绕过本地解析器的递归代查，从本机亲自演示向各级权威服务器迭代查询的过程：

```bash
dig +trace math.stackexchange.com
```

**第一步：获取根域名服务器列表（`.` 的 NS 记录）**

```text
; <<>> DiG 9.16.1-Ubuntu <<>> +trace math.stackexchange.com
;; global options: +cmd
.                       36213   IN      NS      j.root-servers.net.
.                       36213   IN      NS      d.root-servers.net.
.                       36213   IN      NS      k.root-servers.net.
.                       36213   IN      NS      l.root-servers.net.
.                       36213   IN      NS      h.root-servers.net.
.                       36213   IN      NS      g.root-servers.net.
.                       36213   IN      NS      b.root-servers.net.
.                       36213   IN      NS      f.root-servers.net.
.                       36213   IN      NS      i.root-servers.net.
.                       36213   IN      NS      c.root-servers.net.
.                       36213   IN      NS      a.root-servers.net.
.                       36213   IN      NS      m.root-servers.net.
.                       36213   IN      NS      e.root-servers.net.
;; Received 228 bytes from 172.17.88.65#53(172.17.88.65) in 840 ms
```

> **纠正“群发全部根服务器”与“锁死单台”的误解**：
> 递归解析器内置了 13 组根服务器的地址提示文件（`named.root` / Root Hints）。它**不会**把每个查询群发给全部 13 组根服务器（那会造成 13 倍流量浪费），也**不会**永久锁死最先回复的那一台。
> 真实解析器（如 BIND、Unbound）会维护每台根服务器的 **SRTT（Smoothed Round-Trip Time，平滑往返时间，动态统计的网络延迟指标）**，**动态选优并单发**迭代查询（`RD=0`）给当前 RTT 较低的服务器；若超时未响应，则自动切换到备选根服务器，并偶尔探测其他服务器以更新 SRTT。

**第二步：查询顶级域 `.com` 的 NS 记录**

```text
com.                    172800  IN      NS      a.gtld-servers.net.
com.                    172800  IN      NS      f.gtld-servers.net.
com.                    172800  IN      NS      c.gtld-servers.net.
com.                    172800  IN      NS      d.gtld-servers.net.
com.                    172800  IN      NS      l.gtld-servers.net.
com.                    172800  IN      NS      j.gtld-servers.net.
com.                    172800  IN      NS      g.gtld-servers.net.
com.                    172800  IN      NS      e.gtld-servers.net.
com.                    172800  IN      NS      i.gtld-servers.net.
com.                    172800  IN      NS      b.gtld-servers.net.
com.                    172800  IN      NS      h.gtld-servers.net.
com.                    172800  IN      NS      k.gtld-servers.net.
com.                    172800  IN      NS      m.gtld-servers.net.
;; Received 1213 bytes from 192.36.148.17#53(i.root-servers.net) in 70 ms
```

根服务器返回 `.com` 域的 13 组权威服务器 NS 记录（以及 Additional 段中附带的 IP 地址胶水记录）。

**第三步：查询二级域 `stackexchange.com.` 的 NS 记录**

```text
stackexchange.com.      172800  IN      NS      ns-925.awsdns-51.net.
stackexchange.com.      172800  IN      NS      ns-1832.awsdns-37.co.uk.
stackexchange.com.      172800  IN      NS      ns-cloud-d1.googledomains.com.
stackexchange.com.      172800  IN      NS      ns-cloud-d2.googledomains.com.
;; Received 825 bytes from 192.42.93.30#53(g.gtld-servers.net) in 230 ms
```

**第四步：查询主机名 `math.stackexchange.com.` 的 A 记录**

```text
math.stackexchange.com. 3600    IN      A       151.101.193.69
math.stackexchange.com. 3600    IN      A       151.101.65.69
math.stackexchange.com. 3600    IN      A       151.101.1.69
math.stackexchange.com. 3600    IN      A       151.101.129.69
stackexchange.com.      172800  IN      NS      ns-1832.awsdns-37.co.uk.
stackexchange.com.      172800  IN      NS      ns-925.awsdns-51.net.
stackexchange.com.      172800  IN      NS      ns-cloud-d1.googledomains.com.
stackexchange.com.      172800  IN      NS      ns-cloud-d2.googledomains.com.
;; Received 252 bytes from 205.251.199.40#53(ns-1832.awsdns-37.co.uk) in 130 ms
```

也可以单独查询指定域名的 NS 记录：

```bash
dig ns com
dig ns stackexchange.com
```

### 3. DNS 完整解析时序图（递归 + 迭代）

以下时序图展示了当所有缓存均未命中时，解析 `www.163.com` 的完整交互流程（注意：权威根服务器域名为复数形式的 `a.root-servers.net` ~ `m.root-servers.net`）：

```mermaid
sequenceDiagram
    autonumber
    participant Client as 客户端主机
    participant Resolver as 本地递归 DNS 解析器
    participant Root as 根域名服务器 (a~m.root-servers.net)
    participant TLD as .com 顶级域服务器 (a~m.gtld-servers.net)
    participant Auth as 163.com 权威 DNS 服务器

    Note over Client,Resolver: 递归查询阶段 (客户端期望得到最终答案)
    Client->>Resolver: Query A www.163.com (RD=1)
    Note over Resolver: 检查本地缓存，未命中

    Note over Resolver,Auth: 迭代查询阶段 (基于 SRTT 动态选优单发，超时再切备选)
    Resolver->>Root: Query A www.163.com (RD=0)
    Root-->>Resolver: Referral 返回 .com 的 NS 记录与胶水记录 (RA=0)

    Resolver->>TLD: Query A www.163.com (RD=0)
    TLD-->>Resolver: Referral 返回 163.com 的 NS 记录与胶水记录 (RA=0)

    Resolver->>Auth: Query A www.163.com (RD=0)
    Auth-->>Resolver: Answer 返回 www.163.com 的 A 记录 (AA=1, RA=0, TTL=600)

    Note over Resolver: 将结果按 TTL 写入缓存
    Resolver-->>Client: Answer 返回 A 记录给客户端 (RA=1, TTL=600)
```

### 4. DNS UDP 截断（`TC=1`）切换 TCP 53 重试时序图

当响应报文过大（如未启用 EDNS0 时超过 512 字节，或启用 EDNS0 后仍超过声明上限，如 1232 字节）时，会触发以下回退流程：

```mermaid
sequenceDiagram
    autonumber
    participant Resolver as 递归 DNS 解析器
    participant Auth as 权威 DNS 服务器

    Resolver->>Auth: UDP 53 查询 (例如 DNSKEY / 大量 TXT 记录)
    Note over Auth: 计算响应报文长度超过 UDP 上限 (如 512B 或 EDNS0 1232B)
    Auth-->>Resolver: UDP 53 截断响应 (TC=1, 仅含部分数据)

    Note over Resolver: 检测到 TC=1，丢弃截断数据并切换 TCP 53
    Resolver->>Auth: TCP 53 三次握手 (SYN, SYN-ACK, ACK)
    Resolver->>Auth: TCP 53 重发相同查询 (前加 2 字节报文长度前缀)
    Auth-->>Resolver: TCP 53 返回完整响应 (TC=0, 可承载最大 65535B)
    Resolver->>Auth: TCP 53 挥手关闭连接 (或按 keepalive 复用)
```

---

## UDP 53 与 TCP 53 的分工

DNS 并非“只用 UDP”，TCP 53 在以下场景中必不可少：

| 传输协议与端口 | 适用场景 | 原因说明 |
|----------------|----------|----------|
| **UDP 53** | 绝大多数常规域名查询与响应 | 无需三次握手，延迟低、服务器并发开销小 |
| **TCP 53** | 1. 响应超长触发 `TC=1` 截断重试<br>2. **AXFR（完全区域传送）** / **IXFR（增量区域传送）**（主从权威 DNS 服务器之间同步整个域的记录数据） | 可靠传输，支持流式大数据量（单个 DNS TCP 消息通过 2 字节长度前缀支持最大 65535 字节） |

因此，在配置防火墙安全组放行 DNS 服务时，必须**同时放行 UDP 53 和 TCP 53**。

---

## 多级缓存、负缓存与 Glue Record

### 1. 多级缓存链路

为了提升访问速度并减轻各级权威服务器压力，DNS 在多个位置都设有缓存：

1. **浏览器缓存**：例如 Chrome 会短时间缓存解析结果（可在 `chrome://net-internals/#dns` 查看）。
2. **操作系统缓存与 `hosts` 文件**：Linux 上通常由 `systemd-resolved`、`nscd` 或 `dnsmasq` 提供缓存；本地 `/etc/hosts` 文件拥有更高优先级（受 `/etc/nsswitch.conf` 控制）。
3. **本地递归解析器缓存**：家庭路由器、企业内网 DNS 或运营商/公共 DNS（如 `8.8.8.8`）会按记录的 **TTL** 缓存结果，服务成千上万的用户。

### 2. 负缓存（Negative Caching）

如果一个域名**根本不存在**（返回 `NXDOMAIN`，`RCODE=3`）或者该域名存在但**没有对应类型的记录**（`NODATA`，即 `NOERROR` 且 `ANCOUNT=0`），解析器也会把“查不到”这个结果缓存一段时间，避免恶意或错误的重复查询不断冲击权威服务器。负缓存的时长由响应 Authority 段中 `SOA` 记录的 **`MINIMUM` 字段**（以及 SOA 记录自身 TTL 的较小值）决定（RFC 2308）。

### 3. Glue Record（胶水记录）

设想一个“鸡生蛋、蛋生鸡”的死循环：

- `example.com` 的授权域名服务器是 `ns1.example.com`（域名服务器自己就位于它所管理的域下面）。
- 当解析器向 `.com` TLD 服务器查询 `www.example.com` 时，`.com` 返回：“去问 `ns1.example.com`”。
- 要去问 `ns1.example.com`，解析器必须先知道 `ns1.example.com` 的 IP；但要查 `ns1.example.com` 的 IP，又必须去问 `ns1.example.com`！

解决这个循环依赖的办法就是 **Glue Record（胶水记录）**：在上级域（`.com`）的响应中，不仅在 Authority 段给出 `NS` 记录，同时还在 **Additional 段**直接附带 `ns1.example.com` 的 `A`/`AAAA` 记录（IP 地址）。解析器拿到这个 IP，就能直接打破死循环完成后续查询。

---

## 权威 DNS、反向 DNS 与 13 组根服务器真相

### 1. 权威 DNS 服务器

不需要向其他服务器转查、自身直接保存某个域（Zone）原始记录并对外提供最终解释的服务器，称为**授权 DNS 服务器（又称权威 DNS 服务器，Authoritative Name Server）**。它返回的响应头部会置位 `AA=1`。

### 2. 反向 DNS（Reverse DNS）与 FCrDNS

将 IP 地址反查为域名的过程称为**反向 DNS 解析**，通过特殊的 `PTR` 记录实现：

- **IPv4**：把 IP 倒序后拼接 `.in-addr.arpa`，例如 `192.30.252.153` 对应 `153.252.30.192.in-addr.arpa`。
- **IPv6**：把完整 32 个十六进制半字节（Nibble）倒序并按点分隔后拼接 `.ip6.arpa`。

> **澄清“反向 DNS 很少使用”的误区**：反向 DNS 在普通浏览器上网时确实不常用，但在**服务器运维、网络安全日志审计以及电子邮件反垃圾体系**中被极其广泛地使用！例如，几乎所有大型邮件服务商都会执行 **FCrDNS（Forward-Confirmed Reverse DNS，正反向确认 DNS）** 校验：先查发信 IP 的 `PTR` 记录得到域名，再查该域名的 `A`/`AAAA` 记录，确认能否对应回原 IP，以此验证发信服务器不是伪造来源的垃圾邮件主机。

### 3. 13 组根服务器的真相

根域的管理与协调涉及多方机制：

- **根区管理**：由 **ICANN（Internet Corporation for Assigned Names and Numbers，互联网名称与数字地址分配机构）** 下属的 **IANA（Internet Assigned Numbers Authority，互联网号码分配机构）** 负责根区数据的分配与变更协调（Verisign 负责根区文件的维护与分发）。
- **13 组逻辑根服务器由 12 家机构运营**：并非全部归 ICANN 所有！例如 Verisign 运营 `a` 和 `j` 两组，NASA、美国陆军研究实验室、RIPE NCC、WIDE（日本）、Netnod（瑞典）等机构分别运营其余各组（ICANN 自身运营的是 `l.root-servers.net`）。
- **为什么恰好是 13 组？** 这源于早期 **UDP 512 字节限制**：在 IPv4 地址、DNS 报文头部与名称压缩指针的计算下，13 组根服务器的 NS 记录和对应 IPv4 A 记录恰好能完整塞进一个 512 字节的 UDP 报文中，无需分片或触发 TCP。
- **为什么能扛住全球流量？** 如今全球实际运行的根服务器节点有**一千多台**，遍布各大洲。它们并不是简单的数据复制，而是依托 **BGP Anycast（Border Gateway Protocol Anycast，边界网关协议任播，让全球多个物理位置的服务器共享同一个 IP 地址，由路由协议自动将用户流量导引至拓扑距离最近的节点）** 技术实现的。

---

## 常见 DNS 记录类型

域名与各类资源之间的映射条目称为 **记录（Record）**。常见类型如下：

| 类型 | 全称 | 说明与关键约束 |
|------|------|----------------|
| **A** | Address | **仅用于 IPv4**，将域名映射到一个 32 bit 的 IPv4 地址 |
| **AAAA** | IPv6 Address | 将域名映射到一个 128 bit 的 IPv6 地址（俗称“四 A 记录”） |
| **NS** | Name Server | 域名服务器记录，指定负责该域或子域的权威 DNS 服务器。**值必须是域名，不能直接填 IP** |
| **CNAME** | Canonical Name | 规范名称（别名）记录，将当前域名指向另一个域名 |
| **MX** | Mail Exchange | 邮件交换记录，指定接收该域邮件的服务器。**包含优先级数值**（数字越小优先级越高），且**目标必须是域名，不能是 IP 地址或 CNAME** |
| **PTR** | Pointer | 指针记录，专用于从 IP 地址反向查询域名 |
| **TXT** | Text | 文本记录，存储任意字符串，广泛用于域名所有权验证及邮件安全策略（**SPF**、**DKIM**、**DMARC**） |
| **SOA** | Start of Authority | 起始授权机构记录，每个域必须有且仅有一条，包含主 NS、管理员邮箱、序列号、主从同步间隔与负缓存 `MINIMUM` 时间 |
| **SRV** | Service | 服务定位记录，描述某项服务的主机名与端口（格式 `_service._proto.name`），常用于 Kubernetes、SIP、Minecraft 等服务发现 |
| **CAA** | Certification Authority Authorization | 证书颁发机构授权记录，指定哪些 CA 被允许为该域名签发 SSL/TLS 证书，防止误签或恶意签发 |

为了保证高可用，一个域通常至少配置 2 条（常见 2~4 条）位于不同网络自治域的 `NS` 记录；`A`/`AAAA` 和 `MX` 记录也可以配置多条实现冗余与负载均衡。

### CNAME 记录示例与重要限制

CNAME 常用于把业务域名灵活指向 CDN（Content Delivery Network，内容分发网络）或云服务商分配的接入域名：

```bash
dig www.lagou.com
```

```text
;; QUESTION SECTION:
;www.lagou.com.                 IN      A

;; ANSWER SECTION:
www.lagou.com.          0       IN      CNAME   lgmain.cdn.lagou.com.
lgmain.cdn.lagou.com.   0       IN      A       117.50.36.103
```

当 CDN 调整边缘节点 IP 时，只需更新 `lgmain.cdn.lagou.com` 的 A 记录，用户访问的 `www.lagou.com` 无需改动。

**CNAME 的两条铁律**：

1. **互斥性与 DNSSEC 例外**：按照 RFC 1034 / RFC 2181，一个域名一旦设置了 `CNAME`，就不能再同时设置 `A`、`MX`、`TXT` 等其他记录，以免产生解析语义冲突。唯一的标准例外是 **DNSSEC 相关记录**（如 `RRSIG`、`NSEC`/`NSEC3`），它们用于对这条 CNAME 记录本身进行签名与防篡改证明，可以共存。
2. **根域（Zone Apex，如 `example.com`）不能配置标准 CNAME**：因为每个域的根域必须包含 `SOA` 和 `NS` 记录，若再放置 CNAME 就违反了互斥规则。各云 DNS 服务商提供的所谓 `ALIAS`、`ANAME` 或 `CNAME Flattening`（CNAME 展平）功能，本质上是由权威服务器在后台代为解析目标并直接对外返回 `A`/`AAAA` 记录。

### PTR 记录示例

使用 `dig -x` 可以方便地发起反向查询：

```bash
dig -x 127.0.0.1
```

```text
;; QUESTION SECTION:
;1.0.0.127.in-addr.arpa.                IN      PTR

;; ANSWER SECTION:
1.0.0.127.in-addr.arpa. 0       IN      PTR     kubernetes.docker.internal.
```

也可以指定查询特定记录类型：

```bash
dig a github.com
dig aaaa github.com
dig ns github.com
dig mx github.com
dig txt github.com
```

---

## 其他常用 DNS 工具

### `host` 命令

`host` 可以看作 `dig` 的简化版，输出简洁直观：

```bash
$ host github.com
github.com has address 52.74.223.119
github.com mail is handled by 5 alt1.aspmx.l.google.com.
github.com mail is handled by 10 alt4.aspmx.l.google.com.
github.com mail is handled by 5 alt2.aspmx.l.google.com.
github.com mail is handled by 10 alt3.aspmx.l.google.com.
github.com mail is handled by 1 aspmx.l.google.com.
```

注意上述 MX 记录前的数字 `1`、`5`、`10` 即**优先级**，数值越小优先级越高（`aspmx.l.google.com.` 最先尝试投递）。

反向查询：

```bash
$ host 192.30.252.153
153.252.30.192.in-addr.arpa domain name pointer lb-192-30-252-153-iad.github.com.
```

### `whois` 命令

`whois` 用于查询域名的注册归属、注册商、到期时间与权威 NS 服务器（不同国家/注册局的输出格式略有差异）：

```bash
$ whois github.com
Domain Name: GITHUB.COM
Registry Domain ID: 1264983250_DOMAIN_COM-VRSN
Registrar WHOIS Server: whois.markmonitor.com
Updated Date: 2020-09-08T09:18:27Z
Creation Date: 2007-10-09T18:20:50Z
Registry Expiry Date: 2022-10-09T18:20:50Z
Registrar: MarkMonitor Inc.
...
Name Server: DNS1.P08.NSONE.NET
Name Server: DNS2.P08.NSONE.NET
Name Server: DNS3.P08.NSONE.NET
Name Server: DNS4.P08.NSONE.NET
Name Server: NS-1283.AWSDNS-32.ORG
Name Server: NS-1707.AWSDNS-21.CO.UK
Name Server: NS-421.AWSDNS-52.COM
Name Server: NS-520.AWSDNS-01.NET
```

---

## DNS 安全、隐私与高级特性

### 1. Search Domain 与 `ndots`（不是“域名劫持”！）

在企业内网或 Kubernetes 集群中，`/etc/resolv.conf` 常包含如下配置：

```text
search mydomain.com svc.cluster.local
options ndots:5
```

当用户输入一个**不带末尾根点且点号数量少于 `ndots`** 的域名（例如 `web` 或 `www.google.cn`）时，系统解析库（Stub Resolver）会先自动拼接搜索后缀去查询 `www.google.cn.mydomain.com`。这是一种**合法的本地域名补全机制**（方便内网用短主机名互访），**绝不是“域名劫持”**。但如果管理员在内网错误地配置了通配符解析（如 `*.mydomain.com`），就可能导致意外的解析结果或额外的延迟查询。

### 2. DNS 劫持 vs DNS 污染（投毒）

这是两种截然不同的网络篡改/攻击手段：

| 对比维度 | DNS 劫持（DNS Hijacking） | DNS 污染 / 投毒（DNS Poisoning / Spoofing） |
|----------|---------------------------|--------------------------------------------|
| **发生机制** | 篡改客户端 DNS 设置、hosts 文件，或在路由器/运营商网关上直接拦截 UDP 53 查询并返回伪造 IP | 旁路监听设备发现明文 DNS 请求后，抢在合法权威服务器之前**竞速伪造**一个虚假响应包回给查询者 |
| **典型特征** | 真正的 DNS 服务器根本没机会响应（或直接被替换成恶意服务器） | 合法响应其实也会稍后到达，但因为查询者的 `ID` 和端口已被率先到达的伪造包消耗，合法包会被丢弃 |
| **常见防御** | 使用可信公共 DNS、锁定路由器安全、启用加密 DNS | 启用 **DNSSEC** 验签，或使用 **DoT / DoH / DoQ** 隐藏明文 DNS 流量 |

### 3. DNSSEC 与现代加密 DNS 协议

传统 DNS 默认既**不加密**（任何人可窃听你访问了哪些域名）也**不防篡改**（无法验证答案是否来自真正的权威服务器）。现代 DNS 安全体系从两个维度解决该问题：

| 协议 / 机制 | 传输层与默认端口 | 核心作用 |
|-------------|------------------|----------|
| **DNSSEC** | 复用 UDP/TCP 53 | 通过非对称密码学为 DNS 记录建立**从根域到终端域的签名信任链**，确保数据完整性与来源真实性（**防篡改，但不加密**） |
| **DoT（DNS over TLS）** | TCP **853** | 将 DNS 报文封装在 TLS（Transport Layer Security，传输层安全协议）加密隧道中（**防窃听与旁路投毒**） |
| **DoH（DNS over HTTPS）** | TCP **443** | 将 DNS 报文封装在 HTTPS 请求中，与普通网页流量混在一起，穿透性与隐私性极强 |
| **DoQ（DNS over QUIC）** | UDP **853** | 基于 QUIC（Quick UDP Internet Connections，基于 UDP 的低延迟加密传输协议），消除 TCP 队头阻塞并支持更快的握手恢复 |

### 4. ECS（EDNS Client Subnet）

在 CDN 场景下，权威 DNS 需要根据“用户身处哪个地区/运营商”来返回最近的边缘节点 IP。但权威服务器直接看到的来源 IP 是**本地递归解析器**（例如位于新加坡的 `8.8.8.8` 节点），而不是真实用户 IP。

**ECS（EDNS Client Subnet，RFC 7871）** 允许递归解析器在向权威服务器转发查询时，通过 EDNS0 选项附带客户端 IP 的**前缀网段**（例如 IPv4 的 `/24`，隐藏具体末位主机号以兼顾隐私）。权威 DNS 据此即可完成精准的就近调度。

---

## 域名委派与注册生态

DNS 的强大在于**分级委派（Delegation）**：

- 根域（`.`）将 `.com` 委派给 `.com` 顶级域管理机构（Verisign）。
- `.com` 将 `google.com` 委派给 Google 自己管理的权威 DNS 服务器。
- 购买域名时，你打交道的是 **域名注册商（Domain Name Registrar）**，例如 Cloudflare、Namecheap、GoDaddy、阿里云万网等。绝大多数注册商同时提供免费的权威 DNS 托管服务，你只需在控制面板配置 `A`、`AAAA`、`CNAME`、`MX` 等记录即可。

正是这种“树形分层 + 逐级委派 + 多级缓存 + 任播容灾”的精妙设计，让 DNS 成为了互联网稳健运转至今的核心基础设施。
