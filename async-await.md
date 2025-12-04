# Async Await

## Basic Usage

Sequential:

We can trigger one after another. Example:

```ts
async function A() {
  await fetch('FIRST_API_CALL_URL');
}
async function B() {
  await fetch('SECOND_API_CALL_URL');
}
async function C() {
  await A(); // run A() first
  await B(); // then run B(), we have sequential control !!
}
```

Running time ⏰ ~= `A()` + `B()`

Parallel:

We can trigger multiple promise functions in parallel. Example:

```ts
async function A() {
  await fetch('FIRST_API_CALL_URL');
}
async function B() {
  await fetch('SECOND_API_CALL_URL');
}
async function C() {
  await Promise.all([A(), B()]); // run A() and B() parallel, we have parallel control !!
}
```

Running time ⏰ ~= `max(A(), B())` (More efficient !!!)
