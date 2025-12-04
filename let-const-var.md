# let, const, var

## let -> recommended to use

- let is a block-scoped variable.
- can be reassigned
- cannot be redeclared

## const -> recommended to use

- const is a block-scoped variable.
- cannot be reassigned
- cannot be redeclared

## var (legacy) -> not recommended to use

- var is a function-scoped variable.
- can be redeclared in the same scope
- can be reassigned


## When to Use Which?

const (Preferred):

- For variables that shouldn’t be reassigned (e.g., API URLs, configs).
- Objects/arrays where the reference stays the same (contents can change).

let:

- For variables that need reassignment (e.g., loop counters).

var:

- Avoid in modern code (legacy systems only).


## TDZ (Temporal Dead Zone) -> let and const variables are in TDZ until the line they are declared.

## Example

```javascript
console.log(x); // Uncaught ReferenceError: x is not defined
let x = 1;
console.log(y); // Uncaught ReferenceError: y is not defined
let y = 2;
console.log(z); // undefined
var z = 3;
z // 3
```
