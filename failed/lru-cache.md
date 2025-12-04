# Failed interview question: Create a own LRU Cache in JS

```js
class LRUCache {
  constructor(capacity) {
    this.capacity = capacity;
    this.cache = new Map();
  }

  get(key) {
    if (!this.cache.has(key)) return -1;
    
    const value = this.cache.get(key);
    
    // Update to the latest used key
    this.cache.delete(key);
    this.cache.set(key, value);

    return value;
  }

  put(key, value) {
    if (this.cache.has(key)) {
      this.cache.delete(key);
    } else if (this.cache.size >= this.capacity) {
      // delete the oldest one (First element from Map)
      const oldestKey = this.cache.keys().next().value;
    
      this.cache.delete(oldestKey);
    }

    this.cache.set(key, value);
  }

  keys() {
    return Array.from(this.cache.keys());
  }
}

// Demo
const lruCache = new LRUCache(3);

lruCache.put('A', 1);
lruCache.put('B', 2);
lruCache.put('C', 3);

console.log(lruCache.keys()); // ['A', 'B', 'C']

lruCache.get('A'); // 1

console.log(lruCache.keys()); // ['B', 'C', 'A']

lruCache.put('D', 4);

console.log(lruCache.keys()); // ['C', 'A', 'D']
```