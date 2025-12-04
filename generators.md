# ES6 Generators

## What are Generators?

Generators are functions that can be paused and resumed. They are denoted by the `*` symbol.

- Scenario: Fetch data from an API in batches, retry failed requests, and process results incrementally.


## Why Generators?

Pause/resume between batches.

Retry logic without nested callbacks.

Process data as it arrives (no need to wait for all batches).


## When should I use Generators?

1. Memory Efficiency (Lazy Evaluation)
Generate values on-demand instead of storing a large array in memory.

Example: Processing a 10GB file line by line without loading it entirely.

2. Cooperative Multitasking
Pause/resume async operations (though async/await is often simpler).

3. Complex Iteration Logic
Custom iteration with yield pauses/resumes.

Example: Traversing a tree with backtracking.


```javascript
async function* batchFetchWithRetry(urls, batchSize = 5, maxRetries = 3) {
  for (let i = 0; i < urls.length; i += batchSize) {
    const batch = urls.slice(i, i + batchSize);
    let retryCount = 0;
    let success = false;
    let results = [];

    // Retry logic for the entire batch
    while (!success && retryCount <= maxRetries) {
      try {
        const promises = batch.map(url => 
          fetch(url).then(res => res.json())
        );
        results = await Promise.all(promises);
        success = true;
      } catch (error) {
        retryCount++;
        if (retryCount > maxRetries) {
          console.error(`Batch failed after ${maxRetries} retries`);
          results = batch.map(() => null); // Mark as failed
        } else {
          console.log(`Retrying batch (attempt ${retryCount})`);
          await new Promise(resolve => setTimeout(resolve, 1000 * retryCount));
        }
      }
    }

    // Yield each result one by one
    for (const result of results) {
      yield result;
    }
  }
}

// Usage
const urls = [
  'https://api.example.com/1',
  'https://api.example.com/2',
  // ... 100 more URLs
];

(async () => {
  const generator = batchFetchWithRetry(urls, 5);
  for await (const data of generator) {
    console.log(data); // Process data incrementally
  }
})();
```
