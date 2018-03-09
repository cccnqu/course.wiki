# Windows 需要知道的操作方法

本指南適用於《陳鍾誠的課程》 ，特別是《系統程式課程》！ 

## 常見的錯誤與解決方法

## 在 windows 中安裝 gcc 的方法

要在 Windows 中使用 C 語言，您可以安裝 CodeBlocks ，請到下列網址下載 codeblocks-xx.xxmingw-setup.exe 那一版 (注意是要有 MinGW 的版本)。

* http://www.codeblocks.org/downloads/binaries

安裝完成之後，記得要設定 gcc 的路徑到《系統路徑 PATH》中，這樣您才能在 《命令提示字元 cmd》中，以及 PowerShell 當中使用 gcc 指令。 

設定方法是在《控制台/系統及安全性/系統/進階系統設定/進階》 中選取環境變數，然後將您的 gcc.exe 所在的路徑 (通常是 "C:\Program Files (x86)\CodeBlocks\MinGW\bin" )加入到《系統變數/PATH》中。

注意：設定完系統變數之後，必須重新啟動 cmd, shell 或 VisualStudioCode 才能生效，此時打 gcc 會出現如下訊息：

```
$ gcc
gcc.exe: fatal error: no input files
compilation terminated.
```

看到上述訊息代表你的 gcc 已經安裝成功了！
