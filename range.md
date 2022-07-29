Find the difference between the largest and smallest values.

> Similar: [mean], [median], [modes], [variance], [range].

<br>

```javascript
function range(...xs)
// xs: a list of numbers
```

<br>

```javascript
const {range} = require('extra-math');


range(1, 7);
// → 6

range(1, 7, 6);
// → 6

range(1, 7, 8, 6);
// → 7
```

<br>
<br>


## References

- [Range (statistics): Wikipedia](https://en.wikipedia.org/wiki/Range_(statistics))


[mean]: https://github.com/nodef/extra-math/wiki/mean
[median]: https://github.com/nodef/extra-math/wiki/median
[modes]: https://github.com/nodef/extra-math/wiki/modes
[variance]: https://github.com/nodef/extra-math/wiki/variance
[range]: https://github.com/nodef/extra-math/wiki/range
