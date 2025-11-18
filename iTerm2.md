# Preferences

## General

* 取消 Copy to clipboard on selection
* 勾選 Allow clipboard access to terminal apps (允許某些預設無法 copy 的程式也可 copy, 如 tmux)
* 取消 Confirm closing multiple sessions (多 tabs 關閉時不警告，但保留 `cmd+Q` 的警告)
* Selection > 取消 Clicking on the command selects it to restrict Find and Filter (滑鼠點擊的時候會 highlight 一個段落)

## Appearance

* 取消 Hide tab bar when there is only one tab
* Dimming amount 調小一點，大概 10% 的位子
* 勾選 Dimming affects only text, not background.

## Profiles

### Profiles > General

* 選擇 Reuse previous session's directory

### Profiles > Colors

* Use separate colors for light and dark mode > 取消 (因為我要它總是 dark mode)
* Load Presets... > import > 匯入 Monokai_Pro_mod (這是我從 Monokai_Pro 抓出來魔改的結果，因為我的 IDE 使用 Monokai Pro)
* Load Presets... > 選擇 Monokai_Pro_mod

### Profiles > Text

參考 [[Fonts]] 安裝 Source Code Pro

* Source Code Pro 13 pt

### Profiles > Window

* Transparency 調到大約 5%~10%
* Columns 調到 100
* Rows 調到 30

### Profiles > Terminal

* Scrollback Lines 調到 10,000

### Profiles > Keys

* 刪除 `option` + `←` (因為會跟下一節要新增的快速鍵衝突所以要砍掉)
* 刪除 `option` + `→`
* Load preset... > xterm with Numeric Keypad (支援 100% 鍵盤的右邊數字鍵)

### Profiles > Advanced

* Semantic History > Open with editor... > VS Code (這個是選擇 cmd+click 檔案路徑的時候，要用哪一個 IDE 打開)

## Keys

* 新增 `cmd` + `shift` + (`↑` / `↓` / `←` / `→`) : Select Split Pane on (Above / Below / Left / Right)
* 新增 `option` + `←`：Send Escape Sequence > 填入 b (往前跳一個 word) (此行為可能要重開 iTerm 才會生效)
* 新增 `option` + `→`：Send Escape Sequence > 填入 f (往後跳一個 word)
* 新增 `option` + `Backspace`：Send Hex Code > 填入 0x17 (砍掉一個 word)
* 修改 `cmd` + `←`：Send Hex Code > 填入 0x01 (跳到行首)
* 修改 `cmd` + `→`：Send Hex Code > 填入 0x05 (跳到行尾)
