Re-map a number from one range to another.

> Similar: [constrain], [normalize], [remap], [lerp].

<br>

```javascript
function remap(x, r, R, t, T)
// x: a number
// r: lower bound of current range
// R: upper bound of current range
// t: lower bound of target range
// T: upper bound of target range
```

<br>

```javascript
const {remap} = require('extra-math');


remap(25, 0, 100, 0, 1366);
// → 341.5
remap(110, 0, 100, -20, -10);
// → -9
```

<br>
<br>


## References

- [map(): Processing reference](https://processing.org/reference/map_.html)


[remap]: https://github.com/nodef/extra-math/wiki/remap
