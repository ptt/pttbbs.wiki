# 開放 websocket 連線

目前僅適用於 Debian GNU/Linux , 其他作業系統環境沒試過所以不確定 .

## 前置作業

除了確認已完整安裝您的 PttBBS 以外, 亦請確認已經安裝以下套件:
* [logind](logind): 高效能登入前導程式 (可參考連結內指示安裝)
* [Docker](https://www.docker.com/) -- 建議按照官網指示的步驟下載安裝

下列套件後續會有安裝步驟指示:
* [robertabcd/openresty-debian](https://github.com/robertabcd/openresty-debian) -- 站長自行 Forked 並修改過的 [OpenResty](https://openresty.org) 套件. (安裝完此套件即不須再手動安裝 `nginx`、`lua`、`openssl` 等)
* [vstruct](https://github.com/toxicfrog/vstruct/) -- Lua 相關所需要用到的程式庫.

## 建立(build) OpenResty 相關套件程式

## 下載 vstruct

## 初步調整 nginx 相關設定

## 確認權限相關

## 初步測試未加密之 websocket 連線

## 參考手冊

* https://github.com/ptt/pttbbs/blob/master/daemon/wsproxy/README.md