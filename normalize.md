Normalize a number from its current range into a value between 0 and 1.

> Similar: [constrain], [normalize], [remap], [lerp].

<br>

```javascript
function normalize(x, r, R)
// x: a number
// r: lower bound of current range
// R: upper bound of current range
```

<br>

```javascript
const xmath = require('extra-math');


xmath.normalize(20, 0, 50);
// → 0.4

xmath.normalize(-10, 0, 100);
// → -0.1
```

<br>
<br>


## References

- [norm(): Processing reference](https://www.example.com/)


[normalize]: https://github.com/nodef/extra-math/wiki/normalize
[constrain]: https://github.com/nodef/extra-math/wiki/constrain
[remap]: https://github.com/nodef/extra-math/wiki/remap
[lerp]: https://github.com/nodef/extra-math/wiki/lerp
