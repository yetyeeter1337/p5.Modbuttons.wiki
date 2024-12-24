## Customization

Modbuttons is designed around being customizable, and as such much of it is intended to be modified.

This page is intended to go over how to customize buttons, however, this is not a strict guide.

If you know what you're doing, customizing Modbuttons should (hopefully) be fairly intuitive.


### modifying a button (tutorial)
***

Buttons can be created outside or inside of `setup()`, they should only be created once.

```js
let testButton = new Button("box", 100, 100)
```
![image](https://github.com/user-attachments/assets/1dc62f29-a855-4465-94e5-961b34d39f2f)


So you've created a button, great, but it looks... really boring. How do we fix that?

To change the look of the button, we can change the button's `render` function.

By default, the button's render function looks like this:

```js
   if(this.type == "BOX"){
      fill(this.fill)
      stroke(this.stroke)
      strokeWeight(this.strokeWeight)
      rect(this.x, this.y, this.width, this.height)
    }else if(this.type == "CIRCLE"){
      fill(this.fill)
      stroke(this.stroke)
      strokeWeight(this.strokeWeight)
      circle(this.x, this.y, this.radius * 2)
    }
```
All its doing is drawing a rectangle or a circle depending on the mode, this is mostly intended as a placeholder.

Unless you are going to be changing the button's type during execution, we don't really need to care about the mode.

All buttons are just objects, so to change `render`, we just need to assign it a new function.

```js
testButton.render = function(){
  // new code goes in here
}
```
In any of the button's functions, all of the button's values can be accessed using the `this` keyword.

Lets put the button's default box rendering code into the render function so we can actually see it.

```js
testButton.render = function(){
  fill(this.fill)
  stroke(this.stroke)
  strokeWeight(this.strokeWeight)
  rect(this.x, this.y, this.width, this.height)
}
```
Great! You've made a custom render function, but it still looks exactly the same.

### Custom Values
***

Lets change the width and height.

```js
testButton.width = 120
testButton.height = 40
```

Your button should now look like this:

![image](https://github.com/user-attachments/assets/3e087502-74db-42b4-9374-91c866929b4c)

Since buttons are just objects, we can add whatever value to them we want.

Lets add a text value:
```js
testButton.text = "BUTTON!1!!"
```

The button is now storing a text value, but it isn't actually doing anything with it, lets fix that.

In `testButton.render`, add the following code:
```js
testButton.render = function(){
  // the rest of the code

  textAlign(CENTER, CENTER) // aligns the text to the center of the button
  textSize(15)
  noStroke() // disables drawing the stroke of the text, because it looks bad (in my opinion)
  fill(0) // sets the text color to be black
  text(this.text, this.x, this.y, this.width, this.height)
}
```

And now it should look like this:

![image](https://github.com/user-attachments/assets/04b86664-898d-4513-b1ea-773222deea3e)

Generally, it's good practice to make value to you might want to change a variable, so lets do that.
```js
testButton.textSize = 15
testButton.textColor = [0,0,0] // color objects can only be created within setup, but p5js also accepts arrays for colors

testButton.render = function(){
  // the rest of the code

  textAlign(CENTER, CENTER) // aligns the text to the center of the button
  textSize(this.textSize)
  noStroke() // disables drawing the stroke of the text, because it looks bad (in my opinion)
  fill(this.textColor) // sets the text color to be black
  text(this.text, this.x, this.y, this.width, this.height)
}
```

### Detecting When Hovered and/or Pressed
***

Our button still is unresponsive to pressing or hovering.

Buttons include a `pressed` and `hover` value, which indicate whether the user is pressing or hovering over the button.

they also include several "event" functions: `onHoverBegin()` `onHoverEnd()` `onPressBegin()` `onPressEnd()`

These automatically run whenever their events happen.

Lets make the button change color when hovered using `onHoverBegin()` and `onHoverEnd()`
```js
testButton.onHoverBegin = function(){
  cursor(HAND) // sets the mouse cursor to the hand image
  this.fill = [0,0,0]
  this.textColor = [255,255,255]
}

testButton.onHoverEnd = function(){
  cursor() // resets the mouse cursor
  this.fill = [255,255,255]
  this.textColor = [0,0,0]
}
```

The button should now look like this when hovered:

![image](https://github.com/user-attachments/assets/6bc8ae56-a07b-4943-aa97-944e648fa55a)

### Animated Effects
***

**WIP**

tips:

  Store the current value of any values/colors you want to animate during the event function, and then use `Clerp` in the `render` function to lerp between that value and and the destination value.
 This will prevent animations from looking choppy if they are interrupted before they are finished.

Example:
```js
testButton.Pfill = testButton.fill

testButton.PtextColor = testButton.textColor

testButton.render = function(){
  let Htimer = this.timeSinceHoverChange // for convenience
  
  if(this.hover){
    this.fill = ClerpColor(this.Pfill, [0,0,0], Htimer*2)
    this.textColor = ClerpColor(this.PtextColor, [255,255,255], Htimer*2)
  }else{
    this.fill = ClerpColor(this.Pfill, [255,255,255], Htimer*2)
    this.textColor = ClerpColor(this.PtextColor, [0,0,0], Htimer*2)
  }

  // the rest of the code
}

testButton.onHoverBegin = function(){
  cursor(HAND) // sets the mouse cursor to the clicky hand
  this.Pfill = this.fill
  this.PtextColor = this.textColor
}

testButton.onHoverEnd = function(){
  cursor() // resets the mouse cursor
  this.Pfill = this.fill
  this.PtextColor = this.textColor
}
```

This will make the button fade between the two colors when hovered/unhovered.