## 準備

作成するファイルと最初のコードは以下の通り。

- index.html
- style.css
- sketch.js

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://cdn.jsdelivr.net/npm/p5@1.11.2/lib/p5.min.js"></script>
  <!-- <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.8.0/addons/p5.sound.min.js"></script> -->
  <link rel="stylesheet" type="text/css" href="style.css">
  <title>p5.jsの練習</title>
</head>
<body>
  <script src="./sketch.js"></script>
</body>
</html>
```

```css
html, body {
  display: flex;
  justify-content: center;
}
canvas {
  display: block;
}
```

```javascript
let winWidth = 400;
let winHeight = 300;

function setup() {
  // Create the canvas (adjust width and height as needed)
  let canvas = createCanvas(winWidth, winHeight);
}

function draw() {
  background(51);
}
```

## div要素の追加

```javascript
// Create the Game Boy emulator container
let gameBoyEmulator = createDiv();
gameBoyEmulator.id("game-boy-emulator");

// Create the game container
let gameContainer = createDiv();
gameContainer.id("game-container");

// Create the score container
let scoreContainer = createDiv("Score: ");
scoreContainer.id("score-container");
//Create the score element in paragraph
let scoreSpan = createP("0");
scoreSpan.id("score");

// Create the Game Boy text
let gameBoyText = createDiv("GameBoy");
gameBoyText.id("game-boy-text");

// Create the button container
let buttonContainer = createDiv();
buttonContainer.id("button-container");

// Create the arrow buttons container
let arrowButtons = createDiv();
arrowButtons.id("arrow-buttons");

// Create the left and right buttons container
let leftRightButtons = createDiv();

leftRightButtons.id("leftRightButton");

// Create the action buttons container
let actionButtons = createDiv();
actionButtons.id("action-buttons");
```

```javascript
let winWidth = 400;
let winHeight = 300;

function setup() {
  // Create the canvas (adjust width and height as needed)
  let canvas = createCanvas(winWidth, winHeight);

  // Create the Game Boy emulator container
  let gameBoyEmulator = createDiv();
  gameBoyEmulator.id("game-boy-emulator");

  // Create the game container
  let gameContainer = createDiv();
  gameContainer.id("game-container");

  // Create the score container
  let scoreContainer = createDiv("Score: ");
  scoreContainer.id("score-container");
  //Create the score element in paragraph
  let scoreSpan = createP("0");
  scoreSpan.id("score");

  // Create the Game Boy text
  let gameBoyText = createDiv("GameBoy");
  gameBoyText.id("game-boy-text");

  // Create the button container
  let buttonContainer = createDiv();
  buttonContainer.id("button-container");

  // Create the arrow buttons container
  let arrowButtons = createDiv();
  arrowButtons.id("arrow-buttons");
  
  // Create the left and right buttons container
  let leftRightButtons = createDiv();

  leftRightButtons.id("leftRightButton");

  // Create the action buttons container
  let actionButtons = createDiv();
  actionButtons.id("action-buttons");
}

function draw() {
  background(51);
}
```

## p5.Elementsをそれぞれのコンテナに追加する

```javascript
// Select the page's body element and
// Return it wrapped in a p5.Element
let body = select('body');

// Add the gameboyEmulator to the body element
body.child(gameBoyEmulator);

// Add containers to the main container
gameBoyEmulator.child(gameContainer);
gameBoyEmulator.child(gameBoyText);
gameBoyEmulator.child(buttonContainer);

// Add elements to their respective containers
gameContainer.child(scoreContainer);
gameContainer.child(canvas);
scoreContainer.child(scoreSpan);
buttonContainer.child(arrowButtons);
buttonContainer.child(actionButtons);
```

```javascript
let winWidth = 400;
let winHeight = 300;

function setup() {
  // Create the canvas (adjust width and height as needed)
  let canvas = createCanvas(winWidth, winHeight);

  // Create the Game Boy emulator container
  let gameBoyEmulator = createDiv();
  gameBoyEmulator.id("game-boy-emulator");

  // Create the game container
  let gameContainer = createDiv();
  gameContainer.id("game-container");

  // Create the score container
  let scoreContainer = createDiv("Score: ");
  scoreContainer.id("score-container");
  //Create the score element in paragraph
  let scoreSpan = createP("0");
  scoreSpan.id("score");

  // Create the Game Boy text
  let gameBoyText = createDiv("GameBoy");
  gameBoyText.id("game-boy-text");

  // Create the button container
  let buttonContainer = createDiv();
  buttonContainer.id("button-container");

  // Create the arrow buttons container
  let arrowButtons = createDiv();
  arrowButtons.id("arrow-buttons");

  // Create the left and right buttons container
  let leftRightButtons = createDiv();

  leftRightButtons.id("leftRightButton");

  // Create the action buttons container
  let actionButtons = createDiv();
  actionButtons.id("action-buttons");

  // Select the page's body element and
  // Return it wrapped in a p5.Element
  let body = select('body');

  // Add the gameboyEmulator to the body element
  body.child(gameBoyEmulator);

  // Add containers to the main container
  gameBoyEmulator.child(gameContainer);
  gameBoyEmulator.child(gameBoyText);
  gameBoyEmulator.child(buttonContainer);

  // Add elements to their respective containers
  gameContainer.child(scoreContainer);
  gameContainer.child(canvas);
  scoreContainer.child(scoreSpan);
  buttonContainer.child(arrowButtons);
  buttonContainer.child(actionButtons);
}

function draw() {
  background(51);
}
```

## スタイルの設定

見た目を調整する。

```javascript
// Set styles for the Game Boy emulator container
gameBoyEmulator.style("background-color", "#8b8b8b");
gameBoyEmulator.style("border", "10px solid #000");
gameBoyEmulator.style("border-radius", "10px");
gameBoyEmulator.style("padding", "20px");
gameBoyEmulator.style("box-shadow", "0 0 20px rgba(0, 0, 0, 0.8)");

// Set styles for the button container
buttonContainer.style("display", "flex");
buttonContainer.style("align-items", "center");
buttonContainer.style("justify-content", "space-between");
buttonContainer.style("margin-top", "20px");

// Set styles for the arrow buttons container
arrowButtons.style("display", "flex");
arrowButtons.style("flex-direction", "column");
arrowButtons.style("align-items", "center");

// Set styles for the action buttons container
actionButtons.style("display", "flex");
actionButtons.style("align-items", "center");
```

```javascript
let winWidth = 400;
let winHeight = 300;

function setup() {
  // Create the canvas (adjust width and height as needed)
  let canvas = createCanvas(winWidth, winHeight);

  // Create the Game Boy emulator container
  let gameBoyEmulator = createDiv();
  gameBoyEmulator.id("game-boy-emulator");

  // Create the game container
  let gameContainer = createDiv();
  gameContainer.id("game-container");

  // Create the score container
  let scoreContainer = createDiv("Score: ");
  scoreContainer.id("score-container");
  //Create the score element in paragraph
  let scoreSpan = createP("0");
  scoreSpan.id("score");

  // Create the Game Boy text
  let gameBoyText = createDiv("GameBoy");
  gameBoyText.id("game-boy-text");

  // Create the button container
  let buttonContainer = createDiv();
  buttonContainer.id("button-container");

  // Create the arrow buttons container
  let arrowButtons = createDiv();
  arrowButtons.id("arrow-buttons");

  // Create the left and right buttons container
  let leftRightButtons = createDiv();

  leftRightButtons.id("leftRightButton");

  // Create the action buttons container
  let actionButtons = createDiv();
  actionButtons.id("action-buttons");

  // Select the page's body element and
  // Return it wrapped in a p5.Element
  let body = select('body');

  // Add the gameboyEmulator to the body element
  body.child(gameBoyEmulator);

  // Add containers to the main container
  gameBoyEmulator.child(gameContainer);
  gameBoyEmulator.child(gameBoyText);
  gameBoyEmulator.child(buttonContainer);

  // Add elements to their respective containers
  gameContainer.child(scoreContainer);
  gameContainer.child(canvas);
  scoreContainer.child(scoreSpan);
  buttonContainer.child(arrowButtons);
  buttonContainer.child(actionButtons);

  // Set styles for the Game Boy emulator container
  gameBoyEmulator.style("background-color", "#8b8b8b");
  gameBoyEmulator.style("border", "10px solid #000");
  gameBoyEmulator.style("border-radius", "10px");
  gameBoyEmulator.style("padding", "20px");
  gameBoyEmulator.style("box-shadow", "0 0 20px rgba(0, 0, 0, 0.8)");

  // Set styles for the button container
  buttonContainer.style("display", "flex");
  buttonContainer.style("align-items", "center");
  buttonContainer.style("justify-content", "space-between");
  buttonContainer.style("margin-top", "20px");

  // Set styles for the arrow buttons container
  arrowButtons.style("display", "flex");
  arrowButtons.style("flex-direction", "column");
  arrowButtons.style("align-items", "center");
  
  // Set styles for the action buttons container
  actionButtons.style("display", "flex");
  actionButtons.style("align-items", "center");
}

function draw() {
  background(51);
}
```

## テキストスタイルの設定

```javascript
// Add styles
scoreContainer.style("position", "absolute");
scoreContainer.style("margin-left", "340px");
scoreContainer.style("color", "#fff");
scoreContainer.style("margin-top", "5px");

// Add styles
gameBoyText.style("margin", "10px 145px");
gameBoyText.style("font-size", "25px");
gameBoyText.style("color", "#fff");
gameBoyText.style("background-color", "#0077b6");
gameBoyText.style("padding", "5px");
gameBoyText.style("border-radius", "5px");
```

```javascript
let winWidth = 400;
let winHeight = 300;

function setup() {
  // Create the canvas (adjust width and height as needed)
  let canvas = createCanvas(winWidth, winHeight);

  // Create the Game Boy emulator container
  let gameBoyEmulator = createDiv();
  gameBoyEmulator.id("game-boy-emulator");

  // Create the game container
  let gameContainer = createDiv();
  gameContainer.id("game-container");

  // Create the score container
  let scoreContainer = createDiv("Score: ");
  scoreContainer.id("score-container");
  //Create the score element in paragraph
  let scoreSpan = createP("0");
  scoreSpan.id("score");

  // Create the Game Boy text
  let gameBoyText = createDiv("GameBoy");
  gameBoyText.id("game-boy-text");

  // Create the button container
  let buttonContainer = createDiv();
  buttonContainer.id("button-container");

  // Create the arrow buttons container
  let arrowButtons = createDiv();
  arrowButtons.id("arrow-buttons");

  // Create the left and right buttons container
  let leftRightButtons = createDiv();

  leftRightButtons.id("leftRightButton");

  // Create the action buttons container
  let actionButtons = createDiv();
  actionButtons.id("action-buttons");

  // Select the page's body element and
  // Return it wrapped in a p5.Element
  let body = select('body');

  // Add the gameboyEmulator to the body element
  body.child(gameBoyEmulator);

  // Add containers to the main container
  gameBoyEmulator.child(gameContainer);
  gameBoyEmulator.child(gameBoyText);
  gameBoyEmulator.child(buttonContainer);

  // Add elements to their respective containers
  gameContainer.child(scoreContainer);
  gameContainer.child(canvas);
  scoreContainer.child(scoreSpan);
  buttonContainer.child(arrowButtons);
  buttonContainer.child(actionButtons);

  // Set styles for the Game Boy emulator container
  gameBoyEmulator.style("background-color", "#8b8b8b");
  gameBoyEmulator.style("border", "10px solid #000");
  gameBoyEmulator.style("border-radius", "10px");
  gameBoyEmulator.style("padding", "20px");
  gameBoyEmulator.style("box-shadow", "0 0 20px rgba(0, 0, 0, 0.8)");

  // Set styles for the button container
  buttonContainer.style("display", "flex");
  buttonContainer.style("align-items", "center");
  buttonContainer.style("justify-content", "space-between");
  buttonContainer.style("margin-top", "20px");

  // Set styles for the arrow buttons container
  arrowButtons.style("display", "flex");
  arrowButtons.style("flex-direction", "column");
  arrowButtons.style("align-items", "center");

  // Set styles for the action buttons container
  actionButtons.style("display", "flex");
  actionButtons.style("align-items", "center");
  
  // Add styles
  scoreContainer.style("position", "absolute");
  scoreContainer.style("margin-left", "340px");
  scoreContainer.style("color", "#fff");
  scoreContainer.style("margin-top", "5px");

  // Add styles
  gameBoyText.style("margin", "10px 145px");
  gameBoyText.style("font-size", "25px");
  gameBoyText.style("color", "#fff");
  gameBoyText.style("background-color", "#0077b6");
  gameBoyText.style("padding", "5px");
  gameBoyText.style("border-radius", "5px");
}

function draw() {
  background(51);
}
```

参考:https://p5js.org/tutorials/creating-styling-html/