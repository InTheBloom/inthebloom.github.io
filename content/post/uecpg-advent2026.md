---
title: コッホ雪片 in JavaScript
# description: 

date: 2026-12-06
# lastmod: yyyy-mm-dd
# hidedate: true

# ogimage: https://hoge/fuga/piyo.img

tags:
  - UECPG Advent Calendar
  - JavaScript
archives:
  - 2026
  - 2026-12
# sample
# - yyyy
# - yyyy-mm

# math: true
# toc: false
# build: {list: never}
---

## はじめに
[電通大プログラミング教室 Advent Calendar 2026](https://adventar.org/calendars/13060)の8日目です。
昨日作ろうと思っていたんだけど、あまりの疲れに気絶していました。
今日は5時50分に起きたので間に合うやろの精神で作りました。
<div style="overflow: scroll;">
    <iframe src="https://adventar.org/calendars/13060/embed" width="620" height="362" frameborder="0" loading="lazy"></iframe>
</div>

## コッホ曲線
コッホ曲線という図形があります。数学Ⅲをやったことある方なら見かけたことあるかもしれません。

詳しいことは[wikipedia](https://ja.wikipedia.org/wiki/%E3%82%B3%E3%83%83%E3%83%9B%E6%9B%B2%E7%B7%9A)を見てほしいのですが、スウェーデンの数学者ヘルゲ・フォン・コッホにより考案されたフラクタルと呼ばれる図形の一つになります。
「フラクタル」というのも専門用語であり、（[wikipedia](https://ja.wikipedia.org/wiki/%E3%83%95%E3%83%A9%E3%82%AF%E3%82%BF%E3%83%AB)参照）その意味は自己相似性を持つというものです。
すなわち、自分が自分を含むような不思議な図形です。
コッホ曲線は有限な面積にそのすべてを描くことができるのにもかかわらず、一筆書きをしようとすると終わらない（外周の長さが無限大に発散している）という性質を持っており、チクチクしていて面白いです。

## 本題
今回は単にJavaScriptでコッホ雪片というコッホ曲線の亜種を描画してみたという内容です。

というわけで、作りました。[https://github.com/InTheBloom/koch\_snowflake](https://github.com/InTheBloom/koch_snowflake)

GitHub Pagesに公開してあるため、ブラウザから手元で実行することもできます。
[https://inthebloom.github.io/koch\_snowflake/](https://inthebloom.github.io/koch_snowflake/)

再帰数というものを上げるとより細かい描画になります。なお、「コッホ雪片」と呼ばれるのは再帰数が無限大のときの図形なので、正確にはコッホ雪片に向かう列とでもいうべきなのでしょうか？

再帰数2です。

![再帰数2](/images/uecpg-advent2026/level2.png)

再帰数5です。

![再帰数5](/images/uecpg-advent2026/level5.png)

折角なのでプログラムは（どうしてもわからなかったバグ1つを見つけること以外は）生成AI freeで作成しました。簡単なコードなので1時間ちょいくらいで作成することができました。ある程度手慣れた言語で簡単なものを書くというのもなかなか乙といったところでしょう。
しかし久しぶりにGUIが伴うプログラムを書きましたが、やはりGUIは煩雑、、ちゃんといろいろやろうとすると面倒だよなぁって思いました。クラスベースの言語が生まれたのにはわけがあるんだと改めて感じました。

以前再帰図形の描画はどのようにするべきなのだろうかと考えていて、始点を持つ再帰関数みたいなのを使うと良いのかなぁとぼんやり考えていました。今回はそういった思考に対するアンサーにもなっています。やはりフラクタル図形の描画には再帰が寛容で、始点とその他の情報（今回は偏角）を持って、描画が終わった座標を返却すると良い感じになることがわかりました。

浮動小数点数で座標管理を行う都合上誤差が気になっていましたが、指数的に小さくなっていく誤差は特に気にしなくてよいこともわかりました。こういうのは頭で理解するよりも実際体験した方が経験値になるかなと思います。

あともう一つ学びとして、今までDOMContentLoadedイベントを捕捉してから`main`を発火させていたのですが、グローバルスコープでcanvas elementを捕まえることが出来なくてもやもやしていました。
しかしこれは単に`<script src=src.js defer></script>`を用いることで解決できるみたいです。HTMLと密に結合したJavaScriptならではの難しさだなぁと思いました。
それと、いい加減canvas APIの使い方の自分用サンプル集みたいなのを作りたいです。毎回わからなくなる...

## おわりに
もう12月って怖いですね。今年は人生を無駄に消費しましたが、来年はマトモ人間になりたいです。
参加者の皆さん、残りの記事も楽しみにしていますのでよろしくね。

ちなみに僕はQiitaの方でもアドベントカレンダー参加してたりします。D言語に興味がある人は見に来てね。
[Qiitaマイページ](https://qiita.com/InTheBloom)
