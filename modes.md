Gives the values that appear most often.

```javascript
math.modes(...n);
// n: a list of numbers
```

```javascript
const math = require('extra-math');

math.modes(1, 2);
// [1, 2]

math.modes(1, 2, 2);
// [2]

math.modes(1, 2, 2, 3, 3);
// [2, 3]
```

### references

- [Mode (statistics)](https://en.wikipedia.org/wiki/Mode_(statistics))
