# Welcome to the pttbbs wiki!

***請留意***：因近期系統改版, 本文件(包含連結文件的相關內容)可能已過時或有明顯改動, 依照相關文件實作前請審慎評關該文件最後更新時間, 行有餘力建議一併確認是否可追溯之最新程式改動.

---

若認為內容中有任何覺得不正確的部分/細節, 可自行修改, 使這邊更加完善.

## Install
*想初步嘗試體驗的新手可從此處參考*
  + [**How to Install**](INSTALL): PttBBS 初步架站手冊 ( [English Version](INSTALL-en) )
  + [**Docker Image Experience**](Docker): 簡易體驗：安裝 Docker image (非官方)
  + **WSL2 Experience**: 簡易體驗：直接在 WSL2 上執行現成的 PttBBS 映像檔
  + [**Dependencies**](Dependencies): 需要先安裝的套件
  + [**Directory Structure**](STRUCTURE): BBS 目錄與程式規劃

## Backup
  + [**How To Move Your Site**](MOVE): BBS資料搬家步驟
  + [**Personal Board Backup**](ptt2backup): 如何備份個人看板
  + [**Personal Backup FAQ**](ptt2backupFAQ): 個板備份常見問題
  + [**Personal Backup Export**](ptt2backupExport): 匯出備份個板至其他 Current Ptt

## Configuring
  + [**pttbbs.conf**](CONFIG): 調整編譯設定檔 / 重新編譯程式
  + [**rc.local**](rc.local): 開機自動啟動 BBS
  + [**Cron Tasks**](CRON): 建立與調整 BBS 所在作業系統的定期工作
  + [**Internet Mail**](POSTFIX): 如何設定 Internet 寄信/站際信箱
  + [**Tickets**](TICKETS): 全站彩券功能開啟設定
  + [**Note**](Note): note 板精華區目錄 - 建議排序

## Install additional daemon:
  + [**logind**](logind): 高效能登入前導程式
  + [**fromd**](fromd): 故鄉查詢常駐程式
  + [**postd & commentd**](postd): 文章、推文記錄常駐程式
  + [**wsproxy**](wsproxy): 開啟 websocket 連線服務
  + **boardd & mand**: gPRC 介接界面 (可串接 [pttweb](https://github.com/ptt/pttweb/wiki) )

## Other Feature:
  + [**bbsctl**](bbsctl): BBS 程序執行管理程式
  + [**SSH/UTF-8**](SSH): 開放 SSH 連線 / 連入預設顯示 UTF-8 編碼
  + [**BBSLua**](BBSLua): 體驗 BBSLua 介面！
  + [**InterNetNews For BBS**](INNBBS): ~~(**非官方**)舊有轉信功能安裝說明~~ (文件已停止維護)

### [**FAQ**](FAQ): 其他常見問題
### [**To Do List**](TODO): 待撰條目
