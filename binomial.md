Gives ways to choose k elements from a set of n elements.

```javascript
math.binomial(...n);
// n: elements in source set
// k: elements in choose set
```

```javascript
const math = require('extra-math');

math.binomial(4, 1);
// 4

math.binomial(4, 2);
// 6

math.binomial(4, 3);
// 4
```

### references

- [alawatthe/MathLib binomial.ts](https://github.com/alawatthe/MathLib/blob/master/src/Functn/functions/binomial.ts)
- [Binomial coefficient](https://en.wikipedia.org/wiki/Binomial_coefficient)
