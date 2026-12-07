# Q16. What is the difference between require() and import?

**Interview Answer (Simple):**
Both `require()` and `import` bring code from other files or packages into your file, but they belong to two different module systems.
`require()` is from CommonJS, Node's older style that loads files synchronously wherever you call it in your code.
`import` is from ES Modules (the modern JavaScript standard), which is placed at the top of the file and works across both browsers and Node.js.

**Key Points:**
- `require()` belongs to CommonJS (with `module.exports`); `import` belongs to ES Modules (with `export`).
- `require()` loads at runtime and can be called inside conditions; static `import` is parsed at the top.
- Static `import` lets bundlers remove unused code (tree shaking) and supports top-level `await`.
- To use `import` in Node.js, add `"type": "module"` to `package.json` or name files `.mjs`.

**Example:**
```js
// CommonJS
const express = require('express');

// ES Modules ("type": "module" in package.json)
import express from 'express';
```

**Hindi Summary:**
`require()` CommonJS ka purana tareeka hai jo synchronously aur code ke andar kahin bhi call ho sakta hai.
`import` modern ES Modules ka standard hai jo file ke top par likha jata hai, aur `"type": "module"` ya `.mjs` se Node mein chalta hai.
