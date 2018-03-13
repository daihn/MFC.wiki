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