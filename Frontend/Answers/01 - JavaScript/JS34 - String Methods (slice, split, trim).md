# JS34. String Methods in JavaScript

**Interview Answer (Simple):**
Strings in JavaScript are **immutable** — every string method returns a new string without changing the original.

1. **`slice()`**
   - Extracts a portion of a string and returns a new string (supports negative indices).
2. **`substring()`**
   - Similar to `slice()`, extracts characters between two indices, but treats negative indices as `0`.
3. **`split()`**
   - Divides a string into an **array** of substrings based on a separator.
4. **`trim()`**
   - Removes whitespace from both the **beginning and end** of a string (`trimStart()` / `trimEnd()` for one side).
5. **`includes()`**
   - Checks if a string contains a given substring and returns `true` or `false`.
6. **`startsWith()`**
   - Returns `true` if the string starts with the specified characters.
7. **`endsWith()`**
   - Returns `true` if the string ends with the specified characters.
8. **`indexOf()`**
   - Returns the index of the **first** occurrence of a substring, or `-1` if not found.
9. **`lastIndexOf()`**
   - Returns the index of the **last** occurrence of a substring, or `-1` if not found.
10. **`replace()`**
    - Replaces the **first** matching substring (or regex match) with a new value.
11. **`replaceAll()`**
    - Replaces **all** occurrences of a matching substring with a new value.
12. **`toUpperCase()`**
    - Converts the entire string to **uppercase** letters.
13. **`toLowerCase()`**
    - Converts the entire string to **lowercase** letters.
14. **`charAt()` / `at()`**
    - Returns the character at a specific index (`at(-1)` supports negative indexing for the last character).
15. **`padStart()` / `padEnd()`**
    - Pads the start or end of a string until it reaches a target length.
16. **`repeat()`**
    - Returns a new string repeated a specified number of times.

**Example:**
```js
const raw = "  hello,world,js  ";
const clean = raw.trim();          // "hello,world,js"

clean.slice(0, 5);                 // "hello"
clean.substring(0, 5);             // "hello"
clean.split(",");                  // ["hello", "world", "js"]
clean.includes("world");           // true
clean.startsWith("hello");         // true
clean.endsWith("js");              // true
clean.indexOf("o");                // 4
clean.lastIndexOf("o");            // 7
clean.replace(",", " ");           // "hello world,js"
clean.replaceAll(",", " ");        // "hello world js"
clean.toUpperCase();               // "HELLO,WORLD,JS"
"5".padStart(3, "0");              // "005"
"ha".repeat(3);                    // "hahaha"
```

**Hindi Summary:**
JavaScript mein strings **immutable** hoti hain. `slice()` aur `substring()` string ka hissa nikaalte hain, `split()` string ko array mein todta hai, `trim()` extra spaces hatata hai, `includes()`/`startsWith()`/`endsWith()` text check karte hain, `replace()`/`replaceAll()` text badalte hain, aur `toUpperCase()`/`toLowerCase()` case change karte hain.
