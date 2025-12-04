# Map & Set

Why Map and Set? Performance, Performance and Performance

- When to use Map: when you have key value pair of data format

- When to use Set: when you need unique data (eg: remove duplicate elements for an array)

## Examples:

(0). Basic Examples:

```javascript
// Map example:
const baseMap = new Map([['name', 'damon'], ['hobby', 'reading']]);
baseMap.has("name"); // true
baseMap.clear();
baseMap.set("newPropKey", { propKey: "newValue" });
baseMap.set("secondPropKey", { secondPropKey: "newValue for second one" });
const mapArr = Array.from(baseMap);
const formattedMapArr = Object.fromEntries(mapArr); // convert to { key: value } object format 
baseMap.get("newPropKey")
baseMap.size;

// Set example: Set is unordered
const arr = [1,2,3,4,3,1,2];
const arrSet = new Set(arr); // {1,2,3,4}
arrSet.add(5);
arrSet.delete(2);
arrSet.add({"key": "value"});
arrSet.add([38,21,33]);
arrSet.has(4); // true
arrSet.size; // 6
const newArr = [...arrSet]; // convert back to array
arrSet.clear();
```

(1). Using replacer to read Map and Set data as string format ~

```javascript
const mapExample = new Map(Object.entries({
  hello: "world"
}));

const mapExampleString = JSON.stringify(mapExample, (key, value) => {
  // This is called as replacer function for JSON.stringify()
  if (value instanceof Map) return Object.entries(value);

  if (value instanceof Set) return Array.from(value);

  return value;
}, 2);

// Above example is a way to convert Map or Set data into a string format ~
```

(2). convert string format data to Map or Set !!!

```javascript
const map = JSON.parse('{ "hello": "world" }', (key, value) => {
  if (Array.isArray(value)) {
    return new Set(value);
  }

  if (value && typeof value === "object") {
    return new Map(Object.entries(value));
  }

  return value;
});

// Above example is a way to convert string data to Map adn Set format ~
```

(3). How to get `Set` values `(CONVERT IT TO ARRAY PLEASE)`? ~

```javascript
const setExample = new Set();
setExample.add(1);
setExample.add(2);
const setValues = [...setExample]; // [1,2]
```

(4).
