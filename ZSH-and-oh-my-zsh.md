# Zsh and oh-my-zsh

## Install oh-my-zsh

參考 [oh-my-zsh 的 The automatic installer](https://github.com/robbyrussell/oh-my-zsh#the-automatic-installer-do-you-trust-me) 小節安裝，目前的指令如下：

    curl -L http://install.ohmyz.sh | sh

他應該也會順便幫你把 default shell 改成 zsh

## Plugins

### 內建 plugins

* `bundler`: 會自動幫你加上 `bundle exec`
* `sublime`: 增加 `st` 跟 `stt` 兩個指令。`st` 幾乎可取代官方的 `subl` 指令
* 可以到官方 wiki 找 plugins 用法、也可以看其原始碼來了解用法 https://github.com/robbyrussell/oh-my-zsh/wiki/Plugins

### zsh-syntax-highlighting

Follow https://github.com/zsh-users/zsh-syntax-highlighting/blob/master/INSTALL.md#oh-my-zsh

### git-prune

Follow https://github.com/Seinh/git-prune

## 套用 .zshrc

套用 https://github.com/ascendbruce/dotfiles/blob/master/.zshrc

> 我使用 gentoo theme，因為這個最類似傳統的 linux prompt，且速度快。
>
> 有人喜歡 agnoster (常見特徵是藍色底的路徑箭頭、漂亮的 git 提示 icon)，但開啟比較慢所以我不喜歡。

## Command line tools

### subl

    ln -s /Applications/Sublime\ Text.app/Contents/SharedSupport/bin/subl /usr/local/bin/subl

### github

先裝 app 再從選單裝 command line tool

### stree

先裝 app 再從選單裝 command line tool

### ksdiff

先裝 app 再從選單裝 command line tool

## Vim

透過這兩個專案來安裝

* https://github.com/tpope/vim-bundler
* https://github.com/tpope/vim-rails
