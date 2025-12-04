# Function Expression

## What is a function expression?

A function expression is a function that is defined as an expression.

## Failed question:

```javascript
function showWord() {
  let word = "This is a word";

  function printWord() {
    console.log(this.word); // this.word will be undefined because "this" refers to window object
  }

  printWord;
}

showWord(); // this will show the printWord function as code because we are returning function expression inside the showWord function
```


## What is the difference between function declaration and function expression?

Function declaration:

- Is hoisted (Can be called before it is defined).
- Is parsed before the code is executed.

```javascript
functionDeclaration(); // Function get called and run before it is defined.

function functionDeclaration() {
  console.log("Function declaration");
}
```

Function expression:

- Is not hoisted (Cannot be called before it is defined).
- Is not parsed before the code is executed.

```javascript
const functionExpression = function() {
  console.log("Function expression");
};

console.log(functionExpression); // this is calling as a function expression which will show function code
```
