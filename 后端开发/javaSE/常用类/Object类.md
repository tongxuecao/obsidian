Object类

### 概述

1. java.lang.Object是所有类的超类。java中所有类都实现了这个类中的方法。

2. Object类是我们学习JDK类库的第一个类。通过这个类的学习要求掌握会查阅API帮助文档。

3. 现阶段0bject类中需要**掌握**的方法：
   **toString**：将java对象转换成字符串。
   **equals**：判断两个对象是否相等。

4. 现阶段object类中需要**了解**的方法：
   1.**hashCode**：返回一个对象的哈希值，通常作为在哈希表中查找该对象的键值。Object类的默认实现是根据对象的内存地址生成一
   个哈希码(即将对象的内存地址转换为整数作为哈希值）。hashCode(）方法是为了HashMap、Hashtable、HashSet等集合类进行优化而设置的，以便更快地查找和存储对象。
   2.**finalize**：当java对象被回收时，由GC自动调用被回收对象的finalize方法，通常在该方法中完成销毁前的准备。

   在对象生命周期中的销毁的前，由jvm自动调用，可以重写，但是现在已经不再使用。

   3.**clone**：对象的拷贝。（浅拷贝，深拷贝）

   1. protected修饰的只能在同一个包下或者子类中访问。
   2. 只有实现了Cloneable接口的对象才能被克隆。

### 详细知识点

#### 一、toString()方法

1. Object类设计toString()方法的目的：

   将java中的对象转换为字符串表示形式。

2. object类中的默认实现

   ```java
     public String toString() {
           return getClass().getName() + "@" + Integer.toHexString(hashCode());
       }
   
   ```

   默认实现是：完整类名+@+十六进制的数字
   这个输出结果可以等同看做一个java对象的内存地址

​	可以选择重写(@override)该方法。

​	println()方法，会自己调用toString()方法。

#### 二、equals()方法

1. Object类中的equals()方法的作用和目的：

   作用：判断两个对象是否相等。

   equals()方法返回true/false，true：两个对象相等，false：两个对象不相等。

2. Object类中equals()方法的默认实现

   ```java
    public boolean equals(Object obj) {
           return (this == obj);
       }
   //a.equals(b)表面是a和b的比较，实际上是this和obj的比较。
   ```

3. 关于== 运算符的运算规则

   ==只有一个规则：永远比较两个变量中保存的值。

   只不过这个值有时候是基本数据类型，有时候是引用数据类型（对象的内存地址）。

4. equals()方法为什么重写？

   因为Object类中equals()方法的默认实现是比较两个人java对象的内存地址。我们希望比较的是对象的内容。只要对象的内容相等我们就认为相等

5. 字符串比较要用equals()方法不能用==，String类中的equals()方法已经被重写了。

6. equals方法重写要“彻底“。如果两个类是组合关系（A has a B）,那么A和B的equals()方法都要重写。

#### 三、clone()方法

1. clone()方法的作用：对象拷贝，通常在开发中保护原对象的数据结构(对象的属性值)，生成一个新对象，对新对象进行操作。

2. Object类中的默认实现：

   `protected native Object clone() throws CloneNotSupportException;`

   解释：受保护的方法，专为子类使用的。native表示本地方法，底层调用C++程序可以完成对象的创建。

3. 对象的调用

   在子类中重写clone()方法。

   （1）重写克隆方法，因为在外部类中访问这个类的克隆方法是非法的（因为它是在object类中受保护的权限），所以要重写它并改为public访问权限。

   （2）要实现cloneable接口作为一个标签接口，让虚拟机能够分辨出来。

   为保证clone()方法在任何位置都可以调用，建议将其修饰符改为：public

   凡是参加克隆的对象，必须实现一个标志接口`JAVA.lang.cloneable`

   

   接口包括两大类，一类是其标志性作用，让JVM识别，另一类是普通接口，常量+抽象方法

4. 深拷贝和浅拷贝

   克隆分为浅拷贝和深拷贝。

   浅拷贝对于一个类A中，如果有其他类B作为它的属性，例如组合关系，浅拷贝只会拷贝B的引用，因此对于一个A类对象拷贝完之后的C对象，A对象和c对象使用的是同一个b对象。

   对于深拷贝，就是再重写clone方法的时候，将自身属性的类对象（也要重写其clone方法）也要克隆一份返回。

   重写clone()方法：

   ```java
   @Override
   public native Object clone() throws CloneNotSupportException{
       return super.clone();
   }
   ```

   深拷贝

   ```java
   private String name;
   private Address address;
   /**
   ……
   */
   @Override
   public native Object clone() throws CloneNotSupportException{
       User copyUser=(User)super.clone();
       Address addressclone=(address)this.getAddress().clone();
       copyUser.setaddress(addressclone);
       return copyUser;
   }
   ```

   