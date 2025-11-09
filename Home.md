# 我的 Mac 環境設定

這個 wiki 是我的慣用環境設定，主要是重慣後需做的設定的備忘，因此步驟將相當省略，也不會詳細解釋為何採用此設定，此外有 sync 服務的軟體就不會提及設定值了。

另有 [[Windows]] (as 遊戲機) 設定。

## 基本順序

1. 用 GetMacApps 安裝常見軟體
2. 單獨安裝並開啟 1Password
3. 安裝設定 [[git]]
4. 抓下本 dotfiles 專案並安裝設定 zsh
5. 依照 GoRails 的教學設定安裝 Rails, [default install bundler](https://philna.sh/blog/2017/03/22/always-install-bundler-alongside-ruby-with-rbenv/)。
  * 其中注意一下 readline 的 config，可參考 [MACOSX 下 RUBY 無法在 IRB 中輸入中文的方法](https://medium.com/@esther.tsai/macosx-%E4%B8%8B-ruby-%E7%84%A1%E6%B3%95%E5%9C%A8-irb-%E4%B8%AD%E8%BC%B8%E5%85%A5%E4%B8%AD%E6%96%87%E7%9A%84%E6%96%B9%E6%B3%95-4012c04f1edb)
6. 安裝其他要用的軟體
  * RescueTime

# Mac 設定

## 安裝軟體

### 剛重灌後

[Get Mac Apps](http://getmacapps.com/) 可快速勾選安裝一些常用的工具

其中 1Password 要盡早設定完成，才能方便登入各種服務，但因為牽涉到密碼，建議自己去官網下載。

安裝 Dropbox 時 **不要** 給系統密碼。原因: http://applehelpwriter.com/2016/07/28/revealing-dropboxs-dirty-little-security-hack/

Monterey 目前有個問題是左右切換 spaces 時動畫特別慢，目前已知的 workaround 是停用 ProMotion (120Hz)

我不定期會更新 [[Apps 備忘]] 列表，可以參考。

### 若遇到無法安裝的 App

錯誤訊息 `can't be opened because it is from an unidentified developer`

到 `System Preferences... > Security & Privacy` 允許該程式、或暫時允許任何程式安裝

## 系統設定調整

### 自動清理 Downloads 資料夾

安裝 https://github.com/ascendbruce/downloads-folder-cleaner

### 改變 screenshot 圖片儲存位置

改到 Downloads 下讓自動清理去清。

依照 https://www.ihash.eu/2014/11/change-screenshot-save-file-location-os-x-10-10-yosemite/ 說明

    defaults write com.apple.screencapture location ~/Downloads
    killall SystemUIServer

### 停用 Accent Picker

停用以後，長按鍵盤時就會重複打字，而不是出現發音選項。

    defaults write -g ApplePressAndHoldEnabled -bool false

### 禁止挖礦網站

https://github.com/Marfjeh/coinhive-block/wiki/Installation-on-windows-Linux-Mac-OSX

### Apple Calendar sync Google Calendar 出錯

> The URL https://apidata.googleusercontent.com/caldav/v2/xxxxxx/user/ encountered HTTP error 404. Make sure the URL is correct.

根據[這篇](https://productforums.google.com/forum/#!topic/calendar/phPuCRXiJXc) 執行：

```
rm -fr  ~/Library/Calendars/Pending\ Events/*
rm -fr ~/Library/Calendars/Incoming/*
```

## Window Manager

- Rectangle

<img width="962" height="886" alt="Rectangle shortcuts" src="https://github.com/user-attachments/assets/c496f5a8-858e-4eb8-a168-6fa4fbd33446" />

- Swift Shift

<img width="322" height="527" alt="swift-shfit" src="https://github.com/user-attachments/assets/def3af64-6171-4923-95b8-462cbecbfa75" />


## 這幾個是我後來基本上也不採用了，留在這裡當備忘而已

### 改回 Old style sleep mode 以加快 wakeup 速度

http://www.macworld.com/article/1053471/sleepmode.html

### 直接刪除檔案

https://github.com/alexandroid/delete-immediately

現在已內建，組合鍵是 `cmd+option+delete`

### 解除 iTunes play button 綁架

http://ascendbruce.logdown.com/posts/141169-get-rid-of-itunes-and-media-keys-binding

### System Preferences

這份設定大至上以 macOS 10.12 Sierra 為基準，其他版本上的文字、選項不一樣是正常的。

* General > Appearance > Graphite
* Dock > 
  * Minimize windows using > 選 Scale effect
  * Double-click a windows' title bar to > 選 minimize
* Accessibility > 
  * Mouse & Trackpad > Trackpad Options... >
    * Scroll speed > 右邊倒數一格（接近最快）
    * Enable dragging > three fingers drag
  * Zoom >
    * 游標大小: 調整到與 System Preferences 右上角的 search box 同高
    * 勾選 Use keyboard shortcuts to zoom
    * 勾選 Use scroll gesture with modifier keys to zoom. modifier 選 Ctrl
    * More Options... > When zoomed in, the screen image moves > Continuously with pointer
  * Speech > Speak selected text when the key is pressed > Option+Esc
* Mission Control > 
  * Automatically rearrange spaces based on most recent use > 取消
  * Displays have separate Spaces > 取消
  * When switching to an application, switch to a Space with open windows for the application > 取消 (如此一來，switch 到 Finder 就不會亂跳 Space，按個 Cmd+N 就可在當前 Space 開新 finder 視窗)
* Trackpad > 
  * Silent clicking
  * 進階手勢全開
* Language & Region >
  * Preferred langauges >
    1. English
    2. 繁體中文
    3. 簡體中文
  * First day of week > Monday
  * Advanced >
    * 把各種日期格式都改成接近 ISO8601 的格式 (YYYY-MM-DD)
* Date & Time >
  * Clock >
    * 勾選 Show date
    * 勾選 Announce the time > On the hour
* Sound > Sound Effects > Play feedback when volume is changed
* Keyboard > Key Repeat 跟 Delay Until Repeat 都拉到最右邊
* Keyboard > Text >
  * Correct spelling automatically: 取消
  * Capitalize words automatically: 取消
  * Add period with double-space: 取消
  * Touch bar typing suggestions: 取消 (因為我基本上用外接鍵盤，這功能不太有用，反而會在視線邊邊閃爍)
  * Spelling > Set up... > 勾選 U.S. English & 取消 British English
* Keyboard > Keyboard Shortcuts >
  * Input Source > 
    * Select the previous input source: option+space (會跟 trello app 的預設衝突，把 trello 的快速鍵取消)
    * Select next source in input menu: 取消
  * Spotlight > Show Spotlight search: ctrl+option+space
  * Accessibility > 取消所有快速鍵 (目前用不到，且會跟我的 Alfred 快速鍵衝突)
  * Application Shortcuts >
    * LightPaper
      * cmd+shift+[ : Next Document
      * cmd+shift+] : Previous Document
    * Ehon
      * ↑ : Next Page
      * ↓ : Previous Page
* Internet Accounts
  * 登入 iCloud
  * 登入 Google 但只留下想 Sync 的服務
    * Google Calendar：當次要 Calendar，因為有些共用日曆還是透過 Google
    * Google Contact：設為主要 Contact，原因是使用 Gmail 往來 Emails 時就會自動更新 Google Contact，因此應該以這邊為主。手機上也要做此設定。
* Network
  1. `168.95.192.1` (如果是 HiNet 用戶)
  2. `8.8.8.8`
* Sharing > 設定 Computer Name

### 優化儲存空間

* Apple logo > About this Mac > Storage > Manage... >
  * 啟用 Store in iCloud
  * 啟用 Optimize Storage
  * 啟用 Empty Trash Automatically

### MIDI 設定

拿出支援 96kHz 的 DAC 裝置然後：

Audio MIDI Setup > Built-in Output > 改成 2 ch 24-bit integer 96.0 kHz

## 個別軟體設定調整

### Calendar

* Calendar.app > Preferences > General > Start week on > 改成 Monday

### iTunes

* Preferences > General > Notifications > 取消勾選 When song changes
* Preferences > Advanced > Share iTunes Literary XML with other applications (Alfred 整合才能正常運作)

### Chrome

* Chrome 選單 > Warn Before Quitting > 勾選

### Alfred

有些是出於隱私考量，Alfred 本身不會 sync 的設定。

* PowerPack > 載入 License
* Advanced > Syncing > 設定 sync 資料夾
* General > Alfred Hotkey 改成 cmd + space
* Features > Clipboard > 啟用
* Features > Snippets > 勾選 Automatically expand snippets by keyword 並授權
* Features > Web Bookmarks > 啟用 Google Chrome Bookmarks
* Appearance > 選 Yosemite Custom (v3)
* 設定 Alfred Remote

如果是 TimeMachine restore，得把 remote 資料夾砍掉重設 [[Solved] Can't connect two macs to Alfred Remote](https://www.alfredforum.com/topic/12126-solved-cant-connect-two-macs-to-alfred-remote/)

### Dash Doc

* General >
  * Set Up Syncing... > 選 Dash.dashsync 所在的資料夾
  * Dismiss main window when I active a different app (同時也把 Dash 指定成 Assign to All Desktop)

### HyperDock

* Window Management >
  * Snap windows when dragging to screen edges > Dely (near screen border) > 改 99
  * 取消勾選 Scroll a window's titlebar to snap & change space

### Dropbox

* 安裝時
  * 不要給系統密碼、不要給 Accessibility 權限，如果已經給了，請移除重裝。[原因](http://applehelpwriter.com/2016/07/28/revealing-dropboxs-dirty-little-security-hack/)
  * 不要開 Camera upload
  * 不要開 Screenshot upload
* General > Dropbox badge > 選 Never show (這個功能似乎是一直討權限的原因)

### 新自然輸入法

* 安裝後輸入金鑰、重開機、到輸入法列表加進來
* General >
  * CH/EN Switch Alert > 改成 ON
  * Spacebar > 改選 Display Candidate Window
* Candidates >
  * Candidate List > 改成 Horizontal
  * Up, Down, Left or Right key behavior for Candidate Window > 改 Switch page
  * Candidate Selection > 改成 asdfzxcvb
* Advanced >
  * Display Input Code > 改 Pinyin

### Finder 設定

拖到 sidebar:

* Go > 按住 option > 出現 Library
* Dropbox 等其他個人慣用資料夾

Path bar, Status bar 通通叫出來

* Preferences > 
  * General > New finder windows show > 選擇 Download (是我打開 Finder 最常見的情境)
  * Sidebar >
    * 隱藏 All my files
    * 顯示 home dir
  * Advanced >
    * Check “Show all filename extensions”
    * Uncheck “Show warning before changing an extension“
    * When performing a search > 選擇 “the current folder”

### Go2Shell

請使用官網版 <http://zipzapmac.com/go2shell>，如果已經裝 App Store 版，請先移除。

官網版給的是安裝程式，調整參數：

* 選 iTerm2
* 指令改為 `cd %PATH%`

安裝後後就會幫你放到 Finder 視窗工具列上。

### AntiRSI

* Micro Pause Duration > 拉到最左邊 = not in use
* Time Between Breaks > 50 minutes
* Work Break Duration > 10 minutes
* 勾選 Start AntiRSI on system startup
* 取消勾選 Show status in menu bar

### Skype

* Notifications 通通關掉

### Hocus Focus

* General >
  * Launch on start > 開啟
  * Shortcut > 取消
* Profile > 只留下一個 profile 就好
  * Default timeout interval: 9999999
* 要自動隱藏的程式選 Hide when the focus is lost

### Docker + Kitematic

DBMS
Redis

### Source Tree

* 見 [[Source Tree]]

### iTerm 2 與 command line 環境

* 見 [[iTerm2]] 與 [[ZSH and oh my zsh]]

### Sublime Text 3

* 見 [[Sublime Text 3]]

# 授權說明

<a rel="license" href="http://creativecommons.org/licenses/by/3.0/tw/"><img alt="創用 CC 授權條款" style="border-width:0" src="http://i.creativecommons.org/l/by/3.0/tw/88x31.png" /></a><br />本著作係採用 <a rel="license" href="http://creativecommons.org/licenses/by/3.0/tw/">創用 CC 姓名標示 3.0 台灣 授權條款</a> 授權.
