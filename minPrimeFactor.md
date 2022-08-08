Find the least prime number which divides a number.

> Similar: [minPrimeFactor], [maxPrimeFactor], [primeFactors].

<br>

```javascript
function minPrimeFactor(x)
// x: a number
```

<br>

```javascript
const xmath = require('extra-number');


xmath.minPrimeFactor(1);
// → 0

xmath.minPrimeFactor(3);
// → 3

xmath.minPrimeFactor(21);
// → 3

xmath.minPrimeFactor(55);
// → 5

xmath.minPrimeFactor(53);
// → 53
```

<br>
<br>


## References

- [Least Prime Factor: Wolfram MathWorld](https://mathworld.wolfram.com/LeastPrimeFactor.html)


[minPrimeFactor]: https://github.com/nodef/extra-math/wiki/minPrimeFactor
[maxPrimeFactor]: https://github.com/nodef/extra-math/wiki/maxPrimeFactor
[primeFactors]: https://github.com/nodef/extra-math/wiki/primeFactors
