Gets remainder of x/y with sign of y (floored division). [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [rem], [mod], [modp].

```javascript
math.mod(x, y);
// x: dividend
// y: divisor
```

```javascript
const math = require("extra-math");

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
[:running:]: https://npm.runkit.com/@extra-math/mod
[:vhs:]: https://asciinema.org/a/337188
[:package:]: https://www.npmjs.com/package/@extra-math/mod
[:moon:]: https://www.npmjs.com/package/@extra-math/mod.min
[:ledger:]: https://unpkg.com/@extra-math/mod/
