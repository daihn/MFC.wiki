1.MFC结构
1）主要有以下四个类：
-- CWinApp：应用程序类
-- CFrameWnd：相框
-- CView：图片
-- CDocument：文档
***
- CDialogEx：关于对话框
2）
- 显示的部分要写在CView下，写在CFrameWnd中是不起作用的
- OnDC可以画图，OnPaint也可以， 同时画图时，OnDc将不起作用

3）CWinApp主要函数：InintInstance()

4) CFrameWnd主要函数：Create()   (会自动发送消息ON_CREATE)

5) 主界面生成之前可以修改一次，函数名称：PreCreateWindow

6 MFC开发中一般在类图中进行，右键类->属性->消息：有很大的方便
