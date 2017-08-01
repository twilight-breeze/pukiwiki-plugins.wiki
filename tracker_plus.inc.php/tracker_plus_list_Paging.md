# tracker_plus_list.inc.php の ページング機能について

## 設定方法

tracker_plus.inc.php のスクリプト内にある以下の定数定義を目的にあったものに変更します. 0 は ページング機能無効. 1 〜 3 はページング機能を有効にした時のリンク表示方法を指定するものです.

```
//define('TRACKER_PLUS_LIST_PAGING', 0);
//define('TRACKER_PLUS_LIST_PAGING', 1);
//define('TRACKER_PLUS_LIST_PAGING', 2);
define('TRACKER_PLUS_LIST_PAGING', 3);
```

また、必要に応じて、以下の値も修正してください.

```
define('TRACKER_PLUS_LIST_PAGING_MARK_NUMBER_PER_ONCE', 10);
```

あとは、tracker_plus_list()のlimit 引数を指定するだけです.