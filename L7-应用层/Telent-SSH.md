# Telnet 与 SSH（含密码学基础、CA 证书与 SSL/TLS/HTTPS 详解）

> **文件名说明**：本文件保留历史文件名 `Telent-SSH.md` 以免破坏外部链接，协议正确拼写为 **Telnet**。

---

## 一、网络设备的本地登录与远程登录

管理一台路由器、交换机或 Linux 服务器，登录行为称为 **Login**，通常分为**本地登录**和**远程登录**两种。

### 1. 本地登录（Console 口）

通过一根 **Console（控制台）线缆**（常见接口为 RJ45、DB9 或 USB 转串口）将笔记本与网络设备的 Console 口直连，再使用 SecureCRT、Xshell、PuTTY 等终端软件接入。出厂初始化时 Console 口通常无需网络连通性，适合设备初次开局配置或网络故障抢修。

### 2. 远程登录与 Telnet

**Telnet** 是一种古老的应用层终端仿真协议，基于 **TCP（Transmission Control Protocol，传输控制协议）23 端口**，通过网络提供双向的命令行字符交互。

远程登录的前提是：

- 网管 PC 与被管设备之间**网络连通**（可通过 `ping` 验证）；
- 设备开启了 **VTY（Virtual Teletype Terminal，虚拟终端，例如 `0 4` 共 5 个并发远程会话）** 与登录认证（本地账号密码或 **AAA（Authentication, Authorization, Accounting，认证、授权与计费）** 服务器，如 RADIUS / TACACS+ / Cisco ISE）；
- **注意配置持久化**：网络设备当前生效的配置保存在内存（RAM / Running-config）中，修改后**必须手动保存到 NVRAM / Flash**（如 Cisco 执行 `write memory`，华为执行 `save`），否则断电重启后全部丢失！
- **权限分级对比（常见混淆澄清）**：
  - **Cisco IOS**：权限分为 **0–15 级**（`1` 为普通查看级，`15` 为最高特权级，可通过命令授权实现类似 RBAC 的角色隔离，如网络组与存储组各自管理对应命令）。
  - **华为 VRP**：经典用户级别为 **0–3 级**（`0` 参观、`1` 监控、`2` 配置、`3` 管理），启用精细分级模式后同样可扩展为 **0–15 级**。

### 3. Telnet 的致命缺陷：明文传输与 MITM 攻击

**Telnet 没有任何加密保护**，敲入的用户名、密码和每一条命令都以**明文**在网络上裸奔。攻击者只要实施 **MITM（Man-in-the-Middle，中间人攻击，例如通过 ARP 欺骗劫持流量）**，就能偷窥甚至篡改所有指令。

> **安全铁律**：**Telnet 早已被淘汰，严禁用于生产环境的远程登录**（现代最多仅用 `telnet <IP> <端口>` 临时探测 TCP 端口是否可达，更推荐 `nc -zv`）。

#### Telnet 明文 MITM 攻击时序图

```mermaid
sequenceDiagram
    autonumber
    participant PC as 网管 PC (Telnet 客户端)
    participant Attacker as 攻击者 (中间人主机)
    participant Router as 路由器 (TCP 23)

    Note over PC,Router: 攻击者通过 ARP 欺骗或路由劫持置身通信路径中间
    PC->>Attacker: 明文请求登录 (TCP 23)
    Attacker->>Router: 原样转发登录请求
    Router-->>Attacker: 返回提示 "Username:"
    Attacker-->>PC: 原样转发 "Username:"

    PC->>Attacker: 发送明文用户名 "admin"
    Note over Attacker: 直接记录账号 admin
    Attacker->>Router: 转发 "admin"

    Router-->>Attacker: 返回提示 "Password:"
    Attacker-->>PC: 转发 "Password:"

    PC->>Attacker: 发送明文密码 "Secret123!"
    Note over Attacker: 直接窃取密码 Secret123! (甚至可篡改后续命令)
    Attacker->>Router: 转发 "Secret123!"
    Router-->>Attacker: 登录成功，返回命令提示符
    Attacker-->>PC: 转发提示符 (双方毫无察觉)
```

---

## 二、密码学三剑客：现代安全通信的基石

在理解 SSH 与 TLS 之前，必须先厘清密码学的三类核心工具。

| 类别 | 代表算法 | 密钥特点 | 核心作用 | 优缺点 |
|------|----------|----------|----------|--------|
| **对称加密** | **AES-GCM**、**ChaCha20-Poly1305**（*DES 仅 56 位密钥，已彻底淘汰*） | 加密与解密使用**同一把密钥** | 高速加密大量业务数据 | **优点**：速度极快、密文紧凑。<br>**缺点**：密钥分发与管理困难（团队人员变动需重新分发） |
| **非对称加密 / 数字签名** | **RSA**、**ECDH / ECDSA**、**Ed25519** | **一对密钥**：公钥（公开）+ 私钥（严格保密） | 身份认证、数字签名、密钥协商 | **优点**：无需事先共享秘密。<br>**缺点**：计算开销大，不适合直接加密大流量 |
| **哈希（摘要）与 MAC** | **SHA-256**、**SHA-384**、**HMAC** | 单向不可逆，无密钥（HMAC 带共享密钥） | 数据完整性校验、防篡改 | 计算极快，输入改动 1 bit 输出雪崩变化 |

### 关键概念纠偏

1. **私钥并非“自己都不能看”**：私钥文件所有者完全可以管理或查看自己的私钥，但必须在操作系统中严格限制权限（Linux 下 SSH 私钥通常设为 **`600`**，即仅属主可读写），**核心原则是绝不泄露给任何第三方或上传至代码仓库**。
2. **AEAD（Authenticated Encryption with Associated Data，带关联数据的认证加密）**：现代协议（TLS 1.3、SSH）推荐 `AES-GCM` 或 `ChaCha20-Poly1305`，它们把**加密（保密性）**和**认证标签（防篡改完整性）**融为一体，远优于老旧的 `CBC + HMAC`。
3. **数字签名的准确表述**：数字签名不是对整份大文件做加密，而是**先对消息计算哈希摘要，再用私钥对该摘要生成签名**。此外，“私钥加密、公钥解密”这种通俗说法**只勉强适用于教科书式 RSA**，**不适用于 ECC / ECDSA / Ed25519** 等现代算法。更严谨的通用模型是：
   - **签名**：`signature = Sign(private_key, hash(data))`
   - **验签**：`Verify(public_key, hash(data), signature) → true / false`

---

## 三、SSH 安全外壳协议

**SSH（Secure Shell，安全外壳协议）** 是运行在 **TCP 22 端口**之上的应用层安全协议，通过加密通道彻底取代明文 Telnet，广泛用于远程登录、文件传输（`scp`、`sftp`、`rsync`）与端口转发隧道。

> **关于“暴力破解 SSH”的纠偏**：
> 现代 SSH 通信使用的会话密钥（如 AES-256、ChaCha20）在现有算力下**绝对不可能通过暴力破解还原**。所谓“破解 SSH”或历史传闻中的攻击，通常针对的是**弱口令猜测、私钥泄露、旧版弱算法或配置不当**，而非强会话密钥本身。同时，OpenSSH 服务端限制单次连接密码尝试次数的参数 **`MaxAuthTries` 默认值是 `6`**（而非 3 次）。

### 1. SSH 三层架构

1. **传输层（SSH-TRANS）**：负责版本协商、算法协商、**ECDH（Elliptic Curve Diffie-Hellman，椭圆曲线迪菲-赫尔曼）** 密钥交换、服务器主机密钥验证与加密隧道建立。
2. **用户认证层（SSH-USERAUTH）**：在已加密的隧道内验证客户端用户身份（支持密码认证、公钥免密认证等）。
3. **连接层（SSH-CONNECT）**：在一条加密连接上多路复用多个逻辑通道（Channel），同时承载交互式 Shell、SFTP 文件传输、端口转发等。

### 2. `ssh` 与 `sshd` 组件

- **`sshd`**：隶属于 **`openssh-server`** 软件包，是服务端守护进程（配置文件位于 `/etc/ssh/sshd_config`，主机密钥对位于 `/etc/ssh/ssh_host_*`）。
- **`ssh`**：隶属于 **`openssh-client`** 软件包，是客户端连接工具（*注意：它属于 client 包，而非 server 包*）。

基本连接命令：

```bash
ssh [-p 端口] <USER>@<SERVER_IP>
```

> **TOFU 与 `known_hosts`（防中间人攻击）**：
> 首次连接某台新服务器时，客户端会弹出提示询问是否信任对方的主机公钥指纹。输入 `yes` 后，公钥会被记录到本机 `~/.ssh/known_hosts` 文件中。这种机制称为 **TOFU（Trust On First Use，首次使用即信任）**。如果以后该 IP 对应的主机公钥突然变更，SSH 会发出醒目的 `REMOTE HOST IDENTIFICATION HAS CHANGED` 红色警告，提示可能遭遇了 MITM 攻击（或服务器重装系统）。

### 3. SSH 密钥交换（ECDH）与公钥免密认证原理

很多人误以为“SSH 免密登录就是把私钥发给服务器”——**大错特错！** 私钥永远不离开你的本机。真实流程是**挑战-签名（Challenge-Response）**：

```mermaid
sequenceDiagram
    autonumber
    participant C as SSH 客户端 (持有私钥 id_ed25519)
    participant S as SSH 服务端 (authorized_keys 存有公钥)

    Note over C,S: 第一阶段：TCP 三次握手 + 传输层密钥交换
    C->>S: TCP 22 三次握手 + 协议版本与算法协商
    C->>S: ECDH 临时公钥 (ClientPub)
    S-->>C: 服务端临时公钥 (ServerPub) + 主机公钥 (HostKey) + 握手哈希签名
    Note over C,S: 双方各自独立算出相同的对称会话密钥 (不经过网络传输)
    Note over C: 客户端对照 ~/.ssh/known_hosts 校验主机公钥 (TOFU 防 MITM)
    Note over C,S: 后续所有交互进入 AEAD 对称加密隧道

    Note over C,S: 第二阶段：公钥免密认证 (挑战-签名，私钥绝不出本机)
    C->>S: 请求使用 user 账号 + 客户端公钥登录
    Note over S: 查找 ~/.ssh/authorized_keys，确认该公钥被允许登录
    S-->>C: 生成一次性随机挑战数据 (Challenge / 会话哈希) 并发送
    Note over C: 客户端使用本地私钥对 (会话 ID + 认证请求信息) 计算数字签名
    C->>S: 提交数字签名 (Signature)
    Note over S: 用 authorized_keys 中保存的公钥验证签名是否有效
    S-->>C: 验签通过！SSH 登录成功，分配 PTY 终端
```

### 4. SSH 免密登录实操（已脱敏）

**第一步：在本地客户端生成密钥对**

- ⚠️ **算法说明**：`dsa` 和 `rsa1` 均已被废弃禁用；**OpenSSH 9.5+ 及现代 Linux 发行版推荐使用 `ed25519`**（密钥更短、运算更快、安全性更强）。

```bash
ssh-keygen -t ed25519 -C "my-laptop"
```

（若使用兼容老系统的 RSA，示例输出如下，路径已脱敏：）

```text
$ ssh-keygen -t rsa -b 3072 -C "ssh server"
Generating public/private rsa key pair.
Enter file in which to save the key (/c/Users/<USER>/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /c/Users/<USER>/.ssh/id_rsa
Your public key has been saved in /c/Users/<USER>/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:<REDACTED_FINGERPRINT> ssh server
```

执行后，本地 `~/.ssh/` 目录下会生成：
- 私钥：`id_ed25519`（或 `id_rsa`）—— 权限设为 `600`，严禁外泄；
- 公钥：`id_ed25519.pub`（或 `id_rsa.pub`）—— 可以安全地分发给目标服务器。

**第二步：将客户端公钥上传至目标服务器**

```text
$ ssh-copy-id <USER>@<SERVER_IP>
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/c/Users/<USER>/.ssh/id_ed25519.pub"
The authenticity of host '<SERVER_IP> (<SERVER_IP>)' can't be established.
ED25519 key fingerprint is SHA256:<REDACTED_HOST_FINGERPRINT>.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
<USER>@<SERVER_IP>'s password:

Number of key(s) added: 1
```

该命令会把你的公钥追加到目标服务器上 **`<USER>` 对应家目录的 `~/.ssh/authorized_keys`** 文件中。

**第三步：免密登录验证**

⚠️ **注意用户对应关系**：你把公钥装给了 `<USER>`，就只能免密登录 **`<USER>`**，而**不是**自动免密登录 `root`！

```bash
ssh <USER>@<SERVER_IP>
```

**常见报错排查：`ERROR: No identities found`**

```text
/usr/bin/ssh-copy-id: ERROR: No identities found
```

该报错的**根本原因**是：当前执行命令的本机用户 `~/.ssh/` 目录下**找不到任何可用的默认私钥/公钥文件**（例如从未运行过 `ssh-keygen`，或者不小心登录到远端服务器上执行了 `ssh-copy-id`）。解决方式：回到持有密钥的本地终端执行，或使用 `ssh-copy-id -i /path/to/key.pub <USER>@<SERVER_IP>` 显式指定公钥路径。

### 5. 文件拷贝与 SSH 隧道 / 跳板机

拷贝文件夹到服务器：

```bash
scp -r Code/cloud/deployment/nginx <USER>@<SERVER_IP>:/home/<USER>/deployment
```

SSH 还内置了极其强大的**加密端口转发（隧道）与跳板机**能力：

| 参数 | 名称 | 命令示例 | 典型用途 |
|------|------|----------|----------|
| **`-L`** | 本地端口转发 | `ssh -L 3307:127.0.0.1:3306 <USER>@<SERVER_IP>` | 把远端内网数据库端口映射到本机 `3307` 安全访问 |
| **`-R`** | 远程端口转发 | `ssh -R 8080:127.0.0.1:3000 <USER>@<SERVER_IP>` | 让公网跳板机把 `8080` 流量反向转回本机 `3000` |
| **`-D`** | 动态端口转发 | `ssh -D 1080 <USER>@<SERVER_IP>` | 在本机开启 SOCKS5 加密代理端口 |
| **`-J`** | ProxyJump 跳板机 | `ssh -J <USER>@<BASTION_IP> <USER>@<INTERNAL_IP>` | 经由堡垒机/跳板机直连内网机器，无需在跳板机存私钥 |

### 6. WSL / Ubuntu 开启 SSH 服务

```bash
# 1. 若尚未安装 openssh-server，先执行安装
sudo apt-get update && sudo apt-get install -y openssh-server

# 2. 编辑服务端配置（注意：sshd_config 语法是空格分隔，没有等号！）
sudo vi /etc/ssh/sshd_config
# Port 22                  # 默认 22 端口，如与宿主机冲突可改其他端口
# ListenAddress 0.0.0.0    # 指定监听地址，默认监听所有网卡
# PermitRootLogin no       # 生产环境建议禁止 root 直接密码登录
# PasswordAuthentication yes # 若临时需密码登录改为 yes；配好免密后建议改回 no
# MaxAuthTries 6           # 单连接最大认证尝试次数（默认 6）

# 3. 若启动提示 sshd: no hostkeys available -- exiting，先生成主机密钥
sudo dpkg-reconfigure openssh-server

# 4. 启动并检查服务状态
sudo service ssh start
service ssh status
```

---

## 四、CA 数字证书体系：如何确认“对方不是假冒的？”

单纯使用非对称加密依然防不住 MITM 攻击——攻击者可以伪造一对自己的公钥发给你。要证明“这把公钥确实属于 `www.example.com`”，就需要引入全球公认的第三方公证机构：**CA（Certificate Authority，证书颁发机构）**。

### 重大原理纠偏（避开三大常见误区）

1. **误区 1：“证书签名请求 CSR 包含握手时的 `Server Hello` 和随机数 `RN-S`。”**
   - **真相**：完全错误！服务器证书是运维人员**提前数周/数月离线**向 CA 申请签发的，**CSR（Certificate Signing Request，证书签名请求）** 中只包含域名、组织信息、服务端公钥等静态身份信息，根本不可能包含未来某次实时握手才生成的随机数 `RN-S` 或 `Server Hello`。
2. **误区 2：“CA 用私钥把整个证书/Server Hello 加密起来，客户端用 CA 公钥解密出明文。”**
   - **真相**：**X.509 数字证书主体是完全明文编码的**！CA 是先对证书主体信息计算**哈希摘要**，再用 **CA 私钥对该摘要做数字签名**，并将签名附加在证书末尾。
3. **误区 3：“TLS 证书一定要花大钱购买。”**
   - **真相**：**Let's Encrypt**、ZeroSSL 等公益机构提供完全**免费**、自动化续期且受全球主流浏览器信任的 **DV（Domain Validation，域名验证型）** 证书。收费的通常是 **OV（组织验证）** 或 **EV（扩展验证）** 及商业保障服务。

### CA 离线签发与客户端证书链在线验证时序图

```mermaid
sequenceDiagram
    autonumber
    participant Admin as 网站运维 / 服务端
    participant CA as 权威 CA 机构 (如 Let's Encrypt)
    participant Browser as 客户端浏览器 (内置受信任根 CA 公钥)

    Note over Admin,CA: 阶段一：提前离线申请与签发 (与实时用户访问完全无关)
    Admin->>Admin: 生成服务端密钥对 (PrivKey + PubKey)
    Admin->>CA: 提交 CSR (包含域名/SAN、PubKey、组织信息，不含私钥和 RN-S)
    CA->>CA: 验证域名控制权 (如 DNS TXT / HTTP-01 验证)
    CA->>CA: 对明文 X.509 证书主体计算哈希 H，并用 CA 私钥对 H 生成数字签名
    CA-->>Admin: 签发终端证书 (Leaf Cert) 与中间证书链 (Intermediate CA)
    Note over Admin: 部署到 Nginx/服务器，私钥严密保存在本机

    Note over Admin,Browser: 阶段二：客户端实时在线校验证书链
    Browser->>Admin: 访问 https://example.com
    Admin-->>Browser: 返回证书链 (Leaf Cert -> Intermediate CA Cert)
    Browser->>Browser: 1. 对 Leaf 证书明文主体自算哈希 H1
    Browser->>Browser: 2. 用上级 CA 公钥验签还原 H2，比对 H1 == H2
    Browser->>Browser: 3. 逐级向上验证至浏览器内置受信任的 Root CA
    Browser->>Browser: 4. 校验 SAN 域名匹配 + 有效期 + CRL/OCSP 未被吊销
    Note over Browser: 全部通过，信任 Leaf 证书中的服务端公钥！
```

其中客户端校验证书的 **4 个关键检查项**：
- **完整证书链信任**：`Leaf（终端证书） → Intermediate CA（中间 CA） → Root CA（操作系统/浏览器预置根 CA）`；
- **SAN（Subject Alternative Name，使用者备用名称）**：当前访问的域名必须精准匹配证书声明的 SAN 列表（或通配符）；
- **有效期**：当前时间必须在 `Not Before` 与 `Not After` 之间；
- **吊销状态**：通过 **CRL（Certificate Revocation List，证书吊销列表）** 或 **OCSP（Online Certificate Status Protocol，在线证书状态协议）** 确认证书未因私钥泄露等原因被提前作废。

---

## 五、SSL/TLS 协议与 HTTPS 详解

**HTTPS（Hypertext Transfer Protocol Secure，超文本传输安全协议）** 是在 HTTP 与 TCP 之间插入 **TLS（Transport Layer Security，传输层安全协议）** 所构建的安全通信协议。

### 分层与端口纠偏（务必牢记！）

1. **传输层是 L4，不是 L3！** TCP/UDP 属于 **L4（传输层）**（IP 属于 L3 网络层）。无论 HTTP 还是 HTTPS，建立传输前都需要先完成 **TCP 三次握手**。
2. **TLS 所在层次**：在 **OSI 七层模型**中，TLS **横跨 L5（会话层）和 L6（表示层）**；在 **TCP/IP 四层模型**中，它位于 **传输层（TCP）与应用层（HTTP）之间**。
3. **灾难级误区澄清：HTTPS 全程使用 TCP 443 端口！** TLS 握手**与**后续加密后的 HTTP 请求/响应，**全部在同一条 TCP 443 连接上完成**，**绝对不会**在握手完成后切换到 80 端口！
4. **协议演进现状**：**SSL 1.0 / 2.0 / 3.0** 以及 **TLS 1.0 / 1.1** 存在严重安全漏洞，均已被全面废弃（RFC 8996）。现代互联网生产环境应仅启用 **TLS 1.2** 与 **TLS 1.3**。

下面是一张经典 TLS 通信流程动画示意图：

![tls通信.gif](tls通信.gif)

### 关键安全演进：为什么废除静态 RSA 密钥交换与 TLS 压缩？

- **静态 RSA 密钥交换被淘汰（无 PFS）**：早期 TLS 1.2 允许客户端生成“预主密码（Pre-Master Secret）”并用证书里的 RSA 公钥加密发送。这会导致一个致命隐患：缺少 **PFS（Perfect Forward Secrecy，前向安全性）**——一旦服务器私钥在多年后泄露，攻击者就能解密过去录制下来的**全部**历史通信流量！因此 **TLS 1.3 已彻底废除静态 RSA 密钥交换**，现代 TLS 1.2 与 1.3 均主打 **ECDHE（Elliptic Curve Diffie-Hellman Ephemeral，临时椭圆曲线迪菲-赫尔曼）** 算法：每次会话都生成一次性临时密钥对，用完即毁，即使日后长期私钥泄露也无法破解历史会话。
- **TLS 压缩被禁用/移除**：TLS 层的报文压缩会引发 **CRIME** 旁路攻击（攻击者通过观察密文长度变化即可逐字节猜出 Cookie 等机密），因此在 TLS 1.2 中被默认禁用，在 TLS 1.3 中被彻底移除。
- **mTLS（双向 TLS 认证）**：若服务端要求同时验证客户端身份（常见于银行、零信任内网、Kubernetes 组件间），客户端不仅要发送自己的证书，还要发送 **`CertificateVerify`** 消息——**用客户端私钥对整个握手历史消息的哈希摘要进行数字签名**（而非“用私钥加密随机字节”），证明自己真正持有对应私钥。

### TLS 1.2（ECDHE 2-RTT）与 TLS 1.3（1-RTT）握手对比时序图

> **关键扩展 `SNI`**：ClientHello 中的扩展字段是 **SNI（Server Name Indication，服务器名称指示，如 `server_name: www.baidu.com`）**，不是 `service name`。它允许同一台 IP 地址上托管多个 HTTPS 网站时，服务器能根据域名精准选出对应的证书。

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端 (浏览器)
    participant S as 服务端 (TCP 443)

    Note over C,S: === TLS 1.2 (ECDHE，需要 2-RTT 完成握手) ===
    C->>S: 1. ClientHello (版本, 密码套件, Random_C, SNI=example.com)
    S-->>C: 2. ServerHello (选定套件, Random_S) + Certificate + ServerKeyExchange (ECDHE 临时公钥及签名) + ServerHelloDone
    Note over C: 校验证书链与签名，计算 ECDHE 共享密钥
    C->>S: 3. ClientKeyExchange (客户端 ECDHE 临时公钥) + ChangeCipherSpec + Finished (已加密)
    Note over S: 计算相同对称会话密钥，校验 Finished
    S-->>C: 4. ChangeCipherSpec + Finished (已加密)
    Note over C,S: 经过 2-RTT，开始在同一条 TCP 443 连接上加密传输 HTTP 数据

    Note over C,S: === TLS 1.3 (精简至 1-RTT，强制 PFS，移除静态 RSA 与压缩) ===
    C->>S: 1. ClientHello (密码套件, Random_C, SNI, 直接预带 KeyShare 临时公钥)
    Note over S: 立即算出握手密钥，从首轮响应开始即加密后续消息
    S-->>C: 2. ServerHello (选定套件, KeyShare) + [Encrypted: Certificate + CertificateVerify + Finished]
    Note over C: 验证证书链与签名，算出相同会话密钥并验证 Finished
    C->>S: 3. [Encrypted: Finished] + 加密的 HTTP 请求 (1-RTT 即可发业务数据！)
    S-->>C: 4. [Encrypted: HTTP 响应] (全程同一条 TCP 443 连接)
```

### TLS 1.2 vs TLS 1.3 核心差异速查表

| 对比维度 | TLS 1.2（现代推荐配置） | TLS 1.3（RFC 8446，当前最佳） |
|----------|------------------------|------------------------------|
| **首次握手耗时** | **2-RTT**（往返两次） | **1-RTT**（首轮即预带 `KeyShare` 临时公钥） |
| **会话恢复** | Session ID / Session Ticket（1-RTT） | **PSK（预共享密钥）**，支持 **0-RTT** 早期数据（注意需防重放攻击，仅用于幂等请求） |
| **密钥交换** | 支持静态 RSA（不推荐）与 ECDHE | **强制要求 ECDHE / DHE**（原生保障 PFS） |
| **加密套件** | 组合复杂，含大量已废弃弱算法（RC4/3DES/CBC） | 精简至仅 **5 个**强 **AEAD** 套件（如 `TLS_AES_128_GCM_SHA256`、`TLS_CHACHA20_POLY1305_SHA256`） |
| **证书传输保密性** | 握手证书默认**明文**发送 | `ServerHello` 之后的证书与签名消息**全部加密** |
| **压缩支持** | 默认禁用（防 CRIME） | **彻底移除** |
