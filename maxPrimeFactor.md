Find the greatest prime number which divides a number.

> Similar: [minPrimeFactor], [maxPrimeFactor], [primeFactors].

<br>

```javascript
function maxPrimeFactor(x)
// x: a number
```

<br>

```javascript
const xmath = require('extra-number');


xmath.maxPrimeFactor(1);
// → 0

xmath.maxPrimeFactor(3);
// → 3

xmath.maxPrimeFactor(21);
// → 7

xmath.maxPrimeFactor(55);
// → 11

xmath.maxPrimeFactor(53);
// → 53
```

<br>
<br>


## References

- [Greatest Prime Factor: Wolfram MathWorld](https://mathworld.wolfram.com/GreatestPrimeFactor.html)
- [Find largest prime factor of a number: GeeksforGeeks](https://www.geeksforgeeks.org/find-largest-prime-factor-number/)


[maxPrimeFactor]: https://github.com/nodef/extra-math/wiki/maxPrimeFactor
[minPrimeFactor]: https://github.com/nodef/extra-math/wiki/minPrimeFactor
[primeFactors]: https://github.com/nodef/extra-math/wiki/primeFactors
