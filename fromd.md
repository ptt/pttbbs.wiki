* Note: 此處文件待更新，參考 commit: [`920b5b2`](https://github.com/ptt/pttbbs/commit/920b5b2fb3cdeb47ca4f988952d2f58e7e2c7468)

# 背景伺服外部程式安裝 (故鄉)

剛架完自己的 CurrentPtt 後,

應該就可以在 `(0)Admin【 系統維護區 】`裡 `(X)file 編輯系統檔案` 中裡面的 `etc/domain_name_query.cidr`

(或直接在 `bbsadm` 的 shell 裡:
```sh
nano ~/etc/domain_name_query.cidr
```
)

發現站方給的故鄉對應表

但要讓它能夠派上用場需要編譯安裝以下資料夾裡的程式:

`~/pttbbs/daemon/fromd`           (故鄉)

*因應近期相關的[程式碼更新](https://github.com/ptt/pttbbs/commit/49fd16bf73656abc1604efb157eb23fc04da14ca):

```
-------------------------------------------------------------------------------
2017/06/04 定期更新

1. [系統] 故鄉現在可以顯示國家。
-------------------------------------------------------------------------------
```

 請先另行將您的作業系統安裝以下套件再繼續進行安裝步驟:

    libgeoip1
    libgeoip-dev
    geoip-bin

(ref: [geoip-api-c](https://github.com/maxmind/geoip-api-c) )

以下記錄相關安裝步驟:

先至 pttbbs.conf 加上以下定義:
```c
/* 使用 daemon/fromd, 使用外部daemon紀錄上站故鄉名稱 */
#define FROMD
#define FROMD_ADDR ":5130"
```

編譯fromd外部程式:
```sh
cd ~/pttbbs/daemon/fromd/
```
檢查裡面的 `Makefile` 檔案, 確認要 `make` (`pmake *`)的指令後, 執行:
```sh
make fromd clean
```
重新編譯整個CurrentPtt程式:
```sh
cd ~/pttbbs
make clean && make all install clean
```
將相關程式 kill 掉後重新啟動: (或直接reboot, 讓作業系統重新開機)

    ~/pttbbs/daemon/fromd/fromd
    ~/bin/mbbsd -d -p [你要開的port]

之後也可以加在 `/etc/rc.local`、`/etc/rc.d/rc.local` 或是其他 shell script 裡當作
開機後自動執行的腳本, 這樣以後一上自己的BBS就可以在使用者名單查看上站故鄉了