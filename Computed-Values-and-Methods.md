# Computed Values and Methods
## The ```computed``` property
[Official docs](https://vuejs.org/v2/guide/computed.html) (pretty good explanation - also goes into ```watch``` which I didn't talk about)

Before, we included a ```data``` property which stored an object in the object passed in the Vue constructor. Now, we'll look into the computed property. This looks something like so:
```
<div id="my-app">
  <div>{{ message }}</div>
  <div>{{ bangMessage }}</div>
  <input type="text" v-model="message">
</div>
<script src="https://cdn.jsdelivr.net/npm/vue@2.5.17/dist/vue.js"></script>
<script>
var app = new Vue({
  el: '#my-app',
  data: {
    message: 'Hello World!'
  },
  computed: {
    bangMessage() {
      return this.$data.message + '!';
    }
  }
});
</script>
```
A few things that maybe don't make sense immediately.

First, there's new ES6 shortcut for putting functions in objects.
Now, we can take this
```
var obj = {
  x: 1,
  update: function() {
    this.x += 1;
  }
}
```
and turn it into this
```
var obj = {
  x: 1,
  update() { // yay! this line is shorter
    this.x += 1;
  }
}
```

which is what you see in the ```bangMessage``` declaration above.

Second, I include ```this.$data.message``` to show you how to access our Vue data object. ```this.message``` would also work for now, but later we'll have to use the ```$data```, and I don't want it to be surprising then.

Last, ```bangMessage``` is a function that returns something, but the html doesn't need parentheses after the name. The details are a little hard to explain, but, basically, Vue assumes you're not wanting to display a function definition, so calling it would be redundant.

That's basically the idea of computed values. If you have data, and want to display something calculated from the data, use the computed property.

## Methods
[Official docs](https://vuejs.org/v2/guide/events.html)

Here's a simple example of using a method.
```
<div id="my-app">
  <div>{{ message }}</div>
  <button @click="showMessage">Click Me</button>
  <input type="text" v-model="message">
</div>
<script src="https://cdn.jsdelivr.net/npm/vue@2.5.17/dist/vue.js"></script>
<script>
var app = new Vue({
  el: '#my-app',
  data: {
    message: 'Hello World!'
  },
  methods: {
    showMessage() {
      alert(this.message);
    }
  }
});
</script>
```
This time, I left out the ```$data```.
Note we have to use ```@click``` and not ```onclick```. It could be ```@click="showMessage"``` or ```@click="showMessage()"```. Use the latter for sending parameters. ```@click``` is actually shorthand for ```v-on:click```. You'll see more uses of ```v-on``` or ```@``` as you do more with Vue.

Methods can mutate data values.