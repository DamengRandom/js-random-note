# Debounce and Throttle

Debouncing vs Throttling

- Debouncing: `Delays` execution until after a pause in events.	
- Search input (wait for typing to stop).
- lodash.debounce(search, 300)

- Throttling: `Limits` execution to once per time interval.	
- Scroll/resize handlers.
- lodash.throttle(scroll, 100)
