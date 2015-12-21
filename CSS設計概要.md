まずはこれを読め  
[CSS設計の教科書](http://www.amazon.co.jp/dp/4844336355)  
### CSSの基礎  
まずはCSSがあたる理屈を把握  
[カスケーディングと詳細度](http://pepabo.github.io/css/specificity/)   
[詳細度チェックテスト](http://qiita.com/izumin5210/items/8ae78cb4f4bd325bccb4)  

用語の補足（詳細度の高い順）  
1.!important(プロパティの値の後ろに半角スペースに続けて記述すると、最も優先されるルールとなる呪文）  
例:.button{color:red !important;}  

2.インライン記述(HTMLのstyle属性で記述する）  
<button style="color:red">保存する</button>  

3.IDセレクタ(#をつけて宣言するセレクタ。同一HTML内で同じIDセレクタは一度しか使用できない）  
`#primary{color:red;}  `

4.クラスセレクタ（「.」をつけて宣言するセレクタ。同一HTML内で何度でも使用出来る）  
.button{color:red;}  

5.要素セレクタ（`<button>`や`<table>`など、HTMLでタグとして存在するもの）  
.buttonとbuttonは別物。HTMLの構造に依存する  

詳細度の点数計算は下記ページで確認できる  
[CSS詳細度計算](http://specificity.keegan.st/)  

[その他参考](http://www.slideshare.net/horiguchiseito/master-architecture-forcss)  

***
### レイヤーCSSの基本
[MCSS](http://operatino.github.io/MCSS/ja/)に代表されるように、最近のCSS設計ではレイヤー概念の導入が前提。  
各レイヤーの役割分担は設計方針で多少異なるが、ほぼ下記の通り。  
1.Foundationレイヤー  
アプリ全体に影響するスタイルを担うレイヤー。reset.cssやnormalize.cssなどの各ブラウザ依存スタイルのリセットや、フォントなどを設定する。  
まず初めに読み込まれるレイヤー。  
2. Baseレイヤー  



### NewtonのCSS設計方針  
同一詳細度かつHTMLの構造に依存しないようクラスセレクタを使用。ナビゲーションバーなど、ページ内で1つしか現れないものについてはIDセレクタを使用する。　　
それ以外のセレクタは基本的に使用不可とする。　　


[FLOCSS](https://github.com/hiloki/flocss)  
命名規則などは上記をベース概念とする。  
細かいところは別途・・・   

Sassを使ってみよう!      　　
[Sassってなに](http://liginc.co.jp/web/html-css/css/56599)  
[Sassのスライド](http://webnaut.jp/markup/663.html)  





  