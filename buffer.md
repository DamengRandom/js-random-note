# Micro-Batching (Buffer):

## What is Micro-Batching?

Micro-Batching is a technique used to optimize the performance of a system by reducing the number of times a function is called.

## Example:
```javascript
const BATCH_SIZE = 5;
const BATCH_TIME = 1000;

let buffer = [];
let timer = null;

function processBuffer() {
  if (buffer.length === 0) return;

  console.log(buffer);
  
  clearTimeout(timer);
  buffer = [];
  timer = null;
}

function addToBuffer(item) {
  buffer.push(item);

  if (buffer.length >= BATCH_SIZE) {
    processBuffer();
    return ;
  }

  if (!timer) {
    timer = setTimeout(() => { processBuffer(); }, BATCH_TIME);
  }
}

// Example of demo:
const intervalId = setInterval(() => {
  addToBuffer({ id: Math.random(), value: Math.random() });
}, 300);

clearInterval(intervalId); // to stop the setInterval function
```

```javascript
// Class based implementation:
class Buffer {
  constructor(size, time) {
    this.size = size;
    this.time = time;
    this.buffer = [];
    this.timer = null;
  }

  add(item) {
    this.buffer.push(item);

    if (this.buffer.length >= this.size) {
      this.process();
      return;
    }

    if (!this.timer) {  
      this.timer = setTimeout(() => { this.process(); }, this.time);
    }
  }

  process() {
    if (this.buffer.length === 0) return;

    console.log(this.buffer);
    
    this.buffer = [];
    this.timer = null;
  }
}

const buffer = new Buffer(5, 1000);

const intervalId = setInterval(() => {
  buffer.add({ id: Math.random(), value: Math.random() });
}, 300);

clearInterval(intervalId); // to stop the setInterval function
```

