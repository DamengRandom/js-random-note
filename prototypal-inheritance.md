# Prototypal Inheritance

## What is prototypal inheritance?

Prototypal inheritance is a way to create new objects based on existing objects.

## Example

```javascript
const parent = { name: "Parent" };
const child = Object.create(parent); // child.__proto__ = parent
console.log(child.name); // "Parent" (inherited)
```


## Object.create(proto) vs new Constructor()

Object.create(proto):

- Creates an object with [[Prototype]] = proto.
- No constructor call.

new Constructor():

- Calls a constructor function, linking this.__proto__ to Constructor.prototype.
- Runs constructor logic.
