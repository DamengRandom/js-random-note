# JavaScript Hoisting

## 1. What is Hoisting?

- Hoisting is a JavaScript mechanism where variables and function declarations are moved to the top of their scope before code execution.

## 2. Examples

### 2.1. Example 1

```javascript
function hoistCaller() {
    return num + 1; // use num before declaration ~
}

var num = 1;

console.log(hoistCaller()); // 2
```

### 2.2. Example 2


