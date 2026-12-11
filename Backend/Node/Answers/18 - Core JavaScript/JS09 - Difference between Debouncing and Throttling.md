# JS9. What is the difference between Debouncing and Throttling?

**Interview Answer (Simple):**
Debouncing and throttling are techniques used to limit how often a function runs when an event fires rapidly, like typing or scrolling.
Debouncing waits until the user stops triggering the event for a set delay, and then runs the function once (great for search boxes).
Throttling runs the function at most once every fixed time interval, no matter how many times the event fires (great for scroll or resize events).

**Key Points:**
- Debounce: delays execution until after `X` ms of inactivity.
- Throttle: guarantees execution at most once every `X` ms.
- Debounce use cases: search autocomplete, form validation, saving drafts.
- Throttle use cases: infinite scroll, window resize, button spam prevention.

**Example:**
```js
function debounce(fn, delay) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}
```

**Hindi Summary:**
Debounce tab function chalata hai jab user kuch der ke liye ruk jaaye (jaise search box mein typing).
Throttle fix time interval par ek baar function chalata hai chahe event kitni bhi baar trigger ho (jaise scroll event).
