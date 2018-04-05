# 安裝相依套件

## Debian/Ubuntu

```
git
python
bmake
clang
ccache
libevent-dev
```

## CentOS/RHEL/Fedora

* CentOS 沒有提供 `bmake` 套件，請自行至 http://crufty.net/ftp/pub/sjg/ 下載相關版本，並自行用 root 權限 ./boot-strap --install 安裝。

* Fedora 中的 `bmake` 套件，若採用之較新釋出的版本可能會有一些 [編譯](https://github.com/ptt/pttbbs/issues/30) 上的問題，若可行建議下載 20160220 附近的版本編譯。

## Arch Linux

* Arch Linux 中的 `bmake` 套件，若採用之較新釋出的版本可能會有一些 [編譯](https://github.com/ptt/pttbbs/issues/30) 上的問題，若可行建議下載 20160220 附近的版本編譯。

## FreeBSD

使用 `pkg` 指令安裝相關套件即可 ( `make` , `clang` 已經是預設採用套件 )