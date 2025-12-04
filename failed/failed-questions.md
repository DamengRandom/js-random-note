# JavaScript Failed Questions

## 1. Water Capacity [x-axis, y-axis] iteration based question

```javascript
function waterCapacity(height) {
    let left = 0;
    let right = height.length - 1; // [1,8,6,2,5,4,8,3,7] => 8 (gaps / spaces between the bars)
    let maxArea = 0;
    
    while (left < right) { // left = 0, right = 8 => 0 < 8 => true
        let h = Math.min(height[left], height[right]); // height[left] = 1, height[right] = 7 => 1
        let w = right - left; // right = 8, left = 0 => 8
        let area = h * w; // 1 * 8 = 8
        
        maxArea = Math.max(maxArea, area); // maxArea = 0, area = 8 => 8
        
        if (height[left] < height[right]) { // height[left] = 1, height[right] = 7 => 1 < 7 => true
            left++; // left = 1
        } else {
            right--; // right = 7
        }
    }
    
    return maxArea;
}

console.log(waterCapacity([1,8,6,2,5,4,8,3,7]));
console.log(waterCapacity([1,1]));
```

## 2. Leecode `binary tree right side view`

* NOTE: PLEASE UNDERSTAND, ITS NOT FOR YOU TO THINK THE ISSUE FROM JS PERSPECTIVE, but also from the `alogorithm` perspective, the question itself not for js only, but also with algorithm please !!!

Think from the `algorithm` perspective, its not a `js` question !!!

Also, for this question, we needc to use BFS (Breadth-First Search) to solve it, because we need to traverse the tree level by level, and we need to get the rightmost node at each level !!!


### The code:
```javascript
const result = [];
const queue = [root];

while (queue.length > 0) {
  const levelSize = queue.length;
  let rightmost = null;

  for (let i = 0; i < levelSize; i++) {
    const node = queue.shift();

    if (node) {
      rightmost = node.val; // last one at this level will be the rightmost

      queue.push(node.left);
      queue.push(node.right);
    }
  }

  if (rightmost !== null) {
    result.push(rightmost);
  }
}
```

### The explanantion note:

▶️ Step 1: Initialize

```js
const result = [];        // right-side values
const queue = [1];        // queue starts with root node
```

▶️ Step 2: First level (node = 1)

```js
levelSize = 1;
rightmost = null;
```

Loop over `i = 0`:

`queue.shift() → node 1`

`rightmost = 1`

`queue.push(2)` and `queue.push(3)`
➡️ Queue becomes: `[2, 3]`

At end of this level:

`result.push(1) → result = [1]`

▶️ Step 3: Second level (nodes = 2, 3)

```js
levelSize = 2;
rightmost = null;
```

Loop over `i = 0`:

node = `2`

`rightmost = 2`

push `2.left = 5`, push `2.right = null`

Queue: `[3, 5, null]`

Loop over `i = 1`:

node = `3`

`rightmost = 3` ✅ (it's the last one this level)

push `3.left = null`, push `3.right = 4`

Queue: `[5, null, null, 4]`

At end of this level:

- `result.push(3) → result = [1, 3]`

▶️ Step 4: Third level (nodes = 5, null, null, 4)

```js
levelSize = 4;
rightmost = null;
```

`i = 0`: node = 5

`rightmost = 5`

push `null`, `null`

`i = 1`: node = `null` → skip

`i = 2`: node = `null` → skip

`i = 3`: node = 4

`rightmost = 4` ✅

push `null`, `null`

Queue: [`null`, `null`, `null`, `null`]

At end:

result.push(4) → result = [1, 3, 4]

