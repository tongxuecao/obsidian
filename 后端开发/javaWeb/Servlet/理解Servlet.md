Servlet是一套规范（单词由**Server**（服务器）和 **Applet**（小应用程序））
Web应用开发者面向Servlet接口实现具体的方法。
tomcat服务器中有main()方法，会通过反射以及面向接口多态的形式，调用我们写的方法。读取配置文件也是服务器的工作，所以.xml文件要书写规范放在规定的位置。
.xml文件中，主要写请求和类名的映射，通过类名可以利用反射，创建对象，调用相应类中的service()方法。
每次从浏览器发送一次请求，service（）方法就执行一次。
为了保证 web 应用的可移植性（可以运行在不同的 web 服务器中），Servlet 规范中规定了 web 应用的目录结构，一个标准的 JavaWeb 应用目录结构必须遵守以下规范：
```
webapp/root
    |-------html
    |-------css
    |-------javascript
    |-------其它静态资源
    |-------WEB-INF
               |-------classes//编译完的字节码文件
               |-------lib//放自己项目需要用到的jar包，例如JDBC;
               |-------web.xml
```
1. 静态资源直接放在 web 应用的根目录下即可。这里的静态资源包括但不限于：html css javascript images 等。
2. WEB-INF 名字必须是全部大写的 `WEB-INF`
3. 放在 `WEB-INF`目录下的资源是**受保护的**，不可在**浏览器**地址栏上通过地址直接访问。例如在 `WEB-INF`放一个 `index.html`，在浏览器地址栏上访问 `http://localhost:8080/webapproot/WEB-INF/index.html`会出现 `404`错误。（404 是 HTTP 状态码，表示访问的资源找不到。）
4. `WEB-INF\classes`目录下放字节码。
5. `WEB-INF\lib`目录下放第三方的 `jar`包。如连接数据库的驱动 jar 包。当然也可以放到 `CATALINA_HOME/lib`目录下也是可以的，`CATALINA_HOME/lib`是全局的，`WEB-INF/lib`是局部的。
6. `WEB-INF\web.xml`文件中编写请求路径和 Servlet 全限定类名的映射关系。

Servlet 规范中规定了 web 应用的配置文件不能随意编写，因为 Tomcat 服务器是按照这个规范去找这个文件，去解析这个文件的：

1. 文件名必须叫做 `web.xml`。
2. 文件必须存放到 `webapproot/WEB-INF/web.xml`这个位置。
3. web.xml 文件中的具体配置信息也不能随便写，例如要配置一个请求路径和 Servlet 全限定类名之间的映射关系，必须按照以下配置进行：
4. ``` xml
<!--servlet配置信息-->
<servlet>
  <!--servlet的名字随便写一个，但是要保证和servlet mapping中的servlet名字一致。-->
  <servlet-name>loginServlet</servlet-name>
  <!--这里必须填写Servlet类的全限定类名-->
  <servlet-class>com.jkweilai.servlet.LoginServlet</servlet-class>
</servlet>
<!--servlet映射信息-->
<servlet-mapping>
  <servlet-name>loginServlet</servlet-name>
  <!--请求路径必须以 / 开始，不要添加项目名。-->
  <url-pattern>/login</url-pattern>
  <!--支持编写多个-->
  <url-pattern>/a/b/c</url-pattern>
</servlet-mapping>   
   ```

**Web Application: Exploded**（展开的/解压目录形式）
exploded：爆炸开的，解压后的；

为什么webapps文件夹中的web项目可以任意起名
```
http://localhost:8080 / 项目根路径 / 具体的资源或Servlet
                     \____________/ \___________________/
                      Context Path        URI / ServletPath
```
- 每次启动时，Tomcat 会去遍历扫描 `webapps/` 目录下的所有子文件夹。
- **文件夹叫什么名字，Tomcat 就为它在内存中注册一个同名的 Context Path。**

## 在IDEA中开发webapp
1.创建java模块 -->添加web支持，web模块-->（先将写好的代码构建为artfact）配置tomcat服务器（运行配置）

### 为什么必须配置 Artifact？
**Artifact 的核心任务就是“组装工件”**： IDEA 会在后台帮你执行一套搬运工作：
1. 编译你的 `.java` 文件，把生成的 `.class` 收集起来放到 `WEB-INF/classes/`；
    
2. 把项目中用到的 Maven/Gradle 第三方依赖包拷贝到 `WEB-INF/lib/`；
    
3. 把 HTML、JSP、静态资源与 `web.xml` 组装在顶层和 `WEB-INF` 下；
    
4. 最终在 `out/artifacts/...` 目录下生成一个**符合规范的最终成品**。
    

**配置 Tomcat 时选择 Artifact，本质上就是告诉 Tomcat：“请去读取 IDEA 拼装好的这个成品目录（或 war 包），而不是读取我的原始源代码文件夹。”**

IDEA会自动生成虚拟的tomcat，不会直接放在电脑装的tomcat中的webapp中


在 IDEA 中右键一个 jar 包点击 **Add as Library**，本质上是告诉 **IDEA 的编译器（javac）**：

> “请把这个 jar 包加入当前项目的 **Classpath（编译类路径）**。当我写 Java 代码（`src` 目录）时，如果有用到这个包里的类，请允许我 `import` 它，不要报红报错，代码补全时提示出来。”

根据 Java EE 的 Servlet 规范，**Tomcat 的类加载器（WebAppClassLoader）会自动把项目中 `WEB-INF/lib` 下的所有 `.jar` 文件全部加载进运行时的类路径**。

**把 `.jar` 丢到 `WEB-INF/lib` 作为代码库/驱动调用**：Tomcat 会自动加载其字节码供程序执行。

一个 `.jar`（Java Archive）包本质上就是一个封装好的代码与资源集合，里面可以包含不同定位的内容：
1. 驱动类 / 插件类 jar 包：核心是「规范的实现类」
2. 仅包含「标准接口」的 API 包，例如：`servlet-api.jar`我们写的是实现这个接口的实现类。
3. 通用工具类包（Utility）
4. 可直接执行的独立程序（Executable JAR）


在IDEA中使用tomcat服务器中的文件结构

```
web02/
├── src/                                  <-- 存放所有 Java 源代码
│   └── com/
│       └── example/
│           └── LoginServlet.java         <-- Servlet、Filter、DAO、实体类等
├── web/                                  <-- Web 应用的根目录（静态资源直接对外公开）
│   ├── index.html                        <-- 网站首页
│   ├── login.html                        <-- 普通 HTML 页面
│   ├── css/                              <-- 样式文件 (style.css 等)
│   ├── js/                               <-- 脚本文件 (main.js 等)
│   ├── images/                           <-- 图片等静态资源
│   └── WEB-INF/                          <-- 【安全目录 / 受保护目录】
│       ├── web.xml                       <-- 核心配置文件（Servlet/路径映射）
│       └── lib/                          <-- 第三方 jar 包（如 mysql-connector.jar，需手动新建）
└── web02.iml                             <-- IDEA 项目配置文件（无需改动）
```
#### 各目录的核心规则：

1. **`src`**：放所有 `.java` 文件。编译后它们会被 IDEA 自动打包到运行时的 `WEB-INF/classes/` 目录下。
    
2. **`web` 根目录**：放所有允许被外界**直接通过浏览器 URL 访问**的前端资源（HTML、CSS、JS、图片等）。
    
3. **`WEB-INF`（极其重要）**：
    
    - 属于 **受保护目录**。
        
    - **浏览器绝对无法直接通过 URL 访问该目录下的任何文件**（直接输入路径访问会返回 **404**）。
        
    - 所以像 `web.xml`、第三方驱动 `.jar`（放在 `lib` 下）、或者不希望用户直接在地址栏输入的 JSP/私密页面，必须放在这里。
![[Pasted image 20261006183809.png|600]]

资源存放
本地没有tomcat中实现类的api需要在本地将Servlet-api.jar包作为library让编译通过，运行时，是tomcat服务器调用我们实现的方法，它身就有Servlet实现类所以不用将实现类放在WEB-INF包下的lib