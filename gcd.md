Gives greatest common divisor of numbers (aka GCD/HCF).

```javascript
math.gcd(...n);
// n:   a list of numbers
```

```javascript
const math = require('extra-math');

math.gcd(6, 15);
// 3

math.gcd(6, 15, 21);
// 3

math.gcd(6, 15, 20);
// 1
```

### references

- [Fastest way to compute the greatest common divisor](https://lemire.me/blog/2013/12/26/fastest-way-to-compute-the-greatest-common-divisor/)
