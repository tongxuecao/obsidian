将一个项目的每个包，新建为一个模块然后通过依赖将不同模块连接起来
记得要将分出来的模块install构建仓库


![[Pasted image 20261116120354.png]]
![[Pasted image 20261116120633.png]]

继承：将共同的依赖提取出来放在父工程中，通过让子工程继承父工程，继承依赖，简化代码
1.定义公共的，直接继承所有


2.定义需要管理的，子类选择性继承，在子类中写上就继承，但是不能写版本号，要让父类统一管理
![[Pasted image 20261116121306.png|278]]
![[Pasted image 20261116120953.png|375]]


属性：
![[Pasted image 20261116121643.png|425]]
![[Pasted image 20261116121706.png|325]]



多环境开发
![[Pasted image 20261116211150.png|300]]
![[Pasted image 20261116211215.png|450]]

跳过测试
![[Pasted image 20261116212155.png|300]]
![[Pasted image 20261116212354.png|400]]

配置文件：file是指打包后的jar包所在的文件夹地址
classpath：开发环境，resource中
![[Pasted image 20261117172955.png|375]]


SpringBoot中的启动类就是配置类
![[Pasted image 20261117173613.png|475]]



![[Pasted image 20261117174543.png]]