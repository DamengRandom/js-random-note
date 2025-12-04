# Explain call(), apply(), and bind().

## call()

```javascript
function greet(name, age) {
  console.log(`Hello, ${name}! You are ${age} years old. (${this.job})`);
}

const person = { job: "Developer" };

greet.call(person, "Alice", 25);  
// Output: "Hello, Alice! You are 25 years old. (Developer)"
```

## apply()

```javascript
function greet(name, age) {
  console.log(`Hello, ${name}! You are ${age} years old. (${this.job})`);
}

const person = { job: "Designer" };

greet.apply(person, ["Bob", 30]);  
// Output: "Hello, Bob! You are 30 years old. (Designer)"
```

## bind()

```javascript
function greet(name, age) {
  console.log(`Hello, ${name}! You are ${age} years old. (${this.job})`);
}

const person = { job: "Manager" };
const boundGreet = greet.bind(person, "Charlie");  

boundGreet(40);  
// Output: "Hello, Charlie! You are 40 years old. (Manager)"
```

## Summary

- `call()` and `apply()` are used to call a function with a specific `this` value.
- `bind()` is used to create a new function with a specific `this` value.
