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