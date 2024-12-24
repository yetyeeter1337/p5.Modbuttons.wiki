# Setup
to use Modbuttons, place the Modbuttons.js in your project and then add the following line of code to your index.html file before your sketch but after p5js:
```html
  <script src="modbuttons.js"></script>
```
the `updateButtons()` function must be placed in your draw function in order for Modbuttons to work, preferrably at the end
```js
  function draw() {
    // your code

    updateButtons()
  }
```

Modbuttons contains an array `buttons`

this stores every button created, and is used by several functions, including `updateButtons`, as such, overwriting this value will likely break Modbuttons, so don't do that ok
```js
  buttons = "on my coat" // NO
  let buttons = 2 // DO NOT
```