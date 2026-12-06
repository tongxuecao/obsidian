### 关于Java类库中提供的一个可变长度的字符串：

1.java中提供了可变长度的字符串类型，包括两个：
**java.lang.StringBuilder**
**java.lang.StringBuffer**

2.两个可变长的字符串的**区别**：
StringBuilder是非线程安全的。
StringBuffer是线程安全的。所有方法带synchronized。（效率低，因为它要兼顾线程安全问题）

3.String不够用吗，**为什么要用StringBuilder/StringBuffer**？
String在进行字符串拼接的时候，效率极低，空间复杂度极高。只要拼接就会创建新的字符串对象。
StringBuilder/stringBuffer专门为字符串拼接的场景设计的。
实际开发中拼接字符串的场景，千万不要使用String然后+=进行拼接，
一定要手动调用StringBuffer/stringBuilder的append方法进行追加。
底层不会创建新对象，空间不够的时候，最多就是扩容数组。

4.**StringBuilder/stringBuffer原理**是什么？怎么拼接的？
StringBuilder/StringBuffer的共同父类：AbstractStringBuilder
AbstractstringBuilder类中有一个属性：byte[]value;
这个value属性和String中的value属性最大的区别是：没有final
StringBuilder/stringBuffer中的value引用是可以指向新的数组对象的。达到可变。|

5.StringBuffer/StringBuilder的默认**初始化容量是16**

6，可以给定初始化容量：通过构造方法也可以指定初始化容量。

7.StringBuffer/StringBuilder都有一个append方法，来完成拼接。append方法支持重载的，很好用。

8.StringBuffer/StringBuilder满了之后会**自动扩容**。

9.**怎么优化**StringBuffer/StringBuilder?
在创建StringBuffer/stringBuilder对象时，**预估字符串的长度，尽量给定初始化容量**，
减少底层数组扩容的次数，提高程序的执行效率。

10.StringBuilder/StringBuffer的扩容策略？
（原容量+1）✖️2
为什么+1？因为初始化容量可能是0，如果是0，不加1会导致扩容失败。

```java
 public static void main(String[] args) {
        //apend()方法
        StringBuilder sb = new StringBuilder();
        sb.append("asdf").append(123).append(true).append('a');
        System.out.println(sb);
        //insert()方法
        sb.insert(3,"AAA");
        System.out.println(sb);
        //delete()方法
        sb.delete(0,5);
        System.out.println(sb);
        //repace()方法
        sb.replace(1,3,"BBBB");
        System.out.println(sb);
        //reverse()方法
        sb.reverse();
        System.out.println(sb);
        //setCharAt()
        sb.setCharAt(sb.length()-1,'Z');
        System.out.println(sb);
        //indexOf()
        System.out.println("indexOf:"+sb.indexOf("Z"));
        //charAt()
        System.out.println(sb.charAt(3));
    }
```



