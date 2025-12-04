# JavScript Pure Function

## 1. What is Pure Function?

- A function that returns a new value without modifying the input value
- A function that does not have side effects
- A function that has been given a same input, will always return the same output - deterministic

Side Effects:

- Modifying variables or data outside the function
- Performing API calls
- Throw an errors, logs or exceptions


## 2. Examples

### 2.1. Example 1

```javascript
const add = (a, b) => a + b;

console.log(add(1, 2)); // 3
```

### 2.2. Example 2 - Redux reducer example (must be pure function)

```javascript
const initialState = {
  count: 0,
};

const counterReducer = (state = initialState, action) => {
  switch (action.type) {
    case "INCREMENT":
      return {
        ...state,
        count: state.count + 1,
      };
    case "DECREMENT":
      return {
        ...state,
        count: state.count - 1,
      };
    default:
      return state;
  }
};
```
