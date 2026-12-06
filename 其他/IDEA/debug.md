![image-20260819155446858](C:\Users\caolonghao\AppData\Roaming\Typora\typora-user-images\image-20260819155446858.png)

<img src="C:\Users\caolonghao\AppData\Roaming\Typora\typora-user-images\image-20260819161025466.png" alt="image-20260819161025466" style="zoom: 67%;" />

### IDEA解释

1. debug时的蓝色背景框表示程序执行到这这一行，但是这一行还没执行。

2. 圈三：执行到下一个断点上，如果断电有条件，执行到条件成立的语句上。

3. Thread&Variables区域查看各个变量的值，右键可以"new watch"添加变量，查看变量的值。Evaluate expression：输入表达式可以查看其值；
4. 再断点处右键可以添加条件，与圈三配合
5. 多线程调试时使用ALL,如图二。
6. 点击按钮右侧的三个点：run to cursor:执行光标处；