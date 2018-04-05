# BBS資料搬家步驟

若有任何需要補充與修正的地方歡迎直接修改 :)

***

### 以 root 權限

#### 1. BBS 資料

小站：
```
    -root- # cd /home
    -root- # tar -zpcv -f bbs.tgz bbs        ## 若家目錄名稱有更改，請自行修正
```
大站： 請自行依照目錄規劃特性分批打包

[`~/boards`、`~/etc`、`~/home`、`~/man`、`~/log`...等，甚至是更下層以字母分類的看板]

 **BBS家目錄第一層**的`.PASSWDS`、`.BRD` 等**相關重要檔案務必不能忘記備份!!**

然後將您的備份打包檔移動或複製到備份裝置

#### 2. pttbbs.conf、crontab、rc.local、其他系統設定檔

1. `pttbbs.conf` 不多說，自行複製到備份裝置中你記得的地方。

2. `crontab` 匯出方式: (以`bbsadm`權限)
```
    -bbsadm- $ crontab -l >> ~/crontab.backup
```
(匯出檔名可自行調整)

3. 自行從`/etc/rc.local`或`/etc/rc.d/rc.local`等地方找到你要的開機自動設定檔後，自行備份即可。 

往後安裝步驟除 **請勿** 執行 `initbbs` 以外，皆可參考 [此處](INSTALL) 。