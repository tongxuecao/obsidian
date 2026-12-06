WEB-INF文件是受保护的，不能通过路径访问
在前后端的代码中的路径要一一对应。
get：读取资源的操作
post：修改资源的操作

# HTTP
## 什么是HTTP协议

**HTTP（HyperText Transfer Protocol，超文本传输协议）** 是一种用于分布式、协作式超媒体信息系统的应用层协议。它是万维网（WWW）数据通信的基础，基于**客户端-服务器模型**，通过请求-响应模式工作。
**核心特点**：
- **无状态**：默认不保留之前的请求/响应信息（可通过Cookie/Session实现状态管理）。
- **基于TCP/IP**：默认端口80（HTTPS为443）。
- **灵活可扩展**：支持自定义头部、多种数据格式（JSON、XML等）。

**HTTP 协议版本：**
- HTTP/1.0：短连接。每次浏览器向服务器发起一个请求，都会建立一个全新的 TCP 连接。
- HTTP/1.1：持久连接。浏览器和服务器建立一次 TCP 连接后，可以在这个连接上连续进行多次请求和响应。

**HTTP1.1 连接是可复用的：**
- 对同一域名的请求，可以复用同一个连接
- 在 HTTP/1.1 时代，浏览器通常为每个域名开启 **6** 个左右的并行连接


## HTTP请求报文详解
``` http
GET /index.html?name=value&name=value HTTP/1.1          # 请求行（方法 + URI + 协议版本）
Host: www.example.com                                   # 请求头部（键值对）
User-Agent: Mozilla/5.0          
Accept: text/html,application/xhtml+xml
Accept-Language: en-US           
Connection: keep-alive
Content-Type: application/x-www-form-urlencoded
Cookie: sessionId=abc123; userId=admin
                                                         # 空行（分隔头部和体）
name=John&age=30                                         # 请求体（GET通常无体，POST/PUT等有）
```

**关键字段说明**：

- **请求行**：
	- **方法**：GET（获取资源）、POST（提交数据）、PUT（更新）、DELETE（删除）等。
	- **URI**：请求的资源路径（如`/index.html`）。
	- **协议版本**：HTTP/1.1 或 HTTP/2。
- **请求头部**：
	- `Host`：目标服务器域名（必填）。
	- `User-Agent`：客户端标识（如浏览器类型）。
	- `Content-Type`：请求体的数据类型（`application/x-www-form-urlencoded`表示普通表单提交，`application/json`表示以 JSON 格式提交数据）。
	- `Cookie`：客户端携带的会话信息。
- **请求体**：仅POST/PUT等方法携带数据（如表单、JSON）。

get的请求数据在请求头中，post的请求数据key-value在请求体中

请求中的数据存储方式
![[Pasted image 20261017120442.png|500]]

## HTTP响应报文详解
``` http
HTTP/1.1 200 OK                  # 状态行（协议版本 + 状态码 + 描述）
Server: nginx/1.18.0             # 响应头部
Date: Mon, 01 Jun 2025 12:00:00 GMT
Content-Type: text/html; charset=UTF-8          
Content-Length: 1234             
Connection: keep-alive          
Set-Cookie: session_id=abc123; HttpOnly; SameSite=Strict
                                 # 空行
<!DOCTYPE html>                  # 响应体（实际数据）
<html>...</html>
```

**关键字段说明**：
- **状态行**：
	- **状态码**：
		- `200 OK`**：成功。**
		- `404 Not Found`**：资源不存在。**
		- `405`**：请求方式和服务器端的处理方式不一致。（例如：前端请求方式为 POST，服务器端处理方式是 GET，则发生 405 错误。）**
		- `500 Internal Server Error`**：服务器错误。** java代码出错。

- **响应头部**：
	- `Content-Type`：响应体类型（如`text/html`、`application/json`）。
	- `Content-Length`：响应体大小（字节）。
	- `Set-Cookie`：服务器设置的会话标识。【HttpOnly设置在浏览器不能使用 document.cookie 读取，防止 XSS 攻击。 SameSite=Lax允许部分安全的跨站请求（如导航链接），SameSite=Strict最严格，完全禁止在跨站请求中发送Cookie】

- **响应体**：返回的实际数据（HTML、JSON等）。






## 10.4. GET与POST的区别及选择

|             |                        |                 |
| ----------- | ---------------------- | --------------- |
| **特性**      | **GET请求**              | **POST请求**      |
| **数据位置**    | URL查询参数（如`?name=John`） | 请求体中（不可见）       |
| **数据长度限制**  | 受URL长度限制（约2048字符）      | 无限制（服务器可配置）     |
| **安全性**     | 参数暴露在URL，不适合敏感数据       | 相对更安全（HTTPS下加密） |
| **幂等性**     | 幂等（多次请求结果相同）           | 非幂等（可能修改数据）     |
| **缓存**      | 可被缓存                   | 默认不缓存           |
| **浏览器历史记录** | 保留参数                   | 不保留             |

**幂等性** 就是：同一个操作，你执行1次和执行N次，结果都一样。
**幂等** 操作：你按电梯的“关门”按钮，按1次和疯狂按10次，效果都一样——门只会关一次。
**非幂等** 操作：你喝奶茶，每点一次“加珍珠”按钮，杯子里就多一份珍珠（点10次就爆炸了）。

**提示：GET 和 POST 请求提交数据时的格式都是** `name=value&name=value&name=value...`**。只是提交数据的位置不同，GET 在请求行上提交数据。POST 在请求体中提交数据。**

## 如何选择
- **用GET**：
	- 获取数据（如搜索、页面加载）。
	- 参数简单且非敏感（如分页`?page=2`）。
- **用POST**：
	- 提交敏感数据（如登录表单、支付信息）。
	- 上传文件或大量数据（如JSON body）。
	- 修改服务器状态（如创建/更新资源）。

##  怎么发送 POST 请求
到目前为止，浏览器向服务器发送请求时，我们所掌握的所有的方式包括：
1. 用户在浏览器地址栏上直接输入 URL
2. 用户点击超链接
3. 使用 window.location.href 或 document.location.href
4. 使用 window.open
5. 用户提交 form 表单
6. 使用 `img`的 `src`属性也可以发送请求：GET 请求
以上所有的方式中，只有当使用 `form`表单提交数据，并且 `form`标签的 `method`属性设置为 `post`时，才是 `POST`请求，其它都是 `GET` 请求。






处理乱码
响应编码：
![[Pasted image 20261015122520.png|500]]
请求编码：
get：在conf/server.xml配置URIencoding中的编码方式默认是UTF-8，get请求可以从url中获取参数值，所以是在这里配置
post：request.setCharacterEncoding("UTF-8");//设置“请求体”的字符编码方式UTF-8，在高版本tomcat中默认就为utf-8;