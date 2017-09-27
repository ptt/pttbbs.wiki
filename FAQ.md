這篇文章描述 PttBBS 中常被問到的問題及解決方式.

1. [PttBBS的討論區，以及如何寄送修改給官方](https://github.com/ptt/pttbbs/wiki/FAQ#1-pttbbs-%E7%9A%84%E8%A8%8E%E8%AB%96%E5%8D%80%E4%BB%A5%E5%8F%8A%E5%A6%82%E4%BD%95%E5%AF%84%E9%80%81%E4%BF%AE%E6%94%B9%E7%B5%A6%E5%AE%98%E6%96%B9)
2. [在 Linux底下出現 Makefile 錯誤.](https://github.com/ptt/pttbbs/wiki/FAQ#2-%E5%9C%A8-linux%E5%BA%95%E4%B8%8B%E5%87%BA%E7%8F%BE-makefile-%E9%8C%AF%E8%AA%A4)
3. [加大 shared-memory](https://github.com/ptt/pttbbs/wiki/FAQ#3-%E5%8A%A0%E5%A4%A7-shared-memory)
4. [設定 group](https://github.com/ptt/pttbbs/wiki/FAQ#4-%E8%A8%AD%E5%AE%9A-group)
5. [五子棋盤沒有出現](https://github.com/ptt/pttbbs/wiki/FAQ#5-%E4%BA%94%E5%AD%90%E6%A3%8B%E7%9B%A4%E6%B2%92%E6%9C%89%E5%87%BA%E7%8F%BE)
6. [sendmail.cf要改的地方](https://github.com/ptt/pttbbs/wiki/FAQ#6-sendmailcf-%E8%A6%81%E6%94%B9%E7%9A%84%E5%9C%B0%E6%96%B9)
7. [如何讓用 ssh方式進 bbs不用密碼](https://github.com/ptt/pttbbs/wiki/FAQ#7-%E5%A6%82%E4%BD%95%E8%AE%93%E7%94%A8-ssh%E6%96%B9%E5%BC%8F%E9%80%B2-bbs%E4%B8%8D%E7%94%A8%E5%AF%86%E7%A2%BC)


## 1. PttBBS 的討論區，以及如何寄送修改給官方

主要討論區位於 批踢踢實業坊 ( telnet://ptt.cc ) 的 [PttCurrent 看板](https://www.ptt.cc/bbs/PttCurrent/index.html) .

當你作了某些偉大的修改想與人分享時 (不管是寫了個新遊戲，或是改善了什麼界面)，

可以用 git 作出 diff 並貼在 PttCurrent 上，或上傳到 github 甚至 pull request

pttbbs 的 maintainers 會視情況 (通常是考慮**效能因素**與**安全問題**) 決定要不要把這些修改整合進官方版本中。

如果你的修改沒進入官方 source tree 也沒關係，有興趣的其它開發者們可以自行到 PttCurrent / github 上去抓取並套用你的修改 - 這也是 Open Source 的精神。

## 2. 在 Linux底下出現 Makefile 錯誤.

使用 Linux, 在 compile 的時候出如 
```
Makefile:20: *** missing separator.  Stop.
```
請安裝 `pmake`, 並將 `make` alias 成 `pmake`.
如:

	- root -   # apt-get install pmake
	- bbsadm - $ alias make=pmake

## 3. 加大 shared-memory
(尚未更新及確認內容)

請在 `/etc/sysctl.conf` 裡面加入

in FreeBSD:

	kern.ipc.shmmax=104857600
	kern.ipc.shmall=25600

in Linux:

	kernel.shmmax=104857600
	kernel.shmall=25600

這兩個數值可視須要調整,
在重新開機後會生效.

## 4. 設定 group
以 FreeBSD為例, 您須要更動 `/etc/group` 這個檔案,

`/etc/group` 的語法是:

	group:passwd:gid:member

* `group` 是該 group 的名字,
* `passwd` 一般情況下不設, 以 * 代替,
* `gid` 為一個十進位的數字(如:`99`), 最好不要和其他的重複,
* `member` 為哪些人有在該群組內, 以逗號 (`,`) 隔開.

詳細用法請見 `group(5)`
例如您要將 `aaa`, `bbb` 加入 `bbsadm` 這個 group, 您可能會用:

	bbsadm:*:9876:aaa,bbb

在設定完成後, 原來已經登入的使用者須要重新登入, 才會重新載入至新設的 group內. 您可以參考 `group(5)`.

## 5. 五子棋盤沒有出現

請將 sample/etc/@five 拷貝到 ~bbs/etc/ 即可.

## 6. `sendmail.cf` 要改的地方
(參考用, 還沒確認更新) (by DavidYu)

要注意,tab和space不能混用
```
######################################
###   Ruleset 0 -- Parse Address   ###
######################################
S0

R$*                     $: $>Parse0 $1          initial parsing
R<@>                    $#local $: <@>          special case error msgs
R$*                     $: $>98 $1              handle local hacks
R$+.bbs < @ $=w .>      $#bbsmail $: $1         bbs mail gateway
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
R$*                     $: $>Parse1 $1          final parsing

......

# handle locally delivered names
R$+.bbs                 $#bbsmail $:$1                  bbs mail gateway
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
R$=L                    $#local $: @ $1                 special local names
R$+                     $#local $: $1                   regular local names

###########################################################################
###   Ruleset 5 -- special rewriting after aliases have been expanded   ###
###########################################################################

......

##################################################
###   Local and Program Mailer specification   ###
##################################################

#####  @(#)local.m4     8.30 (Berkeley) 6/30/1998  #####

Mlocal,         P=/usr/libexec/mail.local, F=lsDFMAw5:/|@qSXfmnz9P, S=10/30, R= 
                T=DNS/RFC822/X-Unix,
                A=mail.local -l
Mprog,          P=/bin/sh, F=lsDFMoqeu9, S=10/30, R=20/40, D=$z:/,
                T=X-Unix,
                A=sh -c $u
Mbbsmail,       P=/home/bbs/bin/bbsmail, F=lsSDFMhPu, U=bbs, S=10,R=20/40,
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                A=bbsmail $u
^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

## 7. [如何讓用 ssh方式進 bbs不用密碼](https://github.com/ptt/pttbbs/wiki/SSH#%E5%A6%82%E4%BD%95%E8%AE%93-ssh-%E7%84%A1%E5%AF%86%E7%A2%BC%E7%9B%B4%E6%8E%A5%E7%99%BB%E5%85%A5-bbs-%E4%BB%8B%E9%9D%A2)