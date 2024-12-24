## The Dial Class

the dial class allows you to create dials

dials are a subclass of [buttons](https://github.com/yetyeeter1337/Modbuttons/wiki/Button) and inherit all their functions and values

dials have different 'check' and default 'render' functions from buttons

**IMPORTANT NOTE:** dials use the `DEGREES` angle mode and not `RADIANS`

***

### constructor

`new slider(
  continuous (bool),
  x, y
)`

`continuous` defines whether or not the buttons value should be able to increase/decrease continuously

example: spinning a wheel (continuous) **vs** a dial with a limited amount of rotation (not continuous)


***

### input values

`segments`: int

  how many segments the dial can go between, evenly divided

  if zero or less the dial will be smooth instead

`minAngle`: num

 the minimum angle the dial can turn

 ignored in continuous mode

`maxAngle`: num

 the maximimum angle the dial can turn
 
 ignored in continuous mode

`originOffset`: num

  the number of degrees that the dial is rotated clockwise

  this changes what angle the dial counts as zero


***

### output values

`value`: num
  
  in smooth mode, this is how many degrees (0-360 clockwise) the from the origin the slider's button is

  in segmented mode, this is how many segments the dial has passed from the origin (clockwise), starting at zero

  in continuous mode, this value is uncapped in both directions

`timeSinceValueChange`: num

  how long (in seconds) since the slider's value has changed

`cos`: num

  the cosine value of the button's current angle

  provided for convenience

`sin`: num

  the sine value of the button's current angle

  provided for convenience



***

### functions

`onValueChange(deltaValue)`

  runs whenever the dial's value is changed

  `deltaValue` is how much the dial's value has changed since the last frame