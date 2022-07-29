Finds ways to put n objects in m bins (n=sum(ki)).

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
