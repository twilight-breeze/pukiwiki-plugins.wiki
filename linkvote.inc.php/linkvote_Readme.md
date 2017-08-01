# linkvote.inc.php

- 種別：ブロック型プラグイン/インライン型プラグイン
- ライセンス：PukiWiki の本体と同じライセンスに従います (GPL2)

カスタマイズする際の基にしたvote2.inc.phpのコメントには、 vote.inc.phpをカスタマイズしたものであると記載されています。 ゆえに、このプラグインもPukiWiki本体のライセンス形態に準じます。

## 概要

リンク遷移機能付き、投票カウンターを実現するプラグイン



[org:欲しいプラグイン/25](http://pukiwiki.osdn.jp/?%E6%AC%B2%E3%81%97%E3%81%84%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3%2F25) で提案されている 利用度がわかるカウンター付きのリンク集を tracker.inc.php を用いて実現させたいと思い、このプラグインを作成しました。

上記の記事の中で、shaさんが [vote2.inc.php](http://pukiwiki.osdn.jp/?%E8%87%AA%E4%BD%9C%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3%2Fvote2.inc.php) に リンク遷移機能をつければ実現可能だとコメントされていたのを見て、vote2.inc.phpを元に作ってみたものです。 上記の目的のためだけに作成したものですので、vote2.inc.phpの様々な利用方法を試したわけではありません。

## 使い方

### 設置方法

- [ ] ダウンロードしたファイルをlinkvote.inc.php というファイル名に変更し plugin ディレクトリに格納してください。
- [ ] ファイルのアクセス権限は、参照できるよう適切に変更してください.

### 動作指定フラグ [![Edit](http://10.211.55.3/trunk/contents/twilight-breeze/image/plus/paraedit.png)](http://10.211.55.3/trunk/contents/twilight-breeze/index.php?cmd=edit&page=Lab%2Flinkvote.inc.php&id=x84d02e3)

動作モードを切り替えるフラグがファイルの先頭に定義されています. 必要に応じて値の修正をしてください.

- LINKVOTE_OPEN_LINK_WITH_ANOTHER_WINDOW

  リンクを別窓で開く. 有効にする場合には、TRUE , 無効にする場合には FALSE を指定します.

### 書式

vote2.inc.php のヘルプもあわせてご覧ください.

#### リンク部分の設置

```
&linkvote([vote2-option,...]],[title],[url],[画像ファイルパス]);
```

#### カウンター部分

```
&linkvote(,nolabel);
```

## 関連ページ

- [更新履歴](linkvote_ChangeLog.md)
- [利用例_利用数カウンター付きリンク集](linkvote_Example_LinkTableWithCounter.md)