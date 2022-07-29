Find the mean of squared deviation of numbers from its mean.

> Similar: [mean], [median], [modes], [variance], [range].

<br>

```javascript
function variance(...xs)
// xs: a list of numbers
```

<br>

```javascript
const {variance} = require('extra-math');


variance(1, 2);
// → 0.25

variance(1, 2, 3);
// → 0.6666666666666666

variance(1, 2, 3, 4);
// → 1.25
```

<br>
<br>


## References

- [Variance: Wikipedia](https://en.wikipedia.org/wiki/Variance)


[mean]: https://github.com/nodef/extra-math/wiki/mean
[median]: https://github.com/nodef/extra-math/wiki/median
[modes]: https://github.com/nodef/extra-math/wiki/modes
[variance]: https://github.com/nodef/extra-math/wiki/variance
[range]: https://github.com/nodef/extra-math/wiki/range
