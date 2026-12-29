# HTTP 协议详解

## 什么是 HTTP 与协议？

计算机世界里的**协议（Protocol）**和现实生活中的合同协议完全一样：一式双份或多份，通信双方都遵从同一套共同的规范，否则各说各话、谁也听不懂谁。

**HTTP（Hypertext Transfer Protocol，超文本传输协议）** 是运行在 **TCP（Transmission Control Protocol，传输控制协议）**（HTTP/3 改为基于 **QUIC**）之上的应用层协议，也是万维网（WWW）数据传输的基石。

### 纠偏：`REST` 并不等于 `HTTP + JSON`

常见说法把 `REST = HTTP + JSON`，这其实是一种以偏概全的简化：

- **REST（Representational State Transfer，表述性状态转移）** 是一种面向资源的**软件架构风格**（由 Roy Fielding 在博士论文中提出），核心理念包括：资源由 URI 唯一标识、统一接口（如合理利用 HTTP 方法语义）、无状态交互、可缓存等。
- REST **并不绑定 JSON**——它完全可以返回 XML、HTML、CSV、YAML、Protobuf 或二进制图片；理论上甚至也不强绑定 HTTP（只是 HTTP 最契合它的语义）。

---

## HTTP 报文结构（基于 CRLF）

HTTP/1.1 是基于纯文本的协议，请求与响应遵循高度对称的四段式结构，行与行之间严格使用 **CRLF（Carriage Return + Line Feed，回车换行符 `\r\n`）** 分隔，头部与消息体之间必须有一个**空行（`\r\n`）**：

```text
+--------------------------------------------------+
| 起始行 (Request Line / Status Line)       \r\n   |
+--------------------------------------------------+
| 头部字段 1: 值                            \r\n   |
| 头部字段 2: 值                            \r\n   |
+--------------------------------------------------+
| 空行 (标记头部结束)                       \r\n   |
+--------------------------------------------------+
| 消息体 (Body，可选，由 Length/chunked 界定)      |
+--------------------------------------------------+
```

---

## HTTP 请求方法与安全性、幂等性矩阵

HTTP 请求起始行（Request Line）由“方法 + 请求目标（路径）+ 协议版本”三部分组成，例如 `GET /index.html HTTP/1.1`。

| 方法 | 请求路径示例 | 典型协议 | 说明 | 安全性（Safe） | 幂等性（Idempotent） |
|------|-------------|----------|------|----------------|----------------------|
| **GET** | `/users/1` | HTTP/1.1 | 获取指定资源 | 是 | 是 |
| **HEAD** | `/users/1` | HTTP/1.1 | 与 GET 相同，但**只返回响应头，不返回响应体**，常用于检查资源是否存在或大小 | 是 | 是 |
| **OPTIONS** | `/users` | HTTP/1.1 | 查询目标资源支持的 HTTP 方法或用于 **CORS（Cross-Origin Resource Sharing，跨源资源共享）** 预检请求 | 是 | 是 |
| **TRACE** | `/` | HTTP/1.1 | 沿路径回显请求报文，用于诊断（生产环境通常禁用，防 XST 攻击） | 是 | 是 |
| **POST** | `/users` | HTTP/1.1 | 提交数据，通常用于创建新资源或触发非幂等业务操作 | 否 | **否** |
| **PUT** | `/users/1` | HTTP/1.1 | **全量替换**目标资源；若资源不存在可按约定创建 | 否 | **是** |
| **PATCH** | `/users/1` | HTTP/1.1 | 对资源执行**局部修改**（如仅更新手机号） | 否 | **不保证**（取决于实现，如 `age + 1` 不幂等） |
| **DELETE** | `/users/1` | HTTP/1.1 | 删除指定资源 | 否 | **是** |
| **CONNECT** | `example.com:443` | HTTP/1.1 | 将连接切换为透明 TCP 隧道，常用于通过 HTTP 正向代理转发 HTTPS 加密流量 | 否 | 否 |

> **关键术语解释**：
> - **安全性（Safe）**：请求本身不应改变服务器上的资源状态（只读语义，不包含记录访问日志等无害副作用）。
> - **幂等性（Idempotent）**：**同一个请求执行 1 次和连续执行 N 次，对服务器资源产生的最终状态效果完全相同**。注意：**幂等性是 HTTP 方法（Method）的语义契约，而不是状态码的属性**！例如 `DELETE /users/1` 第一次返回 `204`，第二次返回 `404`，虽然响应状态码不同，但资源“已不存在”的状态一致，因此 `DELETE` 依然是幂等的。

---

## 常见请求头与响应头

### 1. 内容协商与客户端信息

```text
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8
Accept-Encoding: gzip, deflate, br, zstd
Accept-Language: zh-CN,zh;q=0.9
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0.0.0 Safari/537.36
```

- **`Accept`**：声明客户端期望接收的 **MIME（Multipurpose Internet Mail Extensions，多用途互联网邮件扩展）** 媒体类型及权重（`q` 越大越优先）。
- **`Accept-Encoding`**：声明支持的压缩算法，常见有 `gzip`、`deflate`、**`br`（Brotli，压缩率优于 gzip，现代浏览器广泛支持）** 和 **`zstd`（Zstandard，解压极快、压缩比高的新一代算法）**。
- **`Accept-Language`**：声明期望的内容语言。
- **`User-Agent`**：客户端软件标识。

### 2. `Content-Type`（媒体类型）

标明请求体或响应体的实际数据格式：

- 文本与网页：`text/html`、`text/plain`、`text/xml`、`text/css`、`application/javascript`
- 图片：`image/gif`、**`image/jpeg`**（注意：规范写法是 `image/jpeg`，**不是** `image/jpg`）、`image/png`、`image/webp`
- 数据与文档：`application/json`、`application/xml`、`application/xhtml+xml`、`application/atom+xml`、`application/pdf`、`application/msword`
- 二进制流：`application/octet-stream`（通用文件下载）
- 表单提交：
  - `application/x-www-form-urlencoded`：HTML `<form>` 默认编码，格式为 `key1=val1&key2=val2`
  - `multipart/form-data`：表单上传文件时使用，通过 `boundary` 分隔多个字段与二进制文件

### 3. `Content-Encoding`、`Content-Length` 与 `Transfer-Encoding`

- **`Content-Encoding`**：服务器实际采用的响应体压缩格式（如 `gzip`、`br`、`zstd`），客户端收到后按对应算法解压还原。
- **`Content-Length`**：消息体**传输编码后（例如压缩后）的精确字节数（单位：Byte）**。
  - ⚠️ **互斥规则**：`Content-Length` 与 `Transfer-Encoding: chunked` **互斥**，同一条消息中绝不能同时出现（否则容易引发 HTTP 请求走私攻击）。
- **`Connection`**：HTTP/1.1 **默认**启用 `keep-alive`（持久连接），允许在同一条 TCP 连接上连续发送多个 HTTP 请求与响应。

### 4. `Referer`（防盗链）

`Referer` 指示当前请求是从哪个页面链接发起的。服务端常据此实现基本的图片防盗链（若站外域名直接引用本站点图片，返回禁止占位图或 `403`）。不过需要注意，`Referer` 可被客户端伪造或通过 `Referrer-Policy` 隐藏。

### 5. `Cookie` 与 `Set-Cookie`

- **`Set-Cookie`（响应头）**：服务端向客户端下发 Cookie 时使用，并配合安全属性防范攻击：
  - **`HttpOnly`**：禁止前端 JavaScript（`document.cookie`）读取，有效缓解 **XSS（Cross-Site Scripting，跨站脚本攻击）** 窃取会话凭证。
  - **`Secure`**：仅允许通过 HTTPS 加密连接发送。
  - **`SameSite`**（`Strict` / `Lax` / `None`）：控制跨站请求是否携带 Cookie，用于防御 **CSRF（Cross-Site Request Forgery，跨站请求伪造）**。
  - **`Max-Age` / `Expires`**：控制 Cookie 的有效期；不设置则为会话级 Cookie（关闭浏览器后清除）。
- **`Cookie`（请求头）**：客户端后续访问同域/匹配路径时，自动携带有效 Cookie 回传给服务端。

---

## HTTP 缓存机制详解

HTTP 缓存分为**强缓存**和**协商缓存**两层，优先检查强缓存，过期后再进入协商缓存。

### 1. 强缓存（无需请求服务器）

- **`Cache-Control`**（HTTP/1.1，优先级高于 `Expires`）：
  - `max-age=3600`：资源在 3600 秒内处于**新鲜（fresh）**状态，浏览器直接读取本地缓存（不发网络请求）。
  - `no-cache`：**不是不缓存**！而是可以存本地，但**每次使用前都必须向服务器协商校验**资源是否仍然有效。
  - `no-store`：**完全不缓存**，请求和响应的任何内容都不允许落盘或留存在内存中。
  - `must-revalidate`：**重大纠偏**！它**只在缓存已经过期（stale）后**强制要求回源验证，绝不能在未联网或代理出错时继续返回陈旧副本；而在**缓存未过期（fresh）时，依然可以直接命中本地缓存**。
  - `public` / `private`：控制是否允许 CDN 等共享代理缓存（个人敏感数据应设为 `private`）。
- **`Expires`**（HTTP/1.0）：指定一个绝对过期时间（GMT 格式），缺点是依赖客户端本地时钟准确度，因此已被 `Cache-Control: max-age` 取代。

### 2. 协商缓存（回源询问是否更新）

当强缓存过期（或设置了 `no-cache`）时，客户端携带校验凭证向服务器发起条件请求：

**服务端首次响应头**：
- **`ETag`**：资源的唯一内容指纹（如 `"6051fa95-1a30e"`），只要内容改变，指纹随之改变。
- **`Last-Modified`**：资源的最后修改时间（精确到秒，如 `Sat, 21 Nov 2020 12:52:26 GMT`）。

**客户端再次请求头**（**直接原样回传，无需任何计算**）：
- **`If-None-Match`**：原样带上之前收到的 `ETag` 值（**优先级高于 `If-Modified-Since`**，因为 `Last-Modified` 只能精确到秒且内容不变但重新 touch 文件会导致误判）。
- **`If-Modified-Since`**：原样带上之前收到的 `Last-Modified` 值。

**服务端直接判定结果**（客户端无需再发“第二次请求”）：
- 资源**未变更**：服务端直接返回 **`304 Not Modified`**（**无响应体**），客户端复用本地缓存。
- 资源**已变更**：服务端在**同一次响应**中直接返回 **`200 OK` + 最新资源实体**以及新的 `ETag` / `Last-Modified`。

### 3. HTTP 强缓存与协商缓存完整决策时序图

```mermaid
sequenceDiagram
    autonumber
    participant Browser as 浏览器客户端
    participant Cache as 浏览器本地缓存
    participant Server as 源站服务器

    Note over Browser,Server: 场景一：首次访问资源 (本地无缓存)
    Browser->>Server: GET /app.js HTTP/1.1
    Server-->>Browser: 200 OK (Cache-Control max-age=60, ETag "v1", Body)
    Browser->>Cache: 写入资源与缓存元数据 (新鲜期 60s)

    Note over Browser,Cache: 场景二：60s 内再次访问 (强缓存命中)
    Browser->>Cache: 检查 /app.js 是否过期
    Cache-->>Browser: 未过期 (fresh)，直接返回本地缓存 (200 from cache)

    Note over Browser,Server: 场景三：60s 后过期，且资源未修改 (协商缓存命中)
    Browser->>Cache: 检查 /app.js，已过期 (stale)
    Cache-->>Browser: 取出旧 ETag "v1" (优先于 Last-Modified)
    Browser->>Server: GET /app.js (If-None-Match "v1")
    Note over Server: 比对当前 ETag 仍为 "v1"，未修改
    Server-->>Browser: 304 Not Modified (无响应体，刷新缓存有效期)
    Browser->>Cache: 读取本地旧 Body 展示

    Note over Browser,Server: 场景四：过期且资源已更新 (服务端直接返回新资源)
    Browser->>Server: GET /app.js (If-None-Match "v1")
    Note over Server: 比对当前 ETag 为 "v2"，已变化
    Server-->>Browser: 200 OK (ETag "v2", 新 Body)
    Browser->>Cache: 用新资源覆盖旧缓存
```

---

## HTTP 原生报文示例（严格遵循协议格式）

### 1. GET 请求与响应

请求报文：

```http
GET / HTTP/1.1
Host: localhost
```

响应报文：

```http
HTTP/1.1 200 OK
Server: nginx/1.18.0 (Ubuntu)
Date: Tue, 16 Mar 2021 08:50:12 GMT
Content-Type: text/html
Content-Length: 612
Last-Modified: Sat, 21 Nov 2020 12:52:26 GMT
Connection: keep-alive
ETag: "5fb90d8a-264"
Accept-Ranges: bytes

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
    body {
        width: 35em;
        margin: 0 auto;
        font-family: Tahoma, Verdana, Arial, sans-serif;
    }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and working. Further configuration is required.</p>
<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```

### 2. POST 请求与响应

注意请求体 `name=zhangsan&age=9` 的长度精确为 **19 字节**（`n-a-m-e-=-z-h-a-n-g-s-a-n-&-a-g-e-=-9`），因此 `Content-Length` 必须为 `19`：

```http
POST / HTTP/1.1
Host: localhost
Content-Type: application/x-www-form-urlencoded
Content-Length: 19

name=zhangsan&age=9
```

响应报文：

```http
HTTP/1.1 200 OK
Server: nginx/1.18.0 (Ubuntu)
Date: Tue, 16 Mar 2021 08:50:12 GMT
Content-Type: text/html
Content-Length: 612
Last-Modified: Sat, 21 Nov 2020 12:52:26 GMT
Connection: keep-alive
ETag: "5fb90d8a-264"
Accept-Ranges: bytes

<!DOCTYPE html>
...（此处省略 HTML 响应体）
```

### 3. HEAD 请求与响应（只返头部，无响应体）

```http
HEAD / HTTP/1.1
Host: localhost
```

```http
HTTP/1.1 200 OK
Server: nginx/1.18.0 (Ubuntu)
Date: Tue, 16 Mar 2021 11:30:23 GMT
Content-Type: text/html
Content-Length: 612
Last-Modified: Sat, 21 Nov 2020 12:52:26 GMT
Connection: keep-alive
ETag: "5fb90d8a-264"
Accept-Ranges: bytes
```

### 4. GET 请求图片（注意 `image/jpeg` 与方法对应）

要获取图片二进制主体，**必须使用 `GET`**（若用 `HEAD`，响应中不会包含图片字节流），且标准媒体类型为 **`image/jpeg`**：

```http
GET /a.jpg HTTP/1.1
Host: localhost
```

```http
HTTP/1.1 200 OK
Server: nginx/1.18.0 (Ubuntu)
Date: Tue, 16 Mar 2021 11:30:23 GMT
Content-Type: image/jpeg
Content-Length: 2345
Last-Modified: Sat, 21 Nov 2020 12:52:26 GMT
Connection: keep-alive
ETag: "5fb90d8a-264"
Accept-Ranges: bytes

(此处为 2345 字节的 JPEG 二进制图片数据...)
```

### 5. 协商缓存返回 `304 Not Modified`

```http
GET /a.jpg HTTP/1.1
Host: localhost
If-Modified-Since: Wed, 17 Mar 2021 12:48:21 GMT
If-None-Match: "6051fa95-1a30e"
```

```http
HTTP/1.1 304 Not Modified
Server: nginx/1.18.0 (Ubuntu)
Date: Wed, 17 Mar 2021 13:33:04 GMT
Last-Modified: Wed, 17 Mar 2021 12:48:21 GMT
Connection: keep-alive
ETag: "6051fa95-1a30e"
```

---

## HTTP 常见状态码（RFC 9110）

状态码按首位数字分为 5 大类：`1xx` 信息响应、`2xx` 成功、`3xx` 重定向、`4xx` 客户端错误、`5xx` 服务端错误。

| 状态码 | 标准原因短语 | 说明与典型场景 |
|--------|-------------|----------------|
| **101** | Switching Protocols | 协议切换成功（如升级为 **WebSocket**） |
| **200** | OK | 请求成功，返回所请求的资源数据 |
| **201** | Created | 请求成功并创建了新资源（常用于 POST/PUT） |
| **202** | Accepted | 请求已接受，进入后台异步队列处理 |
| **204** | No Content | 请求成功，但无响应体返回（常用于 DELETE 或无需回传数据的 PUT） |
| **301** | Moved Permanently | 永久重定向（浏览器会缓存跳转目标，可能改变原请求方法） |
| **302** | Found | 临时重定向（历史实现中常把 POST 改为 GET） |
| **304** | Not Modified | 协商缓存命中，资源未修改，直接复用本地缓存 |
| **307** | Temporary Redirect | 临时重定向（**严格保持原请求方法与请求体不变**） |
| **308** | Permanent Redirect | 永久重定向（**严格保持原请求方法与请求体不变**） |
| **400** | Bad Request | 客户端请求语法或参数格式有误，服务器无法解析 |
| **401** | Unauthorized | **未认证（未登录、令牌缺失、过期或凭证无效）**，客户端需先完成身份认证 |
| **403** | Forbidden | **已认证但无权限**（服务器认识你是谁，但禁止你访问该资源） |
| **404** | Not Found | 请求的资源不存在 |
| **405** | Method Not Allowed | 请求方法不被目标资源允许（如对只读接口发 `DELETE`） |
| **406** | Not Acceptable | 服务器无法生成满足请求头 `Accept` 条件的表示格式 |
| **410** | Gone | 资源被永久删除且不会再恢复（语义比 `404` 更强） |
| **422** | Unprocessable Content | 请求语法正确，但语义/业务校验失败（RFC 9110 新名称，旧称 `Unprocessable Entity`） |
| **429** | Too Many Requests | 客户端请求频率超过限流阈值（通常配合 `Retry-After` 响应头） |
| **500** | Internal Server Error | 服务器内部发生未预期异常 |
| **502** | Bad Gateway | 网关或反向代理（如 Nginx）从上游服务（如 php-fpm、后端微服务）收到无效响应或连接被拒 |
| **503** | Service Unavailable | 服务器暂时过载或维护中，无法处理请求 |
| **504** | Gateway Timeout | 网关或代理在规定时间内未能从上游服务收到响应（超时） |

> **极易混淆纠偏：`401` vs `403`**
> 记住一句话：**`401` 是“你是谁？”（未认证 / Authentication 失败），`403` 是“我知道你是谁，但你不能进！”（无权限 / Authorization 失败）**。

---

## 持久连接与分块传输编码（`chunked`）

### 1. 纠偏：`Content-Length` 收满并不会断开 TCP 连接！

早期 HTTP/1.0 默认是“短连接”（每次请求完成后关闭 TCP 连接），而 **HTTP/1.1 默认是持久连接（`Connection: keep-alive`）**。

当服务器在响应中给出 `Content-Length` 时，它只是用来**界定这一条 HTTP 响应消息在哪里结束**，好让客户端知道可以开始解析完整响应并在同一条 TCP 连接上继续发送下一个请求——**收满字节数并不会断开 TCP 连接**（除非显式声明了 `Connection: close` 或到达空闲超时）。

### 2. 纠偏：分块传输是 `Transfer-Encoding: chunked`

当服务器需要边生成数据边推送（例如动态流式响应、大文件导出、SSE 前身），事先无法知道整个响应体的总长度时，可以省略 `Content-Length`，改用：

```http
Transfer-Encoding: chunked
```

> **严重错误提醒**：分块传输的响应头**绝不是** `Content-Type: chunked`！`Content-Type` 只描述数据格式（如 `text/html`），`Transfer-Encoding` 才描述传输编码方式。

分块传输的报体格式由“十六进制长度 + `\r\n` + 数据块 + `\r\n`”重复构成，并以一个长度为 `0` 的空块结尾：

```text
5\r\n
Hello\r\n
6\r\n
 World\r\n
0\r\n
\r\n
```

---

## 无状态与身份认证：Cookie、Session 与 JWT

HTTP 本身是**无状态（Stateless）**协议：服务器默认不会记住“这次请求”和“上次请求”是不是同一个用户发来的。为了维持登录态，常见有以下三种方案：

### 1. Cookie + Session 认证时序图

```mermaid
sequenceDiagram
    autonumber
    participant Browser as 浏览器客户端
    participant Server as Web 服务器
    participant Store as Session 存储 (内存 / Redis)

    Browser->>Server: POST /login (用户名 + 密码)
    Server->>Server: 校验账号密码正确
    Server->>Store: 创建 Session (保存 userId, 角色, 过期时间) 并生成随机 sessionId
    Store-->>Server: 保存成功 (sessionId = abc123)
    Server-->>Browser: 200 OK (Set-Cookie sessionId=abc123 HttpOnly Secure SameSite=Lax)

    Note over Browser,Server: 后续请求自动携带 Cookie
    Browser->>Server: GET /api/profile (Cookie sessionId=abc123)
    Server->>Store: 根据 abc123 查询 Session 数据
    Store-->>Server: 返回用户信息 (userId=1001)
    Server-->>Browser: 200 OK (返回用户个人资料)
```

### 2. Cookie / Session / JWT 对比

| 维度 | 纯 Cookie（存业务数据） | Cookie + Session | JWT（JSON Web Token） |
|------|------------------------|------------------|------------------------|
| **状态存放位置** | 客户端浏览器 | **服务端**（内存 / Redis），客户端仅存随机 ID | **无状态自包含**：签名的载荷存放在客户端 |
| **安全性** | 低（易篡改，除非签名/加密） | 高（敏感信息不暴露给客户端） | 中高（**防篡改但不加密**，勿放密码等机密） |
| **服务端扩展性** | 高 | 需共享 Session 存储（如 Redis 集群） | 极高（任意实例凭密钥即可验签） |
| **主动注销/踢下线** | 困难 | **非常简单**（删除 Redis 记录即失效） | 较难（签发后在有效期内天然有效，需额外黑名单） |
| **典型适用场景** | 偏好设置、非敏感状态 | 传统 Web 应用、对即时踢下线要求高的后台 | 微服务间鉴权、移动端 App API、前后端分离单点登录 |

---

## 实时通信演进：短轮询 / 长轮询 / SSE / WebSocket

原文提及的“反向 Ajax（Comet / Server Push）”是早期浏览器为了实现服务端主动推消息而采用的技巧。现代 Web 实时通信方案对比如下：

| 方案 | 协议基础 | 通信方向 | 实现原理与特点 | 典型场景 |
|------|----------|----------|----------------|----------|
| **短轮询（Short Polling）** | HTTP | 客户端拉 | 客户端定时器每隔 N 秒发一次请求；简单但大量空响应浪费带宽 | 低频状态检查 |
| **长轮询（Long Polling）** | HTTP | 伪推送 | 服务端收到请求后**挂起不立即返回**，直到有新数据或超时才响应，客户端随即发起下一次请求 | 早期聊天室、简单消息通知 |
| **SSE（Server-Sent Events）** | HTTP（`text/event-stream`） | **单向**（服务端 → 客户端） | 基于持久 HTTP 连接流式推送文本事件，浏览器原生支持自动重连（`EventSource`） | **AI 大模型流式输出（Token 逐字打字）**、股价/监控大盘 |
| **WebSocket** | `ws://` / `wss://`（经 HTTP `101` 升级） | **全双工**（双向实时） | 建立一次连接后可随时双向发送二进制/文本帧，开销极低 | 在线协作编辑、网页游戏、IM 实时聊天 |

---

## HTTP/1.0、HTTP/1.1、HTTP/2 与 HTTP/3 全面演进

| 特性维度 | HTTP/1.0 | HTTP/1.1 | HTTP/2 | HTTP/3 |
|----------|----------|----------|--------|--------|
| **传输层协议** | TCP | TCP | TCP（通常配合 TLS） | **QUIC（基于 UDP）** |
| **连接复用** | 默认短连接 | 默认持久连接（`keep-alive`），可**共用连接**但请求串行 | **多路复用**（同一 TCP 连接并发交错传输多个 Stream） | 原生多路复用（每个 Stream 独立） |
| **报文格式** | 文本 | 文本 | **二进制分帧**（Frame） | 二进制分帧 |
| **头部压缩** | 无 | 无（重复发送冗长文本头） | **HPACK**（静态表 + 动态表 + 哈夫曼编码） | **QPACK**（适配乱序传输） |
| **应用层队头阻塞** | 严重 | **存在**（同连接内前一个响应未完成，后续响应阻塞） | **已解决** | **已解决** |
| **传输层队头阻塞** | 存在（TCP） | 存在（TCP） | **仍存在**（丢 1 个 TCP 包会卡住同连接内所有 Stream） | **彻底解决**（单 Stream 丢包不影响其他 Stream） |
| **明文 vs 加密** | 明文为主 | 明文 / HTTPS | 协议允许 **`h2c`（明文）**，但主流浏览器**仅支持 `h2`（经 TLS ALPN 协商）** | 强制内置 TLS 1.3 加密 |
| **网络切换/迁移** | 需重建 TCP | 需重建 TCP | 需重建 TCP | 支持 **Connection ID 连接迁移**（Wi-Fi 切 5G 不断连） |

> **术语说明**：
> - **ALPN（Application-Layer Protocol Negotiation，应用层协议协商）**：在 TLS 握手期间直接协商使用 `h2`（HTTP/2）还是 `http/1.1`，避免多花一次往返。
> - **队头阻塞（Head-of-Line Blocking，HOL Blocking）**：队列中排在前面的请求/数据包延迟或丢失时，导致后面本已就绪的数据被迫等待的现象。

### HTTP/1.1 队头阻塞 vs HTTP/2 多路复用对比时序图

```mermaid
sequenceDiagram
    autonumber
    participant C1 as HTTP/1.1 客户端
    participant S1 as HTTP/1.1 服务端
    participant C2 as HTTP/2 客户端
    participant S2 as HTTP/2 服务端

    Note over C1,S1: HTTP/1.1 (共用同一条 TCP 连接，但必须严格排队)
    C1->>S1: GET /slow-api (请求 1)
    Note over S1: 服务端处理慢 (耗时 500ms)
    S1-->>C1: 200 OK (/slow-api 响应 1)
    Note over C1,S1: 必须等响应 1 返回，才能在同一连接发请求 2
    C1->>S1: GET /style.css (请求 2，被队头阻塞)
    S1-->>C1: 200 OK (/style.css 响应 2)

    Note over C2,S2: HTTP/2 (单 TCP 连接内多路复用，二进制帧按 Stream ID 交错传输)
    C2->>S2: Stream 1 HEADERS (GET /slow-api)
    C2->>S2: Stream 3 HEADERS (GET /style.css，无需等待 Stream 1)
    S2-->>C2: Stream 3 HEADERS + DATA (/style.css 立即先返回)
    Note over S2: Stream 1 仍在后台计算，不阻塞 Stream 3
    S2-->>C2: Stream 1 HEADERS + DATA (/slow-api 随后返回)
```
