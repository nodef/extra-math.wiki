Finds the values that appear most often.
[:package:](https://www.npmjs.com/package/@extra-math/modes)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-math)
[:running:](https://npm.runkit.com/@extra-math/modes)
[:vhs:](https://asciinema.org/a/337189)
[:moon:](https://www.npmjs.com/package/@extra-math/modes.min)
[:scroll:](https://unpkg.com/@extra-math/modes/)
[:newspaper:](https://nodef.github.io/extra-math/)
[:blue_book:](https://github.com/nodef/extra-math/wiki/)

> Similar: [mean], [median], [modes], [variance], [range].

<br>

```javascript
math.modes(...n);
// n: a list of numbers
```

```javascript
const math = require("extra-math");

math.modes(1, 2);
// [1, 2]

math.modes(1, 2, 2);
// [2]

math.modes(1, 2, 2, 3, 3);
// [2, 3]
```

<br>
<br>


## References

- [Mode (statistics)](https://en.wikipedia.org/wiki/Mode_(statistics))

[mean]: https://github.com/nodef/extra-math/wiki/mean
[median]: https://github.com/nodef/extra-math/wiki/median
[modes]: https://github.com/nodef/extra-math/wiki/modes
[variance]: https://github.com/nodef/extra-math/wiki/variance
[range]: https://github.com/nodef/extra-math/wiki/range
