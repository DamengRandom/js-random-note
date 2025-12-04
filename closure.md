# JavaScript Closure

## 1. What is Closure?

- A function that retains access to variables in its lexical scope even when the function is executed outside that scope.

(What is Lexical Scope? - The scope in which the function is defined.)

## 2. Examples

### 2.1. Example 1

```javascript
function createCounter(num) {
  return function (inner) {
    return num + inner;
  };
}

const counter = createCounter(1);
console.log(counter(2)); // 3
console.log(counter(3)); // 4
```

### 2.2. Example 2

```javascript

let counter = 0;

function incrementByOne() {
  return counter++;
}

incrementByOne();
incrementByOne();
incrementByOne();

console.log(counter); // 3
```

### 2.3. Example 3

```javascript
const secretsReader = (secret) => ({
  getSecret: () => secret,
  setSecret: (newSecret) => (secret = newSecret),
});

const secret = secretsReader("secret");

console.log(secret.getSecret()); // secret

secret.setSecret("new secret");

console.log(secret.getSecret()); // new secret
```

### 2.4. Example 4 - Data Privacy

```javascript
// The variable counter is private and cannot be accessed directly from outside the function - encapsulated
// This Encapsulation concept is commonly used for JavaScript library creation
const numberCalculator = () => {
  let counter = 0;

  return {
    add: (inner) => (counter += inner),
    multiply: (inner) => (counter *= inner),
    minus: (inner) => (counter -= inner),
    divide: (inner) => (inner === 0 ? counter : (counter /= inner)),
  };
};

const exampleCalculator = numberCalculator(); // can access for numberCalculator function, but no need to access for add, multiply, minus, divide functions

console.log(exampleCalculator.add(10)); // 10
console.log(exampleCalculator.multiply(10)); // 100 -> according to the order of execution, multiply function's counter variable is 10 already because of add function execution, so it will be 100
console.log(exampleCalculator.minus(10)); // 90
console.log(exampleCalculator.divide(10)); // 9
```

### 2.5. Example 5 - Event Handlers

<!-- TODO -->
