# 體驗 BBSLua ！

首先記錄如何在 PttBBS 安裝 BBSLua 功能

關於 BBSLua 的介紹與討論建議可至 https://term.ptt2.cc 的 BBSLua 板參考

如果你在 Linux/FreeBSD 核心作業系統裡的套件安裝軟體可以找到 `lua5.1` `lua5.1-dev`,
<br>請先將此二套件安裝起來, 或是自行到 [Lua 官方網站](https://www.lua.org/) 下載相關程式碼編譯

之後再去 `~/pttbbs/pttbbs.conf` 加上以下定義後重新編譯:

```c
#define USE_BBSLUA
```

另外拿部分 [ptt2](https://term.ptt2.cc) 的BBSLua板上程式碼文章, 移植到自己站台測試執行時, 可能會發生畫面爆炸的情況

這時就需要再配合開啟以下的定義並重新編譯來解決:

```c
#define USE_PMORE
#define USE_PFTERM
```

完成這些步驟後, 你架的BBS站應該就可以很順利的執行BBSLua相關功能了
