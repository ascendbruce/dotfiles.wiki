# 安裝 Package Manager

1. `View > Show Console` 把 Sublime Console 叫出來
2. 把 https://packagecontrol.io/installation 給的適合的版本的安裝指令貼進去執行

# Theme & Color Scheme

* [Monokai Pro](https://www.monokai.pro/) 製作精細、完整度高，但要付費，有 trial 版
* [Seti_UI](https://sublime.wbond.net/packages/Seti_UI) (Theme) + [Railscasts Extended](https://sublime.wbond.net/packages/Railscasts%20Extended) (Color Scheme)

# 比較精華的 Packages

* Alignment (cmd+shift+a 多行對齊)
* ApplySyntax (偵測正確的語法，例如 rb => ruby, ror, rspec...)
* BracketHighlighter
* Chain of Command (下面的 Key Bindings 設定會用到)
* Color Highlighter
* CursorRuler
* Emmet (Zen Code)
* ERB_Snippets (if, ife, else, end, lt 等 snippets)
* Git (用 Command Palette 下 git 指令)
* GitGutter (行號旁邊顯示 +-)
* Githubinator (用 Command Palette 開啓在 Github 上的檔案/blame)
* Rails Developer Snippets
* Rails Latest Migration
* Related Files
* RSpec
* SideBarEnhancements
* TrailingSpaces

# 套件的個別 User Settings

## BracketHighlighter

last updated 2018-05-19

```js
{
    "content_highlight_bar": false,

    // disable gutter icon
    "user_bracket_styles": {
        "default":      { "icon": "none", "style": "outline" },
        "unmatched":    { "icon": "none" },
        "curly":        { "icon": "none" },
        "round":        { "icon": "none" },
        "square":       { "icon": "none" },
        "angle":        { "icon": "none" },
        "tag":          { "icon": "none" },
        "c_define":     { "icon": "none" },
        "single_quote": { "icon": "none" },
        "double_quote": { "icon": "none" },
        "regex":        { "icon": "none" }
    }
}
```

## GitGutter

``` json
{
  "non_blocking": true,
  "show_markers_on_untracked_file": true
}
```

## CursorRuler

```
{
  "cursor_rulers": [0],
}
```

## CTags

新版的內建 index 還算好用的，但想要更高度自訂的話可以用 CTags 解法，參考 http://ascendbruce.logdown.com/posts/179064-sublime-text-integration-with-ctags

但 sublime + Ctags 的缺點是 build 要一段時間，其間有些功能不能用

## ERB `end` tag 衝突問題

參考 [ERB-Sublime-Snippets 的 Resolve conflicting tab trigger 一節](https://github.com/matthewrobertson/ERB-Sublime-Snippets#resolve-conflicting-tab-trigger)

# 歷史設定值

因為 Sublime Text 的設定值比較常變動，不太好追蹤，要換電腦的時候直接貼上來。

### 2018-05-19

key binding

```
[
  {"keys": ["super+shift+r"], "command": "reveal_in_side_bar"},
  {"keys": ["super+k", "super+m"], "command": "chain", "args": { "commands": [ ["toggle_side_bar"], ["toggle_minimap"] ] } },
  {"keys": ["super+b", "super+k"], "command": "toggle_minimap" },
  {"keys": ["option+p"], "command": "side_bar_copy_path_absolute_from_project"},
  {"keys": ["ctrl+shift+r"], "command": "reindent" , "args": {"single_line": false}},
  {"keys": ["super+option+down"], "command": "navigate_to_definition" },
  {"keys": ["super+option+b"], "command": "git_blame" },
  {"keys": ["super+option+c"], "command": "git_raw", "args": { "command": "git checkout", "append_current_file": true } },
  { "keys": ["super+ctrl+alt+down"], "command": "goto_definition" },
  { "keys": ["super+alt+down"], "command": "navigate_to_definition" },
  { "keys": ["super+alt+up"], "command": "jump_back" },
  {"keys": ["super+option+up"], "command": "jump_prev" },
]

```

config

```
{
	"color_scheme": "Packages/User/Monokai Pro Mod/Monokai Pro Mod.tmTheme",
	"detect_slow_plugins": false,
	"fade_fold_buttons": false,
	"file_exclude_patterns":
	[
		"tmp/",
		"*.csv",
		".DS_Store",
		".tags",
		".tags_sorted_by_file",
		".gemtags",
		"coverage/",
		"reek.html",
		"*.dump",
		"log/*.log",
		"rails_best_practices_output.html"
	],
	"find_selected_text": true,
	"folder_exclude_patterns":
	[
		".git",
		"spider",
		"tmp/spider*"
	],
	"font_face": "Source Code Pro",
	"font_size": 14.0,
	"highlight_line": true,
	"hot_exit": false,
	"ignored_packages":
	[
		"ERB Autocomplete",
		"SublimeLinter",
		"Vintage"
	],
	"indent_guide_options":
	[
		"draw_normal",
		"draw_active"
	],
	"rulers":
	[
		100,
		100.2
	],
	"scroll_past_end": true,
	"show_full_path": true,
	"tab_size": 2,
	"theme": "Monokai Pro.sublime-theme",
	"translate_tabs_to_spaces": true,
	"wide_caret": true
}

```

### 2018-11-16

key binding

```
[
  {"keys": ["super+shift+r"], "command": "reveal_in_side_bar"},
  {"keys": ["super+k", "super+m"], "command": "chain", "args": { "commands": [ ["toggle_side_bar"], ["toggle_minimap"] ] } },
  {"keys": ["super+b", "super+k"], "command": "toggle_minimap" },
  {"keys": ["option+p"], "command": "side_bar_copy_path_absolute_from_project"},
  {"keys": ["ctrl+shift+r"], "command": "reindent" , "args": {"single_line": false}},
  {"keys": ["super+option+down"], "command": "navigate_to_definition" },
  {"keys": ["super+option+b"], "command": "git_blame" },
  {"keys": ["super+option+c"], "command": "git_raw", "args": { "command": "git checkout", "append_current_file": true } },
  { "keys": ["super+ctrl+alt+down"], "command": "goto_definition" },
  { "keys": ["super+alt+down"], "command": "navigate_to_definition" },
  { "keys": ["super+alt+up"], "command": "jump_back" },
  { "keys": ["super+option+up"], "command": "jump_prev" },
]
```

config

```
{
	"color_scheme": "Packages/Theme - Monokai Pro/Monokai Pro.tmTheme",
	"detect_slow_plugins": false,
	"ensure_newline_at_eof_on_save": true,
	"fade_fold_buttons": false,
	"file_exclude_patterns":
	[
		"_site/*",
		"tmp/",
		"*.csv",
		".DS_Store",
		".tags",
		".tags_sorted_by_file",
		".gemtags",
		"coverage/",
		"reek.html",
		"*.dump",
		"log/*.log",
		"rails_best_practices_output.html"
	],
	"folder_exclude_patterns":
	[
		".git"
	],
	"font_face": "Source Code Pro",
	"font_size": 13.0,
	"highlight_line": true,
	"hot_exit": false,
	"ignored_packages":
	[
		"Markdown Extended",
		"MarkdownEditing",
		"SmartMarkdown",
		"Vintage"
	],
	"line_padding_bottom": 1,
	"line_padding_top": 1,
	"match_brackets": false,
	"rulers":
	[
		72,
		100,
		100.2
	],
	"scroll_past_end": true,
	"show_full_path": true,
	"tab_size": 2,
	"theme": "Monokai Pro.sublime-theme",
	"translate_tabs_to_spaces": true,
	"trim_trailing_white_space_on_save": false,
	"wide_caret": true
}
```

## 2019-05-18

```
// SublimeLinter Settings - User
{
  "lint_mode": "load_save",
  "styles": [
    {
      "mark_style": "squiggly_underline"
    }
  ],
  "paths": {
    "linux": [],
    "osx": ["~/.rbenv/shims"],
    "windows": []
  }
}

```