tomcat是由java编写的，实现了Servlet和jsp规范，也实现了websocket规范。

**启动和关闭**：在文件配置好后在cmd中输入startup.bat：启动服务器。输入shutdown：关闭服务器。
部署webapp:将编写的webapp代码放在在**webapps**文件夹下。
访问tomcat的root目录路径不用加/ROOT，其他同级目录需要加/目录名

http://10.122.134.107:8080 :我的局域网访问路径，即将localhost换为ipv4地址

对于html中的地址跳转都是绝对地址以'/'开头。

**目录**介绍：
	1. bin（Binary）：存放 Tomcat 的可执行脚本和启动/停止相关的文件。
	2. conf：存放配置文件
	3. lib：存放Tomcat 运行所需的全局 Java 库（JAR 文件）
	4. log：存放 Tomcat 运行日志和应用日志。
	5. **webapps**：默认Web应用部署目录，开发的webapp默认4放到这个目录下
	6. temp：存放临时文件
	7. work：存放运行时生成的临时文件（主要是 JSP 编译后的 Servlet 类文件和 Session 数据）。
## 一些命令知识
1. 在 Windows 的命令提示符（**CMD**）和批处理脚本（`.bat` / `.cmd`）中，**`%变量名%`** 是引用和获取环境变量或自定义变量值的核心语法。
2. 如果是在 **PowerShell** 环境下，语法不再是 `%%`，而是：获取/设置普通变量：`$varName`。获取环境变量：`$env:PATH` 或 `$env:JAVA_HOME`
3. `.sh` 和 `.bat` 都是**批处理脚本文件**（Script Files），本质上就是把一条条原本在终端手动输入的命令写进纯文本文件，让系统自动按顺序执行。`.sh`:在linux中运行。`.bat`在windows中运行。
4. 获取局域网 IP：在cmd中`ipconfig`

