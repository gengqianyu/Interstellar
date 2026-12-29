# TUN 虚拟网卡与内核数据交互过程

## 1. 先分清两种 WireGuard 实现架构

在分析数据包如何在用户态、虚拟网卡和内核之间流转之前，必须先区分两种截然不同的实现形态——它们的**跨态拷贝开销**完全不同：

| 对比维度 | 用户态 VPN（如 `wireguard-go`、OpenVPN） | Linux 5.6+ 原生内核态 WireGuard |
| :--- | :--- | :--- |
| **接口类型** | Linux 为 `/dev/net/tun` 字符设备（常见接口名 `tun0` / `utunX`）；macOS 为 `utun`（`PF_SYSTEM` 控制套接字） | Linux 原生虚拟网卡驱动（`ip link add wg0 type wireguard`），**不经过 `/dev/net/tun`** |
| **加解密位置** | 用户态进程空间 | Linux 内核空间（内核模块直接处理） |
| **内存跨态拷贝** | **有**：明文 IP 包需在「内核 ↔ 用户态」之间拷贝，密文 UDP 包还需经系统调用再次跨越边界 | **无跨态拷贝**：收发包全程在内核 `sk_buff`（Socket Buffer，内核网络数据包缓冲区）中完成，性能更高、延迟更低 |
| **UDP 封装方式** | 用户态通过普通 UDP Socket（套接字，应用与传输层通信的端点）调用 `sendto()` / `recvmsg()` 交给内核传输层 | 内核直接调用内核态 UDP 隧道接口（UDP Tunnel API） |
| **典型场景** | macOS、Windows（Wintun）、iOS/Android、无内核模块权限的 Linux 容器或 Tailscale/NetBird 等组网客户端 | 现代 Linux 服务器、路由网关、高性能 WireGuard 节点 |

> [!IMPORTANT]
> 下文第 2、3 节以**用户态 VPN（通过 TUN 设备工作）**为例讲解跨态交互全链路；第 4 节补充 Linux 原生内核态的差异。

---

## 2. 出站过程：本地应用发包到公网（用户态 VPN）

假设本机应用访问对端 VPN（Virtual Private Network，虚拟专用网络，通过加密隧道在公网之上构建私密网络）内网地址（如 `10.0.0.3`）：

1. **应用产生明文数据**：本地应用调用 Socket 接口（如 `send()` / `write()`）发送业务数据。
2. **内核构建原始 IP 包与路由查找**：内核网络栈封装 TCP/UDP 头，并在路由查找阶段匹配到指向 TUN 接口（如 `tun0` / `utun3`）的路由，于是以该 TUN 接口的 IP 为源地址构造明文 IP（Internet Protocol，网际协议，负责寻址与路由转发的网络层协议）数据包。
3. **跨态读取明文包**：内核将明文 IP 包放入 TUN 队列；用户态 WireGuard 进程调用 `read()`（Linux 读取 `/dev/net/tun` 文件描述符，或 macOS 读取 `utun` 套接字）把明文包**拷贝到用户空间**。
4. **用户态加密并添加 WireGuard 头**：用户态程序按 `AllowedIPs` 查出目标 Peer（对端节点），使用会话密钥执行 ChaCha20-Poly1305 AEAD（Authenticated Encryption with Associated Data，带关联数据的认证加密，同时保证数据机密性与完整性）加密，并在密文前拼装 WireGuard `Transport Data` 报头（含 `Type`、`Receiver Index`、`Counter`），密文末尾附带 16 字节 Poly1305 认证标签。
5. **交给内核传输层添加 UDP 头**：用户态程序调用 `sendto()` 等系统调用，**仅将 WireGuard 报文载荷**发送给已绑定在物理网络栈上的 UDP Socket。**注意：外层 UDP（User Datagram Protocol，用户数据报协议，无连接、低开销的传输层协议）头部是由 Linux/macOS 内核传输层自动添加的，而不是用户态程序手动拼装。**
6. **内核添加外层 IP 头并经物理网卡发出**：内核再次查询路由表，匹配到物理网卡（如 `eth0` / `en0`），为 UDP 包添加外层 IP 头。此时外层源 IP 是**本机物理网卡的内网 IP**（如 `192.168.1.10` 或 `10.248.10.1`），目的 IP 是对端公网 Endpoint IP；若本机位于家庭/企业路由器后，数据包要等经过上级 NAT（Network Address Translation，网络地址转换，在路由器上改写私有 IP/端口与公网 IP/端口的映射机制）网关后，源 IP 才会变成公网 IP。

---

## 3. 入站过程：从公网接收数据到本地应用（用户态 VPN）

1. **物理网卡接收外层 UDP 包**：物理网卡收到发往本机 UDP 监听端口（默认 `51820`）的数据报，经驱动上送内核网络栈。
2. **内核剥离外层头并交付用户态**：内核解析外层 IP 头和 UDP 头（此时看到的外层目的 IP 仍是本机物理网卡内网 IP，已被上级 NAT 还原），命中 WireGuard 的监听 Socket，将数据部分通过 `recvfrom()` / `recvmsg()` 拷贝到用户态 WireGuard 进程。
3. **用户态解密与校验**：WireGuard 使用对应会话密钥验证 16 字节 Poly1305 标签、检查防重放计数器（`Counter`），解密还原出原始明文 IP 包，并执行源 IP 的 `AllowedIPs` 校验（确认该源 IP 确实归属于此 Peer）。
4. **跨态写回 TUN 设备**：用户态程序调用 `write()` 把解密后的明文 IP 包写回 TUN 接口（macOS `utun` 需在包前附带 4 字节协议族头，Linux 开启 `IFF_NO_PI` 后直接写裸 IP 包）。
5. **内核本地递交（Local Delivery）**：内核将从 TUN 读入的包视同真实网卡收到的入站包，经 `PREROUTING` 钩子和路由查找后，若目的 IP 属于本机，则走 **`INPUT` 链（本地递交，Local Delivery）**，剥离 IP/传输层头后放入目标应用的 Socket 接收缓冲队列；**这不是“转发（Forwarding）”**（只有目的 IP 不属于本机、需经其他网卡送出时，才会进入 `FORWARD` 转发流程）。

---

## 4. 全链路时序图（用户态 VPN 基于 TUN）

```mermaid
sequenceDiagram
    autonumber
    participant App as 本地应用
    participant Kernel as 内核网络栈(L3/L4/路由)
    participant TUN as TUN虚拟设备(tun0/utun)
    participant WG as 用户态VPN进程(wireguard-go)
    participant NIC as 物理网卡(eth0/en0)
    participant Net as 上级NAT与公网

    Note over App,Net: 出站方向：本地明文 IP → 跨态拷贝 → 加密 → 内核封装 UDP/IP
    App->>Kernel: 1. send()/write() 发送业务数据至 10.0.0.3
    Kernel->>Kernel: 2. 路由查找命中 tun0，以 10.0.0.2 为源 IP 构建明文 IP 包
    Kernel->>TUN: 3. 写入 TUN 设备队列
    TUN->>WG: 4. read(tun_fd) 内核→用户态拷贝明文 IP 包
    WG->>WG: 5. 查 AllowedIPs，ChaCha20-Poly1305 加密并加 WG 报头/16B Tag
    WG->>Kernel: 6. sendto(udp_fd) 仅交付 WG 载荷给 UDP Socket
    Kernel->>Kernel: 7. 传输层加 UDP 头，路由查 eth0，加外层内网 IP 头
    Kernel->>NIC: 8. 封装以太网帧并发送
    NIC->>Net: 9. 经上级 NAT 网关将外层源 IP 转为公网 IP 后发往对端

    Note over App,Net: 入站方向：外层 UDP → 跨态拷贝 → 解密校验 → 本地递交(INPUT)
    Net->>NIC: 10. 公网发来 UDP 密文包(经 NAT 映射至本机内网 IP:51820)
    NIC->>Kernel: 11. 驱动收帧并剥离 L2/IP/UDP 头，匹配 UDP 监听 Socket
    Kernel->>WG: 12. recvmsg(udp_fd) 内核→用户态拷贝 WG 密文载荷
    WG->>WG: 13. 验签解密，防重放检查，校验源 IP 属于该 Peer 的 AllowedIPs
    WG->>TUN: 14. write(tun_fd) 用户态→内核拷贝明文 IP 包
    TUN->>Kernel: 15. PREROUTING 与路由查找确认目的 IP 为本机
    Kernel->>App: 16. Local Delivery(INPUT 链) 交付至目标应用 Socket 队列
```

> [!TIP]
> 在 **Linux 5.6+ 原生内核态 WireGuard**（`type wireguard`）中，上述第 3~6 步和第 12~14 步的**用户态跨态拷贝全部不存在**：明文包进入 `wg0` 的 `ndo_start_xmit()` 驱动回调后，内核原地加密并调用 UDP Tunnel API 发出；收到 UDP 密文后由内核回调函数原地解密并调用 `netif_rx()` 送回协议栈。

---

## 5. TUN（L3）vs TAP（L2）对比

| 对比项 | TUN（Network Tunnel，三层隧道） | TAP（Network Tap，二层虚拟网卡） |
| :--- | :--- | :--- |
| **OSI 工作层** | **L3 网络层（IP 层）** | **L2 数据链路层（以太网层）** |
| **传输单元** | 裸 IP 数据包（IPv4 / IPv6） | 完整以太网帧（含 MAC 头，如 ARP、广播、VLAN） |
| **包头开销** | 更小（无 14 字节以太网头） | 更大（多出至少 14 字节以太网头） |
| **广播 / ARP 支持** | 不支持（点对点/路由模式） | 支持（可做二层桥接 Bridge） |
| **典型协议/场景** | WireGuard、Tailscale、OpenVPN `dev tun` | OpenVPN `dev tap`、虚拟机网桥（QEMU/KVM）、二层组网 |

---

## 6. 跨平台 TUN 创建机制：Linux vs macOS

1. **Linux（`/dev/net/tun` + `TUNSETIFF`）**
   - 用户态程序调用 `open("/dev/net/tun", O_RDWR)` 打开字符设备，获得文件描述符（FD，File Descriptor，操作系统用于标识已打开文件或套接字的整数句柄）。
   - 构造 `struct ifreq` 结构体，将 `ifr_flags` 设为 `IFF_TUN | IFF_NO_PI`（`IFF_TUN` 表示三层 IP 设备，`IFF_NO_PI` 表示不附加 4 字节 Packet Info 头，直接读写裸 IP 包）。
   - 调用 `ioctl(fd, TUNSETIFF, &ifr)`（Input/Output Control，设备输入输出控制接口），内核即创建名为 `tun0`（或指定名称）的网络接口并与该 `fd` 绑定。
2. **macOS（`PF_SYSTEM` + `utun` 控制套接字）**
   - macOS **不存在 `/dev/utunX` 字符设备文件**。
   - 用户态程序需创建 `socket(PF_SYSTEM, SOCK_DGRAM, SYSPROTO_CONTROL)` 系统控制套接字，通过 `ioctl(fd, CTLIOCGINFO, &ctlInfo)` 查询内核控制名称 `com.apple.net.utun_control` 的动态 ID。
   - 再调用 `connect(fd, (struct sockaddr *)&sc, sizeof(sc))` 连接该控制套接字（`sc_unit = 0` 时由内核自动分配如 `utun3` 的接口编号），之后通过该 Socket 读写数据。
   - macOS 的 `utun` 协议规定：每次读写的数据包开头**必须带有 4 字节大端序协议族头**（`AF_INET = 2` 表示 IPv4，`AF_INET6 = 30` 表示 IPv6）。

---

## 7. 为什么 WireGuard 默认 MTU 是 1420？

MTU（Maximum Transmission Unit，最大传输单元，指链路层单帧能承载的最大网络层数据包大小，标准以太网通常为 1500 字节）决定了内层 IP 包能装多大而不触发分片。

WireGuard 隧道每一层封装的固定开销如下：

| 封装层 | IPv4 外层承载 | IPv6 外层承载 |
| :--- | :---: | :---: |
| 外层 IP 头部 | 20 字节 | 40 字节 |
| 外层 UDP 头部 | 8 字节 | 8 字节 |
| WireGuard Transport Data 报头（Type/Reserved/Index/Counter） | 16 字节 | 16 字节 |
| Poly1305 AEAD 认证标签（Tag） | 16 字节 | 16 字节 |
| **总固定开销** | **60 字节** | **80 字节** |
| **1500 减去开销后的安全内层 MTU** | **1440 字节** | **1420 字节** |

为了在同一个 `wg0` 接口上同时兼容 IPv4 与 IPv6 外层传输、避免路径分片导致丢包或性能下降，WireGuard 默认取两者中的较小值 **`MTU = 1420`**（若底层链路为 PPPoE 且外层 MTU 只有 1492，则需相应下调至 `1412` 或更低）。

---

## 8. 核心结论

- **TUN 是“用户态 ↔ 内核态”的 IP 管道**：它只服务于用户态 VPN 程序；Linux 原生内核态 WireGuard 直接作为网卡驱动运行在内核中，没有跨态拷贝。
- **分工清晰**：用户态只负责加解密与源 IP 校验；**外层 UDP 头由内核传输层添加**，**外层 IP 头是本机物理网卡内网 IP（过上级 NAT 后才变公网 IP）**。
- **入站归属分明**：解密写回 TUN 的包若目标是本机应用，走的是**本地递交（`INPUT`）**，只有去往其他网络的包才走**转发（`FORWARD`）**。
- **物理网卡是最终载体**：所有虚拟网卡的流量最终仍须通过物理网卡封装链路层帧发往真实网络。
