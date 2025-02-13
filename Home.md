# p5.jsのガイド

## 導入

HTMLファイルにp5.jsを読み込む。

p5.jsをダウンロードするか、CDNを利用して使う。

ダウンロード先:https://p5js.org/download/

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://cdn.jsdelivr.net/npm/p5@1.11.2/lib/p5.min.js"></script>
  <title>p5.jsの練習</title>
</head>
<body>
  <script src="./sketch.js"></script>
</body>
</html>
```

## 最初のコード

```javascript
function setup() {
    createCanvas(400, 400);
}

function draw() {
    background(220);
}
```

このコードは、400ピクセル×400ピクセルのキャンバス要素を作成し、背景色をグレーに設定します。



- 参考:[Setting Up Your Environment](https://p5js.org/tutorials/setting-up-your-environment/)