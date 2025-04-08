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

## Vector Substraction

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
  mouse.sub(center);
  
  stroke(0);
  translate(width / 2, height / 2);
  line(0, 0, mouse.x, mouse.y);
}
```

## Vector Muliplication and Division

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

## Vector Magnitude

```javascript
```

## Normalizing Vectors

```javascript
```

## Motion with Vectors

```javascript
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