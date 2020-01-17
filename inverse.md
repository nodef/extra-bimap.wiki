Gives reversed bi-directional map.

```javascript
const BiMap = require('extra-bimap');

var m = new BiMap();
// BiMap [Map] {}

m.set(1, 'a');
// BiMap [Map] { 1 => 'a' }

m.set(2, 'b');
// BiMap [Map] { 1 => 'a', 2 => 'b' }

m.inverse;
// BiMap [Map] { 'a' => 1, 'b' => 2 }

m.inverse.set('b', 3);
// BiMap [Map] { 'a' => 1, 'b' => 3 }

m.inverse.inverse
// BiMap [Map] { 1 => 'a', 3 => 'b' }
```
<br>
<br>

## reference

```javascript
BiMap.prototype.inverse;
// return -> reversed bi-directional map
```
<br>
<br>

## references

- [BiMap by Guillaume Plique](https://yomguithereal.github.io/mnemonist/bi-map)
- [bimap by James Daab](https://www.npmjs.com/package/bimap)
- [Bidirectional Map by Joni Salonen, mawia
](https://stackoverflow.com/a/9783084/1413259)
- [Bi-directional Map in Java? by Willie Scholtz, Danijel](https://stackoverflow.com/a/10699528/1413259)
- [Chapter 13. Boost.Bimap by Boris Schäling](https://theboostcpplibraries.com/boost.bimap)
- [Chapter 1. Boost.Bimap by Matias Capeletto](https://www.boost.org/doc/libs/1_68_0/libs/bimap/doc/html/index.html)
- [Guava's Bidirectional Maps by Dustin Marx](https://dzone.com/articles/guavas-bidirectional-maps)
- [Interface BiMap<K,V>](https://guava.dev/releases/19.0/api/docs/com/google/common/collect/BiMap.html)
- [Bidirectional map](https://en.wikipedia.org/wiki/Bidirectional_map)
- [Map by MDN contributors](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
