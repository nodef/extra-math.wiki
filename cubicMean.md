Find the cubic mean of numbers.

> Similar: [arithmeticMean], [geometricMean], [harmonicMean], [quadriaticMean], [cubicMean].

<br>

```javascript
function cubicMean(...xs)
// xs: a list of numbers
```

<br>

```javascript
const xmath = require('extra-math');


xmath.cubicMean(1, 2);
// → 1.6509636244473134  (Math.cbrt(9/2))

xmath.cubicMean(1, 2, 3);
// → 2.2894284851066637  (Math.cbrt(36/3))

xmath.cubicMean(1, 2, 3, 4);
// → 2.924017738212866  (Math.cbrt(100/4))
```

<br>
<br>


## References

- [Cubic mean: Wikipedia](https://en.wikipedia.org/wiki/Cubic_mean)


[cubicMean]: https://github.com/nodef/extra-math/wiki/cubicMean
[geometricMean]: https://github.com/nodef/extra-math/wiki/geometricMean
[harmonicMean]: https://github.com/nodef/extra-math/wiki/harmonicMean
[quadriaticMean]: https://github.com/nodef/extra-math/wiki/quadriaticMean
[arithmeticMean]: https://github.com/nodef/extra-math/wiki/arithmeticMean
