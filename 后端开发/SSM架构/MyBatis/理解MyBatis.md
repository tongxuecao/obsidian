
MyBatis配置文件
![[Pasted image 20261030152556.png|350]]
**事务**
MyBatis默认使用JDBC的事务管理，默认关闭自动提交，需要手动提交
sqlSession.commit();

`InputStream in = Thread.currentThread().getContextClassLoader().getResourceAsStream("mybatis-config.xml");`
核心目的是：**从“类路径（Classpath）”中寻找文件，而不是从具体的磁盘文件夹中找。**
1. **`Thread.currentThread()`**：获取当前执行这段代码的线程。
2. **`.getContextClassLoader()`**：获取当前线程的**上下文类加载器**（ClassLoader）。类加载器的工作就是去各个地方（如 jar 包、编译后的 classes 文件夹）把 `.class` 文件和资源文件加载到内存。
3. **`.getResourceAsStream("mybatis-config.xml")`**：这是类加载器提供的方法。它会去项目的 **`classpath`** 根目录下寻找这个文件，找到后直接把它包装成一个 `InputStream` 返回给你。


也可以使用MyBatis提供的Resources获取流对象
`InputStream is = Resources.getResourceAsStream("mybatis-config.xml");`

try-with-resource:
try后的()中只能放实现closable接口的对象，需要关闭资源的对象


利用MyBatis实现CRUD
 1. 在JDBC中占位符是 ? 
 2. 在mybatis中占位符是 #{}，本质上mybatis最后还是会将 #{} 变成 ? 
3. 小知识点：当java程序传递过来的数据是一个Map集合的时候，#{key} 里面填写是Map集合的key 
4. 如果 #{} 中提供的 key 不存在的情况，自动是 NULL 值。

![[Pasted image 20261030200037.png]]

传map
#{}占位符中的值为map中的key
传entity对象
#{}中的值写字段名就可以
![[Pasted image 20261030201142.png]]
占位符只有一个时，名字可以随便写，但是一般写可读性强的名字

**命名空间namespace**
区分不同配置文件中，相同SQL_ID的冲突问题，在id前面加上命名空间namespace.id。

## 核心配置文件

environment：运行环境配置的jdbc，sql，用户名，密码
dataSource：指定数据源，配置不同的数据源properity有不同的配置，数据源就是配置数据库连接池
![[Pasted image 20261030212133.png]]
![[Pasted image 20261030212145.png]]

mapper标签用来指定SQL映射文件的路径
```xml
resource，从类的根路径下开始加载
<mappers>
  <mapper resource="CarMapper.xml"/>
</mappers>
```

![[Pasted image 20261030212045.png]]


select要指定返回值类型
`<select id="selectall" resultType="org.example.entity.Car">`


## MyBatis的接口代理机制
在使用Mybatis后DAO中的实现类，基本上是固定的通过sqlSession对象，调用方法，传入mapper配置文件中的id，可以通过MyBatis的接口代理机制，自动生成DAO代理类，我们只需要写接口和配置文件。

![[Pasted image 20261101130606.png|250]]
在MyBatis中，可以通过以下代码为DAO接口生成一个代理类，底层使用了JDK动态代理：

```
AccountDao accountDao = (AccountDao)sqlSession.getMapper(AccountDao.class);
可以直接使用接口中的方法，不用再去使用sqlSession对象原生的方法了
通过namespace和id自动拼接去
```

使用以上代码的前提是：**AccountMapper.xml文件中的namespace必须和dao接口的全限定名称一致，id必须和dao接口中方法名一致。**
==🔴为了让接口所在位置和配置文件一一对应，然后id和接口方法一一对应==
![](https://cdn.nlark.com/yuque/0/2025/png/21376908/1743664727431-954c376f-2ec6-464c-a449-2bf3d4dcea86.png)

当调用 `sqlSession.getMapper(CarMapper.class)` 时，MyBatis 会利用 **JDK 动态代理**生成一个 `CarMapper` 接口的“假”实现类对象。

当你调用它的任何方法（如 `mapper.insertCar(car)`）时，它会在内部拦截，并自动完成两件事：
1. **定位 SQL**：根据**接口的全限定名**（`org.example.mapper.CarMapper`）和**方法名**（`insertCar`），自动拼出完整的 SQL ID（`org.example.mapper.CarMapper.insertCar`），从而找到对应的 SQL 语句。
2. **代为执行**：拿着找到的 SQL ID 和你的入参 `car`，去调用 `SqlSession` 的底层方法（如 `sqlSession.insert(...)`）来完成真正的数据库操作。



##  `#{}`和`${}`

- `#{}`：是**参数占位符**，MyBatis 会将其替换为 `?`，并通过 PreparedStatement 安全地设置参数。能有效**防止 SQL 注入**。
- ``${}``：是**字符串替换**，MyBatis 会将其内容直接**拼接**到 SQL 语句中。**存在 SQL 注入风险**。

## typeAliases
resultType属性用来指定查询结果集的封装类型，这个名字太长，可以起别名，在mybatis-config.xml文件中使用typeAliases标签来起别名，包括两种方式：
一、直接配置每个类
![[Pasted image 20261101232427.png]]
二、配置整个包，别名简化为每个类的类名
只需要指定包名，该包下的所有类都自动起别名，别名就是简类名。并且别名不区分大小写。
![[Pasted image 20261101232504.png|375]]





mapper的最终使用

使用package标签，name为mapper接口的全限定包名。
- SQL映射文件和mapper接口放在同一个目录下。为了让mybatis配置文件能够找到映射配置文集
- SQL映射文件的名字也必须和mapper接口名一致。

全限定类名在maven中从java包下的包开始算起，java包路径最后会变为根目录，classpath;

mybatis底层流程
![[Pasted image 20261101232717.png]]
![[Pasted image 20261101232742.png]]





获取新增主键值，mybatis的底层jdbc
![[Pasted image 20261101230246.png]]
``` 
<insert id="insertCar" parameterType="Car" useGeneratedKeys="true" keyProperty="Car的属性名">

```
1. `useGeneratedKeys="true"`告诉 MyBatis "使用 JDBC 的`getGeneratedKeys()` 拿数据库生成的主键"。
2. `keyProperty="id"`把拿到的主键值**赋值给参数对象的哪个属性**（这里对应 `Car.id`）。


**MyBatis参数处理指的是，在MyBatis当中都有哪些方式可以给SQL语句的占位符**`#{}`**传值？通常有以下几种方式：**
1. **单个简单类型参数**
	1. 简单类型：基本类型+对应的包装类+Data（util/sql）+String
	2. 不用指定ParameterType，Mybatis可以自动推导
	3. 如果使用`<if test="id != null">  `，对于简单类型要使用@param注解，指定参数名`Student selectById(@Param("id") Long id);`
	4. 对于复杂类型使用if不用注解
2. **Map参数**
3. **实体类参数**
4. **多参数**
5. **@Param注解（命名参数）**
	1. `List<Student> selectByNameAndAge(@Param(value="name") String name, @Param("age") int age);`
	2. 对于多参数传值，不能直接用参数变量名，Mybatis识别不出来，要使用@Param为参数起名，增强可读性

resultType
![[Pasted image 20261102150606.png|375]]
在接口中使用注解指定key是谁，一般使用主键
```
@MapKey("id")
Map<Long,Map<String,Object>> selectAllRetMap();
```
## resultMap
规定类的属性和查询结果列的映射关系
property:类的属性
column：查询结果列
![[Pasted image 20261102192527.png]]

## 动态SQL
通过一些标签将查询条件拼接到SQL查询语句上
if
where
set
trim
foreach
## 高级映射
多张表
多对一：
![[Pasted image 20261102170720.png]]
分布查询：
还是利用association标签
先通过s_id查出学生的信息，在通过学生信息中的c_id查出班级信息
![[Pasted image 20261102183347.png]]
延迟加载：
只获取学生姓名时，不进行班级的查询，需要用到班级信息时再执行第二步班级的查询。

缓存cache(了解)
对于同一SqlSession对象，同一条查询语句不变的情况下，Mybatis会将第一次查到的数据放在缓存中，再次使用同一条语句select时，直接从缓存中取

分页查询
在后端一定使用limit的
```
select 
  * 
from 
  tableName ...... 
limit 
  (pageNum - 1) * pageSize, pageSize
```