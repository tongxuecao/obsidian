1. 请求路径
	 在控制台中可以看到Tomcat started on port 8080 (http) with context path '/'：表示默认访问地址为http://localhost:8080
2. Spring Boot 默认只会扫描启动类所在包（com.example.demo）及其子包，所以controller包要写在demo包下

通过jar包运行Springboot
通过配置插件，点击声明周期中的package将项目打为jar包，通过java命令运行jar包即可
这个打包是将用到的jar包都打包了，所以可以运行
![[Pasted image 20261116222323.png]]
![[Pasted image 20261116222202.png]]



![[Pasted image 20261116225842.png]]

![[Pasted image 20261117144212.png]]

![[Pasted image 20261117144356.png|500]]
![[Pasted image 20261117145321.png]]



多环境开发
不同的环境配置不同的配置，通过指定环境，确定SpringBoot的环境
![[Pasted image 20261117151502.png|475]]
![[Pasted image 20261117151533.png|325]]
测试运行
![[Pasted image 20261117151858.png|425]]