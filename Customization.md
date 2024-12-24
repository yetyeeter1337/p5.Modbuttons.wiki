## Customization

Modbuttons is designed around customizable, and as such much of it is intended to be modified

this page is intended to go over how to customize buttons, however, this is not a strict guide

if you know what you're doing, customizing Modbuttons should (hopefully) be fairly intuitive


### modifying a button (tutorial)
***

buttons can be created outside or inside of `setup()`, they should only be created once

```js
let testButton = new Button("box", 100, 100)
```
![image](https://github.com/user-attachments/assets/1dc62f29-a855-4465-94e5-961b34d39f2f)


So you've created a button, great, but it looks... really boring. How do we fix that?

to change the look of the button, we can change the button's `render` function

by default, the button's render function looks like this:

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
all its doing is drawing a rectangle or a circle depending on the mode, this is mostly intended as a placeholder

unless you are going to be changing the button's type during execution, we really don't need to care about the mode

all buttons are just objects, so to change `render`, we just need to assign it a new function

```js
testButton.render = function(){
  // new code goes in here
}
```
in any of the button's functions, all of the button's values can be accessed using the `this` keyword

lets put the button's default box rendering code into the render function so we can see it

```js
testButton.render = function(){
  fill(this.fill)
  stroke(this.stroke)
  strokeWeight(this.strokeWeight)
  rect(this.x, this.y, this.width, this.height)
}
```
great! you've made a custom render function, but it still looks exactly the same.

### custom values
***

lets change the width and height

```js
testButton.width = 120
testButton.height = 40
```

it should now look like this:

![image](https://github.com/user-attachments/assets/3e087502-74db-42b4-9374-91c866929b4c)

since buttons are just objects, we can add whatever value to them we want

lets add a text value
```js
testButton.text = "BUTTON!1!!"
```

the button is now storing a text value, but it isn't doing anything with it, lets fix that

in `testButton.render`, add the following code:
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

and now it should look like this:

![image](https://github.com/user-attachments/assets/04b86664-898d-4513-b1ea-773222deea3e)

generally, its good practice to make value to you might want to change a variable, so lets do that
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

### detecting when hovered and/or pressed
***

our button still is unresponsive to pressing or hovering

buttons include a `pressed` and `hover` value, which indicate whether the user is pressing or hovering over the button

they also include several "event" functions: `onHoverBegin()` `onHoverEnd()` `onPressBegin()` `onPressEnd()`

these automatically run whenever their events happen

lets make the button change color when hovered using `onHoverBegin()` and `onHoverEnd()`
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

the button should now look like this when hovered:

![image](https://github.com/user-attachments/assets/6bc8ae56-a07b-4943-aa97-944e648fa55a)

### animated effects
***

**WIP**

tips:

  store the current value of any values/colors you want to animate during the event function, and then use `Clerp` in the `render` function to lerp between that value and and the destination value.
 this will prevent animations from looking choppy if they are interrupted before they are finished

example:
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

this will make the button fade between the two colors when hovered/unhovered