# Deep & Shallow Copy


## Shallow Copy

- Copies only the top level of an object/array
- Shallow copy:
  - Object.assign()
  - spread ...
  - Array.slice()

Example:

```javascript
const original = { a: 1, b: { c: 2 } };
const shallowCopy = { ...original };

shallowCopy.b.c = 99;
console.log(original.b.c); // -> 99 Oops both changes ~
```


## Deep Copy

- Copy all levels (even nested objects & arrays)
- Deep copy:
  - JSON.parse(JSON.stringify(obj)) (basic way)
  - structuredClone(obj) (modern & safe)
  - Libraries like lodash.cloneDeep()

```javascript
const original = { a: 1, b: { c: 2 } };
const deepCopy = JSON.parse(JSON.stringify(original));

deepCopy.b.c = 99;
console.log(original.b.c); // -> 2 safe, no changes ~
```
