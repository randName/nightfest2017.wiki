# Balls
## Setup
Create an array of 15 circles, each with
- center coords (`cx`, `cy`)
- velocity (`dx`, `dy`)
- color (`cl`)
```javascript
return {
    c: Array.from({length: 15}, ()=>({
        cx: rand(), cy: rand(),
        dx: rand(), dy: rand(),
        cl: rand()
    }))
}
```
## Loop
```javascript
state.c = state.c.map(function(v){
    // v refers to a single circle from the above array

    v.cx += v.dx * dt * 0.1; // move x

    if (v.cx > 1) {    // if reached the edge
        return {
            cx: 0;      // go back to start
            cy: rand(), // and
            dx: rand(), // reset
            dy: rand(), // everything
            cl: rand(), // (also don't bother with y)
        }
    }

    v.cy += v.dy * dt * 0.1; // move y

    if ( v.cy < 0 || v.cy > 1 ) { // if reached the edge
        v.dy = -v.dy;             // bounce (reflect y velocity)
    }

    return v
});
```
## Output
```javascript
var hue = 0, lum = 0; // default to off

// find the index of the circle that contains this point
// for each circle, determine if the point is in the circle (of radius 0.1)
// if multiple circles are on the point, it returns the first one from the array
var cn = state.c.findIndex(v => (hypot((x - v.cx) * 5, y - v.cy) <= 0.1));

if ( cn != -1 ) { // if no circles are on the point, cn is -1
    // turn it on
    lum = 0.5;

    // get the color of the circle and shift it by the time that has passed
    hue = state.c[cn].cl + t*0.0001;
}

return color.setHSL(hue, 1.0, lum);
```

# Rain
## Setup
```javascript
// todo
```
## Loop
```javascript
// todo
```
## Output
```javascript
// todo
```
