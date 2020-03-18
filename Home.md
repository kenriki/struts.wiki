# gitについて

## git log、git diff、git showでの日本語の文字化けをまとめて対策  

```cmd
git config --global core.pager "less -cm"

```

## 蛇足  

> 上記はコマンド「git config」からgitconfigファイルを書き換えましたが、vim ~/.gitconfig とファイルを開いて直接設定ファイルを編集しても、もちろんOKです。

> .gitconfigファイルの中には、内に、こんな風に書かれていれば、大丈夫です。

```vim
[core]
  pager = less -cm
  quotepath = false

```

