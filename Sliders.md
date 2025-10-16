## The Slider Class

the slider class allows you to create sliders, with several different modes and parameters

sliders are a subclass of [buttons](https://github.com/yetyeeter1337/Modbuttons/wiki/Button), and inherit all of their values and functions

sliders have a different `check` function and default `render` function


***

### constructor

`new slider(
  type ("circle" or "box"),
  vertical (bool),
  x, y
)`
`type` defines the shape of the slider's button
`vertical` defines whether the slider is vertical (true) or horizontal (false)


***

### input values

`Slength`: number
 
  the length of the slider in pixels, (x,y) is the bottom or leftmost point

`smooth`: bool

  whether the slider is smooth or segmented

`segments`: int

  how many segments the slider can go between, evenly divided

**NOTE:** `width`, `height`, and `radius` affect the size of the slider's selectable part


***

### output values

`value`: num
  
  in smooth mode, this is how many pixels the from the origin the slider's button is

  in segmented mode, this is how many segments the button has passed from the origin, starting at zero

`timeSinceValueChange`: num

  how long (in seconds) since the slider's value has changed

***

### functions

`onValueChange(deltaValue)`

  runs whenever the slider's value is changed

  `deltaValue` is how much the slider's value has changed since the last frame