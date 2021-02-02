Gets remainder of x/y with sign of x (truncated division). [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [rem], [mod], [modp].

```javascript
math.rem(x, y);
// x: dividend
// y: divisor
```

```javascript
const math = require("extra-math");

math.rem(1, 10);
// 1

math.rem(-1, 10);
// -1

math.rem(1, -10);
// 1
```

### references

- [Modulo operation](https://en.wikipedia.org/wiki/Modulo_operation)

[rem]: https://github.com/nodef/extra-math/wiki/rem
[mod]: https://github.com/nodef/extra-math/wiki/mod
[modp]: https://github.com/nodef/extra-math/wiki/modp
[:running:]: https://npm.runkit.com/@extra-math/rem
[:vhs:]: https://asciinema.org/a/337195
[:package:]: https://www.npmjs.com/package/@extra-math/rem
[:moon:]: https://www.npmjs.com/package/@extra-math/rem.min
[:ledger:]: https://unpkg.com/@extra-math/rem/
