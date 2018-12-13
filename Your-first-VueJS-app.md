## Your first VueJS app.
* [Vue.js 2.0 In 60 Minutes](http://www.youtube.com/watch?v=z6hQqgvGI4Y) (1:01:46)
* [Why Vue?](https://www.youtube.com/watch?v=p1iLqZnZPdo) (6:10)

Videos are nice, but you'll learn much more by working through this tutorial.

Forget npm, cli-tools, webpack, and whatever else for now (or if you don't know them yet, don't worry about them yet). We can still do cool things with Vue!
Create a new html file and import vue.js from the cdn.

```<script src="https://cdn.jsdelivr.net/npm/vue@2.5.17/dist/vue.js"></script>```

Use the provided ```Vue``` class to create a new Vue instance.

```var app = new Vue({});```

The object passed into this constructor will define many things about our Vue app.

First is the element that this app should inhabit. We send it a [query selector string](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors) as the value of the key ```el``` to let it know what element to target.

So far we have:
```
<div id="my-app"></div>

<script src="https://cdn.jsdelivr.net/npm/vue@2.5.17/dist/vue.js"></script>

<script>
var app = new Vue({
  el: '#my-app',
});
</script>
```

## So, what can it do?
Let's experiment with the most basic and most useful part of Vue: data binding.
We'll use the Vue's built in data object to store a message. 
```
var app = new Vue({
  el: '#my-app',
  data: {
    message: 'Hello World!'
  }
});
```

To display it on the screen, we can insert it into our app element using the double curly-brace template syntax.

```<div id="my-app">{{ message }}</div>```

Not too exciting, but we're displaying stuff straight from our JavaScript variables, which seems pretty useful.
This is extra evident if we do something like this:
```
    message: 'Hello World!' + Math.random()
```
Now you'll see something different every time the page loads.

We can 2-way bind the message to a text input using the ```v-bind``` attribute, so changing the variable changes the input's field, and changing the field changes the variable.
Our app div now looks like this:
```
<div id="my-app">
  <div>{{ message }}</div>
  <input type="text" v-model="message">
</div>
```
Try it out!

```
<div id="my-app">
  <div>{{ message }}</div>
  <input type="text" v-model="message">
</div>

<script src="https://cdn.jsdelivr.net/npm/vue@2.5.17/dist/vue.js"></script>

<script>
var app = new Vue({
  el: '#my-app',
  data: {
    message: 'Hello World!'
  }
});
</script>
```

## Loops and conditionals
The following is a quick example to look at, displaying how we can use the special Vue attributes ```v-for``` and ```v-if``` to accomplish some simple things. You can probably figure out the syntax and usage of these two attributes just by looking.
```
<div id="my-app">
  <input type="checkbox" v-model="visible"> Show
  <div v-if="visible">
    <ul>
      <li v-for="msg in messages">
	    {{ msg }}
      </li>
    </ul>
  </div>
</div>
<script src="https://cdn.jsdelivr.net/npm/vue@2.5.17/dist/vue.js"></script>
<script>
var app = new Vue({
  el: '#my-app',
  data: {
    visible: true,
    messages: [
      'Hello,',
      'you',
      'look',
      'great,',
      'today!'
    ]
  }
});
</script>
```
Main takeaways: 
 * Vue lets us easily bind JavaScript variables to things on the DOM.
 * The Vue app lives inside a targeted element.
 * The html app element knows about keys on the data object passed into Vue.
 * Special Vue attributes (directives) also know about them and help us do cool things.

Now you know the basics! Make sure to check out the [docs](https://vuejs.org/v2/guide/)!