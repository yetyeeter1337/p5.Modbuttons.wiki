## The Button Class

the button class is used to create buttons (as the name suggests)  
  
  

***
### constructor
`new button(type ("circle" or "box"), x,y)`
type is the shape of the button's detection

***
### input values:
x,y is the top left corner of the rectangle in box mode
x,y is the center of the circle in circle mode

`active`: bool

 whether the button's logic should run

`hidden`: bool

 whether the button should not be drawn


`width`: num

`height`: num

 used in box mode, sets the width and height of the button

`radius`: num
 
 the radius of the circle in circle mode

`fill`: p5js color/array

 the fill color of the button, used in default rendering

`stroke`: p5js color/array

 stroke color of the button, used in default rendering

`strokeWeight`: num

 the size of the stroke in pixels

***
### output values:

`pressed`: bool

 whether the button is pressed

`hover`: bool

 whether the mouse is over the button

`timeSinceHoverChange`: num 

 how long (in seconds) since the value of `hover` has changed

 useful for effects

`timeSincePressedChange`:

 how long (in seconds) since the value of `pressed` has changed

 useful for effects

***
### functions:

`render()`

 defines how the button looks

 this function is intended to be overwritten

`check()`

 the functionality of the button, not recommended to be overwritten unless you really need or want to rewrite the button's detection code

`update()`

 runs the logic of the button if active, use when you want to update the button early

 should not be overwritten

`draw()`

 draws the button if not hidden, use when you want to draw the button early

 should not be overwritten

`onUpdate()` `onHoverBegin()` `onHoverEnd()` `onPress()` `onPressBegin()` `onPressEnd()`

 onPress runs every update when the button is held down

 event functions, do (mostly) nothing by default

 intended to be overwritten