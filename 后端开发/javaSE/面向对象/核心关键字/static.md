# static 关键字

## 1. static 语法概括

1. static是一个关键字，翻译为：静态的。
2. static修饰的变量叫做静态变量。当所有对象的某个属性的值是相同的，建议将该属性定义为静态变量，来节省内存的开销。
3. 静态变量在类加载时初始化，在 HotSpot JDK8 之后，静态变量**存储在堆内存的 Class 对象的内部**。
4. static修饰的方法叫做静态方法。
5. 所有静态变量和静态方法，统一使用“类名.”调用。虽然可以使用“引用.”来调用，但实际运行时和对象无关，所以不建议这样写，因为这样写会给其他人造成疑惑。
6. 使用“引用.”访问静态相关的，即使引用为null，也不会出现空指针异常。
7. 静态方法中不能使用this关键字。因此无法直接访问实例变量和调用实例方法。
8. 静态代码块在类加载时执行，一个类中可以编写多个静态代码块，遵循自上而下的顺序依次执行。
9. 静态代码块代表了类加载时刻，如果你有代码需要在此时刻执行，可以将该代码放到静态代码块中。



## 6.2. 什么时候定义为静态变量

对于以下代码，如果将 `country`设计为实例变量，则比较浪费空间：

```java
package com.jkweilai.p08;

/*
中国人  类。
 */
public class Chinese {
    // 身份证号
    String idCard;
    // 姓名
    String name;

    // 国籍
    String country = "中国";

    public Chinese(String idCard, String name) {
        this.idCard = idCard;
        this.name = name;
    }
}
```

以上代码的内存结构：

![img](https://cdn.nlark.com/yuque/0/2026/png/21376908/1776593697308-bfea029a-2e2c-4f99-b4fc-86b275701c66.png)



因此，建议将 `country`定义为静态变量，静态变量在类加载时初始化，代码如下：

```java
package com.jkweilai.p08;

/*
中国人  类。
 */
public class Chinese {
    // 身份证号
    String idCard;
    // 姓名
    String name;

    // 国籍
    static String country = "中国";

    static int count = 100;

    public Chinese(String idCard, String name) {
        this.idCard = idCard;
        this.name = name;
    }

    // 请设计一个方法，这个方法可以打印一个“中国人对象”的信息。
    public void print(){
        System.out.println(name);
        doSome();
    }

    public void doSome(){
        System.out.println("do some实例方法");
    }
}
```

请画出以上代码所对应的内存结构图。

## 6.3. 静态变量的访问方式

静态变量既可以使用“类名.”访问，也可以使用“引用.”访问，但建议使用“类名.”访问，并且空的引用访问静态变量不会出现空指针异常：

```java
public class StaticTest01 {

    // 我写好了main方法，等着别人去调用main方法，站在我的角度，可以将main方法称为回调方法/回调函数/callback
    public static void main(String[] args) {

        // 局部变量不能使用static修饰。
        //int i = 100;

        // 创建 Chinese 对象1
        Chinese c1 = new Chinese("123456", "张三");

        // 创建 Chinese 对象2
        Chinese c2 = new Chinese("123457", "李四");

        // 访问静态变量
        System.out.println("国籍：" + Chinese.country);
        System.out.println("count：" + Chinese.count);

        // 这样写可以，编译和运行都不会有问题。
        // 但是按照开发规范来说，你这个代码不符合开发规范。
        // 因为这样写容易误导其他开发者，开发者会认为country是一个实例变量。
        System.out.println("国籍：" + c1.country);
        System.out.println("国籍：" + c2.country);

        c1 = null;
        c2 = null;

        // 并没有出现空指针异常。
        System.out.println("国籍：" + c1.country);
        System.out.println("国籍：" + c2.country);

        // 这里会出现空指针异常
        // 只有当空引用访问实例相关的才会出现空指针异常。
        //System.out.println(c1.name);
    }
}
```



静态上下文中无法直接访问实例变量，但可以自己 new 对象的方式来访问：

```java
package com.jkweilai.p08;

public class StaticTest02 {
    // 实例变量
    int num = 100;

    // 实例方法
    public void test(){
        System.out.println("test method invoke!");
    }

    public static void main(String[] args) {
        // 在静态上下文中不能“直接”访问实例相关的。
        /*System.out.println(num);
        test();*/

        // 能间接
        StaticTest02 st = new StaticTest02();
        System.out.println(st.num);
        st.test();
    }

    public void main2(String[] args) {
        System.out.println(this.num);
        this.test();

        System.out.println(num);
        test();
    }
}
```



## 6.4. 静态代码块

静态代码块的语法规则：

```java
package com.jkweilai.p08;

/*
静态代码块
    1. 语法格式：
        static {}
    2. 静态代码块在类加载时执行，并且只执行一次。（main方法执行之前静态代码块就已经执行了。）
    3. 一个类中可以编写多个静态代码块，并且遵循自上而下的顺序依次执行。
    4. 静态代码块有什么用呢？
        静态代码块实际上就是一个类加载时间节点。
        具体什么时候用？看看你在类加载的时候要不要执行一段代码。这段代码写到对应的位置，到了这个时间节点，系统会自动调用。
        需求：假设任意一个类加载的时候，我要求你记录日志。这个记录日志的代码就可以写到静态代码块中。
 */
public class StaticTest03 {
    static int count = 0;

    static {
        System.out.println(1);
        System.out.println(count);
        // 报错
        //System.out.println(width);
    }

    static int width = 300;

    public static void main(String[] args) {
        System.out.println("main begin");
    }

    static {
        System.out.println(2);
    }

    static {
        System.out.println(3);
    }
}
```

## 6.5. 关于代码的执行顺序

关于代码的执行顺序：

```java
package com.jkweilai.p08;

public class StaticTest04 {
    static {
        System.out.println("静态代码块1执行");
    }

    public static void main(String[] args) {
        System.out.println("main begin");
        new StaticTest04();
        new StaticTest04();
        System.out.println("main over");
    }

    public StaticTest04(){
        System.out.println("构造方法执行");
    }

    {
        System.out.println("构造代码块1执行");
    }

    {
        System.out.println("构造代码块2执行");
    }

    static {
        System.out.println("静态代码块2执行");
    }

    static {
        System.out.println("静态代码块3执行");
    }
}
```

## 6.6. 什么情况下方法定义为静态方法

1. 当在方法体当中需要直接访问实例变量和实例方法时，方法必须定义为实例方法。
2. 一般工具类中的方法都定义为静态方法。


