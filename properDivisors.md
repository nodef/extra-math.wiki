List all divisors of a number, except itself.

> Similar: [properDivisors], [aliquotSum], [isPrime].

<br>

```javascript
function properDivisors(x)
// x: a number
```

<br>

```javascript
const xmath = require('extra-math');


xmath.properDivisors(6);
// → [1, 2, 3]

xmath.properDivisors(1);
// → []

xmath.properDivisors(0);
// → []

xmath.properDivisors(-24);
// → [1, 2, 3, 4, 6, 8, 12]
```

<br>
<br>


## References

- [Proper Divisor: Wolfram Mathworld](http://mathworld.wolfram.com/ProperDivisor.html)


[properDivisors]: https://github.com/nodef/extra-math/wiki/properDivisors
[aliquotSum]: https://github.com/nodef/extra-math/wiki/aliquotSum
[isPrime]: https://github.com/nodef/extra-math/wiki/isPrime
