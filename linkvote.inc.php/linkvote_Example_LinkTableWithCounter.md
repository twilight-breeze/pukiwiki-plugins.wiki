## 利用数カウンター付きリンク集

## 概要

幾つかの プラグイン機能を組み合わせて表題のようなリンク集を作成することができます。

以下のプラグインやカスタマイズを適用しています。

- 利用しているカスタムプラグイン
  - linkvote.inc.php
  - tracker_plus.inc.php

### 補足説明

- tracker.inc.php のカスタマイズによるキャッシュ機能を用いています。これは、ページのタイムスタンプの変更によって更新の有無を検知しているため、タイムスタンプを更新しないとtracker_listの内容が更新されません。


- plugin/attach.inc.php の設定で、ファイル添付時には管理者パスワードを必要とするように設定しているため、バナー画像の登録をフォームから行うことができません.

```
define('PLUGIN_ATTACH_UPLOAD_ADMIN_ONLY', TRUE);
```

## 使い方

### 設置方法

1. tracker_plus の設定ページを作成する.
   - :config/plugin/tracker/LinkTable
   - :config/plugin/tracker/LinkTable/form
   - :config/plugin/tracker/LinkTable/page
   - :config/plugin/tracker/LinkTable/list
2. 設置先のページに、上記の設定を利用する tracker_plus を呼び出す
   - 登録フォームの設置
   - リスト一覧の設置

### 各設定内容

#### :config/plugin/tracker/LinkTable

```
* fields
|項目名      |見出し     |形式    |オプション |デフォルト値|h
|title      |タイトル   |text    |20 ||
|url        |URL       |text    |20 ||
|category   |カテゴリー  |select2 |  ||
|subcategory|サブカテゴリー|text  |10 ||
|banner     |バナー     |file    |   ||
|contributor|投稿者     |page    |20 |anonym|
|counter    |利用数     |hidden3 |0,linkvote,inline|&linkvote(,nolabel);|
|link       |リンク     |hidden2 |   |&linkvote([_page]=0i,nonumber,[title],[url]);|
|linkbanner |バナー     |hidden2 |   |&linkvote([_page]=0i,nonumber,[title],[url],[_page]/[banner]);|
|status     |状態       |hidden2 |0  |正常|
|inputdate  |投稿日     |hidden2 |   |&date;|
|body       |メッセージ  |textarea|60,4||

* status
|条件|セルの書式|ページに記入する書式|h
|正常      |BGCOLOR(#e6ffe6):%s|#listbox3(%s,LinkTable,status)|
|移転/未修正|BGCOLOR(#ffffb3):%s|#listbox3(%s,LinkTable,status)|
|リンク切れ |BGCOLOR(#ffe6ff):%s|#listbox3(%s,LinkTable,status)|

* category
|条件|セルの書式|ページに記入する書式|h
|UNIX Software   |BGCOLOR(#ffe5e5):%s|#listbox3(%s,LinkTable,category)|
|Windows Software|BGCOLOR(#fff7e5):%s|#listbox3(%s,LinkTable,category)|
|Programing      |BGCOLOR(#ffffcc):%s|#listbox3(%s,LinkTable,category)|
|OS Infomations  |BGCOLOR(#ccffcc):%s|#listbox3(%s,LinkTable,category)|
|Web素材          |BGCOLOR(#e5f7ff):%s|#listbox3(%s,LinkTable,category)|
|Wiki関連         |BGCOLOR(#e5e5ff):%s|#listbox3(%s,LinkTable,category)|
|Astornomy       |BGCOLOR(#f7e5ff):%s|#listbox3(%s,LinkTable,category)|
|Etc             |BGCOLOR(#ffe5f7):%s|#listbox3(%s,LinkTable,category)|
```

#### :config/plugin/tracker/LinkTable/form

```
|RIGHT:|LEFT:|c
|~URL|[url](必須入力項目. http:// から入力してください)|
|~タイトル|[title]|
|~投稿者|[contributor]|
|~カテゴリー|[category]|
|~サブカテゴリー|[subcategory]|
|~バナーファイル|[banner]|
|~説明|[body]|
|>|CENTER:[_submit]|

- リンク欄のアドレスのクリックで、リンク先への遷移/利用数のカウントアップがされます。
- バナーイメージをクリックしても、リンク先へは遷移しません。
- リンクが切れていたり、移転していれば、「状態」値を変更してください。
```

#### :config/plugin/tracker/LinkTable/page

```
* [title]
|RIGHT:|LEFT:|c
|~一覧ページへ|[_refer]|
|~カテゴリ|[category]|
|~サブカテゴリ|[subcategory]|
|~投稿日|[inputdate]|
|~投稿者|[contributor]|
|~利用数|[counter]|
|~リンク|[link]|
|~状態|[status]|
|~バナー|[linkbanner]|

----
[body]

#comment
```

#### :config/plugin/tracker/LinkTable/list

```
|CENTER:30|CENTER:|CENTER:|CENTER:|CENTER:|CENTER:|CENTER:30|c
|~[_page]|~[category]|~[subcategory]|~[link]|~[linkbanner]|~[counter]|~[status]|h
|[,category][[[_real]>[_page]]]|[category]|[subcategory,category]|[link,category]|[linkbanner,category]|[counter,category]|[status]|
```

#### 登録フォームの設置

```
#tracker_plus(LinkTable)
```

#### リスト一覧の設置

```
#tracker_plus_list(LinkTable/list,,counter:SORT_DESC;category:SORT_ASC;subcategory:SORT_ASC,,,-2)
```