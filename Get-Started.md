## 座標

キャンバスの原点は左上。

## シェイプとアウトライン

```javascript
function setup() {
  // Creates a canvas 600 pixels wide
  // and 400 pixels high.
  createCanvas(600, 400);
}
function draw() {
  //sky blue background
  background(135, 206, 235);

  //sun in top right
  fill("yellow"); //塗り潰し
  stroke("orange"); //アウトラインの色
  strokeWeight(20); //アウトラインの太さ 

  circle(550, 50, 100);
}
```

`fill()`,`stroke()`,`strokeWeight()`は、シェイプの前に記述する。

## 様々なシェイプ

- ellipse()
- square()
- quad()
- triangle()
- line()
- point()
- arc()

## 絵文字を使う

```javascript
function setup() {
  createCanvas(600, 400);
}

function draw() {
  //sky blue background
  background(135, 206, 235);

  //sun in top right
  fill("yellow");
  stroke("orange");
  strokeWeight(20);
  circle(550, 50, 100);

  //grass on bottom half
  stroke(0);
  strokeWeight(1);
  fill("green");
  rect(0, 200, 600, 200);

  //emojis
  textSize(75)
  text("🌸", 100, 250) //flower
  text("🐞", 300, 250) //ladybug
}
```

## マウス座標を利用した処理

```javascript
function setup() {
  createCanvas(600, 400);
}

function draw() {
  //sky blue background
  background(135, 206, 235);

  //sun in top right
  fill("yellow");
  stroke("orange");
  strokeWeight(20);
  circle(550, 50, 100);

  //grass on bottom half
  stroke(0);
  strokeWeight(1);
  fill("green");
  rect(0, 200, 600, 200);

  //emojis
  textSize(75)
  text("🌸", 100, 250) //flower
  text("🐞", mouseX, mouseY) //ladybug
}
```

てんとう虫の絵文字のx座標とy座標をmouseX, mouseYに変更する。

- 参考:[Get Started](https://p5js.org/tutorials/get-started/)