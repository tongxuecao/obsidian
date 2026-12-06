**Maven 是以 `pom.xml` 为中心，通过“坐标 + 依赖管理 + 生命周期 + 插件”来自动化 Java 项目构建和依赖管理的工具。**
### 仓库：
1. 本地仓库
2. 远程仓库
	1. 私服
	2. 中央仓库
#### Maven 解析依赖时大致是：
1. **先查本地仓库**：有就直接用。
2. 本地没有，则按配置查远程仓库：
    - `settings.xml` 中 `<profiles>` 里的 `<repositories>`
    - `pom.xml` 中的 `<repositories>`
    - 超级 POM 中的中央仓库

3. 如果配置了 `<mirror>`，镜像会拦截/替代对应远程仓库地址。
4. 下载成功后缓存到本地仓库，下次优先本地使用。

### 坐标
搜索各种构件的GAV坐标：[**http://mvnrepository.com/**](http://mvnrepository.com/)
![[Pasted image 20261025145607.png|475]]
## maven项目规定的目录结构

**Maven 的 `src/main/resources` 目录下的内容，构建后会被复制到 `target/classes`，而 `target/classes` 是 classpath 的根路径之一。所以 resources 下的文件在运行期表现为“类根路径下的资源”。**
``` text
maven_project
     |-----src
            |--------main
                       |------java
                       |------resources
            |--------test
                       |------java
                       |------resources
     |-----pom.xml
```
## pom.xml文件
``` xml
<!--添加父工程的引用，当前pom.xml文件中有这个配置，说明当前项目是一个子模块。从父的pom中继承配置-->
<parent>
  <groupId>com.jkweilai.bank</groupId>
  <artifactId>bank-parent</artifactId>
  <version>0.0.1-SNAPSHOT</version>
</parent>

<!--本项目的身份证号gav-->
<groupId>com.jkweilai</groupId>
<artifactId>maven_project</artifactId>	  
<version>1.0.0</version>
<!--打包方式-->
<packaging>war</packaging>

<!--使用Properties集中化管理版本号-->
<properties>
  <!--mysql驱动的依赖-->
  <mysql.version>5.1.32</mysql.version>
  <spring-core-version>5.3.23</spring-core-version>
</properties>

<!-- 主要用于统一管理依赖的版本，它本身不会引入实际的依赖，所有子模块使用相同版本的依赖，避免冲突。 -->
<!-- 子模块在引用这些依赖时，可以省略 <version> 标签 -->
<!-- 只需要在这里修改一个版本号，所有子模块都会生效 -->
<dependencyManagement>
  <dependencies>
    <!-- 声明 Spring 相关依赖 -->
    <dependency>
      <groupId>org.springframework</groupId>
      <artifactId>spring-core</artifactId>
      <version>${spring-core-version}</version>
    </dependency>
  </dependencies>
</dependencyManagement>


<!--添加依赖-->
<dependencies>
  <dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>${mysql.version}</version>
  </dependency>	    
</dependencies>

<build>
  
  <!--聚合工程-->
  <!--当前项目如果作为一个父项目的话，可以有以下的配置，用于声明该项目包含哪些子模块-->
  <modules>
    <module>bank-manager-pojo</module>
    <module>bank-manager-mapper</module>
    <module>bank-manager-service</module>
    <module>bank-manager-web</module>
  </modules>
  
  <!--插件配置-->
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-compiler-plugin</artifactId>
      <configuration>
        <source>17</source>
        <target>17</target>
        <encoding>UTF-8</encoding>
      </configuration>
    </plugin>
  </plugins>
  
  <!--指定配置文件识别路径-->
  <resources>
  <!--如果不配置，java包下的xml文件和properity文件编译后会丢失-->
    <resource>
      <directory>src/main/java</directory>
      <includes>
        <include>**/*.properties</include>
        <include>**/*.xml</include>
      </includes>
    </resource>
  </resources>
</build>


```

![[Pasted image 20261025164412.png|616]]
**Maven 是以 `pom.xml` 为中心，通过“坐标 + 依赖管理 + 生命周期 + 插件”来自动化 Java 项目构建和依赖管理的工具。**![[Pasted image 20261025173358.png|300]]

## 生命周期和插件
Maven 提供三个核心生命周期，每个生命周期包含多个阶段：

|           |                             |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| --------- | --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **生命周期**  | **用途**                      | **关键阶段（顺序执行）**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `default` | 项目构建和部署的完整过程                | `validate` → `compile` → `test` → `package` → `verify` → `install` → `deploy`<br><br> `validate`： 看看这个项目的“身份证”（基本信息）全不全，配置对不对。<br> `compile`： 编译项目的源代码。<br> `test`： 执行程序员编写的所有单元测试。<br> `package`： 将编译后的代码打包，如 JAR、WAR。<br> `verify`： 对打包后的内容进行全面检查。确保质量没问题。<br> `install`： 将打包好的构件安装到**本地仓库**，这样就可以作为其他本地项目的依赖了。<br>`deploy`： 将最终的构件复制到**私服（如果你们搭建了私服的话）**，和其他开发者共享。<br><br>**注意：某阶段执行时，前面所有的阶段会全部执行一遍。**                                                                                                                                                                                    |
| `clean`   | 清理构建产物                      | `pre-clean` → `clean` → `post-clean`<br><br> `pre-clean`： **大扫除之前**的准备工作。（很少用，比如发个通知说“我要开始删了！”）<br> `clean`： **核心阶段**，就是**动手删除** `**target**` **文件夹**。<br> `post-clean`： **大扫除之后**的收尾工作。（很少用，比如记录一下“我删完了”）                                                                                                                                                                                                                                                                                                                                                                                    |
| `site`    | 生成文档和报告（本质上就是执行 javadoc 命令） | `pre-site` → `site` → `post-site` → `site-deploy`<br><br>site 就是给你的项目自动创建一个“产品说明书网站”。<br><br> `pre-site`： **建网站之前**的准备工作。（很少用）<br> `site`： **核心阶段**，就是**动手生成那个“说明书网站”**。生成的文件都在 `target/site` 文件夹里。你可以直接用浏览器打开 `target/site/index.html` 来查看。<br>`post-site`： **建网站之后**的收尾工作。（很少用）<br> `site-deploy`： **把网站发布上网**，把这个“说明书网站”上传到一台服务器上，这样大家通过一个网址就能访问了，不用每个人自己本地生成。<br><br>在 pom.xml 文件中配置这个<br><distributionManagement><br><!-- 配置站点部署的服务器地址 --><br><site><br><id>my-website-server</id><br><url>scp://webhost.mycompany.com/www/docs/myproject/</url><br></site><br></distributionManagement> |
|           |                             |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
生命周期相当于执行流程框架，无实际功能，通过绑定插件实现具体的任务。
maven为核心流程预绑定插件（就是有默认的插件）。
用户也可以自定义绑定的插件在`<build></build>`标签内部

## 命令
1. 在Maven生命周期中，通过`mvn <phase>` 触发构建流程，Maven 会按顺序执行**从初始阶段到目标阶段的所有步骤**。
	![[Pasted image 20261025170610.png|575]]
	`mvn clean`清除生成的target文件夹
	`mvn site`生成帮助文档就是执行javadoc命令
	![[Pasted image 20261025172645.png|617]]
	![[Pasted image 20261025174647.png|450]]
## 依赖
### 依赖范围
Maven 在构建项目时，确实会维护**三套 classpath（类路径）**：
1. **编译 classpath**：编译主代码（`src/main/java`）时用的。
2. **测试 classpath**：编译和运行测试代码（`src/test/java`）时用的。
3. **运行 classpath**：项目打包后，运行（或部署到服务器）时用的。
**依赖范围（Scope）就是用来控制某个 jar 包在这三套 classpath 中，哪几个阶段有效，以及是否会被打进最终的包（jar/war）里。**
![[Pasted image 20261025183343.png]]
import：**它只能用在 `<dependencyManagement>` 标签中**。它的作用不是引入 jar 包，而是**引入另外一个 POM 文件的 `<dependencyManagement>` 配置**
``` xml
<dependency>
  <groupId>org.springframework</groupId>
  <artifactId>spring-context</artifactId>
  <version>6.2.6</version>
  <scope>compile</scope>
</dependency>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>2.7.0</version>
            <!--type配置必须写，表示导入的是一个pom，而不是jar包-->
            <type>pom</type>
            <!--这个scope也必须写，而且必须这样写-->
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>


```
**依赖传递**
![[Pasted image 20261025184519.png|500]]
scope范围会影响依赖传递，**只要参与打包的都会传递。不参与打包的不会传递。**

## **依赖冲突**
1. 使用父工程将子工程的版本锁定
![[Pasted image 20261025190243.png|475]]
2. 短路径优先
	![[Pasted image 20261026092957.png|500]]
3. 声明优先
	![[Pasted image 20261026093024.png]]
4. 特殊优先：
	1. 同一个pom.xml文件中进行了多次依赖不同版本的jar包，后面的覆盖前面的配置。
5. 排除依赖
	1. maven项目有权利决定自己的直接依赖或者间接依赖是否继续传递给其它的maven项目。如果不想传递，添加以下配置
	![[Pasted image 20261026093210.png|475]]
6. **排除依赖**
	1. 当前的maven项目有权利将某个传递过来的依赖排除掉。使用`<exclusions>`配置.
	![[Pasted image 20261026093347.png|475]]
7. **可选依赖和排除依赖的区别：**
	1. 可选依赖是：我不给。
	2. 排除依赖是：我不要。
	3. 可选依赖的优先级高于排除依赖。
	4. 若对于同一个间接依赖同时使用排除依赖和可选依赖进行设置，那么可选依赖的取值必须为 false，否则排除依赖无法生效。

## IDEA中的刷新Maven依赖方式
![[Pasted image 20261026093638.png|500]]

## 资源文件的指定
默认放在`java`目录下的 `.properties`文件以及 `.xml`文件，编译的时候不会自动放到 target 目录下，需要进行以下配置。
``` xml
<build>
    <resources>
        <resource>
            <!--指定java目录下的所有路径下的所有文件-->
            <directory>src/main/java</directory>
            <includes>
                <include>**/*.xml</include>
                <include>**/*.properties</include>
            </includes>
        </resource>
        <resource>
            <!--指定resources目录下的所有路径下的所有文件-->
            <directory>src/main/resources</directory>
            <includes>
                <include>**/*.xml</include>
                <include>**/*.properties</include>
            </includes>
        </resource>
    </resources>
</build>
```


## 继承
1. POM 继承：借鉴了 **Java 面向对象**中的继承思想 。
2. POM 继承：当一个项目包含多个模块时，可以在该项目中再创建一个父模块，并在其 POM 中声明一些模块共有的依赖，其他模块的 POM 可通过继承父模块的 POM 来获得对相关依赖的声明。
3. **父工程的** `packaging` **必须设为** `pom`**，因为它本身不包含代码或需要构建产物（如 JAR/WAR），而是作为管理角色，用于统一配置（依赖、插件等）和聚合子模块（**`<modules>`**）。**
	1. **不打包代码**：父工程只做管理，不编译、不生成 JAR/WAR。
	2. **核心作用**：通过 `<modules>` 管理子模块，通过 `<dependencyManagement>` 统一依赖版本。
	3. **Maven 规范**：`packaging=pom` 是 Maven 识别父工程的标志，确保配置正确继承。如果误设为 `jar`，Maven 会尝试编译父工程（通常无代码），导致构建失败或逻辑混乱。
![[Pasted image 20261026093833.png|500]]
执行父工程的生命周期，子工程也会执行相应的生命周期
![[Pasted image 20261026123251.png|475]]