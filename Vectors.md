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
  mouse.sub(center);  // mouse - center
  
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
let mover;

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

## 加速度

### 一定の加速度

```javascript
class Mover{
  // コンストラクタ
  constructor(){
    // 初期位置
    this.position = createVector(width / 2, height / 2);
    // 初速度
    this.velocity = createVector();
    // 加速度
    this.acceleration = createVector(-0.001, 0.01);
    this.topSpeed = 10;
  }

  // 位置を更新する
  update(){
    // 位置は速度によって変化する
    // console.log(`${this.acceleration.x}, ${this.acceleration.y}`);
    this.velocity.add(this.acceleration);
    // ベクトルの大きさに上限を設ける
    this.velocity.limit(this.topSpeed);
    this.position.add(this.velocity);
    // console.log(`${this.velocity.x}, ${this.velocity.y}, ${sqrt(this.velocity.x*this.velocity.x + this.velocity.y * this.velocity.y)}`);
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

### ランダムな加速度

update()内で加速度の値をランダムに設定する。

オブジェクトはアニメーションのフレーム毎に異なる加速度ベクトルを取得する。

```javascript
class Mover{
  // コンストラクタ
  constructor(){
    this.position = createVector(width / 2, height / 2);  // 初期位置
    this.velocity = createVector();                       // 初速度
    this.acceleration = createVector();                   // 加速度
    this.topSpeed = 5;
  }

  // 位置を更新する
  update(){
    // random2D():ランダムな方向を指す単位ベクトルを返す
    this.acceleration = p5.Vector.random2D();
    this.acceleration.mult(random(2));

    this.velocity.add(this.acceleration);
    this.velocity.limit(this.topSpeed);
    this.position.add(this.velocity);
    // console.log(`${this.velocity.x}, ${this.velocity.y}, ${sqrt(this.velocity.x*this.velocity.x + this.velocity.y * this.velocity.y)}`);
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

### Interactive Motion：マウスに向かって加速する
オブジェクトをマウスに向かわせる手順

1. オブジェクトからマウス（ターゲット位置）を指すベクトルを計算する
1. そのベクトルを正規化する
1. ベクトルを適切な値にスケールする
1. そのベクトルを加速度に割り当てる

※checkEdges()メソッドは使わないので、削除する。

```javascript
/* sketch.js */
let mover;

function setup(){
  createCanvas(640, 240);
  mover = new Mover();
}

function draw(){
  background(200);

  mover.update();
  // mover.checkEdges();
  mover.show();
}
```

```javascript
/* mover.js */
class Mover{
  // コンストラクタ
  constructor(){
    this.position = createVector(width / 2, height / 2);  // 初期位置
    this.velocity = createVector();                       // 初速度
    this.acceleration = createVector();                   // 加速度
    this.topSpeed = 5;
  }

  // 位置を更新する
  update(){
    // マウス座標を取得する
    let mouse = createVector(mouseX, mouseY);
    // ベクトルの方向を求める
    let dir = p5.Vector.sub(mouse, this.position);
    // 正規化する
    dir.normalize();
    // スケールする
    dir.mult(0.2);
    // 正規化とスケールを一緒に行うメソッド
    // dir.setMag(0.2);

    // 加速度を設定する
    this.acceleration = dir;

    this.velocity.add(this.acceleration);
    this.velocity.limit(this.topSpeed);
    this.position.add(this.velocity);
    // console.log(`${this.velocity.x}, ${this.velocity.y}, ${sqrt(this.velocity.x*this.velocity.x + this.velocity.y * this.velocity.y)}`);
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

## 静的メソッドと非静的メソッド

非静的メソッドの場合。

```javascript
function setup() {
  createCanvas(400, 400);
  
  let v = createVector(0, 0);
  let u = createVector(4, 5);
  let w = v.add(u);
  console.log(`${v.x}, ${v.y}`);
  console.log(`${w.x}, ${w.y}`);
}

function draw() {
  background(220);
}
```

変数vが上書きされる。

```
v.x:4, v.y:5
w.x:4, w.y:5
```


静的メソッドの場合。

```javascript
function setup() {
  createCanvas(400, 400);
  
  let v = createVector(0, 0);
  let u = createVector(4, 5);
  // let w = v.add(u);
  let w = p5.Vector.add(v, u);
  console.log(`v.x:${v.x}, v.y:${v.y}`);
  console.log(`w.x:${w.x}, w.y:${w.y}`);
}

function draw() {
  background(220);
}
```

変数vが上書きされない。

```
v.x:0, v.y:0 
w.x:4, w.y:5 
```

## メモ

- |v|：絶対値や複素数の大きさ
- ||v||：ベクトルの大きさ