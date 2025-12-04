# Concurrency vs Parallelism + Async vs Sync

## Concurrency

A single chef (could be single thread) cooking multiple dishes by switching between them quickly

- For I/O tasks ➡️ use async/await (concurrency).

Code example:

```javascript
async function fetchData(id) {
  try {
    console.log('Start fetching ..');
    const res = await fetch(url);
    const json = res.json();
    
    return json;
    console.log(`Fetching completed with id: ${id}`);
  } catch(error) {
    throw new Error(error);
  }
}

async function fetchCaller() {
  const tash1 = fetchData('http://url-example.one');
  const tash2 = fetchData('http://url-example.two');

  await Promise.all([task1, task2]); // run it concurrently
}

fetchCaller();
```

## Parallelism

Multiple chefs (could be multiple threads) cooking multiple dishes at the same time

- For CPU-heavy tasks ➡️ use Worker Threads (parallelism).

Code example:

```javascript
// Inside main.js file
const { Worker } = require('worker_threads');

function runWorker(number) {
  return new Promise((resolve, reject) => {
    const worker = new Worker('./worker.js');

    worker.postMessage(number);

    worker.on('message', resolve);
    worker.on('error', reject);
    worker.on('exit', (code) => {
      if (code !== 0) reject(new Error(`Worker stopped with exit code ${code}`));
    });
  });
}

async function main() {
  console.time('Parallel');
  const result = await Promise.all([
    runWorker(40),
    runWorker(40)
  ]);
  console.timeEnd('Parallel');
  console.log(results);
}

// Inside worker.js file
const { parentPort } = require('worker_threads');

parentPort.on('message', (data) => {
  function fib(n) {
    return n <= 1 ? n : fib(n-1) + fib(n-2);
  }

  const result = fib(data);

  parentPort.postMessage(`Result for ${data}: ${result}`);
})
```

## Synchronous

Synchronous means do task 1 and finish task 1 then start with task 2

Code example:

```javascript
function syncFnDemo() {
  console.log('Task 1 has been completed.');
  console.log('Task 2 has been completed.');
}

syncFnDemo();
```

## Asynchronous 

Asynchronous means start to do task 2 without waiting task 1 to be completed or not

Code example:

```javascript
async function asyncAwaitDemo() {
  const response = await fetch('https://jsonplaceholder.typicode.com/todos/1');
  const json = await response.json();

  // return JSON.stringify(json, null, 2);
  console.log("Data: ", json);
}

async function asyncFnDemo() {
  console.log('Start');

  await asyncAwaitDemo();

  // const timeoutFn = setTimeout(() => {
  setTimeout(() => {
    console.log('SetTimeout task has been completed');
  }, 1000);

  // clearTimeout(timeoutFn);

  console.log('End');
}

asyncFnDemo();

// Output Order will be: 
// Start
// Data: {userId: 1, id: 1, title: 'delectus aut autem', completed: false}
// End
// SetTimeout task has been completed
```

<!-- Tiny: https://www.youtube.com/watch?v=Xs1EMmBLpn4 -->
