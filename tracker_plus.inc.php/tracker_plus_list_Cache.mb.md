# tracker_plus_list.inc.php での キャッシュ機能について

## キャッシュ機能について [![Edit](http://10.211.55.3/trunk/contents/twilight-breeze/image/plus/paraedit.png)](http://10.211.55.3/trunk/contents/twilight-breeze/index.php?cmd=edit&page=Lab%2Ftracker_plus.inc.php%2F%E3%82%AD%E3%83%A3%E3%83%83%E3%82%B7%E3%83%A5%E6%A9%9F%E8%83%BD%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6&id=p12bac63)

[dev:BugTrack/560](http://pukiwiki.osdn.jp/dev/?BugTrack/560)で話題にもなっているように、tracker_listの表示はbugtrack_listと比べてかなり遅いです。

trackerプラグイン は bugtrackと比べて、カスタマイズが可能で高機能な一方、 一覧表示の際には以下のような重い処理(特にhtmlへの変換)を必要とします。

1. 対象ページの該当項目を読み取り
2. 一覧用のPukiWikiのページソースを作成し
3. 上記で作成したPukiWikiソースをhtmlに変換する

## このカスタマイズの方針

一覧作成時の処理時間の中で、(1)対象ページのパース (3) HTML変換の処理 に、 非常に時間が掛かっていたので、処理済の内容をcacheファイルに書き出し、 状況に応じて上記の処理を行う代わりに、cacheファイルの内容を読み出して 代替しようとします。このカスタマイズでは、それぞれの処理結果に対して cacheファイルを準備しようと考えました。

## 指定可能な値 

指定値は以下の５つの値をとります. これらはキャッシュレベルと verbose モードの ON/OFF を組み合わせを表します.

| 値    | 概要                          |
| ---- | --------------------------- |
| -2   | キャッシュ Level2, verbose = on  |
| -1   | キャッシュ Level1, verbose = on  |
| 0    | キャッシュロジックを使用しない             |
| 1    | キャッシュ Level1, verbose = off |
| 2    | キャッシュ Level2, verbose = off |

### キャッシュ指定レベルについて

指定できるキャッシュレベルは3段階あります。

| level | 指定する値 | 概要                                     |
| ----- | ----- | -------------------------------------- |
| Non   | 0     | cacheロジックを利用しない(基本的には今までと同じ動作です)       |
| Lv1   | 1     | (1)ページの読み込み処理に対するcacheのみを有効にする         |
| Lv2   | 2     | Lv1 + (2)htmlに変換後のデータのcacheを可能であれば利用する |

- Non: cacheロジックで不具合が発生した場合は、これを指定してください。
- Lv1: 更新頻度が高いページで、御利用いただくとよいかと思います。
- Lv2: 更新頻度よりも参照頻度が多い場合に御利用いただくとよいかと思います。

cache レベルに Non を指定した場合は、対象ページのキャッシュが存在すれば削除するという動作も行います。 対象ページが同じリストにおいて、キャッシュロジックを有効したものと無効にしたページが存在した時に、 キャッシュロジックを無効にしたページから一覧を表示させると、対象の関連するキャッシュを全て削除してしまいます.

### verboseモード

cacheロジックがどれだけ効いているのかを表示するverboseモードも用意しました。 挙動がおかしいと感じたり、cacheロジックの効果を数値で味わいたい方は、 次のように設定してください。

- cacheレベルの値を負の値に設定してください。

### キャッシュロジックの使用を指定した list表示の指定

tracker_listの六番目のパラメータに、cacheのレベルを指定します。
次の例は、verboseモード付きで、cache.Lv2 を指定しています。

```
(例) #tracker_plus_list(listbox3,,status:SORT_ASC;_past:SORT_ASC,,select1,-2)
```



## trackerの全cacheファイルの一括削除方法 

個々のlistのcacheの削除は、tracker_listプラグインの該当の引数を 0 に変更し、読み直すことでも実現できますが、様々なページで listの設定をしていた場合には、面倒でなりません。

そこで、設置サイト全てのtracker_listのcacheを削除する方法として pluginのコマンドを準備しました。以下のコマンドを実行してください。

```
cmd=tracker_plus_list&cache=DELALL
```

(補足)pukiwikiのプラグインのコマンド実行方法

```
http://<site-address>/pukiwiki.php?cmd=<上記の内容をここに記載>
```

このコマンドの実行には管理者権限は今のところつけていません。 希望があれば実装の検討します。



## (補足)キャッシュの対象範囲について 

ここではcacheレベルが Lv1、Lv2の場合の書き出し対象について説明します. これ以降、Lv1でのcacheを Lv1.cache、Lv2でのcacheを Lv2.cache と書き表します.

### Lv1.cacheについて

このキャッシュには、trakcerの管理基準ページ以下に存在する、各ページのparse(解析)結果を格納します.

キャッシュに書き出す対象は、list表示の対象となっている該当項目とデフォルト項目と呼ばれるもののみです。 **原則一覧に表示しない対象はLv1.cacheの対象範囲外となると考えてください**。 (例外：[(HOWTO) filter機能と連携させるための設置方法](http://10.211.55.3/trunk/contents/twilight-breeze/index.php?Lab%2Ftracker_plus.inc.php%2F%E3%82%AD%E3%83%A3%E3%83%83%E3%82%B7%E3%83%A5%E6%A9%9F%E8%83%BD%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#x2eb2ac2))

また参照しているconfigページの内容が更新された場合には、保持していたキャッシュは無効とし、作成し直します。

なおLv1.cacheの管理単位は以下の3つの情報が合致したものになります。 つまりこの3つの情報が同じtracker_listは、同じLv1.cacheを共有します。

- ベースページ名
- configページ名
- list名



### Lv2.cacheについて

このキャッシュには、一覧表示のためのHTMLコードに変換した内容を格納します。 キャッシュした内容と、読み取り時の内容が 100% 合致した場合には、 HTMLコードの作成をせずに、cacheファイルに保存しておいたHTMLコードを提供します。 このcacheは、Lv1.cacheが一部でも無効になり次第削除しています。

Lv2.cacheの管理単位は以下の4つになります。

- trackerの管理基準ページ
- configページ名
- list名
- filter名



### (HOWTO) filter機能と連携させるための設置方法

filter機能を利用して条件を絞り込んだ一覧として表示させる場合、 すでに絞込み項目の値は既知のため、表示項目数を減らして見やすくするためにも わざわざ一覧項目としない場合があると思います。

しかし、cache機能の仕様は、一覧表示に使用しない項目をcacheしないので、 絞込み条件に利用する項目が一覧表示の設定(list設定)内に存在しないと、 cacheからデータを読み出し時に、filter条件として利用する値が空なので、 条件合致のロジックが期待通りに動きません。

そこで、一覧表示の表示項目としたくはないが、 filteringで利用するため、cacheに取り込ませたい項目が存在する場合は、 以下の例のように、一覧表示の設定(list設定)内のコメントの中に、 該当の項目のタイトル部分をコメント内に記述してください。

```
//|~[priority]|
|~[summary]|~[status]|...|~[enddate]|h
|[,status][[[summary]>[_page]]]|[status]|...|[enddate,status]|
```

この例では、[prioirty]を使ってfilteringした一覧を表示します。 一覧の表示項目の中には、[priority]は存在しませんが、 コメント内に記載されている [priority] はcache内に取り込む項目として判断します。

### cacheロジックの概要

処理内容の質問を受けたので、サマリーとしてこちらにも残しておきます。

~~~
一覧表示の処理概要

plugin_tracker_list_convert() {
    plugin_tracker_getlist() {
        config読み出し.
        filter情報取得.
        new Tracker_list() { // tracker_listの生成
            Tracker_list::get_cache_rows() // cacheからページの列挙と取り込み. (*1)
            Tracker_list::add() // ページデータの取り込み (*2)
            Tracker_list::put_cache_rows() // 取得済みのlistをLv1.cacheへ書き込み(*3)
        }
        if ( filterの指定がある場合 ) 一覧のフィルタリング
        Tracker_list::sort() 並べ替え
        Tracker_list::to_String() { // 一覧表示
            if ( listの対象が0件の場合 ) 表示しないで終了
            Tracker_list::get_cache_cnvrt() // Lv.2 cache の取得
            if ( Lv2.cacheが有効な場合 ) Lv2.cacheを取り込みHTMLを出力して終了.
            // 以下 Lv2.cacheが無効な場合
            listの情報から一覧を作成
            convert_html() wiki表記 -->  HTML表記へparseを行う
            Lv2.cache を書き出す
            HTML表記となった結果を出力して終了
         }
    }
}

*1)
Lv.1 cacheからparse済みデータを読み取り、listに格納する. 
Lv.1 cache作成時刻とpage更新時刻を比較し、Lv.1 cacheデータの方が古ければ取り込まない.
*2)
cacheから取り込まなかったページデータを取り込む.
この対象は、Lv.1 cacheの方が古い または Lv.1 cache作成後に作成されたページ
*3)
更新または追加がなければ更新はしない.
~~~



### 機能制限(仕様)

ひとつのページにcache機能の指定が異なるtracker_plus_listを用いた場合は、指定した通りに動きません。

設置順に処理していくので、以下のように指定すると初めに作成したcacheが消されてしまいます。
（順序を逆にすれば、削除したはずのcacheが作成されてしまいます)

(cacheが消されてしまう場合)

1. \#tracker_list(cacheレベル > 0)
2. \#tracker_list(cacheレベル = 0)

キャッシュレベルを指定しなかった場合（**つまりLv.0**）は Lv1,Lv2のキャッシュを消す処理を行うからです。

’’’