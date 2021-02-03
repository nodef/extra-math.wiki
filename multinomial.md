Finds ways to put n objects in m bins (n=sum(ki)).
[:package:](https://www.npmjs.com/package/@extra-math/multinomial)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-math)
[:running:](https://npm.runkit.com/@extra-math/multinomial)
[:vhs:](https://asciinema.org/a/337191)
[:moon:](https://www.npmjs.com/package/@extra-math/multinomial.min)
[:scroll:](https://unpkg.com/@extra-math/multinomial/)
[:newspaper:](https://nodef.github.io/extra-math/)
[:blue_book:](https://github.com/nodef/extra-math/wiki/)

> Similar: [binomial], [multinomial].

<br>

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

<br>
<br>


## References

- [Multinomial theorem](https://en.wikipedia.org/wiki/Multinomial_theorem)

[binomial]: https://github.com/nodef/extra-math/wiki/binomial
[multinomial]: https://github.com/nodef/extra-math/wiki/multinomial
