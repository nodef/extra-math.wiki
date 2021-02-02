Gives ways to put n objects in m bins (n=sum(ki)). [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [binomial], [multinomial].

```javascript
math.multinomial(...k);
// k: objects per bin (ki)
```

```javascript
const math = require("extra-math");

math.multinomial(1, 2);
// 3

math.multinomial(1, 2, 3);
// 60

math.multinomial(1, 2, 3, 4);
// 12600
```

### references

- [Multinomial theorem](https://en.wikipedia.org/wiki/Multinomial_theorem)

[binomial]: https://github.com/nodef/extra-math/wiki/binomial
[multinomial]: https://github.com/nodef/extra-math/wiki/multinomial
[:running:]: https://npm.runkit.com/@extra-math/multinomial
[:vhs:]: https://asciinema.org/a/337191
[:package:]: https://www.npmjs.com/package/@extra-math/multinomial
[:moon:]: https://www.npmjs.com/package/@extra-math/multinomial.min
[:ledger:]: https://unpkg.com/@extra-math/multinomial/
