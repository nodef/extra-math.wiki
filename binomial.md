Find the number of ways to choose k elements from a set of n elements.

> Similar: [factorial], [binomial], [multinomial].

<br>

```javascript
function binomial(n, k)
// n: elements in source set
// k: elements in choose set
```

<br>

```javascript
const xmath = require('extra-math');


xmath.binomial(4, 1);
// → 4

xmath.binomial(4, 2);
// → 6

xmath.binomial(4, 3);
// → 4
```

<br>
<br>


## References

- [alawatthe/MathLib binomial.ts](https://github.com/alawatthe/MathLib/blob/master/src/Functn/functions/binomial.ts)
- [Binomial coefficient: Wikipedia](https://en.wikipedia.org/wiki/Binomial_coefficient)


[binomial]: https://github.com/nodef/extra-math/wiki/binomial
[multinomial]: https://github.com/nodef/extra-math/wiki/multinomial
[factorial]: https://github.com/nodef/extra-math/wiki/factorial
