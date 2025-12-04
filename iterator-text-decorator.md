# JavaScript streaming data format

## Text Decorator

### `for await...of` (ES9)

```js
const res = await fetch('URL')
for await (const item of res.body) {
  console.log(item);
}
```

As long as data/value has `[Symbol.asyncIterator]()`, which is iterable

The original code to show how it works (Because below code logic is complex, so we have `for await...of` which simplifies the syntax ~)

```js
const res = await fetch('URL');
const asyncIterator = res.body[Symbol.asyncIterator]();
let item;

while(true) {
  item = await asyncIterator.next()

  if (item.done) break;

  console.log(item.value):
}
```


### `for...of` (ES6)

```js
const arr = [1, 2, 3];

for (const item of arr) {
  console.log(item);
}
```

As long as data/value has `[Symbol.iterator]()`, which is iterable

The original code to show how it works (Because below code logic is complex, so we have `for...of` which simplifies the syntax ~)

```js
const arr = [1, 2, 3];
const iterator = arr[Symbol.iterator]();
let item;

while(true) {
  item = iterator.next();

  if (item.done) break;

  console.log(item.value);
}
```

## Async Iterator

`generator*()`: why we need generator function in JS? Answer: for stream transformation !!!

```js
function* gen() {
  yield 1;
  yield 2;
  yield 3;
}

const generator = gen();
const iterator = generator[Symbol.iterator]();
iterator.next(); // { value: 1, done: false }
iterator.next(); // { value: 2, done: false }
iterator.next(); // { value: 3, done: false }
iterator.next(); // { value: undefined, done: true }
```

So now, we can simplify this syntax by doing this:

```js
function* gen() {
  yield 1;
  yield 2;
  yield 3;
}

for (const item of gen()) {
  console.log(item);
}
```

### An good AI stream example

```js
// The stream function: read data faster !!!!
async function* stream(messages: Message[]) {
  const res = await fetch(`${BASE_URL}/chat/completions`, () => {
    method: 'POST',
    header: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${API_KEY}`,
    },
    body: JSON.stringify({
      model: LLMModel,
      messages,
      stream: true
    })
  })

  if (!res.body) {
    throw new Error('Failed to get body');
  }

  const decorator = TextDecorator();

  for await (const value of res.body) {
    const lines = decorator.decode(value, { stream: true }).split("\n").map(chunk => chunk.trim()).filter(Boolean)

    for (line of lines) {
      if (line === 'data: [DONE]') break;

      const json = JSON.parse(line.slice('data: '.length));
      const chunk = json.choices[0].delta.content || '';

      yield chunk as string;
    }
  }
} 
```

```js
// The usage of stream function
while (true) {
  const input = await readInput();
  message.push({ role: 'user', content: input });

  const chunks = stream(messages);

  let reply = "";

  process.stdout.write('Assistant: ');

  for await (const chunk of chunks) {
    process.stdout.write(chunk);

    reply += chunk;
  }

  process.stdout.write("\n\n");

  message.push({ role: "assistant", content: reply });
}
```
