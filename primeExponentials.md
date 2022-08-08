Find the prime factors and respective exponents of a number.

> Similar: [properDivisors], [primeFactors], [primeExponentials], [isPrime].

<br>

```javascript
function primeExponentials(x)
// x: a number
```

<br>

```javascript
const xmath = require('extra-number');


xmath.primeExponentials(1);
// → []

xmath.primeExponentials(9);
// → [[3, 2]]

xmath.primeExponentials(63);
// → [[3, 2], [7, 1]]

xmath.primeExponentials(605);
// → [[5, 1], [11, 2]]

xmath.primeExponentials(53);
// → [[53, 1]]
```

<br>
<br>


## References

- [Prime factors of a big number: GeeksforGeeks](https://www.geeksforgeeks.org/prime-factors-big-number/)
- [FactorInteger: Wolfram Language & System Documentation Center](https://reference.wolfram.com/language/ref/FactorInteger.html)
- [Prime Factorization: Wolfram MathWorld](https://mathworld.wolfram.com/PrimeFactorization.html)
- [Prime Factor: Wolfram MathWorld](https://mathworld.wolfram.com/PrimeFactor.html)


[primeExponentials]: https://github.com/nodef/extra-math/wiki/primeExponentials
[minPrimeFactor]: https://github.com/nodef/extra-math/wiki/minPrimeFactor
[maxPrimeFactor]: https://github.com/nodef/extra-math/wiki/maxPrimeFactor
[primeFactors]: https://github.com/nodef/extra-math/wiki/primeFactors
[properDivisors]: https://github.com/nodef/extra-math/wiki/properDivisors
[isPrime]: https://github.com/nodef/extra-math/wiki/isPrime
