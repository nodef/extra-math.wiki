Sum all proper divisors of a number.

> Similar: [properDivisors], [aliquotSum], [isPrime].

<br>

```javascript
function aliquotSum(x)
// x: a number
```

<br>

```javascript
const xmath = require('extra-math');


xmath.aliquotSum(6);
// → 6 (1+2+3)

xmath.aliquotSum(1);
// → 0

xmath.aliquotSum(0);
// → 0

xmath.aliquotSum(-24);
// → 36 (1+2+3+4+6+8+12)
```

<br>
<br>


## References

- [Proper Divisor: Wolfram Mathworld](https://mathworld.wolfram.com/ProperDivisor.html)
- [Aliquot sum: Wikipedia](https://en.wikipedia.org/wiki/Aliquot_sum)


[properDivisors]: https://github.com/nodef/extra-math/wiki/properDivisors
[aliquotSum]: https://github.com/nodef/extra-math/wiki/aliquotSum
[isPrime]: https://github.com/nodef/extra-math/wiki/isPrime
