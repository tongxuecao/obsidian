## **架构定位：**  
Spring MVC 是经典三层架构（表现层、业务逻辑层、数据访问层）中的 **表现层** 框架。三层架构是纵向的宏观分层，而 MVC 则是表现层内部为了实现“请求处理与视图展示解耦”而采用的**横向切分设计模式**。
**MVC 各组件职责：**
- **M (Model - 模型)**：负责**封装数据**及业务状态。它作为 Controller 和 View 之间的桥梁，负责将处理好的数据传递给视图。
- **V (View - 视图)**：负责**数据展示**与渲染（如 JSP、Thymeleaf、HTML 页面），将 Model 中的数据显示给用户。
- **C (Controller - 控制器)**：负责**接收并解析请求**，调用后端的 Service 层（业务逻辑），组装 Model 数据，并返回指定的视图或数据（如 JSON）。

## RequestMapping注解
`@RequestMapping` 注解是 Spring MVC 框架中的一个控制器映射注解，用于将请求映射到相应的处理方法上。具体来说，它可以将指定 URL 的请求绑定到一个特定的方法或类上，从而实现对请求的处理和响应。




### 为什么要控制 Bean 扫描？

在传统的 Spring MVC 项目中，系统启动时会创建两个独立的 IoC 容器：
1. **父容器（Root WebApplicationContext）**：由 Spring 监听器（`ContextLoaderListener`）创建，负责管理全局的 `Service`、`Dao/Mapper`、数据源、事务等业务组件。
2. **子容器（Servlet WebApplicationContext）**：由 Spring MVC 的前端控制器（`DispatcherServlet`）创建，负责管理 `Controller`、视图解析器、拦截器等 Web 层组件。
**子容器可以访问父容器中的 Bean，但父容器不能访问子容器中的 Bean。** 如果不控制扫描范围，让两个容器都扫描全量包，会导致以下严重问题：
- **事务失效（最常见）**：事务管理器（`@Transactional` / AOP 代理）通常配置在 Spring 父容器中。如果 Spring MVC 子容器也扫描了 `@Service`，就会在子容器中生成一个**没有经过事务代理的普通 Service 实例**。由于 `Controller` 优先从自己的子容器中注入 Bean，最终调用的将是这个“残缺版” Service，导致数据库事务完全失效。
- **内存浪费与实例重复**：同一个 `Service` 或 `Dao` 会在父、子容器中各实例化一次，造成资源浪费，甚至引发定时任务重复执行、缓存状态不一致等 Bug。

### RequestMapping属性
**value属性**：是数组可以指定多个请求路径

**method属性**：指定前端发送请求的方式例如Post,Get等等，前端发送的请求必须和后端的请求路径和methd同时匹配才可以获取到内容。
![[Pasted image 20261112230737.png]]
**对于RequestMapping注解来说，多一个属性，就相当于多了一个映射的条件，如果value和method属性都有，则表示只有前端发送的请求路径 + 请求方式都满足时才能与控制器上的方法建立映射关系，只要有一个不满足，则无法建立映射关系。**

**params属性：**
![[Pasted image 20261112230934.png]]

**HTTP状态码400的原因：请求参数格式不正确而导致的。**


## 获取请求数据：
就是从前端传来的参数中获取数据，可以使用servlet原生的API（HttpServletRequest、HttpServletResponse），也可以使用使用注解
RequestParam注解：写在参数前的注解，为方法参数指定前端传来的参数名，写上注解后框架自动将数据，传到方法的参数上
bean扫描设置



获取json数据
如果使用User类接收，key和set方法名有关
Jackson 在将 JSON 反序列化为 Java 对象（`User`）时，并不是直接去匹配你的私有成员变量名，而是默认遵循 **JavaBean 规范，通过 `Setter` 方法名推导出的属性名** 来与 JSON 的 `key` 进行匹配。
	通过注解指定日期格式
接收日期类型的数据
![[Pasted image 20261113225929.png]]

![[Pasted image 20261113230120.png|300]]
### **响应**
当你方法返回一个 Java 对象（比如 `User`）或集合（`List<User>`）时，加上 `@ResponseBody`，SpringMVC 会调用底层的 **`HttpMessageConverter`（消息转换器）**，默认使用 Jackson 库，**自动将 Java 对象序列化成标准的 JSON 格式字符串**。

### RESTful
优点：
![[Pasted image 20261113232145.png|350]]
![[Pasted image 20261113231841.png]]
RESTful使用
通过RequestMapping注解中的属性指定请求方式，来实现REST风格获取资源的行为方式。
接收参数：使用占位符和注解
占位符接收数据，注解表示参数值从路径上获取
![[Pasted image 20261113233011.png|375]]
![[Pasted image 20261113233916.png]]
使用以下注解替代RequestMapping(value={"",""},method=)简化开发

![[Pasted image 20261113233942.png]]

让SpringMVC对静态页面放行
![[Pasted image 20261113235413.png]]

对于jvmSystem.out.println输出到控制台上的乱码问题：
加 VM 参数 `-Dstdout.encoding=UTF-8 -Dstderr.encoding=UTF-8`



# SSM整合
注解的作用
@Bean修饰的方法由Spring调用返回一个对象由Ioc容器管理
@Component修饰的类是由Ioc容器创建对象并管理


## 配置类
各个配置类之间的关系
![[Pasted image 20261114183306.png|525]]
在纯注解开发的 SSM（Spring + SpringMVC + MyBatis）整合项目中，这 5 个配置类共同取代了传统的 `web.xml`、`applicationContext.xml`、`spring-mvc.xml` 和 `mybatis-config.xml`。

###  各个配置类的核心作用

### **JdbcConfig（数据源与事务配置）**：
读取`jdbc.properties`文件配置数据库连接池对象，将对象交给Spring容器管理
	`javax.sql.DataSource` 是 **Java 官方 JDBC 规范中定义的一个接口**。通过这个接口调用实现类，实现类的对象本质是一个数据库连接池对象。
	通过读取配置文件中的信息，将连接池对象配置好，并返回。
	使用@bean注解标注方法，将返回的数据库连接池对象交给IoC容器管理。
### **MybatisConfig（持久层框架配置）**：
配置`SqlSessionFactoryBean`让 Spring 接管 MyBatis，创建并管理SqlSessionFactory。定义 `MapperScannerConfigurer`（扫描 Dao/Mapper 接口所在的包，为其生成代理对象并放入 Spring 容器）。
 `SqlSessionFactoryBean`是一个实现FactoryBean接口的bean，可以创建`SqlSessionFactory`对象

###  **SpringConfig（Spring 核心/业务层容器配置）**
**核心职责**：作为**父容器**的总指挥，负责非 Web 层的核心业务。
 **具体内容**：使用 `@Configuration` 标记为配置类；通过 `@ComponentScan` 扫描 `service` 层组件；通过 `@PropertySource` 加载配置文件；最关键的是通过 **`@Import({JdbcConfig.class, MybatisConfig.class})`** 将数据库和持久层配置整合进来。

###  **SpringMvcConfig（SpringMVC 表现层容器配置）**
- **核心职责**：作为**子容器**，专门负责 Web 请求的接收与响应。
- **具体内容**：通过 `@ComponentScan` 仅扫描 `controller` 层组件；使用 `@EnableWebMvc` 开启 SpringMVC 的高级功能（如 JSON 自动转换、数据校验等）；配置拦截器、静态资源放行等。

### **ServletConfig（Web 容器启动入口）**
- **核心职责**：替代传统的 `web.xml` 文件，是 Tomcat 启动时最先加载的类。
- **具体内容**：继承 `AbstractAnnotationConfigDispatcherServletInitializer`。它负责初始化 Spring 和 SpringMVC 的双容器，配置前端控制器 `DispatcherServlet` 的拦截路径（通常是 `/`），以及配置全站字符编码过滤器（解决 POST 请求中文乱码）。
- 底层自动加载原理
	1. Tomcat 启动时，会扫描所有 Jar 包下的 `META-INF/services/javax.servlet.ServletContainerInitializer` 文件。
	2. `spring-web` 包中恰好有这个文件，它指向了 Spring 的 `SpringServletContainerInitializer` 类。
	3. Spring 的这个启动器会自动在项目中寻找所有实现了 `WebApplicationInitializer` 接口的类并执行它们。
	4. `AbstractAnnotationConfigDispatcherServletInitializer` 正是这个接口的抽象实现类——**Spring 已经帮你把创建容器、注册 `DispatcherServlet` 的繁琐模板代码写好了，只留出几个“填空题”（抽象方法）让你去重写。**


前后端联动
规定后端的返回值Result
code
data
message

异常处理：
将所有异常上抛，在表现层处理异常，使用AOP思想处理异常

![[Pasted image 20261115182010.png|300]]
![[Pasted image 20261115191037.png]]
![[Pasted image 20261115191001.png|325]]
![[Pasted image 20261115210009.png]]
![[Pasted image 20261115210024.png]]


给静态资源放行：
对于整合了SpringMVC的框架，将访问路径‘/’(即所有路径)都交个中央控制器处理，导致访问静态资源时，中央控制器，接收到请求`.../index.html`，将其看作发出的请求（例如post），无法匹配，抛出异常。做法是让SpringMVC不再拦截某个包下的请求路径，交给tomcat处理静态资源。

对于异常的捕获
当SpringMVC找不到发出的请求路径对应的controller方法时，就会向上抛出异常，SpringMVC不处理就会继续向上抛出异常，将异常抛给tomcat，如果是找不到请求路径，则会返回tomcat已经写好的异常页面

拦截器：
![[Pasted image 20261116102231.png|525]]




![[Pasted image 20261116104241.png|500]]
![[Pasted image 20261116104618.png|500]]