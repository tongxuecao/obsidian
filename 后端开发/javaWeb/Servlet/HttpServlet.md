tomcat服务器提供了GenericServlet抽象类实现了Servlet, ServletConfig等接口，实现了接口中的方法，其中service()方法为抽象方法，需要子类去实现，所以不用再去继承Servlet接口去重写一些对于开发webapp没有用的方法，直接继承GenericServlet类，重写关键的service方法；

Servlet 规范中，专门针对 HTTP 协议提供了一个 Servlet，名字叫做：HttpServlet。通过 `HttpServlet`的源码可以看到，`HttpServlet`继承了 `GenericServlet`。因此 `HttpServlet`也实现了 `Servlet`接口。另外 `HttpServlet`也是一个抽象类。所以对于开发者，直接继承`HttpServlet`类，对于不同的请求类型，重写不同的请求方法doGet()、doPost()等等。专注于收到请求后如何处理数据。

继承httpServlet的类收到请求时的大致执行流程：
收到get请求后，通过配置文件或者注解，找到对应的类，创建对象，执行service方法，然后调用httpServlet类中重写的service方法 ，确定请求类型是get类型后，调用doGet()方法，此方法需要子类重写，如果不重写doGet()方法，则会调用默认1的doGet()方法，出现405错误，即前端的请求类型，和java处理的请求类型不同，就是java没有重写对应的方法去处理请求。






## 对于一个继承HttpServlet类的子类的代码执行过程

1. 当用户发送 get 请求：http://localhost:8080/web01/myservlet
2. Tomcat 服务器接收到 `/web01/myservlet`请求路径
3. Tomcat 服务器在整个容器中查找请求路径对应的 Servlet 实例，结果没找到。
4. Tomcat 服务器通过反射机制调用 `MyServlet`类的无参数构造方法完成实例化操作。
5. Tomcat 服务器调用 `MyServlet`对象的 `init(ServletConfig)`方法。
	1. 由于这个 init 方法并没有在 MyServlet 类中重写，因此会调用 HttpServlet 类的 init 方法。
	2. 通过 HttpServlet 源码可以看到 HttpServlet 的 init 方法调用了 GenericServlet 的 init(ServletConfig) 方法：super.init(config);
	3. 因此，GenericServlet 的 init(ServletConfig) 方法执行，完成了 ServletConfig 属性的赋值操作。
	4. HttpServlet 的 init 方法执行结束后，MyServlet 完成了初始化操作。

6. Tomcat 服务器调用 `MyServlet`对象的 `service`方法，由于在 `MyServlet`类中没有重写 `service`方法，因此会调用 `HttpServlet`的 `service`方法。`HttpServlet`类中的 `service`方法有两个，如下：
	1. service(ServletRequest req, ServletResponse res) ：这个方法是 Servlet 接口中的方法，因此这个方法会先被调用。
	2. service(HttpServletRequest req, HttpServletResponse resp)

7. 通过 `service(ServletRequest req, ServletResponse res)`方法的源码可以看出，将 ServletRequest 转换成了 HttpServletRequest，将 ServletResponse 转换成了 HttpServletResponse，然后调用了 `service(HttpServletRequest req, HttpServletResponse resp)`。
	1. HttpServletRequest 是专门为 HTTP 协议准备的请求对象，全限定接口名：jakarta.servlet.http.HttpServletRequest
	2. HttpServletResponse 是专门为 HTTP 协议准备的响应对象，全限定接口名：jakarta.servlet.http.HttpServletResponse

8. 在 `service(HttpServletRequest req, HttpServletResponse resp)`方法执行的过程中：

9. 第一行代码：String method = req.getMethod(); 获取请求方式，因为前端发送的是 get 请求，因此 method 变量的值是"GET"。
10. 程序继续向下执行，由于前端发送 GET 请求，因此会调用 `doGet`方法，由于 MyServlet 类正好重写了 doGet 方法，因此 MyServlet 对象的 doGet 方法被调用。该方法执行过程中处理当前的用户请求。



## **上下文根路径（Context Path）**。
Tomcat 作为一个 Web 服务器，可以同时运行多个不同的 Web 项目（比如一个叫 `department`，另一个叫 `mall`）。为了区分它们，Tomcat 会给每个项目分配一个名字，这就是**上下文根路径**。

```
http://localhost:8080/department/api/list?id=1
```
Tomcat 接收到请求后，将其拆解如下：

| **方法**                     | **返回值**                | **含义**              |
| -------------------------- | ---------------------- | ------------------- |
| `req.getScheme()`          | `http`                 | 请求协议                |
| `req.getServerName()`      | `localhost`            | 域名/服务器地址            |
| `req.getServerPort()`      | `8080`                 | 端口号                 |
| **`req.getContextPath()`** | **`/department`**      | **当前 Web 应用项目的根路径** |
| `req.getServletPath()`     | `/api/list`            | 映射到具体 Servlet 的路径   |
| `req.getQueryString()`     | `id=1`                 | 请求参数字符串             |
| `req.getRequestURI()`      | `/department/api/list` | 主机名端口之后的完整资源路径      |

> **特别注意**：
> 
> - 如果你的项目被部署为**根应用**（Tomcat 的 `ROOT` 项目，即 Application Context 配置为 `/`），那么 `req.getContextPath()` 将返回**空字符串 `""`**（而不是 `"/"`）。


## 绝对路径和相对路径
前端发送的路径，以/开头，加项目名，因为前端不知道后端服务器的项目是哪个。
对于服务器内部的后端代码，在项目中已知自己在哪个项目了，不用加项目名。
1. 站内绝对路径（以 `/` 开头）
- **规则**：省略 `http://localhost:8080`，但**以 `/` 开头**。浏览器会默认以当前站点的根目录（即 `http://localhost:8080`）为基准向后拼接。
    
- **写法**：
    ```JavaScript
    // 必须带上项目名 /department
    fetch('/department/api/department')
    ```
- **浏览器实际请求**：`http://localhost:8080/department/api/department`。

 1. 相对路径（不以 `/` 开头，最常用）
- **规则**：既不写 `http://localhost:8080`，也**不以 `/` 开头**。浏览器会自动以**当前页面所在的目录层级**为基准向前拼接。
    ``` JavaScript
    // 直接写接口名或下一级路径
    fetch('api/department')
    ```

- **浏览器拼接逻辑**： 当前页面位于 `http://localhost:8080/department/`，因此拼上 `api/department` 后，实际发出的完整请求正好是 `http://localhost:8080/department/api/department`。
- **优点**：即使项目名称未来从 `/department` 改为 `/company`，这行代码也完全不用修改。

## 资源跳转的两种方式：
1. 重定向
	将路径响应给浏览器，浏览器拿到请求路径之后，自发性的自动的再重新向服务器发送请求。
	`resp.sendRedirect(req.getContextPath() + "/department.html");`
	让浏览器发送请求解析需要加上项目根路径（项目名）
2. 转发
	1. 服务器资源的内部跳转，在跳转路径上不需要添加项目根路径
	`req.getRequestDispatcher("/dept").forward(req, resp);`
	2. 获取转发起对象，调用forward()方法，forward方法里面的参数还是这个HttpServlet对象，同一个对象，只在浏览器发送一次请求。可以访问WEB-INF中的资源。
	3. 不走过滤器	 

当满足以下任何一个条件时，使用转发，其它情况一律使用重定向：
 1. 需要在同一次请求中共享数据。
 2. 需要跳转到 WEB-INF 目录下受保护的资源。

### 默认Servlet
在 Tomcat 中，默认的 Servlet 类名是：`org.apache.catalina.servlets.DefaultServlet`，它是服务器内置的，专门用来处理静态资源（HTML,CSS,JS,图片等静态资源）和兜底返回 404 的默认处理器。
自己写的"/"路径的Servlet访问权限更高，就近原则，就没法访问默认的Servlet处理静态资源和404了。
**尽量不要自定义默认 Servlet，也就是说定义资源时不要占用** `<url-pattern>/</url-pattern>`**请求路径。**

## Request 接口常用方法
`public interface HttpServletRequest extends ServletRequest`
`ServletRequest`是父类
![[Pasted image 20261017183352.png|500]]
**ServletRequest 接口** 
``` java
// 将指定名称的属性绑定到请求对象中
void setAttributes(String name, Object o);
// 返回请求对象中指定名称的属性值
Object getAttribute(String name);
// 移除请求对象中指定名称的属性
void removeAttribute(String name);

// 设置请求体的字符编码格式
void setCharacterEncoding(String env);

// 返回请求中指定名称的参数值（单值）,get和post请求都可以获取，获取的是value数组中的第一个元素
String getParameter(String name);
// 返回请求中指定名称的所有参数值（多值，如复选框），获取的是value数组
String[] getParameterValues(String name);
// 返回包含所有请求参数的键值对映射，获取的是请求被包装成的map对象，所有的key-value
Map<String,String[]> getParameterMap();
// 返回请求中所有参数名称的枚举,获取的是map中的所有的key
Enumeration<String> getParameterNames();

// 返回客户端IP地址，remoteAddr=0:0:0:0:0:0:0:1本地Ipv6地址
String getRemoteAddr();
// 返回指定路径的请求分派器，用于服务器端转发
RequestDispatcher getRequestDispatcher(String path);

// 判断请求是否通过安全协议（如HTTPS）发送
boolean isSecure();
```

**HttpServletRequest 接口**
```java
// 返回当前Web应用的上下文路径，项目根路径，跟在端口后的第一个路径
String getContextPath();
// 返回客户端发送的所有Cookie数组
Cookie[] getCookies();
// 返回指定请求头的值
String getHeader(String name);
// 返回HTTP请求方法（如GET、POST等）
String getMethod();
// 返回请求的URI（不包含协议、主机和查询参数），得到项目资源路径
String getRequestURI();
// 返回完整的请求URL（不包括查询参数）
StringBuffer getRequestURL();
// 返回请求URL中调用Servlet的部分
String getServletPath();
// 返回当前会话，若无则创建新会话
HttpSession getSession();

```
