此設定筆記基於 Windows 10 Pro 台灣版。我把 Windows 當作遊戲機使用，因此設定的取向跟工作用電腦是不同的。

# Windows 設定

* Settings
  * Update & security > 
    * Change active hours > 改成 8AM to 2AM (你會用電腦的時間)
    * Restart Option > 關閉
  * Time & language > Region & language > 
    * Add a language > 中文(簡體) > 中文(中華人民共和國)
    * 中文(中華人民共和國) > Options > Microsoft Pinyin > Options > Character set > select "Traditional Chinese"
  * Devices > Mouse > Choose how many lines to scroll each time > 調到 8
  * Personalization > Taskbar > Select which icons appear on the taskbar > 打開 Always show all icons in the notification area
  * Privacy 一個一個檢查
* Control Panel > Clock, Language, and Region >
  * Language >
    * 新增並排序為英文、中文、日文
    * Advanced settings >
      * Override for display language > 選 English
      * Change language bar hot keys > 全部取消　(搭配 Mac style shortcut 使用)
    * Spelling, typing, & keyboard settings  > Typing > Advanced Keyboard settings > Input language hot keys > Change Key Sequence... > 取消 Left Alt + Shift (因為會跟我慣用的 AHK 的 Alt+Shift+方向鍵 衝突)
  * Region > Administrative > Language for non-Unicode programs > 改成 "Japanese (Japan)"
  * Network and Internet > Network Connections > 右鍵點選主要網路 Properties > 選 Internet Protocol Version 4 (TCP/IPv4) > Properties > 修改 DNS 成 8.8.8.8

# 安裝應用程式

使用 https://ninite.com 安裝常見程式

* Steam
* VLC
* iTunes
* 7zip

目前還得另外裝的程式

* 1Password
* Razer Synapse
* uplay
* Origin
* AutoHotkey
* RescueTime
* Workrave
* PIME 拼音輸入法 - 中州韻 https://github.com/EasyIME/PIME/releases
* EAC

# 個別程式設定

## 防毒軟體

目前（2020-02-13）建議使用內建的或 malwarebytes

## 檔案總管

* View > 勾選 File name extensions

## Steam

* Settings > Interface > 打勾 Display Steam URL address bar when available

## AutoHotkey

* 使用這個 script 可以模擬出 cmd+c, cmd+v 等 mac style 快速鍵 https://gist.github.com/ascendbruce/677c3169259c975259045f905cd889d6
* 建立一個捷徑放在 `C:\Users\ascen\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`

## 開機後自動登入預設使用者，不用輸入密碼

https://www.newmobilelife.com/2015/08/24/win-10-auto-login/

# 禁止挖礦網站

https://github.com/Marfjeh/coinhive-block/wiki/Installation-on-windows-Linux-Mac-OSX

# Reclaim Windows 10

把一些侵犯隱私的功能關閉 https://gist.github.com/alirobe/7f3b34ad89a159e6daa1