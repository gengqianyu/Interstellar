# nc (Netcat) 网络调试实战指南 (macOS 适配版)

`nc`（Netcat）被称为网络调试中的“瑞士军刀”，用于直接读写底层的 TCP 和 UDP 网络连接。

> **环境说明**：macOS 系统自带的是 **BSD 版本的 `nc`**，与部分 Linux 发行版（OpenBSD/GNU netcat）在超时参数和监听语法上略有不同。本教程所有命令均已在 macOS 环境下适配，并在关键处标注了差异。

---

## 一、 核心参数速查

| 参数 | 作用说明 | 备注 |
| :--- | :--- | :--- |
| **`-u`** | 使用 **UDP** 协议 | 默认为 TCP 协议 |
| **`-z`** | 零 I/O 模式 | 仅扫描/探测端口是否开放，不发送任何数据 |
| **`-v`** | 详细输出 (Verbose) | 打印连接成功、失败或超时的具体状态 |
| **`-n`** | 禁用 DNS 解析 | 直接使用 IP 地址，加快探测速度 |
| **`-G <秒>`** | **TCP 连接建立超时** | **macOS 特有**：连不上目标时多少秒报错退出 |
| **`-w <秒>`** | **空闲读写超时** | 建立连接后，无数据交互超过指定秒数自动断开 |
| **`-l`** | 监听模式 (Listen) | 作为服务端接收数据（**macOS 监听切勿加 `-p`**） |
| **`-k`** | 保持监听 (Keep-open) | 客户端断开后服务端不退出，继续接收新连接 |

---

## 二、 端口连通性探测

### 1. 探测单个 TCP 端口
```bash
nc -zv -G 3 192.168.1.100 8080
```

### 2. 批量扫描 TCP 端口范围
```bash
nc -zv -G 1 192.168.1.100 8000-8010
```

### 3. 探测 UDP 端口
```bash
nc -uzv -w 2 192.168.1.100 9000
```
> **注意**：由于 UDP 是无连接协议，只要目标主机未返回 `ICMP Port Unreachable`，`nc` 通常都会提示 `succeeded!`。确认 UDP 真正通畅的最佳方式是发送实际业务报文并观察回包。

---

## 三、 TCP 端口数据收发

在 macOS 上通过管道向 `nc` 传数据时，**务必加上 `-w 1`**，防止标准输入结束后 `nc` 依然挂起不退出。

### 1. 交互式发送（终端手动输入）
```bash
nc 192.168.1.100 8080
# 连接后直接输入文本并回车即可发送，按 Ctrl + C 退出
```

### 2. 单次发送文本或文件内容
```bash
# 发送单行文本
echo "hello tcp" | nc -G 3 -w 1 192.168.1.100 8080

# 发送整个文件的内容
nc -G 3 -w 2 192.168.1.100 8080 < test_data.txt
```

### 3. 发送二进制 / 十六进制 (Hex) 报文
适用于物联网、自定义私有协议测试：
```bash
# 方式一：使用 printf 发送原始字节 (如 0x01 0x02 0xFF)
printf '\x01\x02\xff' | nc -w 1 192.168.1.100 8080

# 方式二：使用 xxd 将十六进制字符串转为二进制流
echo "01 02 ff 0a" | xxd -r -p | nc -w 1 192.168.1.100 8080
```

---

## 四、 UDP 端口数据收发

### 1. 交互式发送 UDP 数据
```bash
nc -u 192.168.1.100 9000
# 每输入一行并回车，即作为一个独立 UDP 数据包发出
```

### 2. 单次发送 UDP 数据包
```bash
# 使用 echo -n 去掉末尾默认的换行符 (\n)，防止破坏定长协议解析
echo -n "hello udp" | nc -u -w 1 192.168.1.100 9000
```

---

## 五、 连续请求 / 循环发送测试数据

`nc` 本身不提供发包频率参数，可通过结合 Shell 循环实现不同模式的压力或心跳测试。

### 1. 短连接循环（每次重新建立 Socket 发包）
适合模拟独立客户端周期性上报数据（每秒 1 次）：
```bash
i=1
while true; do
    echo "UDP test packet #$i - $(date +%T)" | nc -u -w 1 192.168.1.100 9000
    echo "Sent #$i"
    ((i++))
    sleep 1
done
```

### 2. 长连接持续流（保持单端口高频发包）
将 `while` 或 `for` 循环放在管道左侧，整个过程中 `nc` 只占用本地一个随机端口，发送效率极高（去掉 `-u` 即为 TCP 长连接）：
```bash
# 连续发送 50 条数据，间隔 100 毫秒 (0.1秒)
for i in {1..50}; do
    echo "Stream packet #$i - $(date +%T)"
    sleep 0.1
done | nc -u 192.168.1.100 9000
```

---

## 六、 发送原始 HTTP 请求

HTTP 协议本质上是基于 TCP 的文本协议。使用 `nc` 构造 HTTP 请求必须严格遵守以下格式：
1. 每行必须以 **`\r\n`**（CRLF）结尾，建议使用 `printf`。
2. 请求头结束后必须有一个**空行**（`\r\n\r\n`）。
3. HTTP/1.1 必须包含 `Host` 请求头；建议加上 `Connection: close` 以便服务端响应后自动断开。

### 1. 发送 HTTP GET 请求
```bash
printf "GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n" | nc -G 3 -w 2 example.com 80
```

### 2. 发送 HTTP POST 请求（自动计算 Content-Length）
```bash
BODY='{"device":"mac","status":"online"}'
LEN=${#BODY}

printf "POST /api/report HTTP/1.1\r\nHost: 127.0.0.1:8080\r\nContent-Type: application/json\r\nContent-Length: %d\r\nConnection: close\r\n\r\n%s" "$LEN" "$BODY" | nc -w 2 127.0.0.1 8080
```

> **HTTPS 补充**：`nc` 不支持 TLS/SSL 加密握手。若需在 macOS 上测试 HTTPS 底层原始报文，可使用系统自带的 OpenSSL：
> ```bash
> printf "GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n" | openssl s_client -connect example.com:443 -quiet
> ```

---

## 七、 本地开启服务端监听（抓包验证）

在调试客户端发包时，可在本地另一个终端启动 `nc` 作为临时服务端接收并打印数据：

*   **启动 TCP 持续监听**：
    ```bash
    nc -lk 8080
    ```
*   **启动 UDP 持续监听**：
    ```bash
    nc -ulk 9000
    ```
*   **伪装极简 HTTP 服务端**（查看客户端发来的完整 HTTP 报文并返回 200 OK）：
    ```bash
    printf "HTTP/1.1 200 OK\r\nContent-Length: 2\r\nConnection: close\r\n\r\nOK" | nc -l 8080
    ```

---

## 八、 常见避坑总结（macOS vs Linux）

1. **监听报错 `nc: invalid option -- p`**：macOS 下启动服务端监听不要加 `-p`，直接写 `nc -l 8080` 即可（Linux 部分版本需要 `nc -l -p 8080`）。
2. **发送完数据不退出**：Linux 上常用 `-q 1` 控制 EOF 后退出，macOS 不支持 `-q`，请统一使用 `-w 1`。
3. **进阶工具推荐**：若需要 `--send-only`（发完立刻断开不等待）或代理转发等高级特性，可通过 Homebrew 安装 Nmap 版本的 `ncat`（`brew install nmap`），它不会覆盖系统自带的 `nc`。