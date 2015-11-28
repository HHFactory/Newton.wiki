## NewtonシステムWiki
適当に書くのでいい感じに修正してね

### 使用システムverなど
-サーバサイド  
1. JDK1.8  
2. ライブラリ管理ツール Gradle  
3. フレームワーク spring boot  
4. MySQL 5.6.21 
5. Elasticsearch 1.7.2(バージョン2が最新だが、springbootとうまく連携できないので安定してる1.7.2を使用）  
6. ElasticsearchJDBC 1.7.2.1(MySQLとの接続に必要。elasticsearchとのバージョンをしっかり合わせる必要あり）  

-フロントサイド
各ライブラリは全てCDN経由で使用(index.htmlに記載）してるのでメインどころのみ記載  
1. angularJS 1.3.13 (バージョンによって記法がかなり異なる。日本語ドキュメントが多い1.3を一旦使う）  
2. jQuery 1.11.1   
3. bootstrap 3.3.5  
4. UIbootstrap 0.14.2(angularjs用に使いやすくしたbootstrap)  

### 参考URL
-angularJS　入門編    　　
1. [ドットインストール](http://dotinstall.com/lessons/todo_angularjs/8301)  
2. [初心者のためのangularJS](http://designup.jp/angularjs-getstarted-337/)  
3. [初めてのspringbootをangularJSで](http://masatoshitada.hatenadiary.jp/entry/2014/12/20/164258)　　

-javascriptのモダンな書き方   
1. [基本編](http://divide-et-impera.org/archives/1921)    　　　　　　　　　
2. [モダン型](http://qiita.com/kaiinui/items/22a75d2adc56a40da7b7)   　　　　　　