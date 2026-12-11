# JP33. Memoize Function Implementation (Caching)

**Interview Answer (Simple):**
Use a closure with a `cache` object. Generate a key from `JSON.stringify(args)`; if `key in cache`, return the cached result, otherwise compute, store in `cache`, and return it.

**Code:**
```javascript
function memoize(fn) {
  const cache = {};
  return function (...args) {
    const key = JSON.stringify(args);
    if (key in cache) {
      return cache[key];
    }
    cache[key] = fn.apply(this, args);
    return cache[key];
  };
}

const slowAdd = memoize((a, b) => a + b);
console.log(slowAdd(2, 3)); // computes 5
console.log(slowAdd(2, 3)); // returns cached 5
```

**Hindi Summary:**
Closure mein `cache` object rakhkar arguments ki key banate hain; agar result pehle se `cache` mein hai toh wahi return kar dete hain, warna function run karke cache mein save kar lete hain.
