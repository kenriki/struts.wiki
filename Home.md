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
## コミットしたユーザーで検索  
```vim

$ git log --author=検索文字列

```

## コミットメッセージで検索  
```vim
$ git log --grep=検索文字列
```

## 気をつけて！Git for Windowsにおける改行コード   
[https://qiita.com/uggds/items/00a1974ec4f115616580](https://qiita.com/uggds/items/00a1974ec4f115616580)

## git管理しているものだけを納品する  
[https://qiita.com/ukaznil/items/e09b7899758c991ba176](https://qiita.com/ukaznil/items/e09b7899758c991ba176)
