## ランダムウォーク

### 4方向のランダムウォーク

上下左右を0~3の数値に対応させる。

```javascript
// ランダムウォーク
class Walker{
  constructor(){
    this.x = width/2;
    this.y = height/2;
  }
  
  step(){
    let choice = floor(random(4));
    
    if(choice === 0){
       this.x++;
    }else if(choice === 1){
       this.x--;
    }else if(choice === 2){
       this.y++;
    }else{
       this.y--;
    }
  } 
  
  show(){
    stroke(0);
    point(this.x, this.y);
  }  
}

let walker;

function setup() {
  createCanvas(640, 240);
  background(200);
  walker = new Walker();
}

function draw() {
  walker.step();
  walker.show();
}
```

### 8方向+1のランダムウォーク

隣接する8方向とその場に留まる場合の9パターンがある。

xstepの取る値を-1,0,1、ystepの取る値を-1,0,1とする。以下の9パターンが考えられる。

- xstep:-1, ystep:-1
- xstep:-1, ystep:0
- xstep:-1, ystep:1
- xstep:0, ystep:-1
- xstep:0, ystep:0
- xstep:0, ystep:1
- xstep:1, ystep:-1
- xstep:1, ystep:0
- xstep:1, ystep:1

```javascript
// ランダムウォーク
class Walker{
  constructor(){
    this.x = width/2;
    this.y = height/2;
  }
  
  step(){
    let xstep = floor(random(3))-1;
    let ystep = floor(random(3))-1;
    //console.log(`xstep:${xstep}, ystep:${ystep}`);
    
    this.x += xstep;
    this.y += ystep;
  } 
  
  show(){
    stroke(0);
    point(this.x, this.y);
  }  
}

let walker;

function setup() {
  createCanvas(640, 240);
  background(200);
  walker = new Walker();
}

function draw() {
  walker.step();
  walker.show();
}
```

### 8方向+1のランダムウォーク：改造版

上記のコードの乱数生成のところを改造する。

```javascript
// ランダムウォーク
class Walker{
  constructor(){
    this.x = width/2;
    this.y = height/2;
  }
  
  step(){
    let xstep = floor(random(-1, 2));
    let ystep = floor(random(-1, 2));
    //console.log(`xstep:${xstep}, ystep:${ystep}`);
    
    this.x += xstep;
    this.y += ystep;
  } 
  
  show(){
    stroke(0);
    point(this.x, this.y);
  }  
}

let walker;

function setup() {
  createCanvas(640, 240);
  // frameRate(1);
  background(200);
  walker = new Walker();
}

function draw() {
  walker.step();
  walker.show();
}
```

## 乱数分布

乱数の分布の様子を棒グラフで見る。

```javascript
// 乱数の分布
let randomCounts = [];
let total = 20;

function setup(){
  createCanvas(640, 240);
  // frameRate(1);
  for(let i = 0; i < total; i++){
    randomCounts[i] = 0;  // 配列の初期化
  }
}

function draw(){
  background(200);
  const index = floor(random(total));
  randomCounts[index]++;
  
  // 棒グラフを描画する
  stroke(0);
  strokeWeight(2);
  fill(127);

  let w = width / 20;
  for(let x = 0; x < total; x++){
    // rect(x, y, w, h)
    rect(x * w, height-randomCounts[x], w-1, randomCounts[x]); 
  }
}
```

## ランダムウォークの確率操作

### 例1：10%の確率でSingを表示する

```javascript
let probability = 0.1;

function setup(){
  frameRate(1);
}

function draw(){
  let r = random(1);
  if (r < probability) {
    console.log("Sing!");
  }else{
    console.log(r);
  }
}
```

### 例2：結果に等しくない重みを適用する

- 60%の確率でSingを表示する
- 10%の確率でDanceを表示する
- 30%の確率でSleepを表示する

```javascript
function setup(){
  frameRate(1);
}

function draw(){
  let r = random(1);
  if (r < 0.6) {
    console.log("Sing!");
  }else if(r < 0.7){
    console.log("Dance!");
  }else{
    console.log("Sleep!");    
  }
}
```

### ランダムウォーカーに偏った確率を適用する

- 20%の確率で上に移動する
- 20%の確率で下に移動する
- 20%の確率で左に移動する
- 40%の確率で右に移動する

```javascript
// ランダムウォーク
class Walker{
  constructor(){
    this.x = width/2;
    this.y = height/2;
  }
  
  step(){
    let r = random(1);
    
    if(r < 0.4){
       this.x++;
    }else if(r < 0.6){
       this.x--;
    }else if(r < 0.8){
       this.y++;
    }else{
       this.y--;
    }
  } 
  
  show(){
    stroke(0);
    point(this.x, this.y);
  }  
}

let walker;

function setup() {
  createCanvas(640, 240);
  background(200);
  walker = new Walker();
}

function draw() {
  walker.step();
  walker.show();
}
```

## 正規分布（ガウス分布）

```javascript
function setup() {
  createCanvas(640, 240);
  background(200);
}

function draw() {
  let x = randomGaussian(320, 60);
  // 上記の書き換え
  // 標準正規分布 * 標準偏差 + 平均
  // let x = 60 * randomGaussian() + 320;
  noStroke();
  fill(0, 10);
  circle(x, 120, 16);
}
```

## 乱数のカスタム分布

### モンテカルロ法

#### An Accept-Reject Distribution

```javascript
// 乱数の発生頻度を記録する配列
let randomCounts = [];

function setup(){
  createCanvas(640, 240);
  for(let i = 0; i < 20; i++){
    randomCounts[i] = 0;
  }
}

function draw(){
  background(200);
  
  // 乱数を選択してカウントを増やす
  let index = int(acceptreject() *randomCounts.length);
  randomCounts[index]++;
  
  // 棒グラフの描画
  stroke(0);
  strokeWeight(2);
  fill(127);
  
  let w = width / randomCounts.length;
  
  for(let x = 0; x < randomCounts.length; x++){
    rect(x * w, height - randomCounts[x], w - 1, randomCounts[x]);
  }
}

// モンテカルロ法に基づいて乱数を抽出するアルゴリズム
// ここでの確率はy=xという式で決定される
function acceptreject(){
  while(true){
    let r1 = random(1);
    let probability = r1;
    let r2 = random(1);
    if(r2 < probability){
       return r1;
    }
  }
}
```

- r1は候補値であり、確率値である
- 確率分布がy=xに設定されている
- 大きな値ほど選ばれる確率が高く、小さな値ほど選ばれる確率が低くなる

#### 円周率πを求める

```javascript
let totalPoints = 0; // 全ての点の数
let insideCircle = 0; // 円内に入った点の数

function setup() {
  createCanvas(400, 400);
  noLoop(); // 描画は一度だけ
}

function draw() {
  background(255);
  
  let radius = width / 2; // 円の半径
  
  push();
  translate(width / 2, height / 2); // キャンバスの中心に移動

  // 描画: 円と正方形
  stroke(0);
  noFill();
  ellipse(0, 0, radius * 2, radius * 2); // 円
  rectMode(CENTER);
  rect(0, 0, radius * 2, radius * 2); // 正方形

  // モンテカルロ法で点を生成
  for (let i = 0; i < 10000; i++) { // サンプル数を指定
    let x = random(-radius, radius); // x座標（正方形内）
    let y = random(-radius, radius); // y座標（正方形内）
    
    // 点が円内にあるか判定
    if (x * x + y * y <= radius * radius) {
      insideCircle++;
      stroke(0, 255, 0); // 円内の点は緑色
    } else {
      stroke(255, 0, 0); // 円外の点は赤色
    }
    point(x, y); // 点を描画
    totalPoints++;
  }

  // 円周率を推定
  let estimatedPi = (insideCircle / totalPoints) * 4;

  // 結果表示
  noStroke();
  fill(0);
  textSize(16);
  textAlign(CENTER);
  text(`推定された円周率: ${nf(estimatedPi, 1, 5)}`, 0, height / 2 - radius - 20);
  pop();
}

// マウスクリックでカウントリセット
function mouseClicked(){
  totalPoints = 0;
  insideCircle = 0;
  clear();  // キャンバスをクリア
  background(255);
  draw();
}
```

- 円と正方形の関係
  - 円の面積：半径1の円の面積はπ×1^2=π
  - 正方形の面積：この円を内接させる正方形の一片の長さは2である。したがって正方形の面積は2×2=4
  - 面積比：円の面積と正方形の面積の日は、π/4となるこの比を利用して、円周率をもとめることができる

モンテカルロ法による円周率推定は次の式で表される。

$$
\frac{\text{円内に入った点の数}}{\text{総試行回数}} \approx \frac{\pi}{4}
$$

これを変形すると

$$
\pi \approx 4 \cdot \frac{\text{円内に入った点の数}}{\text{総試行回数}}
$$



## パーリンノイズ

### パーリンノイズ値の推移グラフ

```javascript
let t = 0.0;

function setup() {
  createCanvas(360, 240);
  // frameRate(1);
}

function draw() {
  background(200);
  let xoff = t;
  noFill();
  stroke(0);
  strokeWeight(2);
  
  beginShape();
  for(let i = 0; i < width; i++){
    let y = noise(xoff) * height;
    xoff += 0.01;
    vertex(i, y);
  }
  endShape();
  t += 0.01
}
```

波形が右から左に移動するように見える理由は、時間経過（t）によってノイズの入力値（オフセット）が変化しているため。

```javascript
let t = 0.0;

function setup() {
  createCanvas(360, 240);
  frameRate(1);
}

function draw() {
  background(255);
  let xoff = t;
  noFill();
  stroke(0);
  strokeWeight(2);
  beginShape();
  console.log(`xoff:${xoff}`);
  for (let i = 0; i < 4; i++) {
    let y = noise(xoff) * height;
    xoff += 0.01;
    vertex(i, y);
    console.log(`y:${y}`);
  }
  endShape();
  t += 0.01;
}
```

```
xoff:0 
y:138.49039084417777 
y:138.43262461600304 
y:138.2615354612132 
y:137.98362662199165 
xoff:0.01 
y:138.43262461600304 
y:138.2615354612132 
y:137.98362662199165 
y:137.6093266999576 
xoff:0.02 
y:138.2615354612132 
y:137.98362662199165 
y:137.6093266999576 
y:137.15240088110642 
```

### ランダムノイズ値の推移グラフ

```javascript
let values = [];

function setup() {
  createCanvas(360, 240);
  // frameRate(1);
  for(let i = 0; i < width; i++){
    values[i] = random(height);
  }
}

function draw() {
  background(200);
  noFill();
  stroke(0);
  strokeWeight(2);
  
  beginShape();
  for(let i = 0; i < width; i++){
    vertex(i, values[(i + frameCount) % values.length]);
  }
  endShape();
}
```

1秒経つ毎にvalues配列に最初にアクセスするインデックスが1つずつずれる。

この波形の周期はキャンバスの幅（width）。

```javascript
let values = [];

function setup() {
  createCanvas(4,240);
  frameRate(1);
  for (let i = 0; i < width; i++) {
    values[i] = random(height);
  }
}

function draw() {
  background(255);
  noFill();
  stroke(0);
  strokeWeight(2);
  beginShape();
  for (let i = 0; i < width; i++) {
    vertex(i,values[(i+frameCount) %values.length]);
    console.log(`i:${[i]}, 配列の添え字:${(i+frameCount) %values.length}, 値:${values[(i+frameCount) %values.length]}`);
  }
  endShape();
}
```

```
i:0, 配列の添え字:1, 値:164.60845672897273 
i:1, 配列の添え字:2, 値:152.00758940990272 
i:2, 配列の添え字:3, 値:27.810489547216566 
i:3, 配列の添え字:0, 値:82.75502901570678 
i:0, 配列の添え字:2, 値:152.00758940990272 
i:1, 配列の添え字:3, 値:27.810489547216566 
i:2, 配列の添え字:0, 値:82.75502901570678 
i:3, 配列の添え字:1, 値:164.60845672897273 
i:0, 配列の添え字:3, 値:27.810489547216566 
i:1, 配列の添え字:0, 値:82.75502901570678 
i:2, 配列の添え字:1, 値:164.60845672897273 
i:3, 配列の添え字:2, 値:152.00758940990272 
```

### 補足：noise()の範囲

noise()は、常に0～1の値を返す。

```javascript
let t = 3;

function setup() {
  frameRate(1);
}

function draw() {
  let x = noise(t);
  console.log(x);
}
```

tを増加させてみる。

```javascript
let t = 0;

function setup() {
  frameRate(1);
}

function draw() {
  let x = noise(t);
  console.log(x);
  t += 0.01;
}
```

```
0.6114390519999552
0.6111482400284974
0.6102869275285888
0.6088878537103175
0.6070035191833354
```

noise()の範囲を目的に合ったサイズにマッピングする。p5.jsのmap()を使用する。

```javascript
let t = 0;

function setup() {
  createCanvas(200, 200);
  // frameRate(1);
}

function draw() {
  background(200, 10);
  
  let n = noise(t);
  let x = map(n, 0, 1, 0, width);
  ellipse(x, height/2, 20, 20);
  console.log(x);
  t += 0.01;
}
```

### パーリンノイズウォーカー

noise()の結果をキャンバスサイズにマップする場合。

```javascript
class Walker{
  constructor(){
    this.tx = 0;
    this.ty = 10000;
  }
  
  step(){
    this.x = map(noise(this.tx), 0, 1, 0, width);
    this.y = map(noise(this.ty), 0, 1, 0, height);
    
    // tx, tyを進める
    this.tx += 0.01;
    this.ty += 0.01;
  } 
  
  show(){
    strokeWeight(2);
    fill(127);
    stroke(0);
    circle(this.x, this.y, 40);
  }  
}

let walker;

function setup() {
  createCanvas(640, 240);
  background(200);
  walker = new Walker();
}

function draw() {
  walker.step();
  walker.show();
}
```

noise()の結果をウォーカーのステップサイズにマップする場合。

```javascript
class Walker{
  constructor(){
    this.x = width / 2;
    this.y = height / 2;
    this.oldx = this.x;
    this.oldy = this.y;
    this.tx = 0;
    this.ty = 10000;
  }
  
  step(){
    this.x += map(noise(this.tx), 0, 1, -1, 1);
    this.y += map(noise(this.ty), 0, 1, -1, 1);
    
    this.tx += 0.01;
    this.ty += 0.01;
  } 
  
  show(){
    stroke(0);
    line(this.oldx, this.oldy, this.x, this.y);
    this.oldx = this.x;
    this.oldy = this.y;
  }  
}

let walker;

function setup() {
  createCanvas(640, 240);
  background(200);
  walker = new Walker();
}

function draw() {
  walker.step();
  walker.show();
}
```

## 2次元ノイズ

### noise()の場合

```javascript
function setup(){
  createCanvas(640, 240);
  
  loadPixels();
  let xoff = 0.0;
  
  for(let x = 0; x < width; x++){
    let yoff = 0.0
    for(let y = 0; y < height; y++){
      const bright = map(noise(xoff, yoff), 0, 1, 0, 255);
      set(x, y, floor(bright));
      yoff += 0.01
    }
    xoff += 0.01;
  }
  
  updatePixels();
}
```

### random()の場合

rgba値にそれぞれ値を設定する場合。

```javascript
function setup(){
  createCanvas(640, 240);
  
  loadPixels();
  for (let x = 0; x < width; x++) {
    for (let y = 0; y < height; y++) {
      let index = (x + y * width) * 4;
      // A random brightness!
      let bright = random(255);
      // Set the red, green, and blue values.
      pixels[index] = bright;
      pixels[index + 1] = bright;
      pixels[index + 2] = bright;
      // Set the alpha value to 255 (no transparency).
      pixels[index + 3] = 255;
    }
  }
  updatePixels();
}
```