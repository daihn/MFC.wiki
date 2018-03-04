- 1.声明宏 写入.h
- 2.分界宏 写入.cpp
- 3.找消息宏写入分界宏中间
- 4.对应函数原型写入 .h 中
- 5.函数实现写入.cpp中
- 6.鼠标、键盘、绘图功能实现

- 备注:
<pre>
  1.声明宏：DECLARE_MESSAGE_MAP 声明将在一个类中使用消息映射，把消息映射到函数（必须用在类声明中） 
  2.分界宏：
     BEGIN_MESSAGE_MAP( theClass, baseClass ) 开始消息映射的定义（必须用在类实现中） 
     参数： theClass 指定消息映射所属的类的名字。  
           baseClass 指定theClass的基类的名字。  

     说明：
       使用BEGIN_MESSAGE_MAP宏开始你的消息映射的定义。
       在你的类的成员函数的实现文件（.CPP）中，使用BEGIN_MESSAGE_MAP宏开始消息映射，然后为每个消息处理函数加入一个入口，
最后用END_MESSAGE_MAP宏结束消息映射。
       关于消息映射和BEGIN_MESSAGE_MAP的更多信息参见《Visual C++教程》中的“加入对话框”。
 
  -- END_MESSAGE_MAP 结束消息映射的定义（必须用在类实现中）  

</pre>
原理图：  
![原理图](https://github.com/daihn/summary/blob/master/picture/消息机制.png)

详细说明：
https://www.cnblogs.com/DeeLMind/p/6886067.html

代码部分键code：MFC机制