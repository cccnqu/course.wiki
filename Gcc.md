# gcc 編譯器

gcc 是 GNU 組織釋出的 C 語言編譯器，包含 make, objdump, ld, as 等一整套工具鏈！

## 使用方式

您可以使用 gcc someFile.c -o someFile 的指令編譯程式，然後用 ./someFile 的方式執行該程式，以下是一個範例：

```
$ gcc hello.c -o hello
$ ./hello
Hello World !
```

## 在 windows 中安裝 gcc 的方法

要在 Windows 中使用 C 語言，您可以安裝 CodeBlocks ，記得要 gcc 的路徑到《系統路徑 PATH》中，這樣您才能在 《命令提示字元 cmd》中，以及 PowerShell 當中使用 gcc 指令。 

設定方法是在《控制台/系統及安全性/系統/進階系統設定/進階》 中選取環境變數，然後將您的 gcc.exe 所在的路徑 (通常是 "C:\Program Files (x86)\CodeBlocks\MinGW\bin" )加入到《系統變數/PATH》中。

注意：設定完系統變數之後，必須重新啟動 cmd, shell 或 VisualStudioCode 才能生效，此時打 gcc 會出現如下訊息：

```
$ gcc
gcc.exe: fatal error: no input files
compilation terminated.
```

看到上述訊息代表你的 gcc 已經安裝成功了！

## 在 Mac 中安裝 gcc 的方法

如果您打 gcc 後發現系統不認識這個指令，那代表您的 Xcode Command Line Tools 沒有裝好，可以用下列指令安裝之：

```
$ xcode-select --install 
```



