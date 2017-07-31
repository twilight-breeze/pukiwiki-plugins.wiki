# tracker_plus.inc.php, tracker_plus_list.inc.php

- 種別：ブロック型プラグイン
- ライセンス：pukiwiki の本体と同じライセンスに従います (GPL2)

## 概要

tracker_plus の機能を用いなければデフォルトのtrackerプラグインでも動くように、 引数指定時の互換性を保ちながら以下の機能を追加しています。

### tracker_plus

- datefield、listbox3 プラグインに対応した入力フォームの提供

### tracker_plus_list

- listbox3 や datefieldプラグインによる入力フィールド表示の抑制
- 一覧表示処理の高速化( see [dev:BugTrack/560](http://pukiwiki.osdn.jp/dev/?BugTrack/560) の patch の適用)など
- 絞り込み表示の機能の追加
- ページング機能の追加

####  一覧表示処理の高速化について

[dev:BugTrack/560](http://pukiwiki.osdn.jp/dev/?BugTrack/560)にある、ぱんださんのパッチを参考に cacheファイルの利用を選択できるようにしました。過去に行ったページ毎のパースおよび、html_convertの処理結果が 利用可能であれば使いまわします。

#### 絞り込み表示の機能について

（当時）trackerの本家であるぱんださんのページの中で、 数名の方が要望を出していますが、まだ実現はされていなかったようでしたので、 参考例として自分用に仕様を考え実装してみたものを公開します。 絞りこみの自由度を確保するように作りこんでみましたが、 妥当なリストの表示速度を確保できることは保証しません。

#### ページング機能の追加について

既存のtracker_listでも、limit 引数を指定することで、設置したページにおいてのみ 表示件数を制限することは可能でしたが、limit件数づつ表示可能となるようにしました.

## 使い方

### 設置方法

- [ ] ダウンロードしたファイルの後ろの Version表記を削って、それぞれ tracker_plus.inc.php, tracker_plus_list.inc.php というファイル名に変更後、plugin ディレクトリに格納してください.
- [ ] ファイルのアクセス権限は、参照できるよう適切に変更してください.
- [ ] 依存プラグインである tracker.inc.php と [datefield.inc.php](../datefield.inc.php/datefield_Readme.md) が参照できるよう、ファイルの先頭付近に定義されている require_once のパスを修正してください.  

```php
(pukiwiki での設置例)
require_once( PLUGIN_DIR . "tracker.inc.php"   );
require_once( PLUGIN_DIR . "datefield.inc.php" );

(pukiwiki plusでの設置例)
require_once( PLUGIN_DIR .     "tracker.inc.php" );
require_once( EXT_PLUGIN_DIR . "datefield.inc.php");
```



### 動作指定フラグ

動作モードを切り替えるフラグがファイルの先頭に定義されています. 必要に応じて値の修正をしてください.

#### (tracker_listにあるデフォルト値と同じもの)

- TRACKER_PLUS_LIST_EXCLUDE_PATTERN
  tracker_listで表示しないページ名(正規表現で指定します)
- TRACKER_PLUS_LIST_SHOW_ERROR_PAGE
  項目の取り出しに失敗したページを(でも)一覧に表示する

#### (tracker_plus_list 特有機能)

- TRACKER_PLUS_LIST_CACHE_DEFAULT
  CacheLevelのデフォルト値を指定します.
  設定値に対する詳細は、[キャッシュ機能について](tracker_plus_list_Cache.mb) をご覧ください.
- TRACKER_PLUS_LIST_DYNAMIC_FILTER_DEFAULT
  filter名の頭に接頭辞(**+** または **-**)をつけなくても、フィルタ選択用のリスト表示を指定します.
  有効にする場合には、TRUE , 無効にする場合には FALSE を指定します. 
  機能についての詳細は [フィルタ機能について](tracker_plus_list_Filter.mb) をご覧ください.
- TRACKER_PLUS_LIST_APPLY_LISTFORM
  動的フィルタのリストラベル拡張を有効にします. 
  有効にする場合には、TRUE , 無効にする場合には FALSE を指定します.
- TRACKER_PLUS_LIST_PAGING
  リスト表示時のページング動作を指定します. 設定値に対する詳細は リスト表示機能について[?](http://10.211.55.3/trunk/contents/twilight-breeze/index.php?cmd=edit&page=Lab%2Ftracker_plus.inc.php%2F%E3%83%AA%E3%82%B9%E3%83%88%E8%A1%A8%E7%A4%BA%E6%A9%9F%E8%83%BD%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6&refer=Lab%2Ftracker_plus.inc.php) を参照してください.
- TRACKER_PLUS_LIST_PAGING_MARK_NUMBER_PER_ONCE
  ページング機能時に表示するlinkMarkの最大数を指定します.
- TRACKER_PLUS_LIST_APPLY_LIMIT_PARSERANGE
  リスト作成時に各ページをパースする範囲を特定の文字列("//////////") の直前までに制限します.
  有効にする場合には、TRUE , 無効にする場合には FALSE を指定します



### 書式

追加パラメータの指定がない場合は、元のtracker.inc.php と同じ動作となるようにしています. 

#### tracker_plus_list

```php
#tracker_plus_list(定義名 [,ベースページ名] [,[ソート項目:ソート順] [,表示上限]
           [,フィルタ指定] [,キャッシュ使用方針] ] );
```

- 定義名
  trackerのテンプレート名. 
  tracker_listの設定と同じで、指定がなければ defaultとなります.

- ベースページ名
  trackerの記事が格納されている場所. 
  tracker_listの設定と同じで、指定がなければ プラグイン設置場所が指定されます.

- ソート項目:ソート順
  ソート条件です。tracker_listの設定と同じです.

- 表示上限
  リストに出力する行数を制限します. tracker_listの設定と同じです.

- フィルタ指定
  フィルタ条件です. 指定に関する詳細は [フィルタ機能について](tracker_plus_list_Filter.mb)をご覧ください.

- キャッシュ使用方針

  キャッシュ使用方針を指定します. 指定に関する詳細は [キャッシュ機能について](tracker_plus_list_Cache.mb) をご覧ください.



## 制限事項/現在わかっている不具合

### 動作環境 [![Edit](http://10.211.55.3/trunk/contents/twilight-breeze/image/plus/paraedit.png)](http://10.211.55.3/trunk/contents/twilight-breeze/index.php?cmd=edit&page=Lab%2Ftracker_plus.inc.php&id=j2c21fa8)

環境の条件は以下の通りです。

- PHPのVersion : 4.3.X
- PukiWiki のバージョン：1.4.x (動作テストはコード公開時の最新版のみです)

### その他の制限事項

- name という項目名のフィールドを含めると不具合が発生します。
- memoxプラグインの引数指定は若干特殊なところがあるため、hidden2/hidden3 での引数抽出機能では、カンマ文字が入ったテキスト内容は一部しか取り込めません.
- NFS のようなファイルシステム上での運用は非推奨です. 
  (理由：実装に flock() を用いていますが、この関数はネットワークファイルシステム(NFS) などでは動きません. この環境依存性を取り除けていないため)



## 関連ページ

- [サポートする追加形式について](tracker_plus_AdditionalFormat.mb)
- [フィルタ機能について](tracker_plus_list_Filter.mb)
- [キャッシュ機能について](tracker_plus_list_Cache.mb)
- [行数表示機能について](tracker_plus_list_ViewLinenum.mb)
- [ページング機能について](tracker_plus_list_Paging.mb)
- [更新履歴](tracker_plus_ChangeLog.mb)


