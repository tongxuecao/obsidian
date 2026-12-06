应用域：application，对应的接口是:jakarta.servlet.ServletContext，应用域的范围较大，是服务器级别的，整个 webapp 中只有一个应用域对象。
##  ServletContext
1. ServletContext 对象在 Web 服务器启动时创建，对于整个 web 应用来说 ServletContext 对象只有一个，在 Web 服务器关闭的时候 ServletContext 对象才会被销毁。
2. 主要作用
	1. **应用范围的数据共享**：在整个Web应用中共享数据
	2. **获取应用初始化参数**：读取web.xml中配置的上下文参数
	3. **访问应用资源**：获取Web应用内的文件资源路径
	4. **日志记录**：提供应用级的日志记录功能



**request 是请求域**，生命周期较短，只在同一次请求当中有效（因为新的请求会对应新的 request 对象）。因此请求域要小于应用域。

域对象的使用原则：优先选择小的域对象，小的满足不了，再选大的。


域对象普遍都有以下三个方法：
```
// 向域绑定数据
void setAttribute(String name, Object data);

// 从域中获取数据
Object getAttribute(String name);

// 删除域中的数据
void removeAttribute(String name);
```