Find the remainder of x/y with +ve sign (euclidean division).

> Similar: [rem], [mod], [modp].

<br>

```javascript
function modp(x, y)
// x: dividend
// y: divisor
```

<br>

```javascript
const xmath = require('extra-math');


xmath.modp(1, 10);
// → 1

xmath.modp(-1, 10);
// → 9

xmath.modp(1, -10);
// → 1
```

<br>
<br>


## References

- [Modulo operation: Wikipedia](https://en.wikipedia.org/wiki/Modulo_operation)


[rem]: https://github.com/nodef/extra-math/wiki/rem
[mod]: https://github.com/nodef/extra-math/wiki/mod
[modp]: https://github.com/nodef/extra-math/wiki/modp
