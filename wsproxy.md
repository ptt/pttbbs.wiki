# 開啟 websocket 連線服務

目前僅適用於 Debian GNU/Linux , 其他作業系統環境沒試過所以不確定 .

## 前置作業

除了確認已完整安裝您的 PttBBS 以外, 亦請確認已經安裝以下套件:
* [logind](logind) -- 高效能登入前導程式 (可參考連結內指示編譯安裝)
* [Docker](https://www.docker.com/) -- 建議按照官網指示的步驟下載安裝

下列套件後續會有安裝步驟指示:
* [robertabcd/openresty-debian](https://github.com/robertabcd/openresty-debian) -- 站長自行 Forked 並修改過的 [OpenResty](https://openresty.org) 套件. (安裝完此套件即不須再手動安裝 `nginx`、`lua`、`openssl` 等)
* [vstruct](https://github.com/toxicfrog/vstruct/) -- Lua 相關所需要用到的程式庫.

## 建立(build) OpenResty 相關套件程式

在任一目錄下執行:

    -anyuser- $ git clone https://github.com/robertabcd/openresty-debian
    -anyuser- $ cd openresty-debian
    -anyuser- $ git checkout ptt
    -root- # ./build
    -root- # dpkg -i artifacts/*.deb

## 下載 vstruct

以下以 bbsadm 權限執行:

    -bbsadm- $ cd ~bbs/pttbbs/daemon/wsproxy && mkdir lib && cd lib
    -bbsadm- $ git clone https://github.com/toxicfrog/vstruct/

## 初步調整 nginx 相關設定

* 在 nginx 下加入參考設定內容，並自行調整: (建議 listen 的 port 可以設定 > 3000, 減少權限問題發生的可能)

```nginx
lua_package_path ";;/home/bbs/pttbbs/daemon/wsproxy/lib/?.lua;/home/bbs/pttbbs/daemon/wsproxy/lib/?/init.lua";
server {
        listen 80 default_server;
        location /bbs {
                #set $bbs_secure 1;
                content_by_lua_file /home/bbs/pttbbs/daemon/wsproxy/wsproxy.lua;
        }
}
```

* 調整 wsproxy.lua 相關白名單 (或在開發之 client 中自行調整):

```lua
local logind_addr = "unix:/home/bbs/run/logind.connfwd.sock"

local origin_whitelist = {
    ["http://www.ptt.cc"] = true,
    ["https://www.ptt.cc"] = true,
    ["https://robertabcd.github.io"] = true,
    ["app://pcman"] = true,
}
```
* 調整 logind 設定 (至 `~bbs/etc/bindports.conf` 編輯)

將以下行取消註解或自行加上:

    logind unix run/logind.connfwd.sock

## 確認權限相關

確認 nginx 有執行 BBS 中 socket 的權限:

    -root- # vim /etc/nginx/nginx.conf

修改其開頭調整執行的使用者

```nginx
#user www-data
user bbs
```

## 初步測試未加密之 websocket 連線

若在虛擬主機下測試且 host 為 Windows, 可由 Windows 底下可執行的 [PCMan 9.5.0 Beta ](https://github.com/pcman-bbs/pcman-windows/releases/tag/v9.5.0-beta) 連線至:

    ws://{虛擬主機位置}:{設定的port}/bbs

若在其他作業系統環境測試連線, 則可運用或自行開發其他 client 測試連線效果.

若有顯示登入畫面且可正常登入, 即代表初步測試成功:

![](https://i.imgur.com/MRTStKC.png)
![](https://i.imgur.com/5Wli19t.png)

但若需達到安全連線之目的, 仍需有其他相關設定.

## 安全連線相關設定

### 先申請 SSL/TLS 憑證

首先需先申請網域名稱，以做為憑證資訊之用

一般 SSL/TLS 加密憑證購買資訊請洽相關銷售單位或詢問網域商是否提供此服務，

其他免費 SSL/TLS 憑證申請與設定，可參考 https://letsencrypt.tw 

### 初步調整 nginx 相關設定

* 在 nginx 下自行調整內容: (port 改成 443, `set $bbs_secure 1;` 那行取消註解 , 加上SSL/TLS憑證檔路徑及相關設定)

```nginx
lua_package_path ";;/home/bbs/pttbbs/daemon/wsproxy/lib/?.lua;/home/bbs/pttbbs/daemon/wsproxy/lib/?/init.lua";
server {
        listen 443 default_server;

        # (中間請自行加上 SSL/TLS 相關設定, 
        # 其他格式可參考nginx原本就有附的範例)

        # 憑證與金鑰的路徑
        ssl_certificate /etc/nginx/ssl/nginx.crt;
        ssl_certificate_key /etc/nginx/ssl/nginx.key;

        location /bbs {
                set $bbs_secure 1;
                content_by_lua_file /home/bbs/pttbbs/daemon/wsproxy/wsproxy.lua;
        }
}
```

## 相關可能發生 bug

1. `wsproxy` 透過 `logind` 要 pass 到 `mbbsd` 的過程中可能會有權限相關問題 (如: `13: Permission denied`)

2. (client端) 離線後重連可能會使 PCMan 會發生錯誤而無回應關掉

## 參考文件

* [daemon/wsproxy/README.md](https://github.com/ptt/pttbbs/blob/master/daemon/wsproxy/README.md)