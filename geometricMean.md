Find the geometric mean of numbers.

> Similar: [arithmeticMean], [geometricMean], [harmonicMean], [quadriaticMean], [cubicMean].

<br>

```javascript
function geometricMean(...xs)
// xs: a list of numbers
```

<br>

```javascript
const xmath = require('extra-math');


xmath.geometricMean(1, 2);
// → 1.4142135623730951  (Math.sqrt(2))

xmath.geometricMean(1, 2, 3);
// → 1.8171205928321397  (Math.cbrt(6))

xmath.geometricMean(1, 2, 3, 4);
// → 2.2133638394006434  (Math.pow(24, 1/4))
```

<br>
<br>


## References

- [Geometric mean: Wikipedia](https://en.wikipedia.org/wiki/Geometric_mean)


[geometricMean]: https://github.com/nodef/extra-math/wiki/geometricMean
[harmonicMean]: https://github.com/nodef/extra-math/wiki/harmonicMean
[quadriaticMean]: https://github.com/nodef/extra-math/wiki/quadriaticMean
[cubicMean]: https://github.com/nodef/extra-math/wiki/cubicMean
[arithmeticMean]: https://github.com/nodef/extra-math/wiki/arithmeticMean
