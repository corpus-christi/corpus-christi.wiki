# Making and Using Vue Components
[Intro to Components](https://www.youtube.com/watch?v=EAONyIKrZN0) (7:08)

[Official docs](https://vuejs.org/v2/guide/components.html)

## Registering your component
To register a component, we simply need to use the ```Vue.component``` function and provide a name and a template to the options dictionary.
```
Vue.component('special-button', {
  template: '<button>This is a special button.</button>'
})
```
Now we have a custom html tag to use. Try it out!
```
<div id="my-app">
  <special-button></special-button>
</div>
<script src="https://cdn.jsdelivr.net/npm/vue@2.5.17/dist/vue.js"></script>
<script>
Vue.component('special-button', {
  template: '<button>This is a special button.</button>'
})

var app = new Vue({
  el: '#my-app',
});
</script>
```

## Data within components

Components can contain their own data, similar to how our app does.
```
Vue.component('special-button', {
  template: '<button>This is a special button. {{ count }}</button>',
  data: function () {
    return {
      count: 0
    }
  }
})
```
The main thing to notice here is that data is not paired with an object anymore, but rather a function that returns an object. This is important to ensure different instances of a component can keep their data separate.

We can use our ES6 shortcut here again.
```
Vue.component('special-button', {
  template: '<button>This is a special button. {{ count }}</button>',
  data() {
    return {
      count: 0
    }
  }
})
```
## Methods within components
These work just the same as before in our Vue instance.

Try out this simple example.
```
<div id="my-app">
  <special-button></special-button>
  <special-button></special-button>
  <special-button></special-button>
</div>
<script src="https://cdn.jsdelivr.net/npm/vue@2.5.17/dist/vue.js"></script>
<script>
Vue.component('special-button', {
  template: `
    <button @click="increment">
      This is a special button. {{ count }}
    </button>
    `,
  data: function () {
    return {
      count: 0
    }
  },
  methods: {
    increment() {
      this.count++;
    }
  }
})

var app = new Vue({
  el: '#my-app',
});
</script>
```

