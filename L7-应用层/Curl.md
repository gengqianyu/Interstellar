# cURL 常用命令与网络排障指南

**cURL**（Client URL，命令行 URL 传输工具）是一款支持 HTTP、HTTPS、FTP、SFTP、SCP、MQTT 等多种协议的开源命令行工具，也是后端开发、运维排障与 CI/CD 自动化测试的必备利器。

> **Shell 引号提醒**：在 `bash` / `zsh` 等 Shell 中，如果 URL 包含 `?`、`&`、`[1-5]`、`{a,b}` 等特殊字符，**务必用单引号或双引号包裹 URL**，防止被 Shell 提前当作通配符或后台执行符解析。

---

## 一、文件下载与上传

### 1. 基础下载（`-o` 与 `-O`）

- `-o <filename>`（`--output`）：将响应写入指定本地文件名（多次调用可按顺序对应多 URL）。
- `-O`（`--remote-name`）：使用远程 URL 路径中的文件名保存到本地（URL 必须包含具体文件名）。

```bash
# 指定本地保存文件名
curl -o image.jpg "https://example.com/assets/image.jpg"

# 使用远程文件名保存
curl -O "https://example.com/assets/image.jpg"
```

### 2. 批量/循环下载与重命名

借助 cURL 的 URL 展开语法（Globbing），可以一次下载一组编号或分组文件。注意：**必须给 URL 加引号**，让 cURL 而不是 Shell 来展开 `[]` 和 `{}`。

```bash
# 批量下载 image1.jpg ~ image5.jpg（可能是前缀相同、序号不同的资源）
curl -O "https://example.com/assets/image[1-5].jpg"

# 不同目录下有同名文件时，直接用 -O 会发生覆盖；
# 应配合 -o 使用 #1、#2 占位符引用第 1、2 组匹配内容：
curl -o "#1_#2.jpg" "https://example.com/{dirA,dirB}/image[1-5].jpg"
# 结果会保存为 dirA_image1.jpg ... dirB_image5.jpg
```

### 3. 分块下载（`-r` / `--range`）

> **严重协议纠偏**：HTTP **`Range` 请求头采用闭区间 `[start, end]`（两端都包含）**！
> 如果写成 `0-100`、`100-200`、`200-`，第 `100` 字节和第 `200` 字节会被**重复下载两次**，合并后的文件必然损坏！

正确写法（前一段结束字节 + 1 = 下一段起始字节）：

```bash
curl -r 0-99   -o part1.bin "https://example.com/archive.bin"  # 第 0~99 字节（共 100 字节）
curl -r 100-199 -o part2.bin "https://example.com/archive.bin" # 第 100~199 字节（共 100 字节）
curl -r 200-   -o part3.bin "https://example.com/archive.bin"  # 第 200 字节到文件末尾
cat part1.bin part2.bin part3.bin > archive.bin
```

> 提示：并非所有服务器都支持 Range 请求，若服务器返回 `200 OK` 而非 `206 Partial Content`，说明它忽略了 Range 并返回了完整文件。

### 4. 进度控制与静默模式（`-#`、`-s`、`-S`）

```bash
# 显示图形化进度条
curl -# -O "https://example.com/large-file.tar.gz"

# 静默模式（隐藏进度条和统计表，同时隐藏错误信息）
curl -s -O "https://example.com/large-file.tar.gz"

# 生产脚本推荐：-sS（隐藏进度条，但出错时仍输出错误原因）
curl -sS -O "https://example.com/large-file.tar.gz"
```

### 5. 断点续传（`-C` / `--continue-at`）

`-C <offset>` 从指定字节偏移量继续传输；传入 **`-`** 时，cURL 会自动检测本地已有文件大小作为续传起点。

> **常见语法错误纠偏**：不能把 `-C` 和 `-O` 粘连成 `-C -O`（这会被解析为从名为 `O` 的偏移量续传），必须写成 **`-C - -O`**！

```bash
# 指定本地文件名并自动断点续传
curl -# -C - -o linux.iso "https://example.com/releases/linux.iso"

# 使用远程文件名自动断点续传（注意中间有空格）
curl -C - -O "https://example.com/assets/image.jpg"
```

### 6. FTP 上传与下载（`-T`、`-u`）

```bash
# 通过 FTP（File Transfer Protocol，文件传输协议）下载文件
curl -O -u "user:password" "ftp://ftp.example.com/pub/file.jpg"

# 通过 FTP 上传文件（-T / --upload-file 在 HTTP 下会发送 PUT 请求）
curl -T local.jpg -u "user:password" "ftp://ftp.example.com/upload/"
```

> **安全提醒**：在命令行直接写 `-u user:pass` 会被 `ps` 等进程命令和 Shell 历史记录看到；更安全的做法是省略密码让 cURL 交互提示，或使用 `~/.netrc` 文件（权限设为 `600`）配合 `-n`。

### 7. 将输出重定向保存（`>` vs `>>`）

```bash
# 覆写保存（推荐，避免重复执行把两个 HTML 拼在一起）
curl -sS "https://example.com" > index.html
# 或直接使用 -o
curl -sS -o index.html "https://example.com"

# 追加保存（仅适合日志等追加场景）
curl -sS "https://example.com/api/log" >> app.log
```

---

## 二、请求头、来源伪造与代理

### 1. 自定义请求头（`-H` / `--header`）

> **参数纠偏**：`-H` 的长选项是 **`--header`**，绝不是 `--head`！**`--head` 是 `-I` 的长选项**，用于发送 HTTP `HEAD` 请求只获取响应头。

```bash
curl -H "Cache-Control: no-cache" -H "X-Request-Id: demo-123" "https://httpbin.org/headers"
```

### 2. 伪造来源页 Referer 与防盗链调试（`-e` / `--referer`）

部分服务器会校验 HTTP **`Referer`**（引用来源头）实现**防盗链**，若发现不是从站内页面跳转而来就会拒绝访问。

```bash
# 设置请求来源页为 https://example.com/home
curl -e "https://example.com/home" "https://httpbin.org/headers"
```

### 3. 设置 User-Agent（`-A` / `--user-agent`）

```bash
# 模拟常见桌面浏览器或爬虫 UA
curl -A "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 Chrome/126.0.0.0 Safari/537.36" \
  "https://httpbin.org/user-agent"
```

### 4. 指定代理服务器（`-x` / `--proxy`）

`-x` **不加协议前缀时默认是 HTTP 代理**；如果要使用 **SOCKS5** 代理，必须显式加上协议前缀：

- `socks5://`：本地做 **DNS（Domain Name System，域名系统）** 解析，再连代理转发流量。
- `socks5h://`（推荐）：**连同域名解析一起交给远程代理端执行**，避免 DNS 污染或内网域名无法本地解析。

```bash
# HTTP 代理
curl -x "http://proxy.example.com:8080" "https://httpbin.org/ip"

# SOCKS5 代理（远程解析 DNS，推荐）
curl -x "socks5h://127.0.0.1:1080" "https://httpbin.org/ip"

# 带认证代理
curl -x "http://user:pass@proxy.example.com:8080" "https://httpbin.org/ip"
```

---

## 三、响应头、状态码与 Cookie

### 1. 查看响应头（`-I` / `--head` 与 `-i` / `--include`）

- **`-I`（`--head`）**：发送 `HEAD` 请求，只打印响应头（注意部分接口不允许 `HEAD`）。
- **`-i`（`--include`）**：按原方法（如 `GET`）请求，打印**响应头 + 响应体**。

```bash
curl -I "https://example.com"
```

典型输出：

```http
HTTP/2 200
content-type: text/html; charset=UTF-8
cache-control: max-age=604800
date: Mon, 01 Jun 2026 08:00:00 GMT
content-length: 1256
```

### 2. 保存响应头（`-D`）vs 保存 Cookie（`-c` / `-b`）

- **`-D <file>`（`--dump-header`）**：保存**全部原始 HTTP 响应头**（不只包含 `Set-Cookie`）。
- **`-c <file>`（`--cookie-jar`）**：专门将响应中的 **Cookie** 按 Netscape 标准格式持久化写入文件。
- **`-b <data|file>`（`--cookie`）**：从字符串或 Cookie 文件读取并在请求中发送 Cookie。

```bash
# 仅保存所有响应头到 headers.txt
curl -D headers.txt -o /dev/null -sS "https://httpbin.org/cookies/set/session/abc123"

# 正确做法：用 -c 专门保存 Cookie 文件，再用 -b 读取并回传
curl -c cookies.txt -L "https://httpbin.org/cookies/set/session/abc123"
curl -b cookies.txt "https://httpbin.org/cookies"

# 直接通过字符串传递临时 Cookie
curl -b "theme=dark; lang=zh-CN" "https://httpbin.org/cookies"
```

### 3. 获取 HTTP 状态码（`-w` + `-L`）

```bash
# -L 跟随重定向，-o /dev/null 丢弃响应体，末尾加 \n 便于终端和脚本读取
curl -L -s -o /dev/null -w "%{http_code}\n" "https://example.com"
```

---

## 四、HTTP 方法与请求体发送（避坑核心区）

> **三大经典错误彻底纠偏**：
> 1. **`-X POST -d` 不等于 `-F`**：
>    - `-d` 默认发送 **`application/x-www-form-urlencoded`** 表单文本；
>    - `-F` 发送 **`multipart/form-data`** 多部分表单（主要用于文件上传）。
>    - 另外，使用 `-d` 时**cURL 会自动采用 `POST` 方法**；**不要多余地手写 `-X POST`**，否则配合 `-L` 遇到 `301`/`302`/`303` 重定向时，cURL 会把本该改成 `GET` 的跳转请求强行保持为 `POST`，引发意外报错！
> 2. **`-X GET -d` 不等于 `-G -d`**：
>    - `-X GET -d "a=1"` 会把 `a=1` 塞进 **GET 请求体（Body）**（很多网关/代理会直接忽略或拒绝）；
>    - **`-G -d "a=1"`** 才会把参数正确拼接到 URL 的 **Query String（查询字符串）** 里（即 `?a=1`）。
> 3. **`-P`（`--ftp-port`）与 HTTP `PUT` 毫无关系**：
>    - `-P` 是 FTP 主动模式指定数据端口的参数！发 HTTP `PUT` 请求应使用 `-X PUT`（或上传文件用 `-T`）。

### 1. 发送 URL 编码表单（`application/x-www-form-urlencoded`）

```bash
# 推荐：不写 -X POST，由 -d 自动触发 POST
curl -d "param1=value1&param2=value2" "https://httpbin.org/post"

# 从文件读取请求体
curl -d "@data.txt" "https://httpbin.org/post"

# 多参数拆分写法（cURL 会自动用 & 连接）
curl -d "a=b" -d "c=d" "https://httpbin.org/post"
```

### 2. 自动 URL 编码参数（`--data-urlencode`）

当参数值里包含 `#`、`&`、空格、中文等特殊字符时，不必手工转义 `%23`，直接使用 **`--data-urlencode`**：

```bash
# GET 查询参数自动编码（等价于 ?a=b%231&c=hello+world）
curl -G --data-urlencode "a=b#1" --data-urlencode "c=hello world" "https://httpbin.org/get"

# POST 表单同样适用
curl --data-urlencode "note=100% pass & ok" "https://httpbin.org/post"
```

### 3. 发送 JSON 数据（推荐 `--json` 或 `--data-binary`）

```bash
# 传统兼容写法（推荐用 --data-binary 保留原始换行与二进制内容）
curl -H "Content-Type: application/json" \
  --data-binary '{"key1":"value1","key2":"value2"}' \
  "https://httpbin.org/post"

# 从 JSON 文件发送
curl -H "Content-Type: application/json" \
  --data-binary "@data.json" \
  "https://httpbin.org/post"

# 现代 cURL（>= 7.82.0）最简写法：--json
# 自动设置 Content-Type: application/json、Accept: application/json 并按二进制发送
curl --json '{"key1":"value1","key2":"value2"}' "https://httpbin.org/post"
```

### 4. 上传文件表单（`-F` / `multipart/form-data`）

```bash
curl -H "Authorization: Bearer <TOKEN>" \
  -F "file=@/path/to/photo.png" \
  -F "description=demo upload" \
  "https://httpbin.org/post"
```

### 5. 发送 `PUT` / `PATCH` / `DELETE`

```bash
# PUT 更新资源（JSON）
curl -X PUT --json '{"name":"updated"}' "https://httpbin.org/put"

# DELETE 删除资源
curl -X DELETE -H "Authorization: Bearer <TOKEN>" "https://httpbin.org/delete"
```

---

## 五、错误处理（`-f` 纠偏）

> **常见误解纠偏**：`-f`（`--fail`）**不是**“显示抓取错误”，恰恰相反：
> 默认情况下，即使服务器返回 `404` 或 `500`，cURL 也认为 HTTP 通信成功（退出码为 `0`），并正常打印错误响应体。
> - **`-f` / `--fail`**：遇到 HTTP 状态码 ≥ 400 时**静默丢弃响应体**，并返回非零退出码 **`22`**（常用于脚本判断是否成功）。
> - **`--fail-with-body`**（cURL >= 7.76.0，**推荐**）：遇到 HTTP ≥ 400 时**保留并打印服务器返回的错误 JSON/HTML 正文**，同时返回退出码 **`22`**。

```bash
# HTTP 500 时隐藏响应体，仅输出错误信息并返回 exit code 22
curl -f -sS "https://httpbin.org/status/500"
echo "exit=$?"

# HTTP 500 时既保留服务端报错 Body，又返回非零退出码 22（CI/CD 最实用）
curl --fail-with-body -sS "https://httpbin.org/status/400"
```

---

## 六、高频工程与排障参数速查

| 参数 | 作用说明 | 典型示例 |
| :--- | :--- | :--- |
| **`-L` / `--location`** | 自动跟随 `3xx` 重定向 | `curl -L "https://example.com"` |
| **`-k` / `--insecure`** | 跳过 **TLS（传输层安全协议）** 证书校验（**仅限本地调试**，生产禁用） | `curl -k "https://localhost:8443/health"` |
| **`--cacert` / `--cert` / `--key`** | 指定自定义 CA 根证书，或配置 **mTLS（双向 TLS 认证）** 客户端证书与私钥 | `curl --cacert ca.pem --cert client.pem --key client.key "https://api.internal"` |
| **`--connect-timeout <sec>`** | 限制建立 **TCP（传输控制协议）**/TLS 连接阶段的超时时间 | `curl --connect-timeout 3 "https://example.com"` |
| **`-m` / `--max-time <sec>`** | 限制整个请求（含传输响应体）的最大耗时 | `curl --connect-timeout 3 -m 10 "https://example.com"` |
| **`--retry <n>`** | 遇到瞬态网络错误或 5xx 时自动重试（可配合 `--retry-delay`） | `curl --retry 3 --retry-delay 2 "https://example.com"` |
| **`--resolve host:port:ip`** | **无需改 `/etc/hosts`**，直接把指定域名解析到特定 IP，同时保留正确 **SNI（服务器名称指示）** 与 `Host` 头（灰度/多机房排障神器） | `curl --resolve example.com:443:127.0.0.1 "https://example.com"` |
| **`--http1.1` / `--http2` / `--http3`** | 强制协商指定 HTTP 协议版本 | `curl --http2 -I "https://example.com"` |
| **`--compressed`** | 自动请求 `gzip`/`br` 等压缩并在本地解压打印 | `curl --compressed "https://example.com"` |
| **`--trace` / `--trace-ascii`** | 记录全量十六进制/ASCII 协议报文，配合 `--trace-time` 打时间戳 | `curl --trace-ascii debug.log --trace-time "https://example.com"` |

---

## 七、全链路耗时分析（`-w`）与请求阶段时序图

使用 `-w`（`--write-out`）配合耗时变量，可以精准定位慢请求卡在 DNS、TCP、TLS、服务端计算（**TTFB，Time To First Byte，首字节时间**）还是响应下载阶段。

```mermaid
sequenceDiagram
    participant C as cURL 客户端
    participant DNS as DNS 服务器
    participant S as 目标服务器(HTTPS)

    Note over C,S: 总耗时终点：time_total (从发起开始累计)
    C->>DNS: 域名解析查询
    DNS-->>C: 返回目标 IP
    Note right of C: ① time_namelookup (DNS 完成)

    C->>S: TCP 三次握手 (SYN / SYN-ACK / ACK)
    Note right of C: ② time_connect (TCP 建连完成)

    C->>S: TLS 握手 (ClientHello / 证书 / 密钥协商)
    Note right of C: ③ time_appconnect (TLS 握手完成)

    Note right of C: ④ time_pretransfer (即将发出请求)
    C->>S: 发送 HTTP 请求头与请求体
    Note over S: 服务端业务处理与数据库查询
    S-->>C: 返回第一个响应字节
    Note right of C: ⑤ time_starttransfer (TTFB 首字节到达)

    S-->>C: 持续传输剩余响应体
    Note right of C: ⑥ time_total (全部响应接收完成)
```

> **各阶段耗时计算公式**：
> - DNS 耗时 = `time_namelookup`
> - TCP 握手耗时 = `time_connect - time_namelookup`
> - TLS 握手耗时 = `time_appconnect - time_connect`
> - 服务端处理等待 = `time_starttransfer - time_pretransfer`
> - 响应体下载耗时 = `time_total - time_starttransfer`

**一键排障模板**（保存为常用命令或 Shell 函数）：

```bash
curl -o /dev/null -sS -L -w "\
status_code:       %{http_code}\n\
remote_ip:         %{remote_ip}:%{remote_port}\n\
http_version:      %{http_version}\n\
time_namelookup:   %{time_namelookup}s\n\
time_connect:      %{time_connect}s\n\
time_appconnect:   %{time_appconnect}s\n\
time_pretransfer:  %{time_pretransfer}s\n\
time_starttransfer:%{time_starttransfer}s\n\
time_total:        %{time_total}s\n\
size_download:     %{size_download} bytes\n\
speed_download:    %{speed_download} B/s\n" \
"https://example.com"
```

---

## 八、自动化定时请求日志脚本示例

若需要通过 **Cron**（Linux 定时任务）每 5 分钟请求一次接口，并将正常输出与错误追踪信息统一追加到按月归档的日志文件（使用 `>> "${logfile}" 2>&1` 避免重复打开文件描述符导致竞争）：

```bash
#!/usr/bin/env bash
set -u

timestamp="$(date '+%F %T')"
logfile="/var/log/api_probe_$(date +%Y%m).log"

{
  printf '\n\n[%s] Start request\n' "${timestamp}"
  curl -v --fail-with-body --connect-timeout 3 -m 10 \
    --trace-time \
    -d "payload=healthcheck" \
    "https://example.com/api/probe"
  printf '\n[%s] End request (exit=%d)\n' "$(date '+%F %T')" "$?"
} >> "${logfile}" 2>&1
```
