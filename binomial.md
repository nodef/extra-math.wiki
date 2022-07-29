Finds ways to choose k elements from a set of n elements.

> Similar: [binomial], [multinomial].

<br>

```javascript
math.binomial(n, k);
// n: elements in source set
// k: elements in choose set
```

```javascript
const math = require("extra-math");

math.binomial(4, 1);
// 4

math.binomial(4, 2);
// 6

math.binomial(4, 3);
// 4
```

<br>
<br>


## References

- [alawatthe/MathLib binomial.ts](https://github.com/alawatthe/MathLib/blob/master/src/Functn/functions/binomial.ts)
- [Binomial coefficient](https://en.wikipedia.org/wiki/Binomial_coefficient)


[binomial]: https://github.com/nodef/extra-math/wiki/binomial
[multinomial]: https://github.com/nodef/extra-math/wiki/multinomial
