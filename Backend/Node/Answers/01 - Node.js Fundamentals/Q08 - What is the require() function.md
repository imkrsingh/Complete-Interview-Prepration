# Q8. What is the require() function in Node.js?

**Interview Answer (Simple):**
`require()` is Node.js's built-in function for importing code from other files, built-in modules, or `npm` packages.
When you call `require()`, Node finds the file, runs its code once, saves the result in memory (caches it), and returns whatever the file exported via `module.exports`.
Because Node caches it, requiring the same file in multiple places returns the saved copy right away without running the file again.

**Key Points:**
- Part of Node's CommonJS module system (paired with `module.exports`).
- Loads built-in modules (`fs`), local files (`./math`), JSON files, and `npm` packages (`express`).
- Loads modules synchronously—it finishes loading before running the next line.
- Cached in `require.cache`, so top-level module code runs only once.

**Example:**
```js
// math.js
module.exports = { add: (a, b) => a + b };

// app.js
const math = require('./math');
console.log(math.add(2, 3)); // 5
```

**Hindi Summary:**
`require()` CommonJS ka function hai jo doosri files, built-in modules (`fs`, `http`) ya `npm` packages ko load karta hai.
Ye file ko run karke uska `module.exports` return karta hai aur memory mein cache kar leta hai taaki dobara call karne par code phir se na chale.
