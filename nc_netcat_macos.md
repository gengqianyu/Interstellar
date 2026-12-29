# nc（Netcat）网络调试实战指南（macOS 适配版）

`nc`（Netcat）被称为网络调试中的“瑞士军刀”，用于直接读写底层的 **TCP（Transmission Control Protocol，传输控制协议）** 和 **UDP（User Datagram Protocol，用户数据报协议）** 连接。

> **环境与版本说明**：macOS 系统自带的 `nc` 源自 **Apple 定制的 OpenBSD 分支**——它保留了 BSD 系的设计，同时增加了 Apple 特有的超时/接口参数（如 **`-G`**、**`-b`**），但**没有**上游新版 OpenBSD `nc` 的 **`-N`**（标准输入 EOF 后自动关闭发送方向）参数。与 Linux 发行版（GNU netcat 或 Debian/Ubuntu OpenBSD netcat）在部分参数和行为上存在显著差异，本文已逐一标出。

---

## 一、核心与高频参数速查

| 参数 | 作用说明 | macOS 备注与差异 |
| :--- | :--- | :--- |
| **`-u`** | 使用 **UDP** 协议 | 默认为 TCP 协议 |
| **`-z`** | 零 I/O 模式（Zero-I/O） | 仅探测端口状态，不发送应用层数据；**与 `-u` 组合不可靠**（见第二节） |
| **`-v`** | 详细输出（Verbose） | 打印连接成功、失败或超时的状态信息 |
| **`-n`** | 禁用 **DNS（Domain Name System，域名系统）** 与服务名解析 | 直接使用 IP 与数字端口，显著加快扫描和调试速度 |
| **`-G <秒>`** | **TCP 连接建立超时** | **macOS 特有**：三次握手连不上目标时多少秒报错退出 |
| **`-w <秒>`** | **空闲读写超时** | 建立连接且标准输入均空闲超过指定秒数后静默断开；**对 `-l` 监听模式无效** |
| **`-l`** | 监听模式（Listen） | 作为服务端接收连接；macOS 下**与 `-p`、`-s`、`-z` 互斥** |
| **`-k`** | 保持监听（Keep-open） | 必须与 `-l` 同用，客户端断开后继续接收新连接（UDP 下有锁死源地址大坑，见第七节） |
| **`-4` / `-6`** | 强制仅使用 IPv4 / IPv6 | 排查双栈环境解析问题时非常实用 |
| **`-p <端口>`** | 指定客户端**源端口** | **仅用于客户端模式**；在 macOS 上是合法参数，但与 `-l` 互斥 |
| **`-s <IP>`** | 指定客户端**源 IP 地址** | 多网卡主机上强制走指定源地址发包；与 `-l` 互斥 |
| **`-b <网卡>`** | 绑定指定网络接口（如 `en0`） | **macOS 特有**（`boundif`），适用于 VPN/多出口路由测试 |
| **`-c`** | 自动以 **CRLF（`\r\n`）** 作为行尾发送 | 调试 HTTP、SMTP、Redis RESP 等文本协议时省去手工转义 |
| **`-U`** | 使用 **UDS（Unix Domain Socket，本地套接字）** | 可直接调试 Docker socket、数据库本地 socket 等文件句柄 |
| **`-x <addr[:port]>`** / **`-X <proto>`** | 通过代理服务器发起连接 | 支持 SOCKS4（`4`）、SOCKS5（`5`，默认）及 HTTP CONNECT（`connect`） |

---

## 二、端口连通性探测

### 1. 探测单个 TCP 端口（推荐加 `-n`）

```bash
nc -nzv -G 3 192.0.2.10 8080
```

### 2. 批量扫描 TCP 端口范围

```bash
nc -nzv -G 1 192.0.2.10 8000-8010
```

### 3. 探测 UDP 端口（重大警告！）

```bash
nc -nuzv -w 2 192.0.2.10 9000
```

> **macOS `man nc` CAVEATS 原文警告**：
> `UDP port scans will always succeed (i.e. report the port as open), rendering the -uz combination of flags relatively useless.`
>
> 由于 UDP 是无连接协议，`-uzv` 零 I/O 扫描**不发任何应用层数据**，macOS `nc` 几乎总会打印 `succeeded!`，**并不可靠！** 即使发送了真实 UDP 报文，防火墙直接 `DROP`（不回 ICMP 报错）也会导致无法区分“端口开着但无响应”与“端口被静默拦截”。验证 UDP 服务是否真通畅的唯一可靠方式是**发送符合协议格式的真实载荷并观察应用层回包**。

### 时序图 1：`nc` TCP 零 I/O 扫描（`-zv`）与管道发包（`-w`）底层报文

```mermaid
sequenceDiagram
    autonumber
    participant NC as macOS nc 客户端
    participant S as 目标服务端

    Note over NC,S: 模式一：nc -nzv -G 3 192.0.2.10 8080 (零 I/O 探测)
    NC->>S: TCP SYN (启动 -G 3s 建连计时器)
    alt 端口开放
        S-->>NC: TCP SYN+ACK
        NC->>S: TCP ACK (握手完成)
        Note over NC: 输出 succeeded!，不发任何业务数据
        NC->>S: TCP FIN+ACK (立即关闭连接)
        S-->>NC: TCP ACK + FIN+ACK
    else 端口关闭
        S-->>NC: TCP RST+ACK
        Note over NC: 立即报错 Connection refused
    else 防火墙 DROP 或主机不可达
        Note over NC: 达到 -G 3s 超时后退出
    end

    Note over NC,S: 模式二：echo hi | nc -n -G 3 -w 1 192.0.2.10 8080
    NC->>S: TCP 三次握手
    NC->>S: 数据 hi 与换行符 (PSH+ACK)
    Note left of NC: 管道已达 EOF，但 macOS 无 -N，等待回包或 -w 1s 空闲超时
    opt 服务端有响应
        S-->>NC: 业务响应数据 (重置空闲计时器)
    end
    Note left of NC: 空闲满 1 秒，静默关闭连接
    NC->>S: TCP FIN+ACK
```

### 时序图 2：`nc` UDP 探测与 `ICMP Port Unreachable` 三种结果对比

```mermaid
sequenceDiagram
    autonumber
    participant NC as macOS nc -u 客户端
    participant S as 目标主机 / 防火墙

    Note over NC,S: 场景 A：仅使用 -uzv (零 I/O)
    Note left of NC: 根本没发有效 UDP 探测包，直接判定成功
    Note over NC: 误报 succeeded! (不可靠)

    Note over NC,S: 场景 B：发送真实 UDP 报文，目标端口开放且有响应
    NC->>S: UDP 业务请求报文
    S-->>NC: UDP 业务响应报文
    Note over NC: 收到回包，可确信端口与服务均正常

    Note over NC,S: 场景 C：发送真实 UDP 报文，端口未监听且无防火墙 DROP
    NC->>S: UDP 数据报
    S-->>NC: ICMP Port Unreachable (Type 3, Code 3)
    Note over NC: 内核收到 ICMP 报错，后续读取/发送可能报错退出

    Note over NC,S: 场景 D：发送真实 UDP 报文，被防火墙静默 DROP 或服务不回包
    NC->>S: UDP 数据报
    Note right of S: 静默丢弃，无任何网络响应
    Note over NC: 等待 -w 超时后退出（无法区分 open 还是 filtered）
```

---

## 三、TCP 端口数据收发与半关闭原理

在 macOS 上通过管道向 `nc` 传数据时，**务必加上 `-w <秒>`**。原因在于 **TCP 半关闭（Half-Close）与 EOF**：
- 管道左侧程序退出只意味着本地 `stdin`（标准输入）到达 **EOF（End of File，文件结束符）**；
- 由于 macOS 自带 `nc` 没有上游 OpenBSD 的 `-N` 参数，它**不会在收到 `stdin` EOF 时立刻关闭发送方向（`shutdown(SHUT_WR)`）并退出**，而是持续等待服务端关闭连接或发回数据。因此若对端不主动关连接，必须用 `-w 1` 触发空闲超时退出。

### 1. 交互式发送（终端手动输入）

```bash
nc -n 192.0.2.10 8080
# 连接后直接输入文本并回车即可发送；按 Ctrl+D 发送 EOF，或 Ctrl+C 强退
```

### 2. 单次发送文本或文件内容（推荐加 `-n`）

```bash
# 发送单行文本（自动带换行符 \n）
echo "hello tcp" | nc -n -G 3 -w 1 192.0.2.10 8080

# 使用 -c 参数自动将行尾 \n 转为 HTTP/文本协议要求的 \r\n (CRLF)
echo "PING" | nc -nc -G 3 -w 1 192.0.2.10 6379

# 传输文件（示例：将本地文件发给监听端）
# 接收端先执行：nc -l 9001 > received.bin
nc -n -G 3 -w 2 192.0.2.10 9001 < test_data.bin
```

### 3. 发送二进制 / 十六进制（Hex）报文

适用于物联网、自定义私有协议调试：

```bash
# 方式一：使用 printf 发送原始字节（如 0x01 0x02 0xFF）
printf '\x01\x02\xff' | nc -n -w 1 192.0.2.10 8080

# 方式二：使用 xxd 将十六进制字符串转为二进制流
echo "01 02 ff 0a" | xxd -r -p | nc -n -w 1 192.0.2.10 8080
```

---

## 四、UDP 端口数据收发

### 1. 交互式发送 UDP 数据

```bash
nc -nu 192.0.2.10 9000
# 每输入一行并回车，即作为一个独立 UDP 数据报发出
```

### 2. 单次发送 UDP 数据包

```bash
# 使用 printf 或 echo -n 避免末尾自动追加换行符 \n，防止破坏定长/二进制协议解析
echo -n "hello udp" | nc -nu -w 1 192.0.2.10 9000
```

> **提示**：同样需统一注意换行符：交互模式每按一次回车、`echo "..."` 默认都会附带 `\n`（LF），而 `echo -n` 或 `printf "hello"` 不会追加任何结尾字节。

---

## 五、连续请求 / 循环发送测试数据

`nc` 本身不提供定时发包间隔参数，可结合 Shell 循环模拟不同连接模式。

### 1. 短连接循环（每次新建 Socket、换新源端口）

适合模拟多个独立客户端周期性上报（每秒 1 次）：

```bash
i=1
while true; do
    echo "UDP test packet #$i - $(date +%T)" | nc -nu -w 1 192.0.2.10 9000
    echo "Sent #$i"
    ((i++))
    sleep 1
done
```

### 2. 长连接持续流（单 Socket 固定源端口高频发包）

把循环放在管道左侧，整个过程只占用本地一个随机源端口（去掉 `-u` 即为 TCP 长连接）：

```bash
# 连续发送 50 条数据，间隔 0.1 秒
for i in {1..50}; do
    echo "Stream packet #$i - $(date +%T)"
    sleep 0.1
done | nc -nu 192.0.2.10 9000
```

---

## 六、发送原始 HTTP 请求

HTTP 本质上是基于 TCP 的文本协议，手写原始请求必须遵守：
1. 每行以 **`\r\n`**（**CRLF**）结尾，建议使用 `printf`（或为 `echo` 搭配 `-c`）；
2. 请求头结束后必须有一个**空行**（`\r\n\r\n`）；
3. HTTP/1.1 必须包含 `Host` 请求头；加上 `Connection: close` 可提示服务端响应完毕后主动断开。

### 1. 发送 HTTP GET 请求

```bash
printf "GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n" | nc -G 3 -w 2 example.com 80
```

### 2. 发送 HTTP POST 请求（精确计算字节数 `Content-Length`）

> **UTF-8 编码隐患纠错**：在中文等 UTF-8 环境下，Bash 的 `${#BODY}` 计算的是**字符数**而非**字节数**！例如 `"你好"` 的 `${#BODY}` 为 `2`，而实际 UTF-8 字节长度为 `6`，会导致 `Content-Length` 算小、服务端截断正文。**务必改用 `wc -c`**（或设置 `LC_ALL=C`）：

```bash
BODY='{"device":"mac","msg":"在线"}'
LEN=$(printf '%s' "$BODY" | wc -c | tr -d ' ')

printf "POST /api/report HTTP/1.1\r\nHost: 127.0.0.1:8080\r\nContent-Type: application/json; charset=utf-8\r\nContent-Length: %d\r\nConnection: close\r\n\r\n%s" "$LEN" "$BODY" | nc -n -w 2 127.0.0.1 8080
```

> **HTTPS 补充**：`nc` 不支持 **TLS（Transport Layer Security，传输层安全协议）** 加密。测试 HTTPS 原始报文可改用系统自带的 `openssl`：
> ```bash
> printf "GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n" | openssl s_client -connect example.com:443 -quiet
> ```

---

## 七、本地开启服务端监听（含实战大坑预警）

在本地另一个终端启动 `nc` 作为临时服务端接收验证：

- **启动 TCP 持续监听**：
  ```bash
  nc -nlk 8080
  ```
- **启动 UDP 监听**：
  ```bash
  nc -nulk 9000
  ```
- **伪装极简 HTTP 服务端**（查看客户端发来的完整请求并返回 200 OK）：
  ```bash
  printf "HTTP/1.1 200 OK\r\nContent-Length: 2\r\nConnection: close\r\n\r\nOK" | nc -nl 8080
  ```

> **实战大坑预警：macOS `nc -ulk` 会“锁死”第一个 UDP 客户端！**
> macOS（BSD）`nc -ulk 9000` 在收到**第一个 UDP 数据报**后，会在内部对该 Socket 调用 **`connect()`** 将其绑定到第一个客户端的源 `IP:Port`。
> - **必坑联动**：如果你用本机另一个终端运行**第 5.1 节的短连接 UDP 循环**（每次重新启动 `nc -u`，每次都换新的随机源端口），那么 **`nc -ulk` 只会收到第 1 条包，后续换了源端口的包全部会被内核静默丢弃！**
> - **应对方法**：联测第 5.1 节短连接 UDP 循环时，请改用 **Python/Go 写 5 行 `recvfrom()` 脚本**，或用 `tcpdump` / `socat`（`brew install socat`：`socat -u UDP-RECV:9000 STDOUT`）抓包查看；只有固定单源端口的**第 5.2 节长连接持续流**才能正常被 `nc -ulk` 持续接收。
> - **另注**：**`-w` 超时参数对 `-l` 监听模式完全无效**，不要指望用 `nc -l -w 5 8080` 让监听端 5 秒自动退出。

---

## 八、高频进阶用法补充

```bash
# 1. 指定本地源端口（客户端模式合法）与源 IP
nc -n -p 54321 -s 192.0.2.20 -G 3 -w 1 192.0.2.10 8080

# 2. 通过指定网卡 en0 发起连接（macOS 特有）
nc -n -b en0 -G 3 -w 1 192.0.2.10 8080

# 3. 调试本地 Unix Domain Socket（例如 Docker 或自定义服务）
printf "GET /_ping HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n" | nc -U /var/run/docker.sock

# 4. 通过 SOCKS5 代理探测目标端口
nc -x 127.0.0.1:1080 -X 5 -zv -G 3 example.com 443
```

---

## 九、常见避坑总结（macOS vs Linux）

1. **`-p` 与 `-l` 互斥的真实报错**：`-p` 在 macOS `nc` 中是**完全合法的客户端源端口参数**，报错并不是 `nc: invalid option -- p`！如果你误将其用于监听模式：
   - 执行 `nc -l -p 8080` 会提示 `nc: missing port with option -l` 并打印 `usage: nc ...`；
   - 执行 `nc -l -p 8080 9000` 会直接提示 `nc: cannot use -p and -l`。
   正确写法是直接省略 `-p`：**`nc -l 8080`**。
2. **发送完数据不退出**：部分 Linux 发行版支持 `-q 1` 或 OpenBSD `nc` 的 `-N`，macOS 均不支持，请统一使用 **`-w 1`** 控制空闲退出。
3. **进阶替代工具推荐**：若需要 `--send-only`、真正的 UDP 多客户端并发监听、TLS 调试或更灵活的代理转发：
   - 执行 **`brew install nmap`**，它会安装 Nmap 旗下的 **`ncat`**（命令名是 `ncat`，**并非** `nc`，不会覆盖系统自带 `nc`）；
   - 或安装 **`socat`**（`brew install socat`），处理 UDP 多源收包、字节流转储和协议桥接极为强大。
