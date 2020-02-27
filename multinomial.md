Gives ways to put n objects in m bins (n=sum(ki)).

```javascript
math.multinomial(...n);
// k: objects per bin (ki)
```

```javascript
const math = require('extra-math');

math.multinomial(1, 2);
// 3

math.multinomial(1, 2, 3);
// 60

math.multinomial(1, 2, 3, 4);
// 12600
```

### references

- [Multinomial theorem](// https://en.wikipedia.org/wiki/Multinomial_theorem)
