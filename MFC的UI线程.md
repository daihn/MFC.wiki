- 1.“UI线程”语源

据考证，“UI线程”的概念最早可能是在MFC中被引入的。目前能找到的官方提法是在:  
官方网站：(<href>http://msdn.microsoft.com/en-us/library/b807sta6(v=vs.110).aspx</href>)

-2.MFC线程创建
<pre>
CWinThread* AFXAPI AfxBeginThread(CRuntimeClass* pThreadClass,
                                  int nPriority = THREAD_PRIORITY_NORMAL,
                                  UINT nStackSize = 0,
                                  DWORD dwCreateFlags = 0,
                                  LPSECURITY_ATTRIBUTES lpSecurityAttrs = NULL);
</pre>

- 3.我们按照(<herf>https://github.com/daihn/MFC/wiki/User-Interface-Thread</href>)的指示，来创建一个“UI线程”。
<pre>
class CMyThread : public CWinThread
{
    DECLARE_DYNCREATE(CMyThread) 
public:
    virtual BOOL InitInstance()
    {
        return TRUE;
    }
};
IMPLEMENT_DYNCREATE(CMyThread, CWinThread)
</pre>
然后，随便找个地方来启动线程：
<pre>
AfxBeginThread(RUNTIME_CLASS(CMyThread));
</pre>

#### 总结：
总的来说，MFC提供的“UI线程”，默认为线程实现了一个带OnIdle机制的消息循环，同时，它Attach了应用程序主窗口，m_pMainWindow被设为了应用程序主窗口，它在OnIdle以及ProcessMessageFilter中被用到。注意到在_AfxThreadEntry中有一行AfxInitThread，这里面注册了一个消息钩子，钩子回调函数里面会调用ProcessMessageFilter。当处于帮助模式的时候，这个函数会向m_pMainWindow发送code为ID_HELP的WM_COMMAND消息。
