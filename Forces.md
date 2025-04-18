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
### 空気抵抗
### 流体抵抗

## 引力
## 複数のオブジェクトに対する力