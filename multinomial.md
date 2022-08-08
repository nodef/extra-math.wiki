Find the number of ways to put n objects in m bins (n=sum(kᵢ)).

> Similar: [factorial], [binomial], [multinomial].

<br>

```javascript
function multinomial(...ks)
// ks: objects per bin (kᵢ)
```

<br>

```javascript
const xmath = require('extra-math');


xmath.multinomial(1, 2);
// → 3

xmath.multinomial(1, 2, 3);
// → 60

xmath.multinomial(1, 2, 3, 4);
// → 12600
```

<br>
<br>


## References

- [Multinomial distribution: Wikipedia](https://en.wikipedia.org/wiki/Multinomial_distribution)


[binomial]: https://github.com/nodef/extra-math/wiki/binomial
[multinomial]: https://github.com/nodef/extra-math/wiki/multinomial
[factorial]: https://github.com/nodef/extra-math/wiki/factorial
