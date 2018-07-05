# Zsh and oh-my-zsh

## Setup oh-my-zsh

檢查是否有過期語法後，執行 https://github.com/ascendbruce/dotfiles/blob/master/setup-zsh.sh

這個 script 會進行：

* 安裝 oh-my-zsh
* 套用 .zshrc (包含 theme, plugins, alias 等設定) 跟 .gemrc
* 安裝 zsh-syntax-highlighting plugin 的 dependancy
* 安裝 git-prune plugin 的 dependancy

參考 plugin 列表：https://github.com/robbyrussell/oh-my-zsh/wiki/Plugins

## zsh-syntax-highlighting

參考 https://github.com/zsh-users/zsh-syntax-highlighting/blob/master/INSTALL.md#oh-my-zsh

## Command line tools

### subl

雖然有 `stt` 可以用，`work` alias 還是需要用這個 command line tool

    ln -s /Applications/Sublime\ Text.app/Contents/SharedSupport/bin/subl /usr/local/bin/subl

### github

先裝 app 再從偏好設定 > Advanced 裡裝 command line tool

or:

```
ls -s /Applications/GitHub\ Desktop.app/Contents/MacOS/github_cli /usr/local/bin/github
```

### stree

先裝 app 再從選單裝 command line tool

如果出現錯誤的話，試試看：

```
ln -s /Applications/SourceTree.app/Contents/Resources/stree /usr/local/bin/
```

### ksdiff

先裝 app 再從選單裝 command line tool

### Heroku Toolbelt

https://devcenter.heroku.com/articles/heroku-command-line

## Vim

透過這兩個專案來安裝

* https://github.com/tpope/vim-bundler
* https://github.com/tpope/vim-rails

# 其他

* 值得參考的懶人包 https://hackernoon.com/macbook-my-command-line-utilities-f8a121c3b019#.2wl9pwie1
