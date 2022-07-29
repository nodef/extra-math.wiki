Finds remainder of x/y with +ve sign (euclidean division).

> Similar: [rem], [mod], [modp].

<br>

```javascript
math.modp(x, y);
// x: dividend
// y: divisor
```

```javascript
const math = require("extra-math");

math.modp(1, 10);
// 1

math.modp(-1, 10);
// 9

math.modp(1, -10);
// 1
```

<br>
<br>


## References

- [Modulo operation](https://en.wikipedia.org/wiki/Modulo_operation)


[rem]: https://github.com/nodef/extra-math/wiki/rem
[mod]: https://github.com/nodef/extra-math/wiki/mod
[modp]: https://github.com/nodef/extra-math/wiki/modp
