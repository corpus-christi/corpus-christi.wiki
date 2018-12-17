[Communicating Events](https://www.youtube.com/watch?v=EYyHIMmilUY) (4:57)

Suppose you want to share data between the app and the component. In general, you send data down (into components and sub-components) using props and emit data up using events.

## Props
[Official docs](https://vuejs.org/v2/guide/components-props.html)

Props are custom html attributes we can add to our components. Let's remove the click action for our button, and add ```count``` as a prop rather than as data. This way, the component isn't responsible for the data.
```
Vue.component('special-button', {
  props: ['count'],
  template: `
    <button>
      This is a special button. {{ count }}
    </button>
    `
})
```
To pass in a value for ```count```, it's as simple as this
```
<special-button count="3"></special-button>
```
Instead of passing in 3, let's store it in the data of our app and pass it in.
```
Vue.component('special-button', {
  props: ['count'],
  template: `
    <button>
      This is a special button. {{ count }}
    </button>
    `
})

var app = new Vue({
  el: '#my-app',
  data: {
    myCount: 3
  }
});
```
To pass it in, we use ```v-bind``` since this is now a dynamic prop (from a variable).
```
<special-button v-bind:count="myCount"></special-button>
```
There's shorthand for this! You can remove ```v-bind``` and just leave the ```:```
```
<special-button :count="myCount"></special-button>
```
Side note: props should be named with camelCase in JavaScript but will be properly read in from html as hyphen-delimited.
## Emitting Events
[Official docs](https://vuejs.org/v2/guide/components-custom-events.html)

Let's add the functionality back into our button. The button component doesn't have direct access to the ```myCount``` data, so we need to emit an event to the app to tell it to update the value.
Here's the full code:
```
<div id="my-app">
  <div>{{ myCount }}</div>
  <special-button :count="myCount" @add-to-counter="myCount++"></special-button>
</div>
<script src="https://cdn.jsdelivr.net/npm/vue@2.5.17/dist/vue.js"></script>
<script>
Vue.component('special-button', {
  props: ['count'],
  template: `
    <button @click="increment">
      This is a special button. {{ count }}
    </button>
    `,
  methods: {
    increment() {
      this.$emit('add-to-counter');
    }
  }
})

var app = new Vue({
  el: '#my-app',
  data: {
    myCount: 3
  },
});
</script>
```
A few things have happened. We've added back in the ```@click``` for our component's button. The increment function now emits an event called "```add-to-counter```". This event is listened for with the ```@add-to-counter``` attribute on the event which contains the event handler. This event handler should be a method within the app if it's any longer than one line.

Now that the buttons share data, and can have custom event listeners, we can do something interesting like this:
```
  <special-button :count="myCount" @add-to-counter="myCount++"></special-button>
  <special-button :count="myCount" @add-to-counter="myCount+=2"></special-button>
  <special-button :count="myCount" @add-to-counter="myCount+=3"></special-button>
```
