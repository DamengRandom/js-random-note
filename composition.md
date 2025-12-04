# JavaScript Composition

## 1. What is Composition?

- A function that takes one or multiple functions as arguments and returns a new function


## 2. Examples

### 2.1. Example 1 - Higher Order Function

```javascript
const hocEg = (cb) => (...args) => cb(...args);

console.log(hocEg((a, b) => (a + b) + (a - b))(1, 2)); // 2
```

### 2.2. Example 2 - function composition

```javascript
const add = (a, b) => a + b;
const multiply = (a, b) => a * b;
const divide = (a, b) => b === 0 ? a : a / b;

const quickComposer = (fn1, fn2, fn3) => (...args) => fn1(fn2(...args), fn3(...args));

const addAndMultiply = quickComposer(multiply, divide,add);

console.log(addAndMultiply(1, 0)); // 1
```
