# Function Expression

## Example of shown function expression when calling from another function:

```js
function show() {
    let word = "I am a word";

    function showWord() {
        console.log("✅✅✅✅✅✅✅✅✅", this); // window object !!!!
        console.log("✅✅✅✅✅✅✅✅✅", this.word); // undefined because we can directly access the word from the show function because of closure concept
        return word;
    }

    return showWord;
}

show(); // -> the function expression:
// showWord() {
//         console.log("✅✅✅✅✅✅✅✅✅", this);
//         return word;
//     }
```
