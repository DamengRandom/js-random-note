# JavaScript Promise

## 1. What is Promise?

- A Promise is a way to handle things that happen later (eg: a dat from server, a timer or a file read and etc)

Story: restaurant making order

You: "I have placed an order for a burger"

Restaurant: "Sure, we will start to cook now ~"

After a while, there will be 2 possible outcomes:

- You: "Yeah, I got my burger ~" (Happy case ✅)
- You: "Oh no, I didn't get a burger ..." (Sad case ❌)


## 2. Examples

### 2.1. Example 1 - Promise With Higher Order Function for parameters passing

```javascript
const promiseWrapper = (cb) => async (...args) => {
  await cb(...args);
  // args.map((arg) => console.log(`Wrapper function called with argument of ${arg}`));
  console.log(`Wrapper function called with arguments of ${JSON.stringify(args)}`);
}

const promiseDemo = ({ num, timer }) => new Promise((resolve, reject) => {
  setTimeout(() => {
    num % 2 === 0 ? resolve("Success") : reject("Error");
  }, timer ?? 1000);
});

const promiseCallback = async (...args) => {
  await promiseDemo(...args)
    .then((result) => {
      console.log(result); // Success
    }).catch((error) => {
      console.log(error); // Error
    })
};

promiseWrapper(promiseCallback)({ num: 2 }); // Success
promiseWrapper(promiseCallback)({ num: 1, timer: 2000 }); // Error
```

### 2.2. Example 2 - Promise Chaining

```javascript
const stringLength = (str) => str.length;

const promiseChainDemo = (arg) => new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("Start of the program.");
  }, 100);
}).then(result => `Promise with arg of ${arg}.`);

const counterPromise = (lengthVal) => new Promise((resolve, reject) => {
  console.log('lengthVal', typeof lengthVal, lengthVal);
  setTimeout(() => {
    return lengthVal % 2 === 0 ? resolve("Success") : reject("Error");
  }, 100);
});
// .then(result => {
//   console.log("Result of counterPromise: ", result);
//   return result;
// });

const countForString = async (str) => {
  const lengthCounter = stringLength(str);
  // const finalResult = await counterPromise(Number(lengthCounter ?? 0));
  // const finalResult = await counterPromise(Number(lengthCounter ?? 0)).then(result => result);
  const counterPromiseResult = await counterPromise(Number(lengthCounter ?? 0));
  const finalResult = await counterPromiseResult; // equivalent to await counterPromise(Number(lengthCounter ?? 0)).then(result => result);
  console.log('Result of counterPromise: ', finalResult);
}

async function runPromiseChain() {
  const awaitForArg = await promiseChainDemo("Hello");

  if (awaitForArg) {
    await countForString(awaitForArg);
  } else {
    console.log("Error in the program.");
  }
}

runPromiseChain();
```

### 2.3 Example 3 - Promise with generator function mixed ~

```javascript
function fetchPage(pageNumber, maxSize) {
  return new Promise((resolve) => {
    setTimeout(() => {
      const loadMore = pageNumber < maxSize; // simulate how many pages of data we are going to fetch from the server
      resolve({ data: [`mock data ${pageNumber * 1}`, `mock data ${pageNumber * 2}`], loadMore });
    }, 1000);
  });
}

function* pageGenerator() {
  let page = 1;

  while (true) {
    yield page++;
  }
}

async function fetchAllUsers() {
  const gen = pageGenerator();
  let done = false;

  while (!done) {
    const { value: page } = gen.next();
    console.log(`Fetching page ${page} ...`);

    const result = await fetchPage(page);
    console.log(`Received data: ${result.data}`);

    if (!result.loadMore) {
      console.log("No more pages ..");
      done = true;
    }
  }
}

fetchAllUsers();
```

## 2.4 Macro Task and Micro Task

<!-- 
  Always remember JavaScript code running sequence is (Same level): Sync task (Promise callback fn) -> MicroTask (process.nextTick > Promise.then) -> MarcoTask (setTimeout)
   1. Sync tasks
    eg: new Promise((resolve, reject) => { // sync task
      console.log(5); // inside Promise, the callback function is sync, which means it will be treated as "sync task" run first !!
      resolve(); // must call resolve to trigger, otherwise, wont get triggered
    }).then(() => {
      console.log(6) // micro task (Promise.then)
    })
    eg: console.log(1); // sync task
   2. Micro tasks
    eg: process.nextTick(() => {
      console.log(2)
    }) // micro task (with higher priority)
    eg: queueMicrotask(() => {
      console.log(3) // micro task
    })
   3. Macro tasks
    eg: setTimeout(() => {
      console.log(4) // macro task
    })
    // Result: 5, 1, 2, 6, 3, 4
-->
