# Fireflies
## Setup
You would not believe your eyes // if 10 million fireflies // lit up the world as I fell asleep
- center coords (`cx`, `cy`)
- movement group and lighting group (`m`, `r`)
```javascript
// generator
var gn = () => ({ cx: rand(), cy: rand(), m: rand(), r: rand()});

return {
    c: Array.from({length: 30}, gn)
}
```
## Loop
```javascript
var a, ct = Math.round(t%4); // wiggle based on timestep
state.c = state.c.map(function(v){
    a = (ct + Math.floor(v.m*4))%4;
    switch(a){
        case 1:  v.cy -= dt*0.08; break;
        case 2:  v.cy += dt*0.08; break;
        case 3:  v.cx -= dt*0.02; break;
        default: v.cx += dt*0.02; break;
    }
    return v
});
```
## Output
```javascript
var lum = 0; // default to off

// find the index of the circle that contains this point
// for each circle, determine if the point is in the circle (of radius 0.1)
// if multiple circles are on the point, it returns the first one from the array
var cn = state.c.findIndex(v => (hypot((x - v.cx) * 5, y - v.cy) <= 0.1));

if ( cn != -1 ) { // if no circles are on the point, cn is -1
    // turn it on, based on cycle
    lum = 0.31 + 0.2*sin(state.c[cn].r*2 + (t*5)%(2*PI));
}

return color.setHSL(0.55, 1.0, lum);
```

# Balls
## Setup
Create an array of 15 circles, each with
- center coords (`cx`, `cy`)
- velocity (`dx`, `dy`)
- color (`cl`)
```javascript
// generator
var gn = (r) => ({ cx: r?0:rand(), cy: rand(), dx: rand(), dy: rand(), cl: rand()});

return {
    gen: gn, // store the generator so we can use it later
    c: Array.from({length: 15}, gn)
}
```
## Loop
```javascript
state.c = state.c.map(function(v){
    // v refers to a single circle from the above array

    v.cx += v.dx * dt * 0.1; // move x

    if (v.cx > 1) {    // if reached the edge
        return state.gn(true); // return new circle
    }

    v.cy += v.dy * dt * 0.1; // move y

    if ( v.cy < 0 || v.cy > 1 ) { // if reached the edge
        v.dy *= -1;               // bounce (reflect y velocity)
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
    // 0.21+0.2*sin(state.c[cn].cl*2+(t*0.9)%(2*PI)) // freaky fading patterns
    // get the color of the circle and shift it by the time that has passed
    hue = state.c[cn].cl + t*0.1;
}

return color.setHSL(hue, 1.0, lum);
```

# Rain
## Setup
```javascript
var gn = (r) => ({ cx: rand(), cz: (r?1:rand())*0.8, dx: rand()-0.5, dz: rand()/4+0.75, cl: rand()});
return {
    gen: gn,
    c: Array.from({length: 15}, gn)
}
```
## Loop
```javascript
state.c = state.c.map(function(v){
    v.cz -= v.dz*dt*0.1;
    if (v.cz < 0) return state.gen(true);
    v.cx += v.dx*dt*0.01;
    return v
});
```
## Output
```javascript
var cn = state.c.findIndex(v=>(hypot((x-v.cx)*5,z-v.cz)<0.05));
return color.setHSL(0.6, 1.0, (cn!=-1)?0.5:0 );
```

# Spiral
## Setup
```javascript
// lrange(n) creates an array with n partitions of the range 0-1
// e.g. lrange(4) gives [0, 0.25, 0.5, 0.75]
var lrange = n => Array.from(Array(n).keys()).map(i=>i/n);

return {
    l: lrange(5)
}
```
## Loop
```javascript

```
## Output
```javascript
// check if the x, y lie within the specified bands
var check = state.l.some(i => abs((((x-i+t*0.0001)%1)*4)-y) < 0.02);
return color.setHSL(z+t*0.0001, 1.0, check?0.5:0 );
```
