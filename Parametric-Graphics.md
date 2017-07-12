# Introduction
The entire tunnel surface can be thought of as a bounded region on the xy-plane, and the LEDs being points on it. By using the coordinates and other parameters, graphics and animations can be generated parametrically

Refer to the [coding reference](./Coding-Reference) for the variables used below.

# Colour
To determine the colour of the LED, a transformation is applied to its coordinates to obtain a RGB (or HSV) value.

*To be completed*

# Shapes
Shapes are just a bunch of selected points. To see if a particular LED should be lit up, the coordinates of the LED are checked against the desired equation.

## Circles
There are 3 parameters that define a circle: the location of the center (`cx`, `cy`) and the radius (`r`). To determine if a point lies in a circle, we check if the distance to the center is less than or equals to the radius.

    if ( hypot(x - cx, y - cy) <= r ) // light up LED

**Note**: As `hypot` takes the square root, it can be slow on hardware as it uses floating point math. The workaround is to square both sides of the equation: `sq(x - cx) + sq(x - cx) <= sq(r)`.

## Unfilled circles
Similar to circles, but instead of checking if the distance is less than or equals, we check that the distance is within a certain distance from the center (`b`, thickness).

    if ( abs(hypot(x - cx, y - cy) - r) <= b ) // light up LED

`abs(a) <= b` is just a lazy way of writing `-b <= a <= b` (which actually needs to be split into 2 statements).

## Rain

*To be completed*

# Animation
To animate graphics, we use the `t` and `dt` values.

*To be completed*