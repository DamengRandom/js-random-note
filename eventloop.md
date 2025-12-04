<!-- Tiny tips: https://www.youtube.com/watch?v=eiC58R16hb8 -->

# About the event loop:

## Few components:

- Call Stack: execute code
- Web APIs: eg: fetch setTimeout, URL, localStorage, sessionStorage, document, HTMLDivElement
- Event Loop: grab microtasks/tasks from queue -> move to event loop -> call stack to execute
- Task Queue: getting some callback functions () => { ... } [From web apis -> task queue] after times up
- Microtask Queue: All mcirotasks need to be done then move to task queue tasks, eg: promise.then() !!!!!!!!!!


```javascript
function promiseDemoWithMicroTask() {
  new Promise((resolve, reject) => {
    console.log("Task 1 done");
  
    resolve("Task 2 done");
  }).then(result => { // this will be put into micrtask queue for execution until all call stack tasks are completed
    console.log(result);
  });

  console.log("Task 3 done");
}

promiseDemoWithMicroTask();

// Code execution order will be:
// Task 1 done
// Task 3 done
// Task 2 done // microtask
```

```javascript
function codeExecutionOrder() {
  Promise.resolve().then(() => console.log('1'));

  setTimeout(() => console.log('2'), 100);

  Promise.resolve().then(() => console.log('3')).then(() => console.log('4'));

  console.log('5');
}

codeExecutionOrder();
// Execution order: 51342
```

## Difference between microtask and task

- Microtask: Promise.then(), Promise.catch(), Promise.finally()
- Task (Macro-task): setTimeout(), setInterval(), setImmediate(), requestAnimationFrame()

## Some basic examples

### What's call stack? 

Call Stack: Last In First Out (LIFO), when calling a function, just put on top of the stack, which triggers to run first ~

When that function finished run, JS will remove it from the stack and continue with next code to run.

Show code example now:

```js
console.log("Message");

logger();

console.log(1);

function logger() {
  console.log(2);
  finish();
  console.log(3);

  function finish() {
    console.log('Finished');
  }
}
// Order will be:
// Message
// 2
// Finished
// 3
// 1
```

### What's web APIs?

Web API: in browsers, web APIs are features provided by the browser itself (not JavaScript) that can do work outside the call stack, like:

- `setTimeout`
- `fetch`
- DOM events (`addEventListener`)
- Websockets
and etc ...

In NodeJS, Web APIs = C++ bindings + Node APIs (eg: `fs`, `http`)

Show code example now:

```js
console.log("Start");

setTimeout(() => console.log("Timer done"), 0);

Promise.resolve().then(() => console.log("Promise done"));

console.log("End");

// Start
// End
// Promise done - Promises belongs to micro task will run first before marco task (eg: setTimeout)
// Timer done // macrotask which always run after micro-task
```

### Running sequence between async and await and normal code

Show code now:

```js
async function test() {
    console.log('really first?');

    const res = await Promise.resolve('first?');

    if (res) console.log(res);

    console.log('second?');
}

test();
// really first?
// first?
// second?
```


## Event Loop Summary

🔄 Event Loop Flow
  🧠 Call Stack
    Executes synchronous code line by line.
    Only one thing runs at a time.

  📥 Web APIs / Browser APIs
    Handles things like setTimeout, fetch, DOM events.
    These run outside the call stack, managed by the browser.

🗂️ Callback Queue (Task Queue / Macro-task Queue)
    Queues up callback functions from Web APIs (e.g. setTimeout, click, setInterval).
    Waits until the call stack is empty.

🕳️ Microtask Queue
    Contains tasks like .then() from promises, MutationObserver.
    Has higher priority than the callback queue.

🔁 Event Loop
    Keeps checking:
    Is the call stack empty?
    If yes, run all microtasks.
    Then run one macro-task (e.g., setTimeout callback).

Repeat forever.
