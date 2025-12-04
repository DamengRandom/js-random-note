# Scope Chain

## What is scope chain?

Scope chain is the order in which the scope is searched for a variable.

From function -> outter function -> global scope to search for a variable.

## Example

```javascript
const globalVar = "Global";

function outer() {
  const outerVar = "Outer";

  function inner() {
    console.log(outerVar); // "Outer" (from outer scope)
    console.log(globalVar); // "Global" (from global scope)
  }

  inner();
}

outer();
```

## Lexical Scope

Lexical scope is the scope that is determined by the physical location of the code.

```javascript
function outer() {
  const x = 10;

  function inner() {
    console.log(x); // 10 (uses outer's scope)
  }

  return inner;
}

const closure = outer();

closure(); // Still accesses `x` from outer()
```

## Dynamic Scope

Dynamic scope is the scope that is determined by the runtime.
