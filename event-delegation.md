# Event Delegation

## What is event delegation?

- Attaching a single event listener to a parent element to manage events for multiple child elements.

## Why use event delegation?

- Performance: Less event listeners to manage.
- Dynamic content: Can handle events for elements added dynamically.

## How to use event delegation?

```javascript
// In this example, the event listener is attached to the parent element. When a click event occurs, the event listener checks if the target element matches the selector. If it does, the event handler is executed.
document.querySelector("#parent").addEventListener("click", (e) => {
  if (e.target.matches("button.child")) {
    console.log("Button clicked!");
  }
});
// Bubbling Phase: Events bubble up the DOM, enabling delegation.
```
