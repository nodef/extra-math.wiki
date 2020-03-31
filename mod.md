Gets remainder of x/y with sign of y (floored division).
> Alternatives: [rem], [mod], [modp].

```javascript
math.mod(x, y);
// x: dividend
// y: divisor
```

```javascript
const math = require('extra-math');

math.mod(1, 10);
// 1

math.mod(-1, 10);
// 9

math.mod(1, -10);
// -9
```

### references

- [Modulo operation](https://en.wikipedia.org/wiki/Modulo_operation)

[rem]: https://github.com/nodef/extra-math/wiki/rem
[mod]: https://github.com/nodef/extra-math/wiki/mod
[modp]: https://github.com/nodef/extra-math/wiki/modp
