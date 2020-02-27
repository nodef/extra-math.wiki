Gives the value separating the higher and lower halves of numbers.

```javascript
math.median(...n);
// n: a list of numbers
```

```javascript
const math = require('extra-math');

math.median(1, 7);
// 1.5

math.median(1, 7, 8);
// 2

math.median(1, 7, 8, 10);
// 2.5
```
