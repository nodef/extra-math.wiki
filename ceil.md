Round up a number to specific precision.

> Similar: [floor], [ceil], [round].

<br>

```javascript
function ceil(x, pre?)
// x:   a number
// pre: to precision [1]
```

<br>

```javascript
const xmath = require('extra-math');


xmath.ceil(9.121, 1);
// → 10

xmath.ceil(9.121, 0.01);
// → 9.13

xmath.ceil(9.1217, 0.05);
// → 9.15
```

<br>
<br>


## References

- [float package by Michael Storgaard](https://www.npmjs.com/package/float)


[floor]: https://github.com/nodef/extra-math/wiki/floor
[ceil]: https://github.com/nodef/extra-math/wiki/ceil
[round]: https://github.com/nodef/extra-math/wiki/round
