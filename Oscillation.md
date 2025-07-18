## 角度：angle

バトン回しの例。

```javascript
let angle = 0;

function setup() {
  createCanvas(640, 240);
}

function draw() {
  background(220);
  
  fill(127);
  stroke(0);
  translate(width/2, height/2);
  // 回転
  rotate(angle);
  // 線の描画
  line(-50, 0, 50, 0);
  // 円の描画
  stroke(0);
  strokeWeight(2);
  fill(127);
  circle(50, 0, 16);
  circle(-50, 0, 16);
  // 角度の値の更新
  angle += 0.1;
}
```

## 角速度と角加速度の導入

バトン回しの例。

```javascript
let angle = 0;
let angleVelocity = 0;
let angleAcceleration = 0.0001;

function setup() {
  createCanvas(640, 240);
}

function draw() {
  background(220);
  
  fill(127);
  stroke(0);
  translate(width/2, height/2);
  // 回転
  rotate(angle);
  // 線の描画
  line(-50, 0, 50, 0);
  // 円の描画
  stroke(0);
  strokeWeight(2);
  fill(127);
  circle(50, 0, 16);
  circle(-50, 0, 16);
  // 角度の値の更新
  angleVelocity += angleAcceleration;
  angle += angleVelocity;
}
```

## Moverクラスに回転運動を組み込む

moverクラスに角度、角速度、角加速度を追加する。

```javascript
/* mover.js */
class Mover{
  constructor(x, y, mass){
    this.mass = mass;
    this.radius = this.mass * 8;
    this.position = createVector(x, y);
    this.velocity = createVector(random(-1, 1), random(-1, 1));
    this.acceleration = createVector(0, 0);
    this.angle = 0;
    this.angleVelocity = 0;
    this.angleAcceleration = 0;
  }
  
  // 力をmoverオブジェクトに適用する
  applyForce(force){
    let f = p5.Vector.div(force, this.mass);
    this.acceleration.add(f);
  }
  
  // 座標を更新する
  update(){
    this.velocity.add(this.acceleration);
    this.position.add(this.velocity);
    // 角度を計算する
    this.angleAcceleration = this.acceleration.x / 10;
    this.angleVelocity += this.angleAcceleration;
    this.angleVelocity = constrain(this.angleVelocity ,-0.1, 0.1);
    this.angle += this.angleVelocity;
    this.acceleration.mult(0);
  }
  
  // moverオブジェクトを描画する
  show(){
    stroke(0);
    strokeWeight(2);
    fill(127, 127);
    push();
    translate(this.position.x, this.position.y);
    rotate(this.angle);
    circle(0, 0, this.radius * 2);
    line(0, 0, this.radius, 0);    
    pop();
  }
}
```

```javascript
/* attractor.js */
class Attractor{
  constructor(){
    this.position = createVector(width/2, height/2);
    this.mass = 20;
    this.G = 1;  // 万有引力定数
  }
  
  // 引力を計算する
  attract(mover){
    // 力の向き
    let force = p5.Vector.sub(this.position, mover.position);
    let distance = force.mag();
    // 距離の範囲を制限する
    distance = constrain(distance, 5, 25);
    // 力の大きさ
    let strength = (this.G * this.mass * mover.mass) / (distance * distance);
    force.setMag(strength);
    return force;
  }
  
  show(){
    strokeWeight(4);
    stroke(0);
    fill(175, 200);
    circle(this.position.x, this.position.y, this.mass * 2);
  }
}
```

```javascript
/* sketch.js */
let movers = [];
let attractor;

function setup() {
  createCanvas(640, 240);
  for(let i = 0; i < 20; i++){
    movers[i] = new Mover(random(width), random(height), random(0.1, 2));
  }
  attractor = new Attractor();
}

function draw() {
  background(220);
  
  for(let i = 0; i < movers.length; i++){
    // 引力
    let force = attractor.attract(movers[i]);
    movers[i].applyForce(force);  
    movers[i].update();
    movers[i].show();
  }  
  attractor.show();
}
```

## 三角法

moverオブジェクトがマウスに向かって加速する場合を考える。

### 移動方向の指示：円の場合

円の方向を気にしない場合。

```javascript
/* mover.js */
class Mover{
  constructor(){
    this.position = createVector(width / 2, height / 2);
    this.velocity = createVector();
    this.acceleration = createVector();
    this.topspeed = 5;
  }
  
  // 座標を更新する
  update(){
    let mouse = createVector(mouseX, mouseY);  // マウス座標
    let dir = p5.Vector.sub(mouse, this.position);
    dir.normalize();  // 正規化
    dir.mult(0.2);  // スカラ倍
    // dir.setMag(0.2);  // 正規化 + スカラ倍
    this.acceleration = dir;
    
    this.velocity.add(this.acceleration);
    this.velocity.limit(this.topspeed);
    this.position.add(this.velocity);
  }
  
  // moverオブジェクトを描画する
  show(){
    stroke(0);
    strokeWeight(2);
    fill(127);
    circle(this.position.x, this.position.y, 48);
  }
}
```

```javascript
/* sketch.js */
let mover;

function setup() {
  createCanvas(640, 240);
  mover = new Mover();
}

function draw() {
  background(220);
  mover.update();
  mover.show();
}
```

### 移動方向の指示：四角形の場合

atan2()または、heading()を使う。atan()は、ベクトルの向き（+/-）を考慮していない。

```javascript
/* mover.js */
class Mover{
  constructor(){
    this.position = createVector(width / 2, height / 2);
    this.velocity = createVector(0, 0);
    this.acceleration = createVector(0, 0);
    this.topspeed = 4;
  }
  
  // 座標を更新する
  update(){
    let mouse = createVector(mouseX, mouseY);
    let dir = p5.Vector.sub(mouse, this.position);
    dir.normalize();  // 正規化
    dir.mult(0.5);  // スカラ倍
    // dir.setMag(0.2);  // 正規化 + スカラ倍
    this.acceleration = dir;
    
    this.velocity.add(this.acceleration);
    this.velocity.limit(this.topspeed);
    this.position.add(this.velocity);
  }
  
  // moverオブジェクトを描画する
  show(){
    // 移動方向の角度
    // let angle = atan2(this.velocity.y, this.velocity.x);
    let angle = this.velocity.heading();
    
    stroke(0);
    strokeWeight(2);
    fill(127);
    push();
    rectMode(CENTER);
    translate(this.position.x, this.position.y);
    rotate(angle);
    rect(0, 0, 30, 10);
    pop();
  }
  
  // moverオブジェクトが端からはみ出たときの処理
  checkEdges(){
    if(this.position.x > width){
      this.position.x = 0;
    }else if(this.position.x < 0){
      this.position.x = width;
    }
    if(this.position.y > height){
      this.position.y = 0;
    }else if(this.position.y < 0){
      this.position.y = height;
    }
  }
}
```

```javascript
/* sketch.js */
let mover;

function setup() {
  createCanvas(640, 240);
  mover = new Mover();
}

function draw() {
  background(220);
  mover.update();
  mover.checkEdges();
  mover.show();
}
```

## 極座標とデカルト座標

回転や円の軌道を描く場合、極座標で考える方が便利。半径とラジアンを使う。

### 極座標とデカルト座標の変換

- cosθ = x / r ⇒ x = r * cosθ
- sinθ = y / r ⇒ y = r * sinθ

```javascript
let r;
let theta;

function setup(){
  createCanvas(640, 240);
  // 変数の初期化
  r = height * 0.45;
  theta = 0;
}

function draw(){
  background(220);
  
  translate(width / 2, height / 2);
  
  // 極座標→デカルト座標
  let x = r * cos(theta);
  let y = r * sin(theta);
  
  // 円の描画
  fill(127);
  stroke(0);
  line(0, 0, x, y);
  circle(x, y, 48);
  
  // thetaの値を更新する
  theta += 0.02;
}
```

### 極座標とデカルト座標の変換：fromAngle()

- fromAngle()：極座標からデカルト座標への変換を行う関数

```javascript
let r;
let theta;

function setup(){
  createCanvas(640, 240);
  // 変数の初期化
  r = height * 0.45;
  theta = 0;
}

function draw(){
  background(220);
  
  translate(width / 2, height / 2);
  
  // 極座標→デカルト座標
  let position = p5.Vector.fromAngle(theta);
  position.mult(r);
  
  // 円の描画
  fill(127);
  stroke(0);
  line(0, 0, position.x, position.y);
  circle(position.x, position.y, 48);
  
  // thetaの値を更新する
  theta += 0.02;
}
```

### 螺旋

```javascript
let r = 0;
let theta = 0;

function setup(){
  createCanvas(640, 240);
  background(220);
}

function draw(){
  // 極座標→デカルト座標
  let x = r * cos(theta);
  let y = r * sin(theta);
  
  // 円の描画
  translate(width / 2, height / 2);
  fill(0);
  noStroke();
  circle(x, y, 16);
  
  // thetaの値を更新する
  theta += 0.01;
  // 半径の値を更新する
  r += 0.05;
}
```

## 振動の特性

- Amplitude：振幅
- Period：周期
- 回転数

sinθの値をx軸に投影する例。

```javascript
function setup(){
  createCanvas(640, 240);
}

function draw(){
  background(220);
  
  let amplitude = 200;  // 振幅
  let period = 120;     // 周期
  
  // x座標を計算する
  let x = amplitude * sin((TWO_PI * frameCount) / period);
  
  // 図形の描画
  translate(width / 2, height / 2);
  stroke(0);
  strokeWeight(2);
  fill(127);
  line(0, 0, x, 0);
  circle(x, 0, 48);
}
```

### 角速度による振動

フレーム数ではなく角速度を用いて、sinθの値をx軸に投影する。

```javascript
let angle = 0;
let angleVelocity = 0.05;

function setup(){
  createCanvas(640, 240);
}

function draw(){
  background(220);
  
  let amplitude = 200;  // 振幅
  // x座標を計算する
  let x = amplitude * sin(angle);
  // 角速の値の更新
  angle += angleVelocity;
  
  // 図形の描画
  translate(width / 2, height / 2);
  stroke(0);
  strokeWeight(2);
  fill(127);
  line(0, 0, x, 0);
  circle(x, 0, 48);
}
```

### 振動する複数のオブジェクト

```javascript
/* oscillator.js */
class Oscillator{
  constructor(){
    this.angle = createVector();
    this.angleVelocity = createVector(random(-0.05, 0.05), random(-0.05, 0.05));
    this.amplitude = createVector(random(20, width/2), random(20, height/2));
  }
  
  update(){
    this.angle.add(this.angleVelocity);
  }
  
  show(){
    let x = sin(this.angle.x) * this.amplitude.x;
    let y = sin(this.angle.y) * this.amplitude.y;
    
    push();
    translate(width/2, height/2);
    stroke(0);
    strokeWeight(2);
    fill(127);
    line(0, 0, x, y);
    circle(x, y, 32);
    pop();
  }
}
```

```javascript
/* sketch.js */
let oscillators = [];

function setup(){
  createCanvas(640, 240);
  for(let i = 0; i < 10; i++){
    oscillators.push(new Oscillator()); 
  }
}

function draw(){
  background(220);
  
  for(let i = 0; i < oscillators.length; i++){
    oscillators[i].update();
    oscillators[i].show();
  }
}
```

## 波：wave

### 静的な波

```javascript
let angle = 0;
let deltaAngle = 0.2;
let amplitude = 100;

function setup(){
  createCanvas(640, 240);
  background(220);
  stroke(0);
  fill(127, 127);
  for(let x = 0; x <= width; x += 24){
    let y = amplitude * sin(angle);
    circle(x, y + height / 2, 48);
    angle += deltaAngle;
  }
}
```

### 動的な波

```javascript
let startAngle = 0;
let deltaAngle = 0.2;

function setup(){
  createCanvas(640, 240);
}

function draw(){
  background(220);
  let angle = startAngle;
      
  stroke(0);
  fill(127, 127);
  for(let x = 0; x <= width; x += 24){
    let y = map(sin(angle), -1, 1, 0, height);
    circle(x, y, 48);
    angle += deltaAngle;
  }
  startAngle += 0.02;
}
```

## 弾性力:ばね

ばねに繋がれたおもりが天井からぶら下がっている例。

おもりはフックの法則に従う。

```javascript
/* spring.js */
class Spring{
  constructor(x, y, length){
    this.anchor = createVector(x, y);  // アンカー座標
    this.restLength = length;          // レスト長
    this.k = 0.2;                      // ばね定数
  }
  
  connect(bob){
    let force = p5.Vector.sub(bob.position, this.anchor);
    let currentLength = force.mag();
    let stretch = currentLength - this.restLength;
    force.setMag(-1 * this.k * stretch);
    bob.applyForce(force);
  }
  
  constrainLength(bob, minlen, maxlen){
    let direction = p5.Vector.sub(bob.position, this.anchor);
    let length = direction.mag();
    
    if(length < minlen){
      direction.setMag(minlen);
      bob.position = p5.Vector.add(this.anchor, direction);
      bob.velocity.mult(0);
    }else if(length > maxlen){
      direction.setMag(maxlen);
      bob.position = p5.Vector.add(this.anchor, direction);
      bob.velocity.mult(0);
    }
  }
  
  show(){
    fill(127);
    circle(this.anchor.x, this.anchor.y, 10);
  }
  
  showLine(bob){
    stroke(0);
    line(bob.position.x, bob.position.y, this.anchor.x, this.anchor.y);
  }
}
```

```javascript
/* bob.js */
class Bob{
  constructor(x, y){
    this.position = createVector(x, y);
    this.velocity = createVector();
    this.acceleration = createVector();
    this.mass = 24;
    this.damping = 0.98;
    this.dragOffset = createVector();
    this.dragging = false;
  }
  
  update(){
    this.velocity.add(this.acceleration);
    this.velocity.mult(this.damping);
    this.position.add(this.velocity);
    this.acceleration.mult(0);
  }
  
  applyForce(force){
    let f = force.copy();
    f.div(this.mass);
    this.acceleration.add(f);
  }
  
  show(){
    stroke(0);
    strokeWeight(2);
    fill(127);
    if(this.dragging){
      fill(200);
    }
    circle(this.position.x, this.position.y, this.mass * 2);
  }
  
  handleClick(mx, my){
    let d = dist(mx, my, this.position.x, this.position.y);
    if(d < this.mass){
      this.dragging = true;
      this.dragOffset.x = this.position.x - mx;
      this.dragOffset.y = this.position.y - my;
    }
  }
  
  stopDragging(){
    this.dragging = false;
  }
  
  handleDrag(mx, my){
    if(this.dragging){
      this.position.x = mx + this.dragOffset.x;
      this.position.y = my + this.dragOffset.y;
    }
  }
}
```

```javascript
/* sketch.js */
let bob;  // おもり
let spring;  // ばね

function setup() {
  createCanvas(640, 240);
  spring = new Spring(width/2, 10, 100);
  bob = new Bob(width/2, 100);
}

function draw() {
  background(220);
  
  let gravity = createVector(0, 2);
  bob.applyForce(gravity);
  
  bob.update();
  bob.handleDrag(mouseX, mouseY);
  
  spring.connect(bob);
  spring.constrainLength(bob, 30, 200);
  
  spring.showLine(bob);
  bob.show();
  spring.show();
}

function mousePressed(){
  bob.handleClick(mouseX, mouseY);
}

function mouseReleased(){
  bob.stopDragging();
}
```