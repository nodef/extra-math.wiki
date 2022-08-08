Find the remainder of x/y with sign of y (floored division).

> Similar: [rem], [mod], [modp].

<br>

```javascript
function mod(x, y)
// x: dividend
// y: divisor
```

<br>

```javascript
const xmath = require('extra-math');


xmath.mod(1, 10);
// → 1

xmath.mod(-1, 10);
// → 9

xmath.mod(1, -10);
// → -9
```

<br>
<br>


## References

- [Modulo operation: Wikipedia](https://en.wikipedia.org/wiki/Modulo_operation)


[rem]: https://github.com/nodef/extra-math/wiki/rem
[mod]: https://github.com/nodef/extra-math/wiki/mod
[modp]: https://github.com/nodef/extra-math/wiki/modp
