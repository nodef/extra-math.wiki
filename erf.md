Gives error function value of number (approximation).

```javascript
math.erf(n);
// n: a number
```

```javascript
const math = require('extra-math');

math.erf(0);
// 9.999999717180685e-10

math.erf(0.1);
// 0.11246296562219549

math.erf(1);
// 0.8427006897475899
```

### references

- [AndreasMadsen/mathfn erf.js](https://github.com/AndreasMadsen/mathfn/blob/master/functions/erf.js)
- [Stand-alone C++ implementation of the error function erf(x)](http://www.johndcook.com/cpp_erf.html)
- [Error function](https://en.wikipedia.org/wiki/Error_function)
