## 使用 homebrew 版本

這樣用 contrib 比較方便

```
brew install git
```

## GitHub Desktop

* Preference > Advanced > Shell > iTerm2
* Dropdown menu > GitHub Desktop > Install Command Line Tools。或者：
    ```
    ls -s /Applications/GitHub\ Desktop.app/Contents/MacOS/github_cli /usr/local/bin/github
    ```

## 啟用 diff-highlight

https://matthewsetter.com/better-git-diff-support/

主要是

```
# change version number accordingly
ln -s /usr/local/Cellar/git/2.19.1/share/git-core/contrib/diff-highlight/diff-highlight /usr/local/bin/diff-highlight
```

跟

```
# ~/.gitconfig

[core]
    pager = /usr/local/bin/diff-highlight | less
```

## 其餘設定

https://github.com/ascendbruce/dotfiles/blob/master/setup-git.sh

## 不同 key

```
# ~/.ssh/config

Host github.com
  User git
  Hostname github.com
  PreferredAuthentications publickey
  IdentityFile ~/.ssh/id_rsa

Host github-work
  User git
  Hostname github.com
  PreferredAuthentications publickey
  IdentitiesOnly yes
  IdentityFile ~/.ssh/id_rsa_at_work
```