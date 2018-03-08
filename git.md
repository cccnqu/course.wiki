# git 的用法

## 最常用的指令

```
$ git clone https://github.com/cccnqu/sp106b.git
$ git add -A
$ git commit -m "modify at lecture 2"
$ git push origin master
```

## 與老師的專案同步

* https://gist.github.com/CristinaSolana/1885435

```
$ git remote add upstream git://github.com/cccnqu/sp106b.git
$ git fetch upstream
$ git pull upstream master
```

再推回你自己的 github 中

```
$ git push origin master
```

## 失敗的處理

在 Mac 上若沒問密碼且推不上去，很可能是裡面已經有設 ssh 證書，請用下列指令清掉。

```
$ git credential-osxkeychain erase
host=github.com
protocol=https
<press return>
```
