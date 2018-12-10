# Notes about source code

## Makefile (NetBSD make) 架構
* pttbbs.mk: 共用編譯參數

## mbbsd: BBS 文字模式 (terminal) 主程式
* acl.c: 新版水桶
* admin.c: 管理者界面
* aids.c: 文章代碼
* angel.c: 小天使
* announce.c: 公佈欄與精華區
* assess.c: 文章評價系統(退文)
* bbs.c: 還不知道
* bbslua.c: BBSLua 
* bbsluaext.c: BBSLua延伸 (bitlib)
* board.c: 看板
* brc.c: 新版看板閱讀記錄
* cache.c: 還不確定
* cal.c: 統計相關
* captcha.c: 防機器人相關
* ccw.c: 新版聊天室client介面
- 棋類遊戲：(Maple3版本會把遊戲放在`so`底下當DSO用,不過pttbbs不考慮)
    * ch_conn6.c: 六子棋
    * ch_dark.c: 暗棋
    * ch_go.c: 圍棋
    * ch_gomo.c: 五子旗
    * ch_reversi.c: 黑白棋
    * chc.c: 象棋
    * chc_tab.c: 象棋相關?
    * chess.c: 棋類主程式
* chicken.c: 小雞遊戲
* comments.c: 推文
* convert.c: Big5 - UTF8 轉換
* edit.c: 編輯器(`ve_edit()`)主程式
* emaildb.c: 認證信箱用
* fav.c: 我的最愛
* friend.c: 好友壞人名單相關
* gamble.c: 全站、看板彩券相關
- 終端機畫面相關程式: MapleBBS 3.x 的 visio.c, (Maple3) visio = (ptt) vtuikit+vtkbd+screen/term.
    * io.c
    * vtuikit.c (2-BSD 釋出)
    * term.c
    * screen.c (傳統預設使用終端機畫面主要程式)
    * pfterm.c piaip's term, piaip 重新開發的終端畫面相關程式 (4-BSD授權,相容其他版本 MapleBBS,預設不使用)

* mail.c: 信箱相關
* mbbsd.c: **BBS server 主程式**
* menu.c: 主選單介面
- 編輯器:
    * more.c: 傳統 BBS 文章閱讀器主程式 (預設使用)
    * pmore.c: piaip's more, piaip 重新開發的閱讀器程式 (4-BSD授權,相容其他版本 MapleBBS,預設不使用)
* name.c: 不太確定
* nios.c: piaip's New implementation for Input and Output System (2-BSD授權)
* ordersong.c: 點歌
- 使用者資料相關: (細節待確認)
    * passwd.c: 使用者帳密相關
    * user.c: 使用者註冊資料等相關
* psb.c: 新板資源回收筒/系統檔案瀏覽器
* read.c: 文章列表瀏覽器
* record.c: BBS系統記錄相關
* register.c: 註冊界面
- 雜物區:
    * stuff.c: *就是放雜物的*
    * kaede.c: Maple2.x SOB 剛開始有水球的時代就留下的雜物區
* syspost.c: 文章發表程序
* talk.c: 一般聊天界面、水球
* telnet.c: 處理 telnet 連線相關的吧 (?
* testsz.c: 編譯的當下，測試執行的作業環境的 `time_t` 相關變數是 `4-bit` (注意: 只支援此長度下的 struct 架構)
* timecap.c: 處理 Unix-Time 相關 (?
* vote.c: 投票系統
* voteboard.c: 連署系統
- 顯示系統資訊相關:
    * xyz.c: 顯示系統資訊介面
    * var.c: 處理 git version+編譯時間(搭配 Makefile 相關編譯程序產生的 vers.c)、BBS程式執行時間、系統負載...等等變數相關

## util: BBS 相關工具

## daemon: 背景服務伺服程式