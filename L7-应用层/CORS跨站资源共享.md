# CORS 跨源资源共享（原名：跨站资源共享）

> **术语勘误说明**：为保持仓库文件引用兼容，本文件保留原文件名 `CORS跨站资源共享.md`，但 **CORS** 的规范中文译名是 **跨源资源共享（Cross-Origin Resource Sharing）**，而非“跨站资源共享”。理解“源（Origin）”与“站（Site）”的区别，是掌握浏览器安全模型的起点。

---

## 一、核心概念：同源（Same-Origin）vs 同站（Same-Site）

- **SOP（Same-Origin Policy，同源策略）**：浏览器最基础的安全边界。它限制了一个源加载的文档或脚本，不能随意**读取**来自另一个源的资源（但默认允许发起如 `<img>`、`<script>`、`<form>` 等部分跨源嵌入或提交）。
- **源（Origin）**：由 **`协议（Scheme） + 主机名（Host） + 端口（Port）`** 三元组共同决定。三者完全相同才算“同源”。
- **站（Site）**：由 **`协议（Scheme） + eTLD+1（有效顶级域名 + 一级子域，即 Registrable Domain 可注册域名）`** 决定（现代浏览器定义的 *Schemeful Same-Site*）。例如 `.com`、`.co.uk`、`.github.io` 属于 **PSL（Public Suffix List，公共后缀列表）** 中的有效顶级域名（eTLD）。

### 同源与同站对比示例

以基准页面 `https://app.example.com:443/index.html` 为例：

| 目标 URL | 协议 | 主机 | 端口 | 是否同源（Same-Origin） | 是否同站（Same-Site） | 原因说明 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `https://app.example.com/api` | `https` | `app.example.com` | `443`（默认） | 是 | 是 | 三元组完全一致 |
| `https://api.example.com/v1` | `https` | `api.example.com` | `443` | **否（跨源）** | **是（同站）** | 子域名不同，但同属 `https://example.com` |
| `http://app.example.com/api` | `http` | `app.example.com` | `80` | **否（跨源）** | **否（跨站）** | 协议不同（Schemeful 规则下也跨站） |
| `https://app.example.com:8443/api` | `https` | `app.example.com` | `8443` | **否（跨源）** | **是（同站）** | 端口不同导致跨源，但协议和 eTLD+1 相同 |
| `https://example.org/api` | `https` | `example.org` | `443` | **否（跨源）** | **否（跨站）** | 可注册域名不同 |

> **一句话区分**：**CORS**、**SOP** 管的是 **Origin（跨源）**；Cookie 的 **`SameSite`** 属性管的是 **Site（跨站）**。

---

## 二、安全背景：XSS 与 CSRF

在理解 CORS 为什么这样设计之前，必须先分清前端最经典的两大攻击：**XSS** 与 **CSRF**。

### 1. XSS（Cross-Site Scripting，跨站脚本攻击）

攻击者将恶意的 JavaScript 代码注入到受信任的网页中，当其他用户浏览该页面时，浏览器把恶意代码当成站内正常脚本执行，从而窃取非 `HttpOnly` Cookie、篡改页面、发起冒充请求或进行钓鱼。

| XSS 类型 | 攻击原理 | 典型场景 |
| :--- | :--- | :--- |
| **存储型（Stored XSS）** | 恶意脚本被持久化保存到服务端数据库，所有访问该页面的用户都会中招（危害最大）。 | 论坛评论区、用户昵称、工单详情未转义直接渲染。 |
| **反射型（Reflected XSS）** | 恶意脚本放在 URL 查询参数中，服务端未过滤直接拼接回响应 HTML 返回给受害者。 | 搜索框、错误提示页 URL（需诱骗用户点击特制链接）。 |
| **DOM 型（DOM-based XSS）** | 恶意脚本完全在客户端由 JS 读取 `location.hash` / `URL` 等数据后写入危险 DOM API 触发，不一定经过服务端。 | `element.innerHTML = location.search`、`eval()`、`document.write()`。 |

**核心防御手段**：

1. **输出编码与转义**：按上下文（HTML 文本、HTML 属性、JS 字符串、URL）进行严格转义；避免 `innerHTML` 等危险 API，优先使用 `textContent` 或现代前端框架（React/Vue）的安全绑定。
2. **CSP（Content Security Policy，内容安全策略）**：通过 HTTP 响应头限制允许加载和执行的脚本来源，禁止内联恶意脚本。
3. **Cookie 加固**：对会话 Cookie 设置 **`HttpOnly`**（禁止 JS 通过 `document.cookie` 读取）和 **`Secure`**（仅限 HTTPS 传输）。

### 2. CSRF（Cross-Site Request Forgery，跨站请求伪造）

攻击者诱骗已登录目标网站的用户访问恶意网站，利用**浏览器在跨站请求中自动携带目标网站 Cookie 的特性**，冒充用户身份向目标网站发起非本意的写操作（如转账、改密、删数据）。

```mermaid
sequenceDiagram
    participant Victim as 用户浏览器
    participant Bank as 合法站点A(example.com)
    participant Evil as 恶意站点B(evil.com)

    Victim->>Bank: 1. 输入账号密码登录
    Bank-->>Victim: 2. 登录成功, 下发会话 Cookie
    Note over Victim: 浏览器已保存站点A的登录态 Cookie
    Victim->>Evil: 3. 同一浏览器新标签页访问恶意网站B
    Evil-->>Victim: 4. 返回含隐藏表单或 img 的恶意页面
    Victim->>Bank: 5. 浏览器自动向A发送请求(并默认携带A的Cookie)
    Note over Bank: 若无CSRF防护, 站点A误以为是用户本人操作并执行
```

**CSRF 核心防御手段**：

1. **`SameSite` Cookie 属性**（现代浏览器最有效的防线）：
   - `Strict`：完全禁止跨站请求携带 Cookie（最安全，但从外部链接跳转过来时需重新登录）。
   - `Lax`（现代 Chrome/Firefox 默认值）：允许顶层导航的 `GET` 等安全请求携带 Cookie，拦截跨站 `POST` 表单、AJAX、iframe 等请求。
   - `None; Secure`：显式允许跨站携带 Cookie，**必须同时设置 `Secure`**（仅 HTTPS 生效）。
2. **Anti-CSRF Token**：服务端为会话或表单下发不可预测的随机 Token，提交时通过自定义请求头或表单字段回传并校验（攻击者受同源策略限制无法读取该 Token）。
3. **校验 `Origin` / `Referer` 与 `Sec-Fetch-Site` 请求头**：服务端检查请求来源是否为受信任源；现代浏览器发送的 `Sec-Fetch-Site`（取值 `same-origin`、`same-site`、`cross-site`、`none`）属于禁止 JS 伪造的元数据请求头，非常适合辅助拦截跨站攻击。
4. **避免用 `GET` 执行有副作用的写操作**，对高危操作增加二次验证（如密码、短信验证码）。

### 3. XSS vs CSRF vs CORS 对比

| 对比维度 | XSS | CSRF | CORS |
| :--- | :--- | :--- | :--- |
| **本质定位** | 安全漏洞（代码注入） | 安全漏洞（请求伪造） | 安全机制（受控放宽同源策略） |
| **攻击方式** | 在**目标站点**注入并执行恶意 JS | 在**第三方站点**借用浏览器登录态发请求 | 配置错误时会扩大数据泄露与跨源风险 |
| **是否能读响应** | **能**（与目标站同源，可读响应与非 `HttpOnly` Cookie） | **不能**（受 SOP 限制，通常只管“盲发”） | 取决于服务端是否返回合法的 `Access-Control-Allow-Origin` |
| **是否需要用户登录** | 不一定 | 通常需要受害者已登录目标站点 | 携带凭证时才依赖用户登录态 |
| **防御/治理核心** | 输入校验、输出转义、CSP、`HttpOnly` | `SameSite` Cookie、CSRF Token、校验 `Origin`/`Sec-Fetch-Site` | 精确 Origin 白名单、禁止盲目反射、配 `Vary: Origin` |

---

## 三、CORS 机制详解

早年为了绕过同源策略进行跨源读取，开发者常用同源反向代理、**JSONP（JSON with Padding，填充式 JSON）** 等变通方案，但 JSONP 仅支持 `GET` 且易引发 XSS。为此，W3C 提出了 **CORS（Cross-Origin Resource Sharing，跨源资源共享）**；如今 CORS 规范已不再是独立的 XMLHttpRequest v2 草案，而是**正式整合进了 WHATWG Fetch Standard（Fetch 标准）**，统一约束 `fetch()`、`XMLHttpRequest`、字体加载、ES Module 等几乎所有跨源请求。

浏览器将跨源请求分为两类：**简单请求（Simple Request）** 和 **非简单请求（需预检请求 Preflighted Request）**。

### 1. 简单请求（Simple Request）的判定条件

根据现行 **WHATWG Fetch Standard**，只有**同时满足以下全部条件**的请求才属于简单请求：

1. **HTTP 请求方法**只能是以下 3 种之一：
   - `GET`
   - `HEAD`
   - `POST`
2. **自定义请求头**除浏览器自动添加的默认头外，只能包含 **CORS 安全列表请求头（CORS-safelisted request-header）**：
   - `Accept`
   - `Accept-Language`
   - `Content-Language`
   - `Content-Type`（其 MIME 类型去掉 `; charset=...` 等参数后，只能是下面 3 种之一）：
     - `application/x-www-form-urlencoded`
     - `multipart/form-data`
     - `text/plain`
   - `Range`（仅限简单字节范围格式，例如 `bytes=0-100`，不支持多段范围）
   > **规范更新提示**：早期规范中的 `Last-Event-ID` 已从简单请求头白名单中**移出**（使用时会触发预检）。另外，所有安全列表请求头的值均受总长度等安全约束（如不含危险控制字符、总长度不超过 128 字节）。
3. **无上传进度监听器**：若使用 `XMLHttpRequest`，`xhr.upload` 对象上不能注册任何事件监听器（例如 `xhr.upload.onprogress`）。
4. **请求体不是流对象**：请求体不能使用 `ReadableStream` 对象。

只要**违反上述任意一条**（例如使用 `PUT`/`DELETE`、发送 `Content-Type: application/json`、携带 `Authorization` 自定义头），请求就属于**非简单请求**。

### 2. 简单请求通信流程

对于简单请求，浏览器**直接发出**跨源 HTTP 请求，并自动在请求头中加上 `Origin` 字段。服务端返回响应后，浏览器再决定是否允许 JS 读取响应内容。

```mermaid
sequenceDiagram
    participant JS as 前端脚本(JS)
    participant Browser as 浏览器内核
    participant Server as 跨源服务端(api.example.net)

    JS->>Browser: 发起简单请求 GET /public-data
    Browser->>Server: GET /public-data (自动附加 Origin: https://app.example.com)
    Note over Server: 服务端已收到并处理该请求
    Server-->>Browser: 200 OK (响应头含或不含 Access-Control-Allow-Origin)
    alt 响应头 ACAO 匹配当前 Origin 或为 "*" (无凭证时)
        Browser-->>JS: 允许 JS 读取响应体与安全响应头
    else 响应头缺失 ACAO 或不匹配
        Browser-->>JS: 拦截响应并抛出 CORS 错误(状态码即使为200也不可读)
    end
```

**请求示例**：

```http
GET /cors HTTP/1.1
Host: api.example.net
Origin: https://app.example.com
Accept-Language: zh-CN,zh;q=0.9
```

**响应示例**：

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
Access-Control-Expose-Headers: X-Request-Id
Vary: Origin
Content-Type: application/json; charset=utf-8
```

#### 核心响应头说明

1. **`Access-Control-Allow-Origin`（简称 ACAO，必需）**
   - 指定允许读取该响应的源，只能是**单个具体源**（如 `https://app.example.com`）或通配符 `*`（不允许逗号分隔多个源）。
   - 如果服务端根据请求 `Origin` 动态匹配白名单后返回不同值，**必须同时返回 `Vary: Origin`**，否则 CDN 或浏览器缓存会把发给 A 源的响应头错误缓存并复用给 B 源。
2. **`Access-Control-Allow-Credentials`（可选）**
   - 仅允许取值为 `true`，表示允许前端在携带凭证（Cookie、HTTP 认证信息、TLS 客户端证书）时读取响应。不需要时直接省略该响应头（不要设为 `false`）。
3. **`Access-Control-Expose-Headers`（可选）**
   - 跨源请求时，JS（`xhr.getResponseHeader()` / `response.headers.get()`）默认只能读取以下 **7 个 CORS 安全列表响应头（CORS-safelisted response-header）**：
     - `Cache-Control`
     - `Content-Language`
     - `Content-Length`（现代 Fetch 标准新增）
     - `Content-Type`
     - `Expires`
     - `Last-Modified`
     - `Pragma`
   - 若想让前端 JS 读取其他自定义响应头（如 `X-Request-Id`、`Authorization`），必须在此头中显式列出。

---

### 3. 凭证传递（`withCredentials` / `credentials`）规则

跨源请求默认**不会**发送和接收 Cookie、HTTP Basic 认证等凭证：

- **现代浏览器默认值**：`XMLHttpRequest` 的 `xhr.withCredentials` 默认为 **`false`**；Fetch API 的 `credentials` 默认为 **`'same-origin'`**（同源带凭证，跨源不带）。
- 要让跨源请求携带 Cookie，**两端必须同时配合**：
  1. 客户端显式开启：
     ```javascript
     // XMLHttpRequest
     const xhr = new XMLHttpRequest();
     xhr.withCredentials = true;

     // Fetch API（推荐）
     fetch('https://api.example.net/profile', {
       method: 'GET',
       credentials: 'include',
     });
     ```
  2. 服务端显式返回：`Access-Control-Allow-Credentials: true`。
- **严禁通配符铁律**：当请求携带凭证（`credentials: 'include'`）时，以下所有 CORS 响应头**均不能使用 `*`**：
  - `Access-Control-Allow-Origin`（必须回显具体且合法的源）
  - `Access-Control-Allow-Methods`（`*` 不被当作通配符）
  - `Access-Control-Allow-Headers`（`*` 不被当作通配符）
  - `Access-Control-Expose-Headers`（`*` 不被当作通配符）
- **跨站 Cookie 限制**：如果前端与后端不仅跨源，还**跨站（Cross-Site）**，后端下发的 Cookie 必须设置 **`SameSite=None; Secure`** 且全站走 HTTPS，否则现代浏览器依然不会随跨站请求发送该 Cookie。
- **无法突破的底线**：即便配置了 `withCredentials = true`，前端 JS **永远只能读取到响应体和被暴露的响应头**，绝不可能通过 `document.cookie` 读取到其他源的 Cookie，也**永远读取不到 `HttpOnly` Cookie 的明文**。

---

### 4. 非简单请求与预检请求（Preflight）

当请求不符合简单请求条件时（例如 `PUT`/`DELETE`、发送 `Content-Type: application/json`、附带 `Authorization` 头），浏览器会在正式请求之前先自动发送一次 **`OPTIONS` 预检请求（Preflight Request）**，询问服务器是否允许该跨源操作。

> **两条铁律**：
> 1. 预检 `OPTIONS` 请求**永远不会携带用户凭证**（无 Cookie、无 `Authorization`），因此服务端不能对 `OPTIONS` 请求做登录鉴权拦截。
> 2. 预检响应的 HTTP 状态码**必须是 `2xx`**（推荐 `204 No Content` 或 `200 OK`），返回 `301`/`302` 重定向或 `401`/`403` 都会直接导致预检失败。

```mermaid
sequenceDiagram
    participant JS as 前端脚本(JS)
    participant Browser as 浏览器内核
    participant Server as 跨源服务端(api.example.net)

    JS->>Browser: 发起非简单请求 PUT /items/42 (含 Authorization 与 JSON Body)
    Note over Browser,Server: 阶段1：OPTIONS 预检请求(永不带 Cookie 或 Authorization)
    Browser->>Server: OPTIONS /items/42 (Origin, Access-Control-Request-Method, Access-Control-Request-Headers)
    alt 服务端返回 2xx 且 Allow-Origin/Methods/Headers 校验通过
        Server-->>Browser: 204 No Content (ACAO, Allow-Methods, Allow-Headers, Max-Age)
        Note over Browser: 按浏览器上限规则缓存预检结果
        Note over Browser,Server: 阶段2：发送正式跨源请求
        Browser->>Server: PUT /items/42 (携带 Origin, Authorization, 可选 Cookie, JSON Body)
        Server-->>Browser: 200 OK (含 Access-Control-Allow-Origin 等响应头)
        Browser-->>JS: 返回响应数据
    else 预检返回非 2xx 或 CORS 头不匹配
        Server-->>Browser: 403 Forbidden 或缺失 CORS 响应头
        Browser-->>JS: 直接阻止发送正式 PUT 请求并抛出 CORS 错误
    end
```

**前端示例代码**：

```javascript
fetch('https://api.example.net/items/42', {
  method: 'PUT',
  headers: {
    'Authorization': 'Bearer <ACCESS_TOKEN>',
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ name: 'demo' }),
});
```

**1）浏览器发送的预检请求头**：

```http
OPTIONS /items/42 HTTP/1.1
Host: api.example.net
Origin: https://app.example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: authorization,content-type
```

- `Access-Control-Request-Method`（必需）：声明正式请求将使用的 HTTP 方法。
- `Access-Control-Request-Headers`（可选）：以逗号分隔，声明正式请求将携带的非安全列表请求头。

**2）服务端允许时的预检响应头**：

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Authorization, Content-Type
Access-Control-Allow-Credentials: true
Access-Control-Max-Age: 7200
Vary: Origin
```

- **`Access-Control-Allow-Methods`**：列出服务端允许的跨源 HTTP 方法（可包含多个，减少后续预检）。
- **`Access-Control-Allow-Headers`**：列出允许的非安全列表请求头。
- **`Access-Control-Max-Age`**：指定预检结果的缓存时长（单位：秒）。

> **浏览器缓存上限纠偏**：即使服务端把 `Access-Control-Max-Age` 设成 `1728000`（20 天），浏览器也会强制截断为自身的上限：
> - **Chromium 内核（Chrome / Edge）**：上限 **7200 秒（2 小时）**
> - **Firefox**：上限 **86400 秒（24 小时）**
> - **Safari（WebKit）**：上限 **600 秒（10 分钟）**
>
> 另外，预检缓存的键包含 **`Origin` + 目标 URL**，且禁用浏览器缓存（DevTools 勾选 Disable cache）或无痕模式会使其失效。

**3）预检通过后的正式请求与响应**：

```http
PUT /items/42 HTTP/1.1
Host: api.example.net
Origin: https://app.example.com
Authorization: Bearer <ACCESS_TOKEN>
Content-Type: application/json

{"name":"demo"}
```

服务端返回正式响应时，**仍然必须携带 `Access-Control-Allow-Origin`**（以及必要时的 `Access-Control-Allow-Credentials`、`Access-Control-Expose-Headers`、`Vary: Origin`）。

---

## 四、Fetch API 的 `mode` 与 `credentials` 模式

使用 `fetch()` 时，了解以下两个选项可以避免绝大多数困惑：

| `mode` 选项 | 行为说明 |
| :--- | :--- |
| **`cors`**（跨源默认） | 遵守 CORS 协议。响应合法时可完整读取响应体与安全响应头；失败则抛错。 |
| **`same-origin`** | 强制只允许同源请求，发起任何跨源请求都会直接抛 `TypeError`。 |
| **`no-cors`** | 仅允许简单请求且不允许自定义头；返回 **Opaque（不透明）响应**（`status` 为 `0`，JS 读不到响应体和头），一般仅用于预缓存资源或上报埋点。 |

| `credentials` 选项 | 行为说明 |
| :--- | :--- |
| **`same-origin`**（默认） | 仅同源请求发送/接收 Cookie 等凭证。 |
| **`omit`** | 无论同源还是跨源，绝不发送/接收凭证。 |
| **`include`** | 无论同源还是跨源都发送/接收凭证（跨源时服务端必须配合 `Allow-Credentials: true` 且 `Allow-Origin` 不能为 `*`）。 |

---

## 五、主流跨域解决方案对比

| 方案 | 支持的 HTTP 方法 | 适用场景 | 优缺点 |
| :--- | :--- | :--- | :--- |
| **CORS** | **全部**（GET/POST/PUT/DELETE 等） | 现代前后端分离 API 标准方案 | 安全性与灵活性最佳；需服务端正确配置响应头。 |
| **反向代理（Nginx / BFF / 开发代理）** | **全部** | 同域网关聚合、本地开发调试、对接无法改头的第三方 API | 浏览器视角下变成**同源请求**，无预检开销，彻底绕过 CORS。 |
| **JSONP** | 仅 `GET` | 仅限兼容极老旧浏览器（如 IE8） | 通过动态 `<script>` 标签回调执行，易引入 XSS 且无法捕获 HTTP 错误码，**已淘汰**。 |
| **`postMessage`** | 不走 HTTP | 跨源窗口、`<iframe>`、Popup 标签页之间的双向通信 | 必须严格校验 `event.origin` 与目标 `targetOrigin`。 |
| **WebSocket** | WS/WSS 全双工长连接 | 实时聊天、行情推送、协同编辑 | 不受浏览器 CORS 限制，但服务端必须在握手阶段严格校验 `Origin` 头防止跨站 WebSocket 劫持（CSWSH）。 |

---

## 六、CORS 常见安全误区与高危错误配置

### 1. 纠偏常见安全误区

- **误区 1：“CORS 会导致 `HttpOnly` Cookie 被 JS 偷走”**
  **错误**。CORS 只决定浏览器是否允许 JS 读取跨源 HTTP 响应内容，永远不会让 JS 读取到 `HttpOnly` Cookie 的明文。若攻击者能通过 CORS 读取接口响应，偷走的是接口返回体里的业务敏感数据（如手机号、令牌、CSRF Token）。
- **误区 2：“所有跨源请求在被 CORS 拒绝时，服务端都没有执行”**
  **错误**。**非简单请求**确实会在预检失败时直接被浏览器拦截，服务端收不到正式请求；但**简单请求**会直接发送到服务端并被**先执行**，浏览器只在收到响应后阻止 JS 读取响应体。因此，服务端决不能把 CORS 当作 CSRF 防护！
- **误区 3：“手机 App / Postman 为什么不受 CORS 限制？”**
  **正确理解**：同源策略和 CORS 是**浏览器内核强制执行的客户端安全规则**。原生 App、命令行工具（如 `curl`）、Postman 和后端服务器之间的调用不会触发 CORS。

### 2. 真实世界的高危错误配置

| 高危错误配置 | 危害原理 | 正确做法 |
| :--- | :--- | :--- |
| **盲目反射请求 `Origin` + `Allow-Credentials: true`** | 服务端直接把请求头 `Origin` 原样填入 `Access-Control-Allow-Origin`，等效于允许任意网站带 Cookie 读取用户敏感数据，破坏同源防线。 | 使用服务端**精确白名单数组**严格比对完整 Origin（含协议和端口）。 |
| **信任 `Origin: null`** | 攻击者可通过沙箱 `<iframe sandbox>`、`data:` URL 或本地文件伪造 `Origin: null` 绕过白名单。 | 生产环境**禁止**将 `null` 加入允许列表。 |
| **正则校验不严谨** | 如 `endsWith("example.com")` 会匹配 `evil-example.com`；`startsWith("https://example.com")` 会匹配 `https://example.com.evil.com`；未转义点号 `.` 会匹配 `exampleXcom`。 | 解析 URL 后**精确全等匹配** `scheme`、`host`、`port`。 |
| **缺少 `Vary: Origin`** | 动态白名单返回 ACAO 但未带 `Vary: Origin`，可能导致 CDN 缓存污染或正常用户偶发 CORS 报错。 | 动态返回 ACAO 时**一律附加 `Vary: Origin`**。 |

### 3. PNA（Private Network Access，私有网络访问）

早期文章常提到的“公网恶意网页通过 `fetch('http://192.168.1.1/...')` 扫描并读取用户路由器/内网敏感接口”，在现代浏览器中已引入 **PNA（私有网络访问，原 CORS-RFC1918，现正演进为 LNA 本地网络访问）** 防御规范：当请求从更公开的地址空间（如公网 HTTPS）发往更私有的地址空间（如局域网 `192.168.x.x` 或本机 `127.0.0.1`）时，现代 Chromium 等浏览器会强制要求安全上下文并触发携带 `Access-Control-Request-Private-Network: true` 的预检（或浏览器用户权限确认），除非目标内网设备显式返回允许头，否则请求将被直接阻断。
