# JavaScript Output

## Examples

```js
const arr = [1,,,2]

// forEach
arr.forEach(i => console.log(i)) // 1 2

// map
console.log(arr.map(i => i * 2)) // [2, empty, empty, 4]

// for ... of
for (const i of arr) {
  console.log(i) // 1 undefined undefined 2
}

// spread
console.log([...arr]) // [1, undefined, undefined, 2]
```

```js
const a = (1,2,3)
console.log(a) // 3
```

```js
const symbol = Symbol('BFE')

const a = {
  [symbol]: 'BFE',
  BFE: 'BFE'
}

console.log(symbol in a) // true
console.log('BFE' in a) // true
console.log(Object.keys(a).length) // 1
console.log(a[symbol]) // "BFE"
```

```js
console.log(parseInt(' 1e2 ')) // 1
console.log(parseInt(0.0000001)) // 1
console.log(parseInt("0x12")) // 18
console.log('10' > '9') // false
console.log(2.0 == "2" == new Boolean(true) == "1") // true
console.log('👍'.length) // 2
```

```js
function log(a,b,c,d) {
  console.log(a,b,c,d)
  arguments[0] = 'bfe'
  arguments[3] = 'dev'
 
  console.log(a,b,c,d)
}

log(1,2,3)
// 1,2,3,undefined
// bfe,2,3,dev
```

```js
var a = 1;
(function() {
  console.log(a + this.a);
  var a = '2'
  console.log(a + this.a);
})();

var name = 1;
(function() {
  console.log(name + this.name);
  var name = '2'
  console.log(name + this.name);
})();
// NaN
// 21
// undefined1
// 21
```

```js
console.log(JSON.stringify(['false', false])) // "["false",false]"
console.log(JSON.stringify([NaN, null, Infinity, undefined])) //"[null,null,null,null]"
console.log(JSON.stringify({a: null, b: NaN, c: undefined})) // "{"a":null,"b":null}"
console.log(Math.min()) // Infinity
console.log(Math.max()) // -Infinity
console.log(Math.min([1,2,3])) // NaN
```


```js
const obj2 = new Map();
obj2.jj = 1;
console.log(obj2.jj); // 1
console.log(obj2); // Map(0) {jj: 1, size: 0}

const proxyMap = new Proxy(obj2, {});
obj2.set("got", "123");
console.log(proxyMap.get("got")); // Error: Uncaught TypeError: Method Map.prototype.get called on incompatible receiver
```
