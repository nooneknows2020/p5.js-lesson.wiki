## 準備

作成するファイルと最初のコードは以下の通り。

- index.html
- style.css
- sketch.js

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://cdn.jsdelivr.net/npm/p5@1.11.2/lib/p5.min.js"></script>
  <!-- <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.8.0/addons/p5.sound.min.js"></script> -->
  <link rel="stylesheet" type="text/css" href="style.css">
  <title>p5.jsの練習</title>
</head>
<body>
  <script src="./sketch.js"></script>
</body>
</html>
```

```css
html, body {
  display: flex;
  justify-content: center;
}
canvas {
  display: block;
}
```

```javascript
let winWidth = 400;
let winHeight = 300;

function setup() {
  // Create the canvas (adjust width and height as needed)
  let canvas = createCanvas(winWidth, winHeight);
}
function draw() {
  background(51);
}
```

## div要素の追加

```javascript
```

## p5.Elementsをそれぞれのコンテナに追加する

```javascript
```

## スタイルの設定

見た目を調整する。

```javascript
```

## テキストスタイルの設定

```javascript
```

参考:https://p5js.org/tutorials/creating-styling-html/