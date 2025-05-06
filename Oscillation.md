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
```


