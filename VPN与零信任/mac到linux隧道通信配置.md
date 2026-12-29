# Mac 到 Linux 的 WireGuard 隧道通信配置

本文记录在 macOS 客户端与 Linux 服务端之间，通过用户态实现 **`wireguard-go`**（由于 macOS 内核不内置 WireGuard 模块，通常采用官方 Go 语言实现的 `wireguard-go` 配合 `utun` 虚拟网卡运行）手动配置并打通 **WireGuard（一种现代、轻量、高性能的三层 VPN 隧道协议）** 隧道的完整步骤。

> **安全警示**：
> 1. 文中私钥/公钥均已替换为 `<PLACEHOLDER>` 占位符。生成或存放私钥文件与配置文件后，务必立即限制权限：`chmod 600 privatekey wg0.conf utun8.conf`，严禁其他用户读取。
> 2. **绝对不要**在包含 `privatekey`、`wg0.conf` 的敏感目录下启动 `python3 -m http.server` 做连通性测试！否则任何人一旦连上该端口，就能通过目录列表直接下载你的 WireGuard 私钥，导致整条加密隧道形同虚设。测试 HTTP 服务请切换到 `/tmp` 或新建空目录。

---

## 整体拓扑

```mermaid
flowchart LR
    subgraph MacHost["Mac 客户端"]
        Utun["utun8 虚拟接口<br/>[POINTOPOINT]<br/>虚拟 IP: 10.0.0.3/24"]
    end

    subgraph LinuxHost["Linux 服务端"]
        Wg0["wg0 虚拟接口<br/>物理 IP: 10.211.55.24<br/>虚拟 IP: 10.0.0.1/24"]
    end

    Utun <-->|"UDP 51820<br/>WireGuard 加密隧道"| Wg0
```

---

## 一、Linux 服务端手动配置

### 1. 生成密钥并严格限制权限

```bash
mkdir -p ~/wg-server && cd ~/wg-server
umask 077
wg genkey | tee privatekey | wg pubkey > publickey
ls -l privatekey   # 确认权限为 -rw------- (600)
```

### 2. 编写 `wg0.conf` 配置文件

> **语法注意**：`wg setconf` **不支持行尾 `#` 内联注释**，也不识别 `Address`、`DNS` 等 `wg-quick` 专属字段；注释必须独占一行。

```ini
[Interface]
PrivateKey = <LINUX_PRIVATE_KEY>
ListenPort = 51820

[Peer]
PublicKey = <MAC_PUBLIC_KEY>
# 仅允许 Mac 客户端的虚拟 IP 10.0.0.3 通过隧道
AllowedIPs = 10.0.0.3/32
```

收紧权限：

```bash
chmod 600 wg0.conf
```

### 3. 启动接口、加载配置并添加 IP 与路由

```bash
# 1. 启动 wireguard-go（如使用 Linux 5.6+ 内核原生模块，则改为: sudo ip link add dev wg0 type wireguard）
sudo LOG_LEVEL=debug wireguard-go -f wg0
```

在另一个终端窗口执行：

```bash
# 2. 为 wg0 绑定虚拟 IP
sudo ip addr add 10.0.0.1/24 dev wg0

# 3. 加载 WireGuard 密钥与 Peer 配置
sudo wg setconf wg0 ~/wg-server/wg0.conf

# 4. 启动网卡
sudo ip link set dev wg0 up
```

### 4. 核心原理解析：为什么 Linux 配 `/32` 曾导致不通？

很多教程会误说“Linux 端配 `10.0.0.1/32` 不通是因为和 Mac 端的 `/24` 子网掩码没对上”。**这个解释是错误的！**

- WireGuard 是纯粹的 **L3（第三层，网络层）点对点隧道**，没有广播域和 ARP（Address Resolution Protocol，地址解析协议）概念，**根本不要求两端虚拟 IP 的子网掩码一致**。
- 当你在 Linux 上配置 `10.0.0.1/24` 时，内核会自动添加一条去往 `10.0.0.0/24 dev wg0` 的直连路由，因此 Linux 知道如何把发往 `10.0.0.3` 的回包送进 `wg0`。
- 但如果你配置的是 `10.0.0.1/32`，内核**不会**自动添加去往 `10.0.0.3` 的路由；同时底层的 `wg setconf` **不像 `wg-quick` 那样**会根据 `AllowedIPs` 自动注入系统路由。结果回包找不到出口，隧道单通！
- **正确做法**：即便服务端配成 `/32`，只要手动补上对端主机路由，同样完全可以正常通信：

```bash
sudo ip addr add 10.0.0.1/32 dev wg0
sudo ip route add 10.0.0.3/32 dev wg0
```

### 5. 在安全目录启动测试 HTTP 服务

```bash
mkdir -p /tmp/wg-http-test
echo "Hello from Linux WireGuard Server!" > /tmp/wg-http-test/index.html
python3 -m http.server 8080 --bind 10.0.0.1 --directory /tmp/wg-http-test
```

---

## 二、macOS 客户端手动配置

macOS 下的虚拟隧道接口是 **`utun`**（User-space Tunnel，用户态三层隧道设备），属于 **`POINTOPOINT`（点对点）** 接口类型。执行 `ifconfig utun8 10.0.0.3 10.0.0.1 netmask 255.255.255.0` 时，macOS 内核通常只会生成一条去往对端单点 `10.0.0.1/32` 的主机路由，而不会自动生成整个 `10.0.0.0/24` 网段的路由。

### 1. 编写 `utun8.conf` 配置文件

同样注意去掉行尾注释并设置 `600` 权限：

```ini
[Interface]
PrivateKey = <MAC_PRIVATE_KEY>
ListenPort = 51820

[Peer]
PublicKey = <LINUX_PUBLIC_KEY>
# 仅允许服务端虚拟 IP 10.0.0.1 走隧道
AllowedIPs = 10.0.0.1/32
Endpoint = 10.211.55.24:51820
PersistentKeepalive = 25
```

```bash
chmod 600 utun8.conf
```

### 2. 完整启动命令链

```bash
# 1. 创建并启动用户态 utun8 接口（需保持运行，或加后台参数）
sudo wireguard-go utun8

# 2. 将 WireGuard 密钥与对端信息下发给 utun8
sudo wg setconf utun8 utun8.conf

# 3. 配置点对点地址（本地 10.0.0.3 -> 对端 10.0.0.1）并启动接口
sudo ifconfig utun8 inet 10.0.0.3 10.0.0.1 netmask 255.255.255.0 up

# 4. 显式添加网段路由（如果只访问 10.0.0.1 则已有 /32 路由；要访问整个 10.0.0.0/24 则必须显式添加）
sudo route -n add -net 10.0.0.0/24 -interface utun8
```

---

## 三、时序图：Mac 与 Linux 隧道建立及 HTTP 通信

```mermaid
sequenceDiagram
    autonumber
    participant App as Mac 浏览器 / curl
    participant MacOS as macOS 内核路由与 utun8
    participant MacWG as wireguard-go (Mac)
    participant LinWG as wireguard-go / wg0 (Linux)
    participant LinHTTP as Linux HTTP 服务 (10.0.0.1:8080)

    Note over MacWG,LinWG: 阶段一: 接口初始化与配置加载
    MacWG->>MacOS: 创建 utun8 (POINTOPOINT) 并注入 10.0.0.0/24 路由
    LinWG->>LinHTTP: 创建 wg0 (10.0.0.1/24) 并绑定 10.0.0.1:8080

    Note over MacWG,LinWG: 阶段二: WireGuard Noise 握手 (1-RTT, UDP 51820)
    MacWG->>LinWG: 发起 Handshake Initiation (加密临时公钥与时间戳)
    LinWG-->>MacWG: 返回 Handshake Response (协商会话密钥完成)

    Note over App,LinHTTP: 阶段三: HTTP 加密隧道通信
    App->>MacOS: TCP SYN 发往 10.0.0.1:8080
    MacOS->>MacWG: 命中 utun8 路由, 将明文 IP 包送入 utun8 字符设备
    Note over MacWG: 查 Cryptokey Routing (AllowedIPs) 加密并套外层 UDP 51820
    MacWG->>LinWG: 外层 UDP (目的 10.211.55.24:51820, 内层加密 TCP SYN)
    Note over LinWG: 解密并通过源 IP 校验 (10.0.0.3 命中 AllowedIPs)
    LinWG->>LinHTTP: 还原明文 IP 包递交 wg0 -> 10.0.0.1:8080
    LinHTTP-->>LinWG: 返回 HTTP 200 OK ("Hello from Linux WireGuard Server!")
    LinWG-->>MacWG: 查路由命中 wg0 -> 加密并原路返回 UDP
    MacWG-->>MacOS: 解密还原明文包写入 utun8
    MacOS-->>App: 收到 HTTP 200 OK 响应内容
```

---

## 四、`wg setconf` 与 `wg-quick` 对比

| 对比项 | `wg setconf`（底层工具） | `wg-quick`（高层封装脚本） |
| :--- | :--- | :--- |
| **配置文件字段** | 仅支持 `PrivateKey`、`ListenPort`、`PublicKey`、`AllowedIPs`、`Endpoint` 等纯 WireGuard 参数 | 额外支持 `Address`、`DNS`、`MTU`、`PreUp`/`PostUp`、`Table` |
| **自动配 IP 与路由** | **否**（必须手动 `ip addr` / `ifconfig` / `ip route` / `route add`） | **是**（根据 `Address` 配 IP，并根据 `AllowedIPs` 自动注入系统路由） |
| **适用场景** | 容器、嵌入式设备、排查底层原理、精细定制路由策略 | 日常桌面端与服务器快速部署 |

---

## 五、连通性与状态验证

### 1. 查看 WireGuard 握手与流量统计（两端通用）

```bash
sudo wg show
```

重点关注以下输出项：
- `latest handshake`：若显示具体秒数/分钟数（如 `12 seconds ago`），说明加密握手已成功。
- `transfer`：`received` 和 `sent` 均大于 `0 B`，说明双向数据正在流动。

### 2. 检查系统路由表

```bash
# macOS 查看路由表（确认 10.0.0.1 或 10.0.0.0/24 指向 utun8）
netstat -rn -f inet | grep 10.0.0

# Linux 查看路由表（确认 10.0.0.0/24 或 10.0.0.3/32 指向 wg0）
ip route show dev wg0
```

### 3. 测试 HTTP 响应

```bash
curl -v http://10.0.0.1:8080/
```

预期返回 `HTTP/1.0 200 OK` 及正文 `Hello from Linux WireGuard Server!`，且不会暴露任何私钥或配置文件。
