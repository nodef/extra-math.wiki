Finds the value separating the higher and lower halves of numbers.

> Similar: [mean], [median], [modes], [variance], [range].

<br>

```javascript
math.median(...n);
// n: a list of numbers
```

```javascript
const math = require("extra-math");

math.median(1, 7);
// 4

math.median(1, 7, 8);
// 7

math.median(1, 7, 8, 10);
// 7.5
```

<br>
<br>


## References

- [Calculating median - javascript @jdmdevdotnet](https://stackoverflow.com/questions/45309447/calculating-median-javascript)
- [Median](https://en.wikipedia.org/wiki/Median)


[mean]: https://github.com/nodef/extra-math/wiki/mean
[median]: https://github.com/nodef/extra-math/wiki/median
[modes]: https://github.com/nodef/extra-math/wiki/modes
[variance]: https://github.com/nodef/extra-math/wiki/variance
[range]: https://github.com/nodef/extra-math/wiki/range
