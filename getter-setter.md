# Getter and Setter

## Getter

Getter is a function that gets a value from an object.

```javascript
const obj = {
  get name() {
    return "John";
  },
};
```

## Setter

Setter is a function that sets a value to an object.

```javascript
const obj = {
  set name(value) {
    this.name = value;
  },
};
```

## Example:

```javascript
const user = {
  _name: "Alice",
  get name() { return this._name; },
  set name(val) { this._name = val.toUpperCase(); }
};
user.name = "Bob"; // Calls setter
console.log(user.name); // "BOB" (calls getter)
```
