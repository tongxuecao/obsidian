Arrays工具类都是static修饰，直接使用类名调用。

```java
Arrays.toString(a);

Arrays.equals(a, b);

Arrays.binarySearch(c, key);

Arrays.fill(d,1);    Arrays.fill(d,2,4,100);

Arrays.copyOf(e,2);    Arrays.copyOfRange(e,1,2)
```



```java
import java.util.Arrays;

public class test {
    public static void main(String[] args) {
        int[] a={1,2,3,4};
        //将数组转换为字符串Arrays.toString()
        String string = Arrays.toString(a);
        System.out.println(string);
        //判断两个数组是否相等
        int[] b={1,2,3,4};
        boolean equals = Arrays.equals(a, b);
        System.out.println(equals);
        //注意字符串的比较，字符串内部重写了equals()方法。

        //排序算法Arrays.sort()
        int[] c={7,58,54,3,53,6,73,5};
        Arrays.sort(c);
        System.out.println(Arrays.toString(c));
        //二分查找binarySearch(数组,key),建立在排序好的数组基础上
        System.out.println(Arrays.binarySearch(c, 54));
        //数组填充
         int[] d={2,2,2,2,2,3,4};
         Arrays.fill(d,1);
         System.out.println(Arrays.toString(d));
         Arrays.fill(d,2,4,100);
        System.out.println(Arrays.toString(d));
        //数组的拷贝
        int[] e={1,24,3,5,455,6,66};
        System.out.println(Arrays.toString(Arrays.copyOf(e,2)) );
        System.out.println(Arrays.toString(Arrays.copyOfRange(e,1,2)));
    }
}
```

