## 跳ね返るボール

```javascript
let x = 100;
let y = 100;
let xspeed = 2.5;
let yspeed = 2;

function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(220);
  
  // ボールを移動させる
  x += xspeed;
  y += yspeed;
  
  // ボールを跳ね返らせる
  if(x > width || x < 0){
     xspeed *= -1;
  }
  if(y > height || y < 0){
     yspeed *= -1;
  }
  
  // 円の描画
  stroke(0);
  fill(127);
  strokeWeight(2);
  circle(x, y, 40);
}
```

## 跳ね返るボール：ベクトル版

```javascript
let position;
let velocity;

function setup() {
  createCanvas(640, 240);
  position = createVector(100, 100);
  velocity = createVector(2.5, 2);
}

function draw() {
  background(220);
  
  // ボールを移動させる
  position.add(velocity);
  
  // ボールを跳ね返らせる
  if(position.x > width || position.x < 0){
     velocity.x *= -1;
  }
  if(position.y > height || position.y < 0){
     velocity.y *= -1;
  }
  
  // 円の描画
  stroke(0);
  fill(127);
  strokeWeight(2);
  circle(position.x, position.y, 40);
}
```

## ベクトルの減算

```javascript
function setup() {
  createCanvas(640, 240);
}

function draw() {
  background(255);
  
  let mouse = createVector(mouseX, mouseY);
  let center = createVector(width/ 2, height / 2);
  
  strokeWeight(4);
  stroke(200);
  line(0, 0, mouse.x, mouse.y);
  line(0, 0, center.x, center.y);
  
  // ベクトル減算
  // マウスの値を更新する
  mouse.sub(center);
  
  stroke(0);
  translate(width / 2, height / 2);
  line(0, 0, mouse.x, mouse.y);
}
```

## ベクトルの乗算と除算

```javascript
function setup() {
  createCanvas(640, 240);
}

function draw() {
  background(255);
  
  let mouse = createVector(mouseX, mouseY);
  let center = createVector(width/ 2, height / 2);
  mouse.sub(center);
  
  translate(width / 2, height / 2);
  strokeWeight(2);
  stroke(200);
  line(0, 0, mouse.x, mouse.y);
  
  // 元のサイズの半分のベクトル
  // mouse.mult(0.5);
  mouse.div(2);
  
  stroke(0);
  strokeWeight(4);
  line(0, 0, mouse.x, mouse.y);  
}
```

## ベクトルの大きさ

ベクトルの成分が負であっても、ベクトルの大きさは常に正である。

```javascript
function setup() {
  createCanvas(640, 240);
}

function draw() {
  background(200);
  
  let mouse = createVector(mouseX, mouseY);
  let center = createVector(width / 2, height / 2);
  mouse.sub(center);
  
  // 画面中央からマウスまでを線で描画する
  push();
  translate(width / 2, height / 2);
  line(0, 0, mouse.x, mouse.y);
  pop();
  
  // ベクトルの大きさを表すバーを描画する
  const m = mouse.mag();
  fill(0);
  rect(10, 10, m, 10);
}
```

## ベクトルの正規化

```javascript
function setup() {
  createCanvas(640, 240);
}

function draw() {
  background(200);
  
  let mouse = createVector(mouseX, mouseY);
  let center = createVector(width/ 2, height / 2);
  mouse.sub(center);
  
  translate(width / 2, height / 2);  
  stroke(0);
  strokeWeight(2);
  line(0, 0, mouse.x, mouse.y);
  
  // ベクトルの正規化
  mouse.normalize();
  // ベクトルを50倍する
  mouse.mult(50);
  stroke(0);
  strokeWeight(8);
  line(0, 0, mouse.x, mouse.y);
}
```

## ベクトルを使用したモーション

Moverクラスを作成する。

作成するファイル。

- index.html
- sketch.js
- mover.js

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://cdn.jsdelivr.net/npm/p5@1.11.2/lib/p5.min.js"></script>
  <title>Motion with Vectors</title>
</head>
<body>
  <script src="./mover.js"></script>
  <script src="./sketch.js"></script>
</body>
</html>
```

```javascript
function setup(){
  createCanvas(640, 240);
  mover = new Mover();
}

function draw(){
  background(200);

  mover.update();
  mover.checkEdges();
  mover.show();
}
```

```javascript
class Mover{
  // コンストラクタ
  constructor(){
    this.position = createVector(random(width), random(height));
    this.velocity = createVector(random(-2, 2), random(-2, 2));
  }

  // 位置を更新する
  update(){
    // 位置は速度によって変化する
    this.position.add(this.velocity);
  }

  // オブジェクトがキャンバスの端に来たときの処理
  checkEdges(){
    if(this.position.x > width){
      this.position.x = 0
    }else if(this.position.x < 0){
      this.position.x = width;
    }
    if(this.position.y > height){
      this.position.y = 0
    }else if(this.position.y < 0){
      this.position.y = height;
    }
  }

  // オブジェクトを描画する
  show(){
    stroke(0);
    strokeWeight(2);
    fill(127);
    circle(this.position.x, this.position.y, 40);
  }
}
```

## Acceleration

```javascript
```

### 一定の加速度

```javascript
```

### 速度と一定の加速度

```javascript
```

### ランダムな加速度

```javascript
```

## Static MethodsとNonstatic Methods

```javascript
```

## Interactive Motion

```javascript
```

## Accelerating Toward the Mouse

```javascript
```