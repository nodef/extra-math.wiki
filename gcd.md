Finds greatest common divisor of numbers.

> Similar: [gcd], [lcm].

<br>

```javascript
math.gcd(...n);
// n: a list of numbers
```

```javascript
const math = require("extra-math");

math.gcd(6, 15);
// 3

math.gcd(6, 15, 21);
// 3

math.gcd(6, 15, 20);
// 1
```

<br>
<br>


## References

- [Fastest way to compute the greatest common divisor](https://lemire.me/blog/2013/12/26/fastest-way-to-compute-the-greatest-common-divisor/)


[gcd]: https://github.com/nodef/extra-math/wiki/gcd
[lcm]: https://github.com/nodef/extra-math/wiki/lcm
