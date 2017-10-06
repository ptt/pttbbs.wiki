# 如何設定 Internet 寄信/站際信箱

## 1. 寄信至站外

1. 找可以 relay 的 server, 或是申請 domain 並確認其有 MX record
2. 安裝 `postfix`, 修改 `/etc/postfix/main.cf`:
```
myhostname = <你申請的domain>
```
確定有:
```
mydestination = $myhostname, ....
```
接著重開postfix: 

    -root- # service postfix restart

* 若主機架設在分享器下，請確認 port 25 有 forwarding

## 2. 從站外收信

若為 Debian Linux , 請確認有安裝 `postfix-pcre` 套件, 並確認相關指令 (如: `postmap` ) 可被執行

以下是以 deer.twbbs.org 為例，請自己改成你的 hostname。

  我們先在 main.cf 裡面新增兩項設定：

    # virtual 的部分，我們用 pcre 來處理 ：
    virtual_maps = pcre:/etc/postfix/virtual

    # transport 的部分，我們用 hash 來處理：
    transport_maps = hash:/etc/postfix/transport

我們先新增 /etc/postfix/virtual： **(請依自己的 domain name 來改變)**

    /^bbs(reg)?@deer\.twbbs\.org(\.tw)?$/ bbs@mailpost.
    /^(.+)\.bbs@deer\.twbbs\.org(\.tw)?$/ $1@bbsmail.
    /^(.+)\.brd@deer\.twbbs\.org(\.tw)?$/ $1@brdmail.

然後再新增 /etc/postfix/transport：

    bbsmail bbsmail:
    brdmail brdmail:
    mailpost mailpost:

新增完以後，跑下面的命令讓它產生相關的設定：

    -root- # postmap hash:/etc/postfix/transport

然後我們要告訴 postfix，bbsmail、brdmail 以及 mailpost 這三個 mailer 到底是那三隻程式負責。

修改 /etc/postfix/master.cf，加到最後面：

    # 請注意，這是沒有換行的，請自行接上：(用 tab)
    bbsmail	unix	-	n	n	-	-	pipe	flags=FR	user=bbs	argv=/home/bbs/bin/bbsmail	$mailbox

    # 這也是沒有換行的，也是用 tab 接上：
    brdmail	unix	-	n	n	-	-	pipe	flags=FR	user=bbs	argv=/home/bbs/bin/brdmail	$mailbox

    # 這也是沒有換行的，也是用 tab 接上：
    mailpost	unix	-	n	n	-	-	pipe	flags=FR	user=bbs	argv=/home/bbs/bin/mailpost

  設定改完以後，請輸入下列指令，讓 postfix 去重新讀入設定：

    -root- # postfix reload

# Reference 
Thanks to:
* bamchisu.bbs＜ａｔ＞ptt.cc
* [**MapleBBS Ver 3.10 postfix FAQ**](https://holishing.github.io/maplebbs-itoc/postfix.txt) by Gea-Suan Lin <gslin＜ａｔ＞ccca.nctu.edu.tw>