Finds remainder of x/y with +ve sign (euclidean division).
[:package:](https://www.npmjs.com/package/@extra-math/modp)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-math)
[:running:](https://npm.runkit.com/@extra-math/modp)
[:vhs:](https://asciinema.org/a/337190)
[:moon:](https://www.npmjs.com/package/@extra-math/modp.min)
[:scroll:](https://unpkg.com/@extra-math/modp/)
[:newspaper:](https://nodef.github.io/extra-math/)
[:blue_book:](https://github.com/nodef/extra-math/wiki/)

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
