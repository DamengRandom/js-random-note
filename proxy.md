# JavaScript Proxy

## What is JavaScript Proxy?

- The Proxy object allows you to create an object that can be used in place of the original object, but which may redefine fundamental Object operations like getting, setting, and defining properties.

- JavaScript proxy is an object that wraps another object and provides a mechanism to intercept and redefine fundamental operations for that object.


## Basic Example

```javascript
const proxy = new Proxy(target, handler);
```

## Proxy handler

The handler is an object that defines the behavior of the proxy. It can intercept and redefine fundamental operations for the target object.

```javascript
const handler = {
  get: function(target, prop, receiver) {
    return target[prop];
  }
};
```

## Completed example

```javascript
const target = { name: "target" };
const handler = {
  // Intercept property access
  get(target, prop, receiver) {
    console.log(`Getting ${prop}`);
    return target[prop];
  },
  
  // Intercept property setting
  set(target, prop, value, receiver) {
    console.log(`Setting ${prop} to ${value}`);
    target[prop] = value;
    return true; // indicate success
  },
  
  // Intercept property existence check
  has(target, prop) {
    console.log(`Checking if ${prop} exists`);
    return prop in target;
  },
  
  // Intercept property deletion
  deleteProperty(target, prop) {
    console.log(`Deleting ${prop}`);
    delete target[prop];
    return true;
  },
  
  // Intercept Object.keys, for...in
  ownKeys(target) {
    console.log("Getting keys");
    return Reflect.ownKeys(target);
  },
  
  // Intercept function calls (when target is a function)
  apply(target, thisArg, argumentsList) {
    console.log(`Function called with args: ${argumentsList}`);
    return Reflect.apply(target, thisArg, argumentsList);
  },
  
  // Intercept constructor calls (when using new)
  construct(target, args, newTarget) {
    console.log(`Constructor called with args: ${args}`);
    return Reflect.construct(target, args, newTarget);
  },
  
  // Define property behavior
  defineProperty(target, prop, descriptor) {
    console.log(`Defining property ${prop}`);
    return Reflect.defineProperty(target, prop, descriptor);
  },
  
  // Get property descriptor
  getOwnPropertyDescriptor(target, prop) {
    console.log(`Getting property descriptor for ${prop}`);
    return Reflect.getOwnPropertyDescriptor(target, prop);
  },
  
  // Control prototype operations
  getPrototypeOf(target) {
    console.log("Getting prototype");
    return Reflect.getPrototypeOf(target);
  },
  
  setPrototypeOf(target, proto) {
    console.log("Setting prototype");
    return Reflect.setPrototypeOf(target, proto);
  },
  
  // Control object extensibility
  isExtensible(target) {
    console.log("Checking extensibility");
    return Reflect.isExtensible(target);
  },
  
  preventExtensions(target) {
    console.log("Preventing extensions");
    return Reflect.preventExtensions(target);
  }
};

const proxy = new Proxy(target, handler);

// Usage examples
proxy.name; // Triggers get trap
proxy.age = 30; // Triggers set trap
"name" in proxy; // Triggers has trap
delete proxy.name; // Triggers deleteProperty trap
Object.keys(proxy); // Triggers ownKeys trap

// Function proxy example
const sum = function(a, b) {
  return a + b;
};

const functionProxy = new Proxy(sum, handler);
functionProxy(2, 3); // Triggers apply trap

// Class proxy example
class Person {
  constructor(name) {
    this.name = name;
  }
}

const ClassProxy = new Proxy(Person, handler);
new ClassProxy("John"); // Triggers construct trap