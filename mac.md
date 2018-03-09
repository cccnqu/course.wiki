# Mac 操作時常見的錯誤與解決方法

## 輸入法

慣用 windows 的人，剛開始使用 Mac 時會不習慣，第一個問題就是輸入法！

Mac 畫面右上角有輸入法圖示，您可以選取《注音》後開始輸入中文。

若要切換輸入法，可用 shift 鍵，若要切換英文大小寫，可以用 《視窗+Tab》鍵！

## 網路

有些 e320 的 MAC 電腦無法上網，或者上網時某些網站會上不去，此時您可以使用《老師機分享的 WiFi 來上網》，老師機的 WiFi 是 csienqu's iMac， 密碼是 12345678 ，連上輸入密碼後應該就可以上網了！(如果還無法上網，試著把有線網路關閉後再試)

## Finder

Finder 就是 Mac 的檔案總管，和 windows 不同的是按下《複製》會直接把資料夾複製成第二份，想要進行《複製後貼上的動作》，請選擇《拷貝》後再按滑鼠右鍵貼上！

您可以在桌面 (Desktop) 建立自己需要用的資料夾，或者在《應用》裡選取自己需要的應用程式，包含《工具/終端機》與《VisualStudioCode》都是本課程常用的應用程式。

## gcc

如果您打 gcc 後發現系統不認識這個指令，那代表您的 Xcode Command Line Tools 沒有裝好，可以用下列指令安裝之：

```
$ xcode-select --install 
```

## Brew

* 當 mac 中的 brew update 失敗時，可以用下列指令重裝
  * https://github.com/Homebrew/brew/issues/3285

```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

## git push 失敗時的處理

在 Mac 上若沒問密碼且推不上去，很可能是裡面已經有設 ssh 證書，請用下列指令清掉。

```
$ git credential-osxkeychain erase
host=github.com
protocol=https
<press return>
```

# go

* http://steventtud.logdown.com/posts/2016/01/09/install-go-in-mac-osx-with-homebrew

