## Other Functions

Modbuttons contains multiple standalone functions as well, used for managing buttons or other purposes


***

`Slerp(start, stop, amt)`

  a simple modification of [the p5js lerp function](https://p5js.org/reference/p5/lerp/) which is has its amt parameter clamped between 0 and 1

`SlerpColor(c1, c2, amt)`

  a simple modification of [the p5js lerpColor function](https://p5js.org/reference/p5/lerp/) which is has its amt parameter clamped between 0 and 1

`saveButtonStatus()` returns array

  returns the value of every button's current `hidden` and `active` values

  intended for use alongside the `loadButtonStatus(status)` function

`loadButtonStatus(status)`

  sets the `hidden` and `active` values of every button according to the status array

  intended for use alongside `saveButtonStatus()`

`disableAllButtons()`

  hides and disables all buttons

### miscellaneous 
***

all buttons and subclasses are placed in the array `p5.prototype.buttons` when they are created

allows several functions, including `p5.prototype.updateButtons()`, to run


`p5.prototype.updateButtons()`

  updates all buttons, automatically run after `draw()`

  you do not need to run this function yourself, if you need to draw or update a button early, use its `draw()` and/or 'update()` function instead