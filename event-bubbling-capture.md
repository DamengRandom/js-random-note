JavaScript Bubbling vs Capturing

- JavaScript bubbling is a DOM event, event starts at clicked element and bubbles up the DOM tree.


Code example:

```html
<body>
  <div id="grandparent" style="padding: 30px; background-color: lightcoral;">
    Grandparent Div
    <div id="parent" style="padding: 20px; background-color: lightblue; margin-top: 10px;">
      Parent Div
      <button id="child" style="margin-top: 10px;">Click Me</button>
    </div>
  </div>
</body>
```

```javascript
// Document click (will always catch bubbled clicks)
document.addEventListener('click', () => {
  console.log('📄 Document clicked');
});

// Grandparent div listener
document.getElementById('grandparent')!.addEventListener('click', () => {
  console.log('👴 Grandparent Div clicked');
});

// Parent div listener
document.getElementById('parent')!.addEventListener('click', (e) => {
  console.log('👨 Parent Div clicked');

  // Uncomment this to stop bubbling past parent!
  // e.stopPropagation();
});

// Button listener
document.getElementById('child')!.addEventListener('click', (e) => {
  console.log('👶 Button clicked');

  // Uncomment this to stop bubbling immediately
  // e.stopPropagation(); // the event will only effect on that specific event, not going to bubbling with its parents of events (eg: Parent Div, Grandparent Div, Document).
});
```

```shell
# Output will be
👶 Button clicked
👨 Parent Div clicked
👴 Grandparent Div clicked
📄 Document clicked
# (child -> parent)
```

JavaScript capturing: event starts at the document and captures down to the target

```html
<div id="parent">
  <button id="child">Click me</button>
</div>
```

```javascript
document.getElementById('parent')!.addEventListener('click', () => {
  console.log('Parent clicked');
});

document.getElementById('child')!.addEventListener('click', () => {
  console.log('Child clicked');
});
```

```shell
# Output will be
Parent clicked
Child clicked
# (parent -> child)
```

Phase	      Direction	      How to listen?
Capturing	  Top ➔ Target	  addEventListener('click', handler, true)
Target	    At the element	Both capture & bubble listeners run here
Bubbling	  Target ➔ Top	  addEventListener('click', handler) (default)


How to stop bubbling?

```javascript
e.stopPropagation(); // the event will only effect on that specific event, not going to bubbling with its parents of events.
```

## event.preventDefault() vs event.stopPropagation()

- event.preventDefault(): Prevents the default action of the event.
- event.stopPropagation(): Stops the event from bubbling up the DOM.
