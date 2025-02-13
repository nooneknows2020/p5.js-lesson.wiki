# p5.js入門

## 導入

p5.jsをダウンロードするかCDNを利用して、HTMLファイルに読み込む。

ダウンロード先:https://p5js.org/download/

作成するファイル
- index.html
- sketch.js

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

このコードは、400ピクセル×400ピクセルのキャンバス要素を作成し、背景色をグレーに設定する。

## キャンバスに図形を描画する

```javascript
function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(220);
  //circle in the center with a width of 100
  circle(200,200,100);
}
```

円を描画する。

## インタラクティブな処理

- mouseIsPressed:マウスが押されているかどうか
- mouseX:マウスのx座標を参照
- mouseY:マウスのy座標を参照

```javascript
function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(220);
  //when mouse button is pressed, circles turn black
  if (mouseIsPressed) {
    fill(0);
  } else {
    fill(255);
  }

  //white circles drawn at mouse position
  circle(mouseX, mouseY, 100);
}
```

マウスの動きに合わせて、円が描画される。マウスが押されている時は、塗りの色を黒にする。マウスが押されていない時は、塗りの色を白にする。

- 参考:[Setting Up Your Environment](https://p5js.org/tutorials/setting-up-your-environment/)