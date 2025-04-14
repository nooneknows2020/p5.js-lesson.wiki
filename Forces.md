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

## 重力と風力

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
      this.velocity.y *= -1;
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

### 質量の影響を反映する


一旦、質量をオブジェクトのサイズに紐づけて考える。

## 摩擦力
## 抵抗力
### 空気抵抗
### 流体抵抗

## 引力
## 複数のオブジェクトに対する力