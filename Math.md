# JS Math

## Common methods with simple explanations & examples


### `Math.floor()`

- Round down to the nearest Integer 

```js
Math.floor(4.9) // 4
Math.floor(-4.9) // -5
```

### `Math.ceil()`

- Round up to the nearest Integer 

```js
Math.ceil(4.1) // 5
Math.ceil(-4.1) // -4
```

### `Math.round()`

- Rounds to the nearest Integer (>= .5 goes up, <= .5 goes down)

```js
Math.round(4.5) // 5
Math.round(4.4) // 4
Math.round(-4.5) // -4
Math.round(-4.1) // -4
Math.round(-4.9) // -5
```

### `Math.trunc()`

- Remove the decimal just keep integer part

```js
Math.trunc(4.9) // 4
Math.trunc(-4.1) // -4
```

### `Math.abs()`

- get the absolute value

```js
Math.abs(-7) // 7
```

### `Math.max()`

- get max value from a list of numbers

```js
Math.max(1, -7, 3) // 3
```

### `Math.min()`

- get min value from a list of numbers

```js
Math.min(1, -7, 3) // -7
```

### `Math.random()`

- get random decimal number between 0 and 1

```js
Math.random(); // e.g. 0.5481909098884088
```

- Get a random number between 1 and 10

```js
Math.floor(Math.random() * 10) + 1
```

### `Math.sqrt()`

- get square root of a number

```js
Math.sqrt(9) // 3
```

### `Math.pow()`

- get power of a number

```js
Math.pow(2, 4) // 16
```
