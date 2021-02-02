Gives greatest common divisor of numbers. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [gcd], [lcm].

```javascript
math.gcd(...n);
// n: a list of numbers
```

```javascript
const math = require("extra-math");

math.gcd(6, 15);
// 3

math.gcd(6, 15, 21);
// 3

math.gcd(6, 15, 20);
// 1
```

### references

- [Fastest way to compute the greatest common divisor](https://lemire.me/blog/2013/12/26/fastest-way-to-compute-the-greatest-common-divisor/)

[gcd]: https://github.com/nodef/extra-math/wiki/gcd
[lcm]: https://github.com/nodef/extra-math/wiki/lcm
[:running:]: https://npm.runkit.com/@extra-math/gcd
[:vhs:]: https://asciinema.org/a/337184
[:package:]: https://www.npmjs.com/package/@extra-math/gcd
[:moon:]: https://www.npmjs.com/package/@extra-math/gcd.min
[:ledger:]: https://unpkg.com/@extra-math/gcd/
