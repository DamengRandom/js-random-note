# Array.from

## What is Array.from?

Array.from is a method that creates a new array from an array-like or iterable object.

## Usage

1. Convert Array-Like Objects to Arrays

```javascript
// Example: Convert NodeList (from querySelectorAll) to an array
const divs = document.querySelectorAll('div');
const divArray = Array.from(divs);  // Now has array methods (e.g., map, filter)
```

2. Convert Iterables (e.g., Set, Map, String)

```javascript
// From a Set
const set = new Set([1, 2, 3]);
const arrayFromSet = Array.from(set);  // [1, 2, 3]

// From a String
const str = "hello";
const chars = Array.from(str);  // ["h", "e", "l", "l", "o"]
```

3. Create Arrays from Objects with length

```javascript
const arrayLike = { 0: 'a', 1: 'b', length: 2 };
const arr = Array.from(arrayLike);  // ["a", "b"]
```

4. Initialize Arrays with a Mapper Function

```javascript
// Create an array of numbers 0-4
const nums = Array.from({ length: 5 }, (_, i) => i);  // [0, 1, 2, 3, 4]

// Double values from an array-like object
const doubled = Array.from([1, 2, 3], x => x * 2);  // [2, 4, 6]
```

5. Clone Arrays (Shallow Copy)

```javascript
const originalArray = [1, 2, 3];
const clonedArray = Array.from(originalArray);  // [1, 2, 3]
```


## Array.from vs Spread Operator

* Array.from is more powerful than the spread operator because it can create arrays from array-like objects and iterables.

```javascript
// Spread operator (only works on iterables)
const set = new Set([1, 2, 3]);
const spreadArray = [...set];  // [1, 2, 3]

// Array.from() works on both iterables and array-likes
const fakeArray = { 0: 'a', 1: 'b', length: 2 };
const fromArray = Array.from(fakeArray);  // ["a", "b"]
// [...fakeArray] → Error (not iterable)
```
