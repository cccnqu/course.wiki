# git 的用法

## github

* 到 https://github.com/cccnqu/ 選擇你上的課程，並進行 fork 動作
* 到 wiki 區開始寫你的課程筆記，該筆記格式採用 [Markdown](Markdown) 語法
* 看看該課程專案的結構，包含程式與 wiki 教材等等。

## 安裝

* 到 https://git-scm.com/downloads 下載 git 軟體並安裝
* 打入 git 指令，應該會出現下列訊息

```
csienqus-iMac:~ csienqu$ git
usage: git [--version] [--help] [-C <path>] [-c name=value]
           [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
           [-p | --paginate | --no-pager] [--no-replace-objects] [--bare]
           [--git-dir=<path>] [--work-tree=<path>] [--namespace=<name>]
           <command> [<args>]

...
``` 

## 最常用的 git 指令

```
$ git clone https://github.com/cccnqu/wd106b.git
$ git add -A
$ git commit -m "modify at lecture 2"
$ git push origin master
```

## 與老師的專案同步

* https://gist.github.com/CristinaSolana/1885435

```
$ git remote add upstream git://github.com/cccnqu/wd106b.git
$ git fetch upstream
$ git pull upstream master
```

再推回你自己的 github 中

```
$ git push origin master
```

## 同步自己在 github 上的資料 -- 拉取

```
$ git pull
```

## git push 失敗時的處理

在 Mac 上若沒問密碼且推不上去，很可能是裡面已經有設 ssh 證書，請用下列指令清掉。

```
$ git credential-osxkeychain erase
host=github.com
protocol=https
<press return>
```
