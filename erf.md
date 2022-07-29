Find error function value of number (approximation).

> Similar: [erf], [erfc].

<br>

```javascript
function erf(x)
// x: a number
```

<br>

```javascript
const {erf} = require('extra-math');


erf(0);
// → 9.999999717180685e-10

erf(0.1);
// → 0.11246296562219549

erf(1);
// → 0.8427006897475899
```

<br>
<br>


## References

- [AndreasMadsen/mathfn erf.js](https://github.com/AndreasMadsen/mathfn/blob/master/functions/erf.js)
- [Stand-alone C++ implementation of the error function erf(x)](http://www.johndcook.com/cpp_erf.html)
- [Error function](https://en.wikipedia.org/wiki/Error_function)


[erf]: https://github.com/nodef/extra-math/wiki/erf
[erfc]: https://github.com/nodef/extra-math/wiki/erfc
