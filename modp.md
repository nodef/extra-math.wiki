Gets remainder of x/y with +ve sign (euclidean division). [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [rem], [mod], [modp].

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

### references

- [Modulo operation](https://en.wikipedia.org/wiki/Modulo_operation)

[rem]: https://github.com/nodef/extra-math/wiki/rem
[mod]: https://github.com/nodef/extra-math/wiki/mod
[modp]: https://github.com/nodef/extra-math/wiki/modp
[:running:]: https://npm.runkit.com/@extra-math/modp
[:vhs:]: https://asciinema.org/a/337190
[:package:]: https://www.npmjs.com/package/@extra-math/modp
[:moon:]: https://www.npmjs.com/package/@extra-math/modp.min
[:ledger:]: https://unpkg.com/@extra-math/modp/
