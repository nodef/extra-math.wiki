Find the value separating the higher and lower halves of numbers.

> Similar: [mean], [median], [modes], [variance], [range].

<br>

```javascript
function median(...xs)
// xs: a list of numbers
```

<br>

```javascript
const xmath = require('extra-math');


xmath.median(1, 7);
// → 4

xmath.median(1, 7, 8);
// → 7

xmath.median(1, 7, 8, 10);
// → 7.5
```

<br>
<br>


## References

- [Calculating median - javascript](https://stackoverflow.com/questions/45309447/calculating-median-javascript)
- [Median: Wikipedia](https://en.wikipedia.org/wiki/Median)


[mean]: https://github.com/nodef/extra-math/wiki/mean
[median]: https://github.com/nodef/extra-math/wiki/median
[modes]: https://github.com/nodef/extra-math/wiki/modes
[variance]: https://github.com/nodef/extra-math/wiki/variance
[range]: https://github.com/nodef/extra-math/wiki/range
