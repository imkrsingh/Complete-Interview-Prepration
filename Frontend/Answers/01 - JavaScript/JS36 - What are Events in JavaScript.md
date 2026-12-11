# JS36. What are Events in JavaScript?

**Interview Answer (Simple):**
**Events** are actions or occurrences that happen in the browser and can be handled using JavaScript.

**Examples of Events:**
- **Mouse Events:** `click`, `dblclick`, `mouseenter`, `mouseleave`
- **Keyboard Events:** `keydown`, `keyup`
- **Form Events:** `submit`, `reset`
- **Input Events:** `input`, `change`, `focus`, `blur`

**Example:**
```js
const btn = document.getElementById("save-btn");
btn.addEventListener("click", (e) => {
  console.log("Button clicked!", e.target);
});
```

**Hindi Summary:**
Events browser mein hone wale actions hote hain (jaise Mouse click, Keyboard press, Form submit, Input change) jinhe JavaScript `addEventListener` se handle karta hai.
