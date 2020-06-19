
# findebugs 使い方
[http://findbugs.sourceforge.net/ja/manual/eclipse.html](http://findbugs.sourceforge.net/ja/manual/eclipse.html)

# gitについて

## 前回作成したgitのwikiメモ  
[https://github.com/kenriki/spring/wiki/](https://github.com/kenriki/spring/wiki/%E4%BB%95%E4%BA%8B%E3%83%A1%E3%83%A2%E7%94%A8%E3%80%80Git%E3%81%AE%E4%B8%96%E7%95%8C)

## 差分確認
[参考1](https://qiita.com/kobake@github/items/fb317b4fdacad718a4b2)
## 参考リンク
> GUI vs CUI  

[https://www.google.com/amp/s/blog.sin-tanaka.com/amp/posts/190613/](https://www.google.com/amp/s/blog.sin-tanaka.com/amp/posts/190613/)

> git pull と git pull –rebase の違いって？図を交えて説明します！  

[https://kray.jp/blog/git-pull-rebase/](https://kray.jp/blog/git-pull-rebase/)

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
