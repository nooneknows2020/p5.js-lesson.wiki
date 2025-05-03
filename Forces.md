## ニュートンの運動法則

- 第1の法則：慣性の法則
- 第2の法則：ma = F（質量 × 加速度 = 力）
- 第3の法則：作用・反作用

## オフジェクトに力を適用する

### 加速度を求める

- ma = F を a = F / mに変形して、加速度を求める
- F の値を外部から与える
- m をここでは1とする

### 力の蓄積

オブジェクトに作用する力が複数ある場合、それらを合計して質量で割る。

$$
a = \frac{F_{\text{重力}}}{m} + \frac{F_{\text{風力}}}{m} + \cdots + \frac{F_n}{m}
$$

ここまでをMoverクラスに実装すると以下のようになる。

```javascript
class Mover{
  constructor(){
    this.mass = 1;
    this.position = createVector(width/2, 0);
    this.velocity = createVector(0, 0);
    this.acceleration = createVector(0, 0);
  }
  
  // 加速度に力を加える
  applyForce(force){
    let f = p5.Vector.div(force, this.mass);
    this.acceleration.add(f);
  }
  
  update(){
    this.velocity.add(this.acceleration);
    this.position.add(this.velocity);
    this.acceleration.mult(0);  // 特定の瞬間に全ての力を合計しているので、update()が呼び出されるたびに0にする。
  }
  
  display(){
    stroke(0);
    strokeWeight(2);
    fill(127, 127);
    ellipse(this.position.x, this.position.y, this.mass*20, this.mass*20);
  }
}
```

### 重力と風力

オフジェクトに重力と風力を作用させる例。

```javascript
/* mover.js */
class Mover{
  constructor(){
    this.mass = 1;
    this.position = createVector(width/2, 0);
    this.velocity = createVector(0, 0);
    this.acceleration = createVector(0, 0);
  }
  
  // 加速度に力を加える
  applyForce(force){
    let f = p5.Vector.div(force, this.mass);
    this.acceleration.add(f);
  }
  
  update(){
    this.velocity.add(this.acceleration);
    this.position.add(this.velocity);
    this.acceleration.mult(0);
  }
  
  display(){
    stroke(0);
    strokeWeight(2);
    fill(127, 127);
    ellipse(this.position.x, this.position.y, this.mass*20, this.mass*20);
  }
  
  checkEdges(){
    if(this.position.x > width){
      this.position.x = width;
      this.velocity.x *= -1;
    }else if(this.position.x < 0){
      this.position.x = 0;
      this.velocity.x *= -1;
    }
    if(this.position.y > height){
      this.position.y = height;
      this.velocity.y *= -1;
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
  
  // 重力
  let gravity = createVector(0, 0.1);
  mover.applyForce(gravity);
  
  // マウスを押している間、風力がかかる
  if(mouseIsPressed){
     let wind = createVector(0.1, 0);
    mover.applyForce(wind);
  }
  
  mover.update();
  mover.display();
  mover.checkEdges();  
}
```

### 質量の違う2つのオフジェクト

質量をオブジェクトのサイズに紐づけてボールを描画する。

```javascript
/* mover.js */
class Mover{
  constructor(x, y, m){
    this.mass = m;
    this.position = createVector(x, y);
    this.velocity = createVector(0, 0);
    this.acceleration = createVector(0, 0);
  }
  
  // 加速度に力を加える
  applyForce(force){
    let f = p5.Vector.div(force, this.mass);
    this.acceleration.add(f);
  }
  
  update(){
    this.velocity.add(this.acceleration);
    this.position.add(this.velocity);
    this.acceleration.mult(0);
  }
  
  display(){
    stroke(0);
    strokeWeight(2);
    fill(127, 127);
    ellipse(this.position.x, this.position.y, this.mass*20, this.mass*20);
  }
  
  checkEdges(){
    if(this.position.x > width){
      this.position.x = width;
      this.velocity.x *= -1;
    }else if(this.position.x < 0){
      this.position.x = 0;
      this.velocity.x *= -1;
    }
    if(this.position.y > height){
      this.position.y = height;
      this.velocity.y *= -1;
    }
  }
}
```

```javascript
/* sketch.js */
let moverA;
let moverB;

function setup() {
  createCanvas(640, 240);
  moverA = new Mover(200, 30, 10);
  moverB = new Mover(440, 30, 2);  
}

function draw() {
  background(220);
  
  // 重力
  let gravity = createVector(0, 0.1);
  moverA.applyForce(gravity);
  moverB.applyForce(gravity);
  
  // マウスを押している間、風力がかかる
  if(mouseIsPressed){
     let wind = createVector(0.1, 0);
    moverA.applyForce(wind);
    moverB.applyForce(wind);
  }
  
  moverA.update();
  moverA.display();
  moverA.checkEdges();
  
  moverB.update();
  moverB.display();
  moverB.checkEdges(); 
}
```

### オブジェクトの質量に応じて重力をスケールする

```javascript
/* mover.js */
class Mover{
  constructor(x, y, m){
    this.mass = m;
    this.radius = m * 8;
    this.position = createVector(x, y);
    this.velocity = createVector(0, 0);
    this.acceleration = createVector(0, 0);
  }
  
  // 加速度に力を加える
  applyForce(force){
    let f = p5.Vector.div(force, this.mass);
    this.acceleration.add(f);
  }
  
  update(){
    this.velocity.add(this.acceleration);
    this.position.add(this.velocity);
    this.acceleration.mult(0);
  }
  
  display(){
    stroke(0);
    strokeWeight(2);
    fill(127, 127);
    ellipse(this.position.x, this.position.y, this.radius * 2);
  }
  
  checkEdges(){
    if(this.position.x > width - this.radius){
      this.position.x = width - this.radius;
      this.velocity.x *= -1;
    }else if(this.position.x < 0){
      this.position.x = 0;
      this.velocity.x *= -1;
    }
    if(this.position.y > height - this.radius){
      this.position.y = height - this.radius;
      this.velocity.y *= -1;
    }
  }
}
```

```javascript
/* sketch.js */

let moverA;
let moverB;

function setup() {
  createCanvas(640, 240);
  moverA = new Mover(200, 30, 10);
  moverB = new Mover(440, 30, 2);
}

function draw() {
  background(220);
  
  // 重力
  let gravity = createVector(0, 0.1);

  // オブジェクトの質量に応じて重力をスケールする
  let gravityA = p5.Vector.mult(gravity, moverA.mass);
  moverA.applyForce(gravityA);

  // オブジェクトの質量に応じて重力をスケールする
  let gravityB = p5.Vector.mult(gravity, moverB.mass);
  moverB.applyForce(gravityB);
  
  // マウスを押している間、風力がかかる
  if(mouseIsPressed){
    let wind = createVector(0.1, 0);
    moverA.applyForce(wind);
    moverB.applyForce(wind);
  }
  
  moverA.update();
  moverA.display();
  moverA.checkEdges();
  
  moverB.update();
  moverB.display();
  moverB.checkEdges(); 
}
```

## 摩擦力

### 動摩擦力

$$ \text{動摩擦力} = \mu \cdot N \cdot \text{速度の単位ベクトル} $$

- μ：摩擦係数（物体と表面間の摩擦の度合い）
- N：垂直抗力（物体が表面に押し付けられる力）

摩擦力をシミュレーションするコード例。

```javascript
/* mover.js */
class Mover{
  constructor(x, y, m){
    this.mass = m;
    this.radius = m * 8;
    this.position = createVector(x, y);
    this.velocity = createVector(0, 0);
    this.acceleration = createVector(0, 0);
  }
  
  applyForce(force){
    let f = p5.Vector.div(force, this.mass);
    this.acceleration.add(f);
  }
  
  update(){
    this.velocity.add(this.acceleration);
    this.position.add(this.velocity);
    this.acceleration.mult(0);
  }
  
  show(){
    stroke(0);
    strokeWeight(2);
    fill(127, 127);
    circle(this.position.x, this.position.y, this.radius * 2);
  }
  
  // 底面に接しているか判定する
  contactEdge(){
    return (this.position.y > height - this.radius - 1);
  }
  
  // 壁と衝突したときの処理
  bounceEdges(){
    // ボールの跳ね返りを減衰させる
    let bounce = -0.9;
    if(this.position.x > width - this.radius){
      this.position.x = width - this.radius;
      this.velocity.x *= bounce;
    }else if(this.position.x < this.radius){
      this.position.x = this.radius;
      this.velocity.x *= bounce;
    }
    
    if(this.position.y > height - this.radius){
      this.position.y = height - this.radius;
      this.velocity.y *= bounce;
    }
  }
}
```

```javascript
/* sketch.js */
let mover;

function setup() {
  createCanvas(640, 240);
  mover = new Mover(width/2, 30, 5);
}

function draw() {
  background(220);
  
  // 重力
  let gravity = createVector(0, 1);
  mover.applyForce(gravity);
  
  // マウスが押されている間、風力を加える
  if(mouseIsPressed){
    let wind = createVector(0.5, 0);
    mover.applyForce(wind);
  }
  
  // moverが底面に接していたら摩擦力を加える
  if(mover.contactEdge()){
    let c = 0.1;
    // moverの速度ベクトルをコピーする
    let friction = mover.velocity.copy();
    // 動摩擦力は速度とは逆向き
    friction.mult(-1);
    friction.setMag(c);
    mover.applyForce(friction);
  }
  
  mover.bounceEdges();
  mover.update();
  mover.show();  
}
```

変数cは、摩擦力の大きさを調整するための定数。

## 抵抗力

$$
F_d = - \frac{1}{2} \rho v^2 A C_d ⋅ 速度の単位ベクトル
$$

- Fd：抵抗力
- ρ：流体の密度
- v^2：速度の2乗
- A：物体の基準面積
- Cd：抗力係数

### 流体抵抗

ここでは、上記の式を単略したものを使ってシミュレーションする。

$$
F_d = - v^2 C_d ⋅ 速度の単位ベクトル
$$

流体抵抗をシミュレーションするコード例。

1/2 ρ A Cdを変数cとしてひとまとめにして扱う。

```javascript
/* mover.js */
class Mover{
  constructor(x, y, mass){
    this.mass = mass;
    this.radius = mass * 8;
    this.position = createVector(x, y);
    this.velocity = createVector(0, 0);
    this.acceleration = createVector(0, 0);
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
    this.acceleration.mult(0);
  }
  
  // moverオブジェクトを描画する
  show(){
    stroke(0);
    strokeWeight(2);
    fill(127, 127);
    circle(this.position.x, this.position.y, this.radius * 2);
  }
  
  // 底に接したら、moverオブジェクトを跳ね返す
  checkEdges(){
    // 底に着くと跳ね返る
    if(this.position.y > height - this.radius){
      this.velocity.y *= -0.9;
      this.position.y = height - this.radius;
    }
  }
}
```

```javascript
/* liquid.js */
class Liquid{  
  constructor(x, y, w, h, c){
    this.x = x;
    this.y = y;
    this.w = w;
    this.h = h;
    this.c = c;
  }
  
  // moverオブジェクトが液体の中にあるか調べる
  contains(mover){
    let pos = mover.position;
    return (
      pos.x > this.x &&
      pos.x < this.x + this.w &&
      pos.y > this.y &&
      pos.y < this.y + this.h
    );
  }
  
  // 抵抗力を計算する
  calculateDrag(mover){
    // 大きさ = 係数 * 速度の2乗
    let speed = mover.velocity.mag();
    let dragMagnitude = this.c * speed * speed;
    // 方向は速度の逆向き
    let dragForce = mover.velocity.copy();
    dragForce.mult(-1);
    dragForce.setMag(dragMagnitude);
    return dragForce;    
  }
  
  show(){
    noStroke();
    fill(220);
    rect(this.x, this.y, this.w, this.h);
  }
}
```

```javascript
/* sketch.js */

let movers = [];
let liquid;

function setup() {
  createCanvas(640, 240);
  // moverオブジェクトを生成する
  reset();
  // liquidオブジェクトを生成する
  liquid = new Liquid(0, height/2, width, height/2, 0.1);
}

function draw() {
  background(255);
  liquid.show();
  
  // moverオブジェクトに対する処理
  for(let i = 0; i < movers.length; i++){
    // moverオブジェクトが液体の中にあったら、抵抗力を適用する
    if(liquid.contains(movers[i])){
      // 抵抗力を計算する
      let dragForce = liquid.calculateDrag(movers[i]);
      // moverオブジェクトに抵抗力を適用する
      movers[i].applyForce(dragForce);
    }    
    
    // 重力を適用する
    let gravity = createVector(0, 0.1 * movers[i].mass);
    movers[i].applyForce(gravity);
    
    // 更新、描画、底に接したか調べる
    movers[i].update();
    movers[i].show();
    movers[i].checkEdges();
  }  
}

function mousePressed(){
  reset();
}

// moverオブジェクトを生成する
function reset(){
  for(let i = 0; i < 9; i++){
    movers[i] = new Mover(40 + i * 70, 0, random(0.5, 3));
  }
}
```

## 万有引力

$$
F = G ⋅ m1 ⋅ m2 / r^2
$$

- G：万有引力定数
- m1：m1の質量
- m2：m2の質量
- r：m1とm2の距離

### 引力

引力のシミュレーションの例。

1つのmoverオブジェクトと1つのattractorオブジェクトがある。moverオブジェクトは、attractorオブジェクトに向かって進むとする。

```javascript
/* mover.js */
class Mover{
  constructor(x, y, mass){
    this.mass = mass;
    this.radius = mass * 8;
    this.position = createVector(x, y);
    this.velocity = createVector(1, 0);
    this.acceleration = createVector(0, 0);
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
    this.acceleration.mult(0);
  }
  
  // moverオブジェクトを描画する
  show(){
    stroke(0);
    strokeWeight(2);
    fill(127, 127);
    circle(this.position.x, this.position.y, this.radius * 2);
  }
}
```

```javascript
/* attractor.js */
class Attractor{
  constructor(){
    this.position = createVector(width/2, height/2);
    this.mass = 20;
    this.dragOffset = createVector(0, 0);
    this.dragging = false;
    this.rollover = false;
  }
  
  // 引力を計算する
  attract(mover){
    // 力の向き
    let force = p5.Vector.sub(this.position, mover.position);
    let distance = force.mag();
    // 距離の範囲を制限する
    distance = constrain(distance, 5, 25);
    // 力の大きさ
    let strength = (G * this.mass * mover.mass) / (distance * distance);
    force.setMag(strength);
    return force;
  }
  
  show(){
    strokeWeight(4);
    stroke(0);
    if(this.dragging){
      fill(50);
    }else if(this.rollover){
      fill(100);         
    }else{
      fill(175, 200);
    }    
    circle(this.position.x, this.position.y, this.mass * 2);
  }
  
  handlePress(mx, my){
    let d = dist(mx, my, this.position.x, this.position.y);
    if(d < this.mass){
      this.dragging = true;
      this.dragOffset.x = this.position.x - mx;
      this.dragOffset.y = this.position.y - my;
    }
  }
  
  handleHover(mx, my){
    let d = dist(mx, my, this.position.x, this.position.y);
    if(d < this.mass){
      this.rollover = true;
    }else{
      this.rollover = false;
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
let mover;
let attractor;
// 万有引力定数
let G = 1;

function setup() {
  createCanvas(640, 240);
  mover = new Mover(300, 50, 2);
  attractor = new Attractor();
}

function draw() {
  background(220);
  
  // 引力
  let force = attractor.attract(mover);
  mover.applyForce(force);  
  mover.update();
  
  attractor.show();
  mover.show();
}

function mouseMoved(){
  attractor.handleHover(mouseX, mouseY);
}

function mousePressed(){
  attractor.handlePress(mouseX, mouseY);
}

function mouseDragged(){
  attractor.handleHover(mouseX, mouseY);
  attractor.handleDrag(mouseX, mouseY);
}

function mouseReleased(){
  attractor.stopDragging();
}
```

### 複数のオブジェクトに対する引力

1つのattractorオブジェクトと複数のmoverオブジェクトの引力をシミュレーションする例。

mover.jsとattractor.jsのコードは、変更なし。

```javascript
/* sketch.js */
let movers = [];
let attractor;
// 万有引力定数
let G = 1;

function setup() {
  createCanvas(640, 240);
  for(let i = 0; i < 10; i++){
    movers[i] = new Mover(random(width), random(height), random(0.5, 3));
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

function mouseMoved(){
  attractor.handleHover(mouseX, mouseY);
}

function mousePressed(){
  attractor.handlePress(mouseX, mouseY);
}

function mouseDragged(){
  attractor.handleHover(mouseX, mouseY);
  attractor.handleDrag(mouseX, mouseY);
}

function mouseReleased(){
  attractor.stopDragging();
}
```

### 相互引力

#### 2つのオブジェクトが互いに引き合う場合

moverクラスの代わりにbodyクラスを作る。このクラスにattract()を追加する。

片方のbodyオブジェクトが進む方向を左に、もう片方を右にすると2つのbodyオブジェクトは円軌道を描く。

```javascript
/* body.js */
class Body{
  constructor(x, y){
    this.mass = 8;
    this.radius = sqrt(this.mass) * 2;
    this.position = createVector(x, y);
    this.velocity = createVector(0, 0);
    this.acceleration = createVector(0, 0);
  }
  
  // 引力を計算する
  attract(body){
    let force = p5.Vector.sub(this.position, body.position);
    let d = constrain(force.mag(), 5, 25);
    // 万有引力定数
    let G = 1;
    let strength = (G * (this.mass * body.mass)) / (d * d);
    force.setMag(strength);
    body.applyForce(force);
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
    this.acceleration.mult(0);
  }
  
  // moverオブジェクトを描画する
  show(){
    stroke(0);
    strokeWeight(2);
    fill(127, 127);
    circle(this.position.x, this.position.y, this.radius * 4);
  }
}
```

```javascript
/* sketch.js */
let bodyA;
let bodyB;

function setup() {
  createCanvas(640, 240);
  bodyA = new Body(320, 40);
  bodyB = new Body(320, 200);
  
  bodyA.velocity = createVector(1, 0);
  bodyB.velocity = createVector(-1, 0);
}

function draw() {
  background(220);
  
  bodyA.attract(bodyB);
  bodyB.attract(bodyA);
  
  bodyA.update();
  bodyA.show();
  bodyB.update();
  bodyB.show();
}
```

#### 複数のオブジェクトが引き合う場合

自分以外のオブジェクトから受ける引力を計算する。

```javascript
/* body.js */
class Body{
  constructor(x, y, m){
    this.mass = m;
    this.position = createVector(x, y);
    this.velocity = createVector(0, 0);
    this.acceleration = createVector(0, 0);
  }
  
  // 引力を計算する
  attract(other){
    let force = p5.Vector.sub(this.position, other.position);
    let d = constrain(force.mag(), 5, 25);
    // 万有引力定数
    let G = 1;
    let strength = (G * (this.mass * other.mass)) / (d * d);
    force.setMag(strength);
    return force;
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
    this.acceleration.mult(0);
  }
  
  // moverオブジェクトを描画する
  show(){
    stroke(0);
    strokeWeight(2);
    fill(127, 127);
    circle(this.position.x, this.position.y, this.mass * 16);
  }
}
```

```javascript
/* sketch.js */
let bodies = [];

function setup() {
  createCanvas(640, 240);
  for(let i = 0; i < 10; i++){
    bodies[i] = new Body(random(width), random(height), random(0.1, 2));
  }
}

function draw() {
  background(220);
  
  for(let i = 0; i < bodies.length; i++){
    for(let j = 0; j < bodies.length; j++){
      if(i !== j){
        // 引力を計算する
        let force = bodies[j].attract(bodies[i]);
        bodies[i].applyForce(force);
      }
    }
    bodies[i].update();
    bodies[i].show();
  }
  
}
```