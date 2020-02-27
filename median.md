Gives the value separating the higher and lower halves of numbers.

```javascript
math.median(...n);
// n: a list of numbers
```

```javascript
const math = require('extra-math');

math.median(1, 7);
// 4

math.median(1, 7, 8);
// 7

math.median(1, 7, 8, 10);
// 7.5
```

### references

- [Calculating median - javascript @jdmdevdotnet](https://stackoverflow.com/questions/45309447/calculating-median-javascript)
- [Median](https://en.wikipedia.org/wiki/Median)
