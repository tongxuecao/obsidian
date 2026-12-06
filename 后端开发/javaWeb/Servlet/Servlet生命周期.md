1. 生命周期
	默认情况下服务器启动时，Servlet 对象并不会创建。 
	当用户发送第一次请求时：  
		Tomcat 服务器会自动调用无参数构造方法创建 Servlet 对象  
		并且立即调用 Servlet 对象的 init 方法完成初始化。  
		然后再调用 Servlet 对象的 service 方法处理请求。 
	当用户发送第 2 + 次请求时：  
		Tomcat 服务器立即从 web 容器中查找请求路径对应的 Servlet 对象。  
		找到 Servlet 对象之后，立即调用 Servlet 对象的 service 方法处理请求。
	当用户长时间没有访问，或者 web 容器关闭的时候：  
		web 容器会自动调用 Servlet 对象的 destroy 方法完成销毁前的准备工作。  
		最终 Servlet 对象被销毁了。

2. Servlet 对象是一个单例对象（但它不符合单例模式）
	Tomcat 服务器底层自动实现了一个线程池，支持多线程并发，因此 Servlet 对象是单例的，并且在多线程并发情况下是共享的。 因此 Servlet 对象存在线程安全风险。
	尽量不要在 Servlet 对象中定义实例变量 / 静态变量。这些这些**可变的实例变量**必然存在线程安全问题。 当然，在方法当中，例如 service 中可以定义变量，局部变量不存在线程安全问题。

3. Servlet 对象的生命周期由 Tomcat 服务器（WEB 容器）来管理的，因此在 Servlet 开发中，不允许程序员自己手动 new Servlet。
	因为自己 new 的 Servlet 对象 Tomcat 不负责管理它的生命周期，很容易导致内存泄漏。
	Servlet 对象的创建、对象上方法何时调用，这些操作，程序员都不要干涉，因为 Tomcat 服务器它全权负责。

4. servlet 接口中的 getServletConfig 和 getServletInfo 没有在生命周期当中。






