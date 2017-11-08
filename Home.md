# ソーシャルアプリの作り方 第一回 - Mixi アプリ

このシリーズでは簡単に始めてしまおうをコンセプトに、ソーシャルアプリの作り方を三回にわたって紹介していこうと思います。

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/52807817@N00/4440363107/" title="Social Application Map"><img src="https://farm3.staticflickr.com/2716/4440363107_5f1f674e88.jpg" width="500" height="375" alt="Social Application Map"></a>

まずは第一回として Mixi アプリを作ってみます。 Mixi アプリに限らず、ソーシャルアプリは基本 JavaScript もしくは Flash で作成しますが、一から作るとなると面倒ですよね。しかし良く考えてみるとブラウザと連携が可能なプラットフォーム、つまりプラットフォームから JavaScript にアクセス出来る仕組みさえあれば、開発は JavaScript に限らず行うことができます。最近では 3D プラットフォーム なども存在します。

今回はちょうど手元にあった、いにしえの Java Applet のプログラムを移植してみます。ブラウザで動く Java には LiveConnect というブラウザとの連携 API が存在します。すべてのブラウザに載っているわけではないのですが Firefox 3.6, Safari 4 等は対応していますのでまあ良しとしましょう。 Mixi アプリはダウンロード元が Mixi のホストになります。Java Applet は自前でホスティングしています。Java Applet はクロスドメイン制約があるため直接 Mixi ホストの OpenSocial API にアクセスすることはできません。よって LiveConnect を使用して JavaScript の関数をを呼ぶことになります。

Java Applet から JavaScript 関数を呼ぶ (ハイスコア)

```java
    JSObject window = JSObject.getWindow(applet);
    window.call("setScore", 1000);
```

JavaScript 側 (外部 API)

```javascript
    function setScore(score) {
      var params = {};
      params[gadgets.io.RequestParameters.AUTHORIZATION] =
          gadgets.io.AuthorizationType.SIGNED;
      gadgets.io.makeRequest(url + "/" + score, setScoreCallback, params);
    }
```

JavaScript 側で OpenSocial API や外部 API 呼出しを行ってあげれば Applet で OpenSocial API を制御できます。 また JavaScript 側の API 呼び出しは非同期が基本ですので、 Java 側にあとで値を設定する場面が出てきます。

JavaScript から Java メソッドを呼ぶ

```javascript
document.applets["appletName"].java_method(args)
```

出来上がりはこんな感じ、

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/52807817@N00/4440262865/" title="Mixi Lode Runner"><img src="https://farm5.staticflickr.com/4026/4440262865_91e206a859_o.gif" width="395" height="445" alt="Mixi Lode Runner"></a>

ゲームオーバーになると自分のスコアが外部 API 呼び出しで登録され、ハイスコアランキングが更新されるようになっています。 版権モノなので残念ながら Mixi では一般公開はしていません。

Java Applet で Mixi アプリの[ソース](https://github.com/umjammer/vavi-apps-gae03/)

### まとめ

Java Applet で Mixi アプリができました。あなたの PC の中でホコリを被っている Applet や、ここで紹介している方法 で iAppli なども Mixi アプリにすることが可能になりますよ！もちろん Flash や JavaScript のゲームですともっと簡単に移植できますね！みなさんが持っていて使わなくなったゲームを再び日の当たる場所に出してあげませんか？