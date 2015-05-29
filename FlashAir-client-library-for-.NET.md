WiFi対応のSDメモリカードである [TOSHIBA FlashAir(TM)](http://www.toshiba.co.jp/p-media/flashair/) のAPIに接続するための.NET版クラスライブラリです。

FlashAirのAPIの詳細はTOSHIBAの[開発者サイト](https://flashair-developers.com/ja/)で公開されています。各APIの仕様を尊重しつつ、.NET的にデータを取扱い安いようにメソッドの名前、パラメーターなどを再構成しています。

.NET Portable ライブラリの形式でまとめてあるので、一般の.NETアプリケーションをはじめ、Windows Storeアプリ、Windows Phone、ASP.NETウェブアプリなど幅広い用途に使用できます。

ライブラリの設計ポリシーとして、メソッドやプロパティの名称は、オリジナルのAPIを尊重しつつ英語としてわかりやすいものに置き換える。時刻情報やフラグは DateTime、 Enum などに、バイナリ（ファイル）の転送には System.IO.Streamを使うなど、.NETネイティブなオブジェクト表現に置き換えしています。