Linearly interpolate a number between two numbers.

> Similar: [constrain], [normalize], [remap], [lerp].

<br>

```javascript
function lerp(x, y, t)
// x: start number
// y: stop number
// t: interpolant ∈ [0, 1]
```

<br>

```javascript
const xmath = require('extra-math');


xmath.lerp(80, 320, 0.8);
// → 272

xmath.lerp(80, 320, 0.20);
// → 128

xmath.lerp(80, 320, 0.32);
// → 156.8
```

<br>
<br>


## References

- [lerp(): Processing reference](https://processing.org/reference/lerp_.html)
- [Vector3.Lerp: Unity documentation](https://docs.unity3d.com/ScriptReference/Vector3.Lerp.html)


[lerp]: https://github.com/nodef/extra-math/wiki/lerp
[constrain]: https://github.com/nodef/extra-math/wiki/constrain
[normalize]: https://github.com/nodef/extra-math/wiki/normalize
[remap]: https://github.com/nodef/extra-math/wiki/remap
