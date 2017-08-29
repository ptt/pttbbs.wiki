# PttBBS 初步架站手冊

以下內容僅參考( [6ad941c on 4 Nov 2014](https://github.com/ptt/pttbbs/commit/6ad941c731961c475192adc30795b512e5e14ad3) ) 版本的 doc/INSTALL 檔案

以及近期在 ptt.cc 中 PttCurrent 看板的文章( [https://www.ptt.cc/bbs/PttCurrent/M.1493311214.A.F80.html](https://www.ptt.cc/bbs/PttCurrent/M.1493311214.A.F80.html) )

若有任何需要補充與修正的地方歡迎直接修改 :)

***

## ０. 安裝作業系統

在正式進行 PttBBS 的設定與安裝之前，首先要安裝合適的作業系統在它底下運行
目前聽說可以編譯原始碼安裝該程式的平台, 就是 Linux、FreeBSD、Sun Solaris..等 (Mac OS X 好像也可以)
可以在 Windows 編譯安裝的版本還沒聽說過, 據說站方也沒打算支援

而自己則是用 Linux 核心的作業系統來嘗試，
在這裡的記錄用的 Linux 發行版本, 則會採用目前仍算主流的 Ubuntu 作業系統
詳細版本為：Ubuntu 16.04.2 Desktop 64bit

(但其實各發行版的相關安裝步驟都大同小異,若有不同之處會將註明附上)

而關於各作業系統(發行版)的安裝方式在此不贅述,僅建議參考相關論壇或看板搜尋各教學資訊.

以 Linux 為例, 則是建議參考( [Linux 看板](https://www.ptt.cc/bbs/Linux/index.html) ), 

該板也放了很多實用教學網站論壇的連結，像是[鳥哥的Linux私房菜](http://linux.vbird.org/)裡面的資料就值得一看

另外會建議如果只是為了測試練習而安裝所需作業系統，

將它們裝在虛擬機器裡後再來進行練習即可，不必去安裝雙系統或直接更換作業系統

減少不必要麻煩。更能輕鬆簡單就測試出自己架的 PttBBS

這裡用 VirtualBox 來安裝 Ubuntu 後，進行以下記錄 (其他類似軟體如 VMware、QEMU 亦有此類功能)

以下直接記錄到 開始設定安裝 PttBBS 運作程式的部分。

***

## １. 建立 bbs 、 bbsadm 帳號

### 以 root 的權限

在 Linux 裡，不是直接登入 root 帳號，就是在自己主要會用的帳號開啟 terminal

輸入 `sudo su` 再打自己密碼後，即可獲得該權限。

![](http://i.imgur.com/S1RUO9K.png)

```
:  在主機上加入兩個 UID 為 9999 的帳號，分別取名為 bbs 與 bbsadm。
:  家目錄設為 /home/bbs，Group 則取名叫 bbs，GID=99。
:  bbs 的 shell 設成 /home/bbs/bin/bbsrf，不設密碼。
:  bbsadm 的 shell 設成 /bin/sh (或 csh/bash, 選喜歡的即可)並設定密碼。
```

這段就是說明要建立的帳號, 使BBS程式之後能主要以該帳號的權限運作
<br>(以下是用 Test BBS 暫時當帳戶名,實際上帳戶名可有可無)

倘若UID 9999已經有帳號在使用了, 請更換成其他值，並於pttbbs.conf做修改, 
<br> (同理如GID)

shell 部分一般常用的就是 `bash` ( `/bin/bash` ), 當然也可依自己的喜好來改
<br>自己到時要登入 bbsadm 的帳戶設定時, 操作順利即可.

```
:  以 FreeBSD 為例:
:  1. 打 vipw, 加入底下兩行
:     bbs::9999:99::0:0:Ptt BBS:/home/bbs:/home/bbs/bin/bbsrf
:     bbsadm::9999:99::0:0:Ptt BBS:/home/bbs:/bin/csh
```

#### 而在 Linux 裡，是這樣設定的：

一樣通常輸入 `vipw` 送出後，部分系統會問你要用哪一個編輯器?

![](http://i.imgur.com/8lpmadf.png)

對於新手而言就是選 `nano` 最方便直覺了，
<br>如果真的沒辦法必須用更傳統的編輯器的話 ( `ed` , `vi` ...)
<br>也有網路上教學資源可以參考。

之後就在最後兩行依照前面類似的形式 (細節意義請參考各個Linux教學資源)鍵入：

```
bbs::9999:99:Test BBS,,,:/home/bbs/:/home/bbs/bin/bbsrf
bbsadm::9999:99:Test BBS,,,:/home/bbs:/bin/bash
```

![]( http://i.imgur.com/l9LpxYQ.png)

之後存檔離開 (用 `nano` 的話也是 Ctrl+X 後依照系統提示存檔)
<br>之後系統會提示你要 `vipw -s` 編輯另一個設定檔

但自己的作法則是在 `passwd bbsadm` 設定好 bbsadm 帳號的密碼後就不必管它了。

```
:  2. 執行 passwd bbsadm 設 bbsadm的密碼
:  3. 在 /etc/group 中加入一行
:     bbs:*:99:
```

這裡則是在一樣的地方加上一行:

```
bbs:x:99:
```

![](http://i.imgur.com/Jx8gAk7.png)

```
:  4. 執行 mkdir /home/bbs
:  5. 執行 chown bbs:bbs /home/bbs
:  6. 執行 chmod 700 /home/bbs
```

看似基本但重要, 沒弄好各種設定或程式執行上都會遇到不少麻煩

之後如果遇到問題要重新設定全部資料夾的權限我會在 chown 後面再加 -R 參數

```bash
chown -R bbs:bbs /home/bbs
```

其他指令意義就參考相關教學.

```
:  當然，你也可以用 adduser 或 useradd 等等程式幫忙建立與設定。
```

以上步驟也可以使用 `addgroup`、`adduser` 等指令完成 (`man addgroup` 或 `man adduser` 照說明以及前面提到各帳號的重要資訊弄即可)

p.s 原始官方文件並未採用上述指令, 可能是因為要將兩個帳號名稱實際對應到同一隻帳號較不方便

***

## ２. 建議安裝套件 (for Linux核心的作業系統)

之後的過程，可能會先建議你安裝一些自己有記到該安裝的套件，會減少一些摸索的時間

因為 Linux 各發行版本或不同的安裝設定就會使原本有的套件不盡相同

造成之後在嘗試在執行一些指令時會因為剛好沒安裝到，使得結果不如預期甚至卡住，

以下是建議先安裝的套件清單，可以用 apt-get, pacman 等指令檢查自己有沒有安裝到：

```
git
pmake (部分Linux可能需要 bmake ) 
clang
ccache
libevent-dev
```

***

## ３. 取得 PttBBS 原始碼

### 以下用 bbsadm 的身分

```
:  7. 您可以透過下列方式下載到本站的原始程式碼:
:     https://github.com/ptt/pttbbs
:     這是目前主要開發的版本, 也是批踢踢實業坊和批踢踢兔兩個站台
:     所使用的版本. 在這個版本中含有最新的程式, 但是可能會不穩定,
:     有 bug, 甚至和之前的版本不相容. 建議您有基礎的程式能力, 並
:     隨時注意 PttCurrent 看板 (在 telnet://ptt.cc 中, 或可以使用
:     網頁版本 http://www.ptt.cc/bbs/PttCurrent/index.html) , 尤
:     其當您在更新程式的時候.
```

進去 bbsadm 帳號, 確認自己在 `/home/bbs` 底下後，就可以執行：

```bash
git clone http://github.com/ptt/pttbbs
```

執行過程如圖：

![](http://i.imgur.com/IeMRaRZ.png)

之後就如說明：

```
:     您可以在該目錄下直接透過 git pull 更新至 pttbbs 最新的源碼. 如:
:     cd /home/bbs/pttbbs; git pull; git rebase
:  8. 切換到 pttbbs 的目錄下 ( cd ~bbs/pttbbs )
:  9. 如果您的 pttbbs.conf並不存在, 可以拷一份預設的來用:
:      cp sample/pttbbs.conf pttbbs.conf
```

***

## ４. 修改 pttbbs.conf 

<br>`:  10.依據您的須求, 修改 pttbbs.conf`
這時候就可以依自己喜好及相關需要選擇各種編輯器 (像是 `gedit` , `vim` 或其它介面等)

另外因為 CurrentPtt 裡面的中文編碼是Big5，因此如果的編輯器顯示起來是亂碼

![](http://i.imgur.com/PphNvLb.png)

就要注意去調整相關字元編碼的設定，才能正確顯示

![](http://i.imgur.com/T4hzjSd.png)

另外也要注意自己是否有權限編輯 (如果沒有，則要提升權限or切換執行的使用者

```
:     請注意, 預設的 pttbbs.conf是給相當大規模的 bbs用的.
:     通常您須要進行修改以符合您的須求
```

以下提及一些在 `pttbbs.conf` 中，很可能關乎編譯安裝是否會成功的一些設定：

如果是在 64bit 的作業系統編譯安裝 PttBBS，請記得開啟以下兩個定義：

```c
#define SHMALIGNEDSIZE (1048576*4)
#define TIMET64
```

![](http://i.imgur.com/Lqe6BSI.png)

![](http://i.imgur.com/xECH7bh.png)

之後編譯才能順利完成

其他各種功能就可視自己需求決定要不要開啟，也可以去 github 裡查閱，或利用`ack-grep`套件檢閱裡面的程式碼來推測可以測試開啟哪些定義

使得一些原本 `pttbbs.conf` 沒列但實際上很實用的功能可以被挖出來玩

(光棒選單、ALLPOST同步、BBSLua、文章屍體、資源回收桶、刪除部分文字、退文...等)

一切設定就緒，就準備進行面對成敗的關鍵─編譯

***

## ５. 編譯 PttBBS

手冊建議:
```
:     * 如果您是用 Linux系統, 請先安裝 pmake, 然後將 make alias 成 pmake *
```

也就是編譯前先記得 

```bash
alias make='pmake *'
```

或是將以下`make`指令都改成`pmake *`

也可以放在 bbsadm 家目錄(`/home/bbs`)底下的 `.bashrc` 檔案末端，這樣每次登入 bbsadm 時就自動幫你做完此步驟了

此外也請確認自己執行`python -V`時出現的訊息是`Python 2.X`

```
:  11. (在 ~bbs/pttbbs 下)  執行 make BBSHOME=/home/bbs all install
```

開始編譯：

![](http://i.imgur.com/s8gRIux.png)

編譯完成：

![](http://i.imgur.com/VYVwRPv.png)

這裡能夠順利完成的話，基本上幾乎就可以架起來了

如果編譯發生各種問題，可以記下來，藉由搜尋引擎或論壇爬文討論找到可能的解法

在ptt的話，[PttCurrent看板](https://www.ptt.cc/bbs/PttCurrent/)就有不少文可以爬看看了

其他相關的專案也可以查詢看看類似使用者回報問題是否有解答，像是 ptt2 的 PttSrc 板

(該板主要討論的 OpenPtt Project 已經沒在進行了,但一些在基本編譯設定上相關的問題, 有不少可以參考的建議、解答)

常會遇到的情況是因為少裝不少套件所以常常編譯到一半就弄不下去，其實可以稍微記一下那些情況中缺少的套件，即可這些常要用的整理起來

***

## ６. 架新站才要做的相關設定

**要協助將BBS站資料搬家時務必注意。**
```
: 其中第 12、13 步是給第一次安裝的時候使用的,
: 如果您的 BBS中已經有資料了, 請務必不要執行這兩個步驟.
```

若確定自己是要架新站：

```
:  12.如果是新架起來的站, 請執行 cd sample; make install
```

![](http://i.imgur.com/ZhvxxzS.png)

```
:  13.執行 cd /home/bbs; bin/initbbs -DoIt
```

*如果參數沒打對的話會出現一些訊息：

![](http://i.imgur.com/mlZum4f.png)

如果參數打對程式就會默默設定了


***

## ７. 啟動BBS

```
: 假如一切都很順利的話, 這樣子大概就安裝完了, 接下來是啟動 bbs 的部份.
:  15.執行 bin/shmctl init (*註1, *註2)
```

順利的話畫面大概會如下：

![](http://i.imgur.com/156rX4D.png)

```
:  16.用 root 執行 bin/mbbsd -p 23 -d (*註3)
:     其中 -d 是指定 daemon mode. 若連線有問題需要方便測試時可以先不加 -d，
:     用別窗直接進行連線以方便找出問題。
```

其實也可以用其他port設定，需要的權限就可以小一些

```
:  17.測試整個系統是否完成:
:     telnet localhost 23 看看 (或其他設定的Port)
```

在 Linux 桌面裡的 terminal 來試因為預設顯示編碼就是 UTF-8

所以剛連進去看到就都是亂碼，可以自行調整 terminal 顯示設定

或直接在key帳號的欄位按 **,** 後Enter轉換顯示編碼，即可看到中文字：

![](http://i.imgur.com/FgIgPtW.png)

***

## ８. 取得站長權限與初步維護BBS系統

其他按照以下設定即可：

```
:     new 一個帳號叫SYSOP, 然後 logout再 login, 這樣子就會擁有站長權限囉~
:     再 new一個帳號叫 guest , 這樣子別人就可以用 guest 參觀你的站了
:     (若系統回應「無法接受這個代號」，請先隨便建一個 guest0 的帳號，
:     (實際上就是會遇到這個情況)
:      再換 SYSOP 登入並把 guest0 改名為 guest, 順便把權限設一定)
:     開板, 開群組, 以及搬動群組的方法請看 PttSrc 板的文摘` 就在 Ptt2.cc

:  18.新功能請參考 ADVANCE
:  19.為了讓開機的時候會自己把 bbs (以及所須要的程式) 跑起來,
:     若您使用 FreeBSD, 您可以將 sample/pttbbs.sh 拷貝到 /usr/local/etc/rc.d/
:     之後您可以重新開機試試看是不是在重開後可以正常運作 :)
```

如果使用 Linux，要讓開機後程式自動開啟，則也可以使用 `rc.local` 或類似系統服務

不太確定要不要先記得開啟該服務:
```bash
sudo service rc.local start
```

(近期較新的發行版採用systemd相關的啟動方式, 沒有預設會開啟)

```bash
sudo systemctl enable rc-local
sudo systemctl start rc-local.service
```

然後自行建立 `/etc/rc.local` 檔案，寫進你要啟動 CurrentPtt 相關的腳本，最後一行記得加上 `exit 0`

記得利用 `chmod` 等指令讓它可以被執行

```bash
sudo chmod u+x /etc/rc.local
```
```
:  20. pttbbs 須要定時執行一些小 tool 來維持系統正常運作,
:     reload cache, 備份, 節日點歌等系統資訊，或其它特殊外部程式等等.
:     請用 bbs的權限, 執行 crontab -e , 內容請參照 sample/crontab
:      (在大部份的情況下, 直接將 sample/crontab 內容拷備進去即可)
```

也就是：
```bash
crontab ~/pttbbs/sample/crontab
```

也可以複製一份出來自己修改後，再 `crontab` 該檔案, 或是就直接 `crontab -e` 複製貼上並編輯現行設定的檔案

```
:  21.在某些情況下, pttbbs會須要一些其他的程式來輔助.
:     下面列出所須要的程式, 預設的路徑, 以及在 FreeBSD ports內對映的路徑
:         tar     /usr/bin/tar            FreeBSD default install
:         gzip    /usr/bin/gzip           FreeBSD default install
:         rm      /bin/rm                 FreeBSD default install
```
Linux 應已預設安裝

***其他部分或此條目未詳盡之處，將再另開條目補充，這裡只敘述快速架設的方法。***
