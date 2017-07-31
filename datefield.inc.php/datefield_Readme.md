# datefield.inc.php

- 種別：ブロック型プラグイン
- ライセンス
  - datefield.inc.php : GPL v2 or (at your option) any later version
  - datefield.js.xxx : 高橋 登史朗 さんの calendar.js に準じます.

datefield.js.xxx は calendar.js を元に修正したものです. calendar.js は [All About Japan](https://allabout.co.jp/gm/gc/24029/)に公開されています. 参照や改変についてはガイド掲示板8496にて問題ないと確認させていただきました.

## 概要

日付入力フィールドを提供するプラグイン

## 使い方

### 設置方法

- [ ] ダウンロードしたファイルを datefield.inc.php に名前を変更して plugin ディレクトリに格納してください.

- [ ] ファイルのアクセス権限は、参照できるよう適切に変更してください.

- [ ] datefield.css ファイルの内容をページのtext/cssとして読み出されるよう設定してください。

      ⇒ skin/default.XX.css に追加するのが簡単かと思いますが、 私は、[Merlin:Skinを変えよう]で紹介されている方法を使っています。 (datefield.js-subwin-1.0 では、ユーザ設定のファイルの名前を、user.ja.css → user.css に変更しています）

- [ ] レイヤー版(datefield.js-layerX.X)のファイル あるいは サブウィンドウ版(datefield.js-subwinX.X)のファイルの名前を は datefield.js という名前に変更後、skinディレクトリに格納してください。

また日付入力用画面の表示は、そのブラウザが以下であることを想定しています。

- Javascriptが有効になっていること
- 表示するブラウザがIE5以上、あるいはNN6以上であること

ブラウザの対応については、[pukiwiki.dev:PukiWiki/1.4/NewTable](http://pukiwiki.osdn.jp/dev/?PukiWiki%2F1.4%2FNewTable)のコメントから 『PukiWikiは PukiWiki 1.3.2からはNetscape 4.xやIE4などには対応していない(切り捨てている)』のそうなので、 (検証範囲を少なくするために)それに倣いました。

#### 動作確認環境

ご覧になった環境やブラウザで確認された結果が 下記のリストになければ追加していただけると幸いです。

| OS                    | Browser                         | Layer-Results | subWindow-Results |
| --------------------- | ------------------------------- | ------------- | ----------------- |
| Linux(Fedora Core3)   | Mozilla Firebird 1.0            | ◯             | ◯                 |
| Windows XP(SP2)       | Opera 7.53                      | ×             | ×                 |
| Windows XP(SP2)       | IE6 SP2                         | ◯             | △                 |
| Windows XP(SP2)       | Opera 8.01                      | ×             | ○                 |
| Linux(Vine Linux 3.1) | Konqueror 3.4.2(KDE 3.4.2-0vl1) | △(限りなく×に近い)   | ○                 |

凡例：

- ◯：動作に支障なし
- △：入力や表示は可能だが、動作が不安定or使い勝手が悪い
- ×：動作しない

### 動作指定フラグ

動作モードを切り替えるフラグがファイルの先頭に定義されています. 必要に応じて値の修正をしてください。

- DATEFIELD_JUMP_TO_MODIFIED_PLACE
  修正後のリロード時に、編集箇所へ表示箇所を移します。
  有効にする場合には、TRUE , 無効にする場合には FALSE を指定します。
- DATEFIELD_APPLY_MODECHANGE
  閲覧/編集モードの切り替えを行います。
  有効にする場合には、TRUE , 無効にする場合には FALSE を指定します。

### 書式

```
#datefield(設定値, 日付書式, カレンダー表示オプション)
```

- 設定値
  テキスト欄に表示する値を指定します.
- 日付書式
  日付書式を指定します. 詳細は [日付書式の説明](date field_DateFormat.mb) をご覧ください.
- カレンダー表示オプション
  カレンダーを表示する際に最初に表示する月を指定します. 詳細は [カレンダ表示オプションの説明](http://10.211.55.3/trunk/contents/twilight-breeze/index.php?Lab%2Fdatefield.inc.php%2F%E3%82%AB%E3%83%AC%E3%83%B3%E3%83%80%E8%A1%A8%E7%A4%BA%E3%82%AA%E3%83%97%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%AA%AC%E6%98%8E) をご覧ください.

### 入力方法

以下の２通りがあります。

#### テキストフィールドに直接入力

テキストフィールド上で日付を記入しEnterキーを押すと、確定と捉えてページの中の該当部分の更新処理を試みます。

#### 日付入力用のカレンダーを用いた入力

ブラウザ上でJavascript を有効にしている方の場合は、 テキストフィールド横のボタンを押していただくと、 日付入力用のカレンダーを表示します。 カレンダーで日付を選択すると、選択したテキストフィールドの中身の更新を行い、 確定と捉えてページの中の該当部分の更新処理を試みます。 ユーザからの入力確定後(テキストフィールド上でEnterが押されるか、日付入力カレンダーでの日付選択後)、 以下の２点について確認を行います。

- 入力文字列が書式通りの設定になっているかどうか
- 日付として正しいものかどうか

日付として正しければページ上を更新しますが、 不整合を見つけた場合には元のページを更新せず、エラーページを出力します。

## 制限事項/現在わかっている不具合

### Layer版, SubWindow版

- XHTML1.1の文法違反になってしまう 
  MozillaやIEがid属性をname属性と同様に認識しないため、 form タグ内にname属性を使用しています。 この問題の解決のためにWeb上を徘徊していた時に、 同様のコメントが記載されていたページを見つけたので参考までに残しておきます([http://www8.big.or.jp/~mihr/comp/js/![img](http://10.211.55.3/trunk/contents/twilight-breeze/image/plus/ext.png)](http://www8.big.or.jp/~mihr/comp/js/) )
  ⇒ datefield プラグインを用いているページは、ページ先頭での宣言を XHTML1.1 ではなく、XHTML1.0 Transitional になるよう変更を加えています。
- OperaではJavascriptによるカレンダー表示/操作に問題があり利用できません。

### SubWindow版

- Mozilla1.2(on Linux)で、日付入力カレンダの表示月を 二ヶ月ほど遷移させると、カレンダーの表示色が脱色してしまいます。
  原因は掴めていないのですが、IEでは再現しないので、 出力コードの問題ではなくブラウザ依存ないだろうかと思っています。-- 2003/12/03 jjyun
- IE6でのSubWindow版では、プラグイン設置ページをロードしてから１度目しかカレンダーを表示ができません。

## 補足説明

### tracker_list での表示について

trackeの設定にdatefieldプラグインを適用した場合、 tracker_listプラグインでの出力による一覧内では変更ができないにも関わらず、 inputフィールドがそのまま表示されてしまうため、 利用者に誤解を与えるような表示になっていると考えるかたも多いと思います。

datefieldをtrackerプラグインで適用する時に、pageでの表示方法とlistでの表示方法を変更するために、 カスタマイズした trackerへの修正差分を準備していますので、[tracker_plus.inc.php](../tracker_plus.inc.php/tracker_plus_Readme.md)を御覧ください。

## 関連ページ

- [更新履歴](datefield_ChangeLog.mb)
- [日付書式の説明](datefield_DateFormat.mb) 
- [カレンダ表示オプションの説明](datefield_CalendarViewOptions.mb)