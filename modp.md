Gets remainder of x/y with +ve sign (euclidean division).

```javascript
math.modp(x, y);
// x: dividend
// y: divisor
```

```javascript
const math = require('extra-math');

math.modp(1, 10);
// 1

math.modp(-1, 10);
// 9

math.modp(1, -10);
// 1
```

### references

- [Modulo operation](https://en.wikipedia.org/wiki/Modulo_operation)
