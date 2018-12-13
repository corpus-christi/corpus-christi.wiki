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
Pretty self-explanatory, but with a couple things to note. The escape character is ```\```, and should pretty much only be used to include ```"``` and ```\``` in the string.

Let's store the string ```It's a \, known as "backslash"``` with the key ```desc```.
```
{
  "desc": "It's a \\, known as \"backslash\""
}
```

### Objects
Yes, you can store objects within objects.
```
{
  "first_name": "John Smith"
  "dog": {
    "name": "Fido"
  }
}
```

Within JavaScript, you can create objects by having them reference other objects. Thus, you can make self-referential objects.
```
var a = {};
a.child = a; // now a has a property "child" that references itself.
```
This kind of thing would result in an infinitely long string. ```JSON.parse``` will give you an error if you try to parse that.

### Arrays
Put any of the above things in arrays.
```
{
  "first_name": "John Smith"
  "superpowers": [
    "likable",
    "kind",
    "funny"
  ]
}
```
```
{
  "people": [
    {"name": "John Smith"},
    {"name": "Jane Doe"},
    {"name": "Tom Nurkkala"}
  ]
}
```
The outer most thing doesn't need to be an object. It doesn't seem very useful to make it a number or string, but having it be an array is sometimes what you want.
```
// people.json

[
  {"name": "John Smith"},
  {"name": "Jane Doe"},
  {"name": "Tom Nurkkala"}
]
```

Next: Leverage your JSON knowledge to create a [[Quick API/DB with json-server]].