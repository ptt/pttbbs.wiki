# PttBBS 舊有轉信功能安裝說明 (文件已停止維護)

* *警告: 因應近期系統改動, 本條目預計短期內不再更新, 若有相關需求者建議另尋替代方式或解決資源管道*
* *警告: 本條目介紹功能並非 PttBBS 官方支援的項目，僅供有興趣之開發者參考，測試前應該已經瞭解需自行承擔相關風險。*

讓現行版本 Current Ptt 加上轉信功能的 patch 已經整理在：

https://github.com/clamtestbbs/innptt

主要內容在 `0001-Revert-Remove-innbbsd.patch` 這邊

patch 純文字連結: https://raw.githubusercontent.com/clamtestbbs/innptt/master/0001-Revert-Remove-innbbsd.patch (縮網址：https://bit.ly/2vty2Wh )

載下來到 pttbbs 的 source code 目錄下，

執行 `git apply 0001-Revert-Remove-innbbsd.patch` 甚至直接 `git am 0001-Revert-Remove-innbbsd.patch` 應該就可以改了
(可能會跳出一些警告，所以若有需要也可以自行再用 `git diff` 檢查修改了哪些)

`build` 這個檔案只是實驗用的腳本，請自行斟酌使用。

如果有興趣想幫自己架的 pttbbs 裝轉信功能

可以抓回去自己研究測試
