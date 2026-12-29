# Interstellar

> *"We've always defined ourselves by the ability to overcome the impossible."*
> — Cooper, Interstellar

深入网络世界的探索之旅 —— 面向软件开发人员的计算机网络协议栈教程。

---

## 项目简介

Interstellar 系统性地覆盖从物理层到应用层的完整网络协议栈知识体系，同时深入 VPN/SDP/零信任等现代网络安全架构。所有文档均按协议层组织，便于按图索骥、逐层深入。

## 知识图谱

```mermaid
flowchart TB
    subgraph Stack["TCP/IP 网络协议栈知识体系"]
        L7["L7 应用层<br/>HTTP / DHCP / DNS / CORS / SSH / AAA / RPC"]
        L4["L4 传输层<br/>TCP / UDP / Socket / 长连接"]
        L3["L3 网络层<br/>IPv4 / IPv6 / ARP / ICMP / NAT / MTU / TOS"]
        L2["L2 数据链路层<br/>Ethernet / VLAN / Hub / Switch / PPPoE"]
        L7 -->|"封装/承载"| L4
        L4 -->|"封装/承载"| L3
        L3 -->|"封装/承载"| L2
    end

    subgraph Security["跨层网络安全与现代组网架构"]
        ZTA["VPN 与零信任架构<br/>WireGuard / IPSec / SDP / ZTA / NetBird"]
    end

    L2 -->|"安全隧道 / 零信任赋能"| ZTA
```

## 目录结构

```text
Interstellar/
├── L2-数据链路层/          以太网帧格式、MAC地址、VLAN、Hub/Switch、网桥、PPPoE
│   ├── Ethernet.md
│   ├── Hub和Switch工作原理.md
│   ├── VLAN.md
│   ├── PPPOE.md
│   └── 网桥.md
│
├── L3-网络层/              IP编址、子网化、路由、地址解析、地址转换、MTU、TOS/TSO
│   ├── IPV4.md
│   ├── IPV6.md
│   ├── ARP和ICMP.md
│   ├── ip-route.md
│   ├── NAT和PAT.md
│   ├── MTU.md
│   ├── TOS.md
│   ├── Loopback.md
│   └── Linux 网络设备驱动程序体系结构.jpg
│
├── L4-传输层/              TCP/UDP协议、三次握手、四次挥手、Socket、长连接
│   ├── TCP.md
│   ├── Socket.md
│   ├── LongLink.md
│   ├── TCP-IP.gif
│   └── TCP有限状态机.png
│
├── L7-应用层/              HTTP、DNS、DHCP、SSH/TLS、CORS、CURL、RPC、AAA
│   ├── HTTP.md
│   ├── DNS.md
│   ├── DHCP.md
│   ├── Telent-SSH.md
│   ├── CORS跨站资源共享.md
│   ├── Curl.md
│   ├── RPC.md
│   ├── AAA.md
│   └── tls通信.gif
│
├── 综合/                   OSI模型、端到端封装、WAN/LAN、Linux内核网络协议栈
│   ├── OSI七层模型.md
│   ├── HTTP数据包封装过程和分工.md
│   ├── WAN和LAN.md
│   ├── Linux-skb-生命周期.md
│   ├── Linux-网络协议栈-input.md
│   ├── Linux-网络协议栈-output.md
│   ├── Linux-网络协议栈-零拷贝.md
│   ├── TCP-IP.gif
│   └── Linux 网络设备驱动程序体系结构.jpg
│
├── WireGuard/              WireGuard 封包与转发全链路专题
│   ├── wireguard_packet_flow.md
│   └── wireguard_receive_forward_flow.md
│
├── VPN与零信任/            WireGuard、IPSec、SDP、ZTA、NetBird、Tailscale
│   ├── WireGuard三个阶段.md
│   ├── wireguard-启动隐蔽操作.md
│   ├── wireguard-封包解包流程.md
│   ├── iptables-rule.md
│   ├── mac到linux隧道通信配置.md
│   ├── tun与内核数据交互过程.md
│   ├── IPSecVPN.md
│   ├── SDP软件定义边界.md
│   ├── ZTA零信任架构.md
│   ├── 控制服务器启动流程.md
│   ├── netbird/
│   │   ├── P2P连接建立.md
│   │   ├── 客户端注册流程.md
│   │   └── 认证流程.md
│   └── (13 张架构图)
│
├── tailscale/              早期调用链草稿（已勘误并整合至 VPN与零信任/控制服务器启动流程.md）
│   └── 控制服务器启动流程
│
└── nc_netcat_macos.md      macOS 下 netcat（nc）实战排障指南
```

## 文档清单

### L2 数据链路层

| 文档 | 核心内容 |
|------|---------|
| [Ethernet.md](L2-数据链路层/Ethernet.md) | IEEE 802.3 标准、Ethernet_II 与 802.3 帧格式对比、MAC 地址结构、单播/广播/组播帧识别 |
| [Hub和Switch工作原理.md](L2-数据链路层/Hub和Switch工作原理.md) | 三层园区架构、拓扑分类、Hub 共享带宽与 CSMA/CD、Switch MAC 自学习与转发模式、bit/Byte 换算 |
| [VLAN.md](L2-数据链路层/VLAN.md) | VLAN 技术、Access/Trunk/Hybrid 接口、802.1Q 标签结构、Default/Native VLAN、SVI、VxLAN |
| [PPPOE.md](L2-数据链路层/PPPOE.md) | PPP 五态与三阶段（LCP/PAP/CHAP/NCP）、PPPoE 发现（PADI/PADO/PADR/PADS）与会话封装、MTU 1492 |
| [网桥.md](L2-数据链路层/网桥.md) | 透明网桥自学习/过滤/转发/泛洪、Hub → Bridge → Switch → Router 演进、Linux 软件网桥与 Docker `docker0` |

### L3 网络层

| 文档 | 核心内容 |
|------|---------|
| [IPV4.md](L3-网络层/IPV4.md) | IPv4 20B 报头、分片与 PMTUD、GRE over IPSec、地址分类、公/私网与保留地址、VLSM、CIDR 与路由汇总 |
| [IPV6.md](L3-网络层/IPV6.md) | IPv6 地址格式与分类（GUA/ULA/LLA）、组播/任播、EUI-64 与隐私扩展、NDP/DAD/RDNSS、SLAAC、DHCPv6、扩展报头 |
| [ARP和ICMP.md](L3-网络层/ARP和ICMP.md) | ARP 地址解析、同网段/跨网段 ARP、Proxy ARP、免费 ARP（Probe/Announcement）、ICMP、ping/traceroute |
| [ip-route.md](L3-网络层/ip-route.md) | RIB 与 FIB、LPM/AD/Metric、Linux 多路由表与 `ip route` 字段、策略路由 `ip rule`、`rp_filter` 与持久化 |
| [NAT和PAT.md](L3-网络层/NAT和PAT.md) | IPv4 枯竭、静态/动态 NAT、PAT/NAPT（按目的端口还原）、Easy IP、SNAT/DNAT、四大 NAT 类型与打洞、CGNAT |
| [MTU.md](L3-网络层/MTU.md) | L2 最大帧长 vs L3 MTU、MSS 双向协商/Clamping、PPPoE/隧道开销、PMTUD 黑洞、巨型帧（9000B） |
| [TOS.md](L3-网络层/TOS.md) | IPv4 TOS/DSCP/ECN 辨析与 QoS 原理；原 TSO（TCP 分段卸载）纠偏、GSO/GRO/LRO 对比与 `ethtool` |
| [Loopback.md](L3-网络层/Loopback.md) | 回环网段 `127.0.0.0/8` 与 `::1/128`、内核 `lo` 机制、`/etc/hosts` + Nginx 虚拟主机、`0.0.0.0` vs `127.0.0.1`、路由器 Loopback0 |

### L4 传输层

| 文档 | 核心内容 |
|------|---------|
| [TCP.md](L4-传输层/TCP.md) | TCP/UDP 报头、字节序号、三次握手/四次挥手、滑动窗口与拥塞控制、SYN Cookies、Keepalive 辨析、UDP SPA |
| [Socket.md](L4-传输层/Socket.md) | Socket 本质、`socket()` 参数（`AF_*`/`PF_*`/`SOCK_*`）、TCP/UDP 生命周期、粘包拆包、I/O 多路复用 |
| [LongLink.md](L4-传输层/LongLink.md) | TCP Keepalive vs HTTP Keep-Alive vs 应用层心跳、HTTP/1.0→3 复用演进、TFO、NAT 保活与连接池 |

### L7 应用层

| 文档 | 核心内容 |
|------|---------|
| [HTTP.md](L7-应用层/HTTP.md) | 方法安全性/幂等性、请求/响应头、`Transfer-Encoding: chunked`、强/协商缓存、状态码（401 vs 403）、Cookie/Session/JWT、HTTP/1→3 |
| [DNS.md](L7-应用层/DNS.md) | DNS 报头（AD/CD/EDNS0）、UDP 512B/TCP 53、递归与迭代查询、13 组根与 Anycast、记录类型、DNSSEC/DoT/DoH |
| [DHCP.md](L7-应用层/DHCP.md) | DHCPv4 DORA 与 ARP Probe、T1/T2 续约与主动释放、DHCP Relay/Snooping、DHCPv6（SARR 与 SLAAC+无状态） |
| [Telent-SSH.md](L7-应用层/Telent-SSH.md) | Telnet 与 MITM、SSH 三层架构/ECDH/公钥免密、密码学三剑客、PKI/CA 证书链、TLS 1.2（ECDHE）vs TLS 1.3（文件名保留原拼写） |
| [CORS跨站资源共享.md](L7-应用层/CORS跨站资源共享.md) | 同源 vs 同站（Origin vs Site）、XSS/CSRF 对比、简单/预检请求、Fetch 标准白名单、`withCredentials`、`Vary: Origin` 与安全隐患 |
| [Curl.md](L7-应用层/Curl.md) | curl 常用与高频工程参数、Range 分片、断点续传、Cookie Jar、`--json`/`--fail-with-body`/`-sS`、`-w` 耗时排障 |
| [RPC.md](L7-应用层/RPC.md) | RPC 架构（IDL/Stub/Skeleton）、TCP 粘包与自定义协议帧、Protobuf、多路复用、服务治理与主流框架对比 |
| [AAA.md](L7-应用层/AAA.md) | 认证/授权/计费框架、RADIUS（UDP 1812/1813/CoA）vs TACACS+/HWTACACS（TCP 49）vs Diameter、RadSec 与 AAA 域 |

### 综合与 Linux 内核网络协议栈

| 文档 | 核心内容 |
|------|---------|
| [OSI七层模型.md](综合/OSI七层模型.md) | OSI 七层 vs TCP/IP 四层/五层、PDU vs SDU、端口分段、跨网段逐跳 MAC/IP 变化、广播域与冲突域 |
| [HTTP数据包封装过程和分工.md](综合/HTTP数据包封装过程和分工.md) | 用户态/内核态（协议栈与邻居子系统）/网卡驱动/硬件分工，端到端封装与解封装全流程 |
| [WAN和LAN.md](综合/WAN和LAN.md) | PAN/LAN/WLAN/MAN/WAN 对比、家用路由器架构、RFC 1918 私网与 CGNAT、光猫桥接/路由、双路由级联 |
| [Linux-skb-生命周期.md](综合/Linux-skb-生命周期.md) | `sk_buff` 四指针内存布局、Ingress/Egress 生命周期、DMA 预分配与 XDP、`kfree_skb` vs `consume_skb`、克隆与拷贝 |
| [Linux-网络协议栈-input.md](综合/Linux-网络协议栈-input.md) | RingBuffer/DMA/硬中断/NAPI/`ksoftirqd`、GRO、`ptype_all/base`、Netfilter Hook、`ip_forward` 与 `epoll` 唤醒 |
| [Linux-网络协议栈-output.md](综合/Linux-网络协议栈-output.md) | `tcp_sendmsg`/`skb_clone`、IP 头构建与 `LOCAL_OUT`/`POST_ROUTING`、GSO vs TSO、TC/QDisc、Tx 与 ACK 双阶段释放 |
| [Linux-网络协议栈-零拷贝.md](综合/Linux-网络协议栈-零拷贝.md) | 6 种传输方式（`read+write`/`mmap`/`sendfile`/SG-DMA/`splice`/`MSG_ZEROCOPY`）拷贝与切换次数精算对比 |

### VPN、WireGuard 与零信任

| 文档 | 核心内容 |
|------|---------|
| [WireGuard三个阶段.md](VPN与零信任/WireGuard三个阶段.md) | 配置准备、`Noise_IKpsk2` 1-RTT 握手（Type 1/2/3/4）与活跃期 Rekey、数据流转三模块 |
| [wireguard-启动隐蔽操作.md](VPN与零信任/wireguard-启动隐蔽操作.md) | `wg` vs `wg-quick` 职责、AllowedIPs 双向约束、路由注入与 Fwmark 策略路由防环路 |
| [wireguard-封包解包流程.md](VPN与零信任/wireguard-封包解包流程.md) | WireGuard L3 封包/解包、内层源 IP 选择时机与例外、PE 侧 Cryptokey Routing 与 SNAT 往返闭环 |
| [WireGuard/wireguard_packet_flow.md](WireGuard/wireguard_packet_flow.md) | 出站封装、懒加载握手队列（Staged Queue）、macOS `IP_BOUND_IF`/`utun`、MTU 1420 与漫游 |
| [WireGuard/wireguard_receive_forward_flow.md](WireGuard/wireguard_receive_forward_flow.md) | 入站解密校验、Linux 转发与 Netfilter 真实顺序、`rp_filter` 排障与公网回程闭环 |
| [iptables-rule.md](VPN与零信任/iptables-rule.md) | NAT 节点四表五链规则、`conntrack` 逆向还原机制与 WireGuard UDP 转发实战（已脱敏） |
| [mac到linux隧道通信配置.md](VPN与零信任/mac到linux隧道通信配置.md) | macOS `utun` + `wireguard-go` 与 Linux `wg0` 完整配置、掩码/路由原理解析与验证（已脱敏） |
| [tun与内核数据交互过程.md](VPN与零信任/tun与内核数据交互过程.md) | TUN vs TAP、用户态 VPN 跨态拷贝 vs Linux 内核态原生 WireGuard、MTU 1420 依据 |
| [IPSecVPN.md](VPN与零信任/IPSecVPN.md) | AH/ESP/IKEv1 vs IKEv2、单向 SA 与 SPD/SAD、NAT-T（UDP 4500）、传输/隧道模式、GRE over IPSec |
| [SDP软件定义边界.md](VPN与零信任/SDP软件定义边界.md) | SDP 架构与部署模型、SPA 单包授权底层实现、mTLS 双向认证与 TLS 降级防护 |
| [ZTA零信任架构.md](VPN与零信任/ZTA零信任架构.md) | NIST SP 800-207 零信任原则、PDP（PE/PA）与 PEP、外围数据源、信任算法与四种部署模式 |
| [控制服务器启动流程.md](VPN与零信任/控制服务器启动流程.md) | 勘误澄清 `tailscale web` 本地管理端 vs Control Server/Headscale/`tailscaled` 三大组件（草稿见 [tailscale/控制服务器启动流程](tailscale/控制服务器启动流程)） |
| [netbird/](VPN与零信任/netbird/) | Management + Signal + ICE（STUN/TURN/Relay）P2P 建连、`GetServerKey`/Login/Sync 注册、OIDC PKCE 与 JWKS 认证 |

### 网络调试工具

| 文档 | 核心内容 |
|------|---------|
| [nc_netcat_macos.md](nc_netcat_macos.md) | macOS Apple OpenBSD 版 `nc` 用法、`-zv` 与 `-ulk` 陷阱、UTF-8 `Content-Length`、TCP 半关闭与 UDP 探测 |

## License

MIT License. 转载请注明出处。
