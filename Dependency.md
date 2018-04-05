# 安裝相依套件

在設定編譯 pttbbs 之前，依照不同環境安裝所需套件有助於編譯工作能夠順利進行：

## Debian / Ubuntu

以下為 pttbbs 在 Debian Stretch 的相關相依套件列表，大致亦適用於其他版本或 Ubuntu：
```
bmake/stable 20160220-2+b1 amd64
ccache/stable 3.3.4-1 amd64
clang/stable 1:3.8-36 amd64
git/stable,stable 1:2.11.0-3+deb9u2 amd64
libevent-dev/stable 2.0.21-stable-3 amd64
python/stable,now 2.7.13-2 amd64
```

## CentOS/Fedora

以下為 pttbbs 在 CentOS Linux 7 的相關相依套件列表，大致亦適用於其他版本或 Fedora：
```
ccache.x86_64                                3.3.4-1.el7                                      @epel    
clang.x86_64                                 3.4.2-8.el7                                      @epel    
git.x86_64                                   1.8.3.1-12.el7_4                                 @updates 
python.x86_64                                2.7.5-58.el7                                     @anaconda
```

* CentOS 沒有提供 `bmake` 套件，請自行至 http://crufty.net/ftp/pub/sjg/ 下載相關版本，並自行用 root 權限 ./boot-strap --install 安裝。

* Fedora 中的 `bmake` 套件，若採用之較新釋出的版本可能會有一些 [編譯](https://github.com/ptt/pttbbs/issues/30) 上的問題，若可行建議下載 20160220 附近的版本編譯。

## Arch Linux

* Arch Linux 中的 `bmake` 套件，若採用之較新釋出的版本可能會有一些 [編譯](https://github.com/ptt/pttbbs/issues/30) 上的問題，若可行建議下載 20160220 附近的版本編譯。

## FreeBSD

使用 `pkg` 指令安裝相關套件即可 ( `make` , `clang` 已隨系統[ FreeBSD 11.1 ]預先安裝 )
以下為 pttbbs 在 FreeBSD 11.1 的相關相依套件列表
```
ccache-3.3.5                   Tool to minimize the compile time of C/C++ programs
git-2.16.3                     Distributed source code management tool
python-2.7_3,2                 "meta-port" for the default version of Python interpreter
```