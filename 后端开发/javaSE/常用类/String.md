### String概述和内存图

![image-20260825231721274](C:\Users\caolonghao\AppData\Roaming\Typora\typora-user-images\image-20260825231721274.png)

1. 字符串的使用非常频繁，java 中为了**提高字符串的访问效率**，给字符串专门准备了一个字符串常量池。

2. 为什么有了字符串常量池效率就高了呢？ 省去了创建字符串对象的过程，提高了效率。 主要还是因为在类加载阶段，就将当前类中所有双引号括起来的字符串字面量全部创建，并将其存放到 "字符串常量池" 中。

3. 字符串常量池在 JDK8 及之后，存储在**堆内存**当中。

4. 字符串常量池本身是不存储字符串对象的，存储的是字符串对象的内存地址。（字符串常量池在底层是一个哈希表的结构）

5. String 类本身是不能被继承的。因为它是 final 修饰的。

6. 字符串字面量本身是不可变的。这句话怎么理解呢？ "abc" 只要类加载的时候，创建好，并存储到字符串常量池中。这一辈子就不能变了。 "abc" 不可能变成 "abcd"

7. 源码分析为什么字符串字面量是不可变？

   1. `private final byte[] value` 存储字符
      1. **`private`**：`value`数组对外完全不可见，外部拿不到这个数组引用，不能直接修改数组里面的元素。
      2. **`final`**：`value`这个引用一旦赋值，**不能指向别的数组**。
      3. 数组一旦创建长度确定。

   2. `public final class String`String类被final修饰
      1. 类被`final`修饰：**String 不能被继承**。 如果可以继承，子类就可以重写方法，破坏不可变性。如果可以继承则可以重写charAt()方法，篡改返回值。

8. 为什么字符串要设计成不可变的？ 字符串常量池本身是共享的，因此字符串字面量肯定是多线程共享的。 为了保证多线程并发的环境下，字符串在共享时仍然是安全的，因此 字符串被设计为不可变的。

![image-20260825234136265](C:\Users\caolonghao\AppData\Roaming\Typora\typora-user-images\image-20260825234136265.png)



### String构造方法

```java
//String类的构造方法：
String(byte[] bytes)
String(byte[] bytes，int offset，int length)
String(byte[] bytes，String charsetName)//编码类型
String(byte[] bytes,Charset charset)
String(char[] value)
String(char[] value，int offset，int count)
String(StringBuffer buffer)
String(StringBuilder builder)
```

指定编码和解码的类型，如果编码和解码采用的方式不同，就会出现乱码。encode:编码，decode:解码。

### String常用方法

```java
public class StringMethod {
    public static void main(String[] args) {
        //获取字符串长度
        System.out.println("111".length());

        //获取指定下标位置的字符
        System.out.println("qwe".charAt(0));

        //indexOf(String subString):获取参数字符串，在当前字符串中第一次出现处的下标。
        System.out.println("qqqeee123eee".indexOf("eee"));

        //indexOf(String subString,int fromIndex):从指定的下标开始，获取字符串在当前字符串中第一次出现处的下标。
        System.out.println("qqqeee123eee".indexOf("eee",4));

        //lastIndexOf(String subString):获取参数字符串在当前字符串中最后一次出现的下标
        System.out.println("asdfghjlk;aas".lastIndexOf("as"));

        //对于lastIndex中的fromIndex参数，是在指定下标的左边寻找。
        System.out.println("asdfghjlk;aas".lastIndexOf("as",10));

        //startWith(String prefix):判断当前字符串是否以当前参数开头
        System.out.println("asdfasfdasdf".startsWith("asdf"));
        System.out.println("asfdasdfasdf".startsWith("asfdg"));

        //endsWith(String suffix):判断当前字符串，是否以当前参数结尾
        System.out.println("Jsdafsdadf".endsWith("adf"));
        System.out.println("Jsdafsdadf".endsWith("adfa"));

        //contains(String subString):判断当前字符串是否包含参数字符串
        System.out.println("asdfasdfzxcv".contains("xcv"));
        System.out.println("asdfasdfzxcv".contains("xcvb"));

    }
}

```

转换方法

```java
public class StringTest05 {
    public static void main(String[] args) {
        //char[] toCharArray():将字符串转换为char[]数组
        char[] charArray = "hello,树先生".toCharArray();
        for (int i = 0; i < charArray.length; i++) {
            System.out.println(charArray[i]);
        }
        //String[] split(String regex):以参数为分隔符拆分字符串为数组
        String[] split = "1970-12-24".split("-");
        for (int i = 0; i < split.length; i++) {
            System.out.println(split[i]);
        }

        //String toUpperCase():转大写
        //String toLowerCase():转小写
        System.out.println("AaBbCcDd".toUpperCase());
        System.out.println("AaBbCcDd".toLowerCase());

        //去除字符串的前后空白
        //trim()
        String s="    as  df    ";
        System.out.println("-->"+s+"<--");
        String trim = s.trim();
        System.out.println("-->"+trim+"<--");
        //String substring(int beginIndex,int endIndex):可以只写第一个参数，默认截取到最后
        //截取的字符串包含beginIndex,不包含endIndex。
        System.out.println("aaaaddddfffsss".substring(4, 10));
        System.out.println("aaaaddddfffsss".substring(4));

    }
}
```



**方法重载，参数越具体，优先调用这个方法。**

replace();替换字符串中的目标串，返回一个新串；

1. String replace(char oldChar，char newChar)替换字符
2. String replace(CharSequence target,CharSequence replacement)替换字符串，CharSequence是String实现的一个接口

+/concat()：拼接字符串，但是不建议使用；使用StringBuilder和StringBuffer，concat不能拼接null。

isEmpty()：判断字符串是否为空，通过value.length判断；

equals()：判断两个字符串内容是否相同；

equalsIgnoreCase()：判断两个字符串内容是否相同；不考虑大小写

String.valueOf()：将不是字符串的数据类型，转换为String类型；底层会调用toString()方法；



新引入的方法

intern();

strip();

join("-", s2, s3)，join("-",s4);s4可以为String数组

```java
String s = new String(new byte[]{99, 98, 97});
        System.out.println(s);

        //intern()从字符串常量池中找字符串，如果找不到就将字符串添加到常量池中并返回。
        String intern = s.intern();

        String s2="cba";
        System.out.println(intern==s2);

        //strip(),去除首尾的空白，包括全角字符（中文）的空白/u3000,返回新字符串
        String s3="\u3000\u3000\u3000aaaa\u3000\u3000\u3000";
        System.out.println("==>"+s3+"<==");

        System.out.println("==>"+s3.strip()+"<==");
        System.out.println("==>"+s3.stripLeading()+"<==");//去除前导空白
        System.out.println("==>"+s3.stripTrailing()+"<==");//去除尾部空白

        //join static方法，将字符串以指定的字符拼接
        System.out.println(String.join("-", s2, s3));
```

### 坑点

![image-20260825234620326](C:\Users\caolonghao\AppData\Roaming\Typora\typora-user-images\image-20260825234620326.png)

+号左右都是字面量时："abc"+"def",编译阶段做了优化，在编译阶段进行拼接，直接是"abcdef"对象，如果+左/右出现了变量，则在jdk8之前，底层生成StringBuilder对象，创建String对象，jdk9之后做了优化，但是还会在堆中创建String对象。

如果变量被 `final` 修饰且在声明时已初始化（如 `final String s = "abc";`），它会被视为编译期常量，拼接时依然会触发常量折叠，不会在运行时走动态拼接流程。

<img src="C:\Users\caolonghao\AppData\Roaming\Typora\typora-user-images\image-20260828220245871.png" alt="image-20260828220245871" style="zoom:67%;" />

方法只能在运行时，执行。不能在编译期，就执行方法体中的代码，因此编译器无法优化+代码。

只要是基本数据类型都可以直接使用运算符

isEmpty()方法：只要length为零则为true;

isBlank()方法：length为0，或者为“    ”，空白都为true
