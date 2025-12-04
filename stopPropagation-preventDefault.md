# stopPropagation() vs preventDefault()

## What?

- stopPropagation(): stop event from bubbling up the DOM tree

Eg: Stop a button click from triggering a parent div's click handler

- preventDefault(): prevent the default action of an event

Eg: prevent a form from submitting

## Examples in React

### Event Delegation Conflicts - When using event delegation patterns

```jsx
function List() {
  const handleItemClick = (e) => {
    e.stopPropagation(); // Prevent list container from receiving event
    console.log('Item clicked:', e.currentTarget.dataset.id);
  };
  
  return (
    <ul onClick={() => console.log('List clicked')}>
      {items.map(item => (
        <li key={item.id} data-id={item.id} onClick={handleItemClick}>
          {item.text}
        </li>
      ))}
    </ul>
  );
}
```

### Dropdown Menus - Prevent clicks inside from closing the menu

```jsx
function Dropdown() {
  const [isOpen, setIsOpen] = useState(false);
  
  return (
    <div>
      <button onClick={() => setIsOpen(!isOpen)}>Toggle Menu</button>
      {isOpen && (
        <div onClick={(e) => e.stopPropagation()}>
          {/* Menu content that shouldn't close the dropdown when clicked */}
        </div>
      )}
    </div>
  );
}
```

### Custom Link Behavior - Prevent navigation for client-side routing

```jsx
function CustomLink() {
  const handleClick = (e) => {
    e.preventDefault();
    // Programmatic navigation (e.g., with react-router)
    navigate('/custom-path');
  };
  
  return <a href="/default-path" onClick={handleClick}>Click me</a>;
}
```

### Drag and Drop - Prevent default drag image

```jsx
function DraggableItem() {
  const handleDragStart = (e) => {
    e.preventDefault(); // Prevent default drag image
    // Custom drag implementation
  };
  
  return <div draggable onDragStart={handleDragStart}>Drag me</div>;
}
```
