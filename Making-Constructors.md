# Making Constructors

At some point you have a program where you want a circle. Easy, we can just declare it using pretty standard object syntax.

```
var myCircle = {x: 0, y: 0, r: 5, color: 'red'};
```
Then you realize you need a lot of them, and maybe they need to be randomized a little. Fine, we'll just do what we did, but in a loop.
```
var circles = [];
for (var i = 0; i < 1000; i++) {
  var randX = Math.floor(Math.random() * 100);
  var randY = Math.floor(Math.random() * 100);
  var randR = Math.floor(Math.random() * 10);
  var circle = {x: randX , y: randY , r: randR, color: getRandomColor()};
  circles.push(circle)
}
```
You realize the inside of that loop should probably be put into a function...
```
var circles = [];
for (var i = 0; i < 1000; i++) {
  var circle = getRandomCircle();
  circles.push(circle);
}

function getRandomCircle() {
  var randX = Math.floor(Math.random() * 100);
  var randY = Math.floor(Math.random() * 100);
  var randR = Math.floor(Math.random() * 10);
  return {x: randX , y: randY , r: randR, color: getRandomColor()};
}
```

You sit back and say it looks a lot cleaner.

But you forgot how simple JavaScript constructors are to make. You basically put all the effort into making one. But didn't. Next time, maybe you'll remember it looks nicer this way.

```
var circles = [];
for (var i = 0; i < 1000; i++) {
  circles.push(new RandomCircle());
}

function RandomCircle() {
  this.x = Math.floor(Math.random() * 100);
  this.y = Math.floor(Math.random() * 100);
  this.r = Math.floor(Math.random() * 10);
  this.color = getRandomColor();
}
```

```RandomCircle``` is a weird class, so maybe it should be like this.

```
var circles = [];
for (var i = 0; i < 1000; i++) {
  var circle = getRandomCircle();
  circles.push(circle);
}

function getRandomCircle() {
  return new Circle(
    Math.floor(Math.random() * 100),
    Math.floor(Math.random() * 100),
    Math.floor(Math.random() * 10),
    getRandomColor()
  );
}

function Circle(x, y, r, color) {
  this.x = x;
  this.y = y;
  this.r = r;
  this.color = color;
}
```