# What is JSON?
[What is JSON? - 3 Minutes of Code](https://www.youtube.com/watch?v=sSL2to7Jg5g)

This is an example of an object I might use in my JavaScript Code:
```
var circle = {
  x: 10,
  y: 20,
  r: 5,
  color: 'red'
}
```
All JavaScript objects can basically be seen as hash tables or dictionaries. They have key-value pairs. To access the value of ```circle```'s x we use either ```circle.x``` or ```circle['x']```.

JSON stands for JavaScript Object Notation. JSON is a format for defining such an object, and it's not necessarily specific to being used with JavaScript. You'll see JSON used to pass data throughout all levels of a multi-tier web app. It's obviously easiest to work with in JavaScript, though.

So the above declaration is definitely JavaScript and not JSON. Here's why:
1. Use of ```var``` and ```=``` indicate that the code is storing a variable somewhere. JSON isn't a coding language and can't do this.
2. Single quotes are used. JSON requires exclusive use double quotes around strings. (You could still do something like ```{"message": "don't die"}```)
3. Keys (such as ```x``` and ```y```) don't have quotes. Valid JSON must have all keys wrapped as strings.

Thankfully, you'll always have the JSON library available to you wherever you're writing JavaScript, so we have an easy way to convert our JavaScript object to JSON.
```
JSON.stringify(circle)
// returns "{"x":10,"y":20,"r":5,"color":"red"}"
```
This line of code will return a string that has the properties of ```circle``` but in valid JSON. Let's take the inside of this string and save it in another file.
```
// circle.json

{"x":10,"y":20,"r":5,"color":"red"}
```
To make it more pleasant to read, we might separate the properties on different lines. We can space out the keys and values too.
```
// circle.json

{
  "x": 10,
  "y": 20,
  "r": 5,
  "color": "red"
}
```
Let's say we somehow loaded the contents of this file in to a string variable named ```circleString```. To convert it to an actual object we'll just use
```
var circle = JSON.parse(circleString)
```
### Types of things you can store
#### Numbers
You see me storing ```10``` for under the property of ```x``` above. You can store decimals, and even scientific notation.
```
// still valid JSON

{
  "x": 10,
  "y": 20,
  "r": 4.75,
  "score": 2.1e4
}
```
#### Strings
Pretty self-explanatory, but with a couple things to note. Escape Characters
