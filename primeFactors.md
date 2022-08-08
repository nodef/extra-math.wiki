Find the prime factors of a number.

> Similar: [minPrimeFactor], [maxPrimeFactor], [primeFactors].<br>
> Similar: [properDivisors], [primeFactors], [primeExponentials], [isPrime].

<br>

```javascript
function primeFactors(x)
// x: a number
```

<br>

```javascript
const xmath = require('extra-number');


xmath.primeFactors(1);
// → []

xmath.primeFactors(3);
// → [3]

xmath.primeFactors(21);
// → [3, 7]

xmath.primeFactors(55);
// → [5, 11]

xmath.primeFactors(53);
// → [53]
```

<br>
<br>


## References

- [Prime factors of a big number: GeeksforGeeks](https://www.geeksforgeeks.org/prime-factors-big-number/)
- [Prime Factor: Wolfram MathWorld](https://mathworld.wolfram.com/PrimeFactor.html)


[primeFactors]: https://github.com/nodef/extra-math/wiki/primeFactors
[minPrimeFactor]: https://github.com/nodef/extra-math/wiki/minPrimeFactor
[maxPrimeFactor]: https://github.com/nodef/extra-math/wiki/maxPrimeFactor
[primeExponentials]: https://github.com/nodef/extra-math/wiki/primeExponentials
[properDivisors]: https://github.com/nodef/extra-math/wiki/properDivisors
[isPrime]: https://github.com/nodef/extra-math/wiki/isPrime
