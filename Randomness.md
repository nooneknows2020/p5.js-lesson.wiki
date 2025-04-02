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
    let h = random(50);
    // rect(x, y, w, h)
    rect(x * w, height-randomCounts[x], w-1, randomCounts[x]); 
  }
}
```

## ランダムウォークの確率操作

## 正規分布（ガウス分布）

## 乱数のカスタム分布

## パーリンノイズ

## 2次元ノイズ