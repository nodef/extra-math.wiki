Find the complementary error function value of number (approximation).

> Similar: [erf], [erfc].

<br>

```javascript
function erfc(x)
// x: a number
```

<br>

```javascript
const {erfc} = require('extra-math');


erfc(0);
// → 0.9999999999999999

erfc(0.1);
// → 0.887537083981715

erfc(1);
// → 0.1572992070502851
```

<br>
<br>


## References

- [AndreasMadsen/mathfn erfc.js](https://github.com/AndreasMadsen/mathfn/blob/master/functions/erf.js)
- [timbre stats](http://pydoc.net/Python/timbre/1.0.0/timbre.stats/)
- [jstat/jstat special.js](https://github.com/jstat/jstat/blob/master/src/special.js)
- [Error function](https://en.wikipedia.org/wiki/Error_function)


[erf]: https://github.com/nodef/extra-math/wiki/erf
[erfc]: https://github.com/nodef/extra-math/wiki/erfc
