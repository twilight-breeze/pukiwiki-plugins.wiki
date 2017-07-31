# tracker_summary_item.inc.php

- 種別：ブロック型プラグイン(タイトル表示あり)/インライン型プラグイン(タイトル表示なし)
- ライセンス：PukiWiki の本体と同じライセンスに従います (GPL2)

## 概要

trackerプラグインで作成したページの一覧に対して、指定した1つの項目の合計値を表示します。

## 使い方

### 設置方法

- [ ] ダウンロードしたファイルを tracker_summary_item.inc.php というファイル名に変更後、plugin ディレクトリに格納してください.

- [ ] ファイルのアクセス権限は、参照できるよう適切に変更してください.

- [ ] tracker_plus.inc.phpに依存しています. プラグインが参照できるよう、ファイルの先頭付近に定義されている require_once のパスを修正してください.

      ```
      (pukiwiki での設置例)
      require_once( PLUGIN_DIR .'tracker_plus.inc.php');

      (pukiwiki plusでの設置例)
      require_once( EXT_PLUGIN_DIR . 'tracker_plus.inc.php');
      ```

### 書式

```
#tracker_summary_item( 
       定義名, [ベースページ名],  
       [フィルタ名], [キャッシュ使用方針],
       [合計項目名:データ型],[入力フォーマット],[出力フォーマット])
       
(注意) ページレイアウトの都合上で改行していますが、設置時には改行する必要はありません. 一行に書き込んでください.
```

定義する引数は、前半はtracker_listのものと同一ですが、指定されても仕方がないSORTや表示行数の指定が除かれていると考えてください. 後半部が集計対象となる項目などの設定になります。

- 定義名

  trackerプラグインで指定した定義名と同じものを指定します。省略時は定義名defaultが指定されたとみなします.

- ベースページ名

  trackerプラグインで指定したベースページ名と同じものを指定します. 省略時は設置したページとなります。

- フィルタ名

  詳細は tracker_plus.inc.php の該当項目を参照してください. 

- キャッシュの使用方針

  詳細は tracker_plus.inc.php の該当項目を参照してください. 

- 合計項目名:データ型

  値を集計する項目名を指定します。項目名には 定義名で指定した tracker のテンプレート定義のfield項目内の項目から選択して下さい。データ型に指定できる値については、[データ型の説明](tracker_summary_item_DataFormat.mb)  をご覧ください.

- 入力フォーマット

  データ型に対して入力フォーマットを指定します. フォーマットに関する詳細は、[データ型の説明](tracker_summary_item_DataFormat.mb)  をご覧ください.

- 出力フォーマット

  データ型に対して合計結果の出力フォーマットを指定します. フォーマットに関する詳細は、[データ型の説明](tracker_summary_item_DataFormat.mb) を御覧ください。



## 関連ページ

- [更新履歴](tracker_summary_item_ChangeLog.mb)
- [データ型の説明](tracker_summary_item_DataFormat.mb)

