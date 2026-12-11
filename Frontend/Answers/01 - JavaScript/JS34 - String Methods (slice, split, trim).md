# JS34. String Methods (slice, split, trim)

**Interview Answer (Simple):**
1. **`slice()`:** Returns a new portion of a string or array without modifying the original.
2. **`split()`:** A string method that divides a string into an array based on a separator.
3. **`trim()`:** Removes whitespaces from both the beginning and end of a string.

**Key Points:**
- Strings in JavaScript are **immutable**—every string method returns a brand-new string.
- `trimStart()` and `trimEnd()` remove whitespace from only one side.

**Example:**
```js
const raw = "  hello,world,js  ";
const clean = raw.trim();          // "hello,world,js"
const parts = clean.split(",");    // ["hello", "world", "js"]
const sub = clean.slice(0, 5);     // "hello"
```

**Hindi Summary:**
`slice()` string ka ek part nikaal kar naya string deta hai, `split()` separator ke base par string ko array mein todta hai, aur `trim()` start aur end ke extra spaces hatata hai.
