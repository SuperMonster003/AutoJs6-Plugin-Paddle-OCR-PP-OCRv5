Paddle OCR (PP-OCRv5) は, AutoJs6 のスクリプトのために画面や画像内の文字を認識します. 認識は端末上で完全にオフラインで行われます. 文字だけを取得することも, 各テキストの信頼度と位置も合わせて取得することもでき, 画面上の文字を探したり画像の内容を読み取ったりするのに使えます.

### はじめに

1. AutoJs6 のプラグインセンターでこのプラグインが有効になっていることを確認します.
2. スクリプトで `ocr.paddle()` を呼び出すと現在の画面を認識し, `ocr.paddle("画像のパス")` を呼び出すと画像ファイルを認識します. 例は下記を参照してください.

### スクリプトでの使い方

現在の画面上の文字を認識し, 文字列の配列を返します (初回実行時にスクリーンキャプチャの権限を求めます):

```js
let texts = ocr.paddle();
console.log(texts);
```

画像ファイル内の文字を認識します:

```js
let texts = ocr.paddle("./test.png");
console.log(texts);
```

信頼度と位置も必要な場合は `detect` を使います. 各結果には文字, 信頼度, 矩形範囲が含まれます:

```js
let results = ocr.paddle.detect("./test.png");
results
    .filter((o) => o.confidence >= 0.8)
    .forEach((o) => console.log(o.text, o.bounds));
```

- このプラグインには複数のバリアントがあります: Mobile (既定), Server (高精度), および English, Korean, Latin, Thai, Greek, Arabic などの多言語バリアント. 韓国語, タイ語, アラビア語などの文字を認識するには, 対応するバリアントをインストールしてください.
- 複数の Paddle OCR プラグインがインストールされている場合, 既定で使うプラグインはこのプラグインの設定画面の "バリアント優先度" で調整できます. 呼び出し時に指定することもできます. 例: `ocr.paddle("./test.png", { variant: "v5", profile: "server" })`.

### 動作要件

- Android 8.0 以降, AutoJs6 6.8.0 以降.
- 画面を認識するには, AutoJs6 にスクリーンキャプチャを許可する必要があります.

認識範囲の指定や結果の絞り込みなど, その他の使い方は AutoJs6 ドキュメントの [Optical Character Recognition (OCR)](https://supermonster003.github.io/AutoJs6-Documentation/#/ocr) の章を参照してください.
