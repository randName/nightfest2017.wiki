# Introduction
The entire tunnel surface can be thought of as a bounded region on the xy-plane, and the LEDs being points on it. By using the coordinates and other parameters, graphics and animations can be generated parametrically.

Khan Academy had a collaboration with Pixar to create [Pixar in a Box](https://www.khanacademy.org/partner-content/pixar), which is a series of videos on some useful concepts. But the relevant topics/videos will be linked in later sections.

Refer to the [coding reference](./Coding-Reference) for the variables used below.

**Note**: While only coordinates and specific parameters are mentioned, any state variables can also be stored and used in calculations.

# Colour
[Pixar in a Box - Color](https://www.khanacademy.org/partner-content/pixar/color) - RGB color model & HSL color model

To determine the colour of an LED, a transformation can be applied to its coordinates to obtain a RGB (or HSL) value.

The HSL colourspace is more suitable when only the hue needs to be adjusted. It is also easy to control brightness.

*To be completed*

# Shapes
[Pixar in a Box - Rigging](https://www.khanacademy.org/partner-content/pixar/pixar-rigging) - Representing a shape object in code

Shapes are just a bunch of selected points. To see if a particular LED should be lit up, the coordinates of the LED are checked against the desired equation. If a LED is off, only the L value needs to be set to 0 in the case of HSL. If RGB is used, all 3 values need to be set to 0.

**Note**: The axes are not of the same scale, i.e. a difference of 0.1 represents different lengths in each axis. This means that if a regular shape is desired, the dimensions need to be scaled appropriately.

## Circles/Ellipses
There are 3 parameters that define a circle: the location of the center (`cx`, `cy`) and the radius (`r`). To determine if a point lies in a circle, the distance to the center should be less than or equals to the radius. But as mentioned, the axes are not to scale; the `x` axis is much sparser and thus needs to be multiplied by a factor (empirically determined to be ~5).

    if ( hypot((x - cx) * 5, y - cy) <= r ) // light up LED

**Note**: As `hypot` takes the square root, it can be slow on hardware as it uses floating point math. The workaround is to square both sides of the equation: `sq((x - cx) * 5) + sq(y - cy) <= sq(r)`.

For an ellipse, each axis has its scaling factor. The magnitude of `r` will be different from a circle of comparable size.

## Unfilled circles/ellipses
Similar to above, but instead of checking just the upper bound, the distance should be within a certain range from the center (`b`, thickness). The same adjustments can be made for ellipses.

    if ( abs(hypot(x - cx, y - cy) - r) <= b ) // light up LED

`abs(a) <= b` is just a lazy way of writing `-b <= a <= b` (which actually needs to be split into 2 statements).

# Animation
[Pixar in a Box - Animation](https://www.khanacademy.org/partner-content/pixar/animate)

To animate graphics, the `t` and `dt` values can be used. The same warning about axis scales apply.

## Affine Transformations
While all affine transformations can be done with the appropriate tranformation matrix, it is often simpler to apply individual transformations separately.

### Translation
Translating a shape requires a velocity vector (`vx`, `vy`) that determines both the speed and direction of movement.

    cx += vx * dt;
    cy += vy * dt;

### Rotation
Rotating a shape requires the speed of rotation (`vr`). The elements of the [rotation matrix](https://en.wikipedia.org/wiki/Rotation_matrix) are calculated:

    cos_t = cos(vr * dt);
    sin_t = sin(vr * dt);

For each coordinate parameter, the new coordinates are obtained with

    new_x = x * cos_t - y * sin_t;
    new_y = x * sin_t + y * cos_t;

## Movement along a path
Obtain the [parameteric form](https://en.wikipedia.org/wiki/Parametric_equation) of the path, and use `t` as the parameter (appropriately scaled). Update the center of the object accordingly.

# Advanced topics

## Patterns
[Pixar in a Box - Patterns](https://www.khanacademy.org/partner-content/pixar/pattern)

### Rain
*To be completed*