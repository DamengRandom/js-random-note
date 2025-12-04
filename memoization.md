# Memoization

## What is memoization?

- Caching function results to avoid redundant computations for the same inputs.

## Why use memoization?

- Performance: Avoids recalculating the same results.
- Reusability: Cached results can be reused.

## Libraries

- `lodash.memoize`
- `reselect` (Redux)

## Example

```javascript
const memoize = (fn) => {
  const cache = new Map();

  return (...args) => {
    const key = JSON.stringify(args);
  
    return cache.has(key) ? cache.get(key) : (cache.set(key, fn(...args)), cache.get(key));
  };
};
```
