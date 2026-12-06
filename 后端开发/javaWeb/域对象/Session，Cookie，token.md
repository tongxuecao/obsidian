request：请求级别
session：会话(用户)级别，包括多个请求
application：servletcontext项目级别
## session
服务器为session对象生成一个sessionId，以cookie的形式发送给浏览器，当浏览器再次发送请求时，会携带着cookie一起发送给服务器，服务器通过sessionId找到session对象。


session生命周期：
1. session对象
	在服务器中session对象的创建到session对象的销毁。一般30min不访问，就会销毁。可以通过xml文件设置。
![[Pasted image 20261015234800.png]]
2. 关闭浏览器后，session对象的销毁流程
	对于保存sessionId的cookie，属于会话cookie，关闭浏览器后，cookie失效。sessionId就找不到了，再打开浏览器，就无法通过sessionId找到对应的对象，session对象在服务器中有超时销毁。

根据 HTTP 状态管理规范，如果一个 `Set-Cookie` 响应头中**既没有 `Max-Age`，也没有 `Expires` 属性**，那么这个 Cookie 就被视为**会话 Cookie**，用户代理（浏览器）应将其保留到“当前会话结束”。


**获取session对象**
`request.getSession(true)` 是 `HttpServletRequest` 接口的方法，作用是：**获取当前请求关联的 `HttpSession`；如果没有有效会话，就创建一个新的。**
`request.getSession(false)`如果没有有效会话，返回null。


禁用cookie后，url重写：会提高后端编程复杂度，不安全，现在基本上不用。![[Pasted image 20261016100357.png|625]]
利用session对象实现登录功能
``` text
┌─────────┐          ┌──────────────┐          ┌─────────────┐          ┌──────────┐
│ 浏览器   │          │   Filter     │          │ LoginServlet│          │  Session │
└────┬────┘          └──────┬───────┘          └──────┬──────┘          └────┬─────┘
     │ POST /login          │                         │                      │
     │─────────────────────>│                         │                      │
     │                      │ /login 在放行名单        │                      │
     │                      │────────────────────────>│                      │
     │                      │                         │ 校验用户名密码        │
     │                      │                         │ 创建新 Session       │
     │                      │                         │─────────────────────>│
     │                      │                         │ setAttribute(loginUser)
     │                      │                         │─────────────────────>│
     │  302 /main + Set-Cookie: JSESSIONID=ABC       │                      │
     │<──────────────────────────────────────────────│                      │
     │                      │                         │                      │
     │ GET /main            │                         │                      │
     │ Cookie: JSESSIONID=ABC                         │                      │
     │─────────────────────>│                         │                      │
     │                      │ /main 在放行名单         │                      │
     │                      │────────────────────────>│ (MainServlet)        │
     │                      │                         │ getSession(false)    │
     │                      │                         │─────────────────────>│
     │                      │                         │ getAttribute(loginUser)
     │                      │                         │<─────────────────────│
     │  200 主页 HTML        │                         │                      │
     │<──────────────────────────────────────────────│                      │
     │                      │                         │                      │
     │ GET /admin           │                         │                      │
     │ Cookie: JSESSIONID=ABC                         │                      │
     │─────────────────────>│                         │                      │
     │                      │ 不在放行名单             │                      │
     │                      │ 取 Session 判断          │                      │
     │                      │ loginUser != null → 放行 │                      │
     │                      │────────────────────────>│                      │
     │                      │                         │                      │
     │ GET /admin (未登录)   │                         │                      │
     │ 无 Cookie            │                         │                      │
     │─────────────────────>│                         │                      │
     │                      │ getSession(false)=null   │                      │
     │                      │ loginUser=null           │                      │
     │  转发 /login.jsp      │                         │                      │
     │<─────────────────────│                         │                      │
     │                      │                         │                      │
     │ GET /logout          │                         │                      │
     │─────────────────────>│                         │                      │
     │                      │ 放行到 LogoutServlet     │                      │
     │                      │────────────────────────>│                      │
     │                      │                         │ session.invalidate() │
     │                      │                         │─────────────────────>│ 销毁
     │  302 /login.jsp      │                         │                      │
     │<──────────────────────────────────────────────│                      │

```



## cookie
cookie也是一个对象，用于在客户端浏览器保存少量数据，由服务器生成，通过响应传递给浏览器，再次向生成cookie的域名发送请求时，会携带本地的cookie，发送到服务器。通过设置浏览器的属性，可以让cookie在浏览器上长时间保存。

### 一、Cookie 的本质与核心机制
- **本质**：由服务器生成并通过 HTTP 响应头发送给客户端（浏览器），保存在客户端本地的一小段纯文本键值对（Key-Value）。
    
- **产生原因**：**HTTP 协议是无状态的（Stateless）**，服务器无法区分两次连续请求是否来自同一客户端。Cookie 充当客户端的“临时身份证”或“状态凭据”。
- **生命周期闭环**：
    1. **下发**：客户端发起请求，服务端通过响应头 `Set-Cookie` 指令将数据写入客户端。
    2. **保存**：客户端根据指令将 Cookie 存储于内存或本地磁盘。
    3. **回传**：后续在符合条件（同域、路径有效、未过期）的请求中，客户端自动在请求头添加 `Cookie` 字段发往服务端。


### 二、Cookie 相关的 HTTP 报文标头

#### 1. 响应头：`Set-Cookie`

由服务端返回，通知客户端存储 Cookie。格式如下：
``` HTTP
Set-Cookie: <name>=<value>[; Expires=<date>][; Max-Age=<seconds>][; Domain=<domain>][; Path=<path>][; Secure][; HttpOnly][; SameSite=Strict|Lax|None]
```
> **注意**：每个 `Set-Cookie` 标头只能设置一条 Cookie。若服务端需同时下发多条，需返回多个独立的 `Set-Cookie` 标头行。

#### 2. 请求头：`Cookie`
客户端发起后续请求时自动附带，格式紧凑，**只携带键值对，不携带任何配置属性**：
``` HTTP
Cookie: name1=value1; name2=value2; name3=value3
```

### 三、Cookie 属性详解

|**属性 Key**|**说明与作用**|**典型示例 / 取值**|
|---|---|---|
|**Name=Value**|Cookie 的核心数据项（键值对）。内容通常经 URL 编码或加密。|`JSESSIONID=A1B2C3D4`|
|**Expires**|Cookie 的具体过期时间（必须为 GMT/UTC 格式绝对时间）。|`Expires=Wed, 21 Oct 2026 07:28:00 GMT`|
|**Max-Age**|Cookie 的存活时长（以秒为单位的相对时间）。优先级高于 `Expires`。`<= 0` 表示立即失效删除。|`Max-Age=3600`（存活 1 小时）|
|**Domain**|指定哪些域名及子域名可以接收此 Cookie。若不显式指定，默认为当前主机名（不含子域名）。|`Domain=example.com`|
|**Path**|指定请求路径的前缀必须包含该路径才允许携带 Cookie。默认为当前路径。|`Path=/web02`|
|**Secure**|指示该 Cookie **只能通过加密的 HTTPS 协议传输**，明文 HTTP 请求不会携带，防止网络监听。|独立标志（布尔型，无值）|
|**HttpOnly**|禁止通过客户端脚本（如 `document.cookie`）读取该 Cookie。核心防范 **XSS（跨站脚本攻击）** 窃取会话凭证。|独立标志（布尔型，无值）|
|**SameSite**|控制跨站请求（Cross-Site）时是否发送 Cookie，核心防范 **CSRF（跨站请求伪造）** 攻击。|`Strict` / `Lax`（现代浏览器默认） / `None`|

> **SameSite 取值解析**：
> 
> - `Strict`：严格模式，任何跨站请求（包括点击链接跳转）都不携带 Cookie。
> - `Lax`：宽松模式，导航到目标网址的 GET 请求会携带，但跨站表单 POST、`<img>`、`<iframe>` 请求不会携带。
> - `None`：跨站请求均可携带，但必须同时设置 `Secure` 属性（即依赖 HTTPS）。

### 五、Cookie 与 Session 的协作关系（以 Java Web 为例）

```
[浏览器 Client]                                      [服务器 Tomcat]
       |                                                    |
       |  1. 首次请求 (无 Cookie)                           |
       | -------------------------------------------------> |
       |                                                    | 执行 request.getSession()
       |                                                    | 创建 Session 内存对象
       |                                                    | 生成唯一 sessionId
       |  2. 响应: Set-Cookie: JSESSIONID=xxx; Path=/...    |
       | <------------------------------------------------- |
       |                                                    |
       |  3. 二次请求: Cookie: JSESSIONID=xxx               |
       | -------------------------------------------------> |
       |                                                    | 根据 sessionId 检索对应会话
```

- **Session 存在于服务端**（内存或 Redis 中），用于存储用户敏感状态与私有数据。
- **Cookie 存在于客户端**，仅作为携带标识符（如 `JSESSIONID`、`token`）的桥梁，避免暴露业务数据。

## Token
Token是一种代表用户身份和权限的凭证，它是在用户成功登录后由服务器生成并返回给客户端的一串随机字符串。客户端在后续请求中携带这个Token来证明自己的身份，而无需每次都发送用户名和密码。

Token 的工作流程

1. 客户端发送登录请求
2. 服务器验证用户名和密码，生成Token，Token 和用户 id 关联存储到数据库表中，然后将 Token 响应给客户端
3. 客户端存储Token（通常在localStorage或cookie中）
4. 后续请求携带Token
5. 服务器验证Token并处理请求

Token 为什么更安全

| **方案**    | **直接存储用户名**     | **存储 Token**      |
| --------- | --------------- | ----------------- |
| **是否可伪造** | ✅ 是（直接改 Cookie） | ❌ 否（需猜中随机 Token）  |
| **是否可撤销** | ❌ 否（除非改用户名）     | ✅ 是（服务器可删除 Token） |
| **有效期控制** | ❌ 永久有效          | ✅ 可设置过期时间         |
| **泄露风险**  | 🔴 高风险（用户名固定）   | 🟢 低风险（Token 无意义） |
| **适用场景**  | ❌ 不推荐           | ✅ 推荐（行业标准）        |

- **直接存用户名**：相当于把家门钥匙放在门口地毯下，谁找到都能用。
- **存 Token**：相当于使用一次性密码锁，钥匙可随时更换，即使被拿到也很快失效。