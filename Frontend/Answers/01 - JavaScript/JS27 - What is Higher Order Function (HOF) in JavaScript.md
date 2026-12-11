# JS27. What is Higher Order Function (HOF) in JavaScript?

**Interview Answer (Simple):**
A **Higher Order Function (HOF)** is a function that takes another function as an argument or returns a function.

**Why we use HOF?**
We use Higher-Order Functions to reuse logic and write cleaner, more flexible code (e.g., `map`, `filter`, `reduce`).

**Key Points:**
- Works because JavaScript functions are **First-Class Citizens** (can be passed and returned like values).
- In `greet(sayHello)`: `greet` is the **Higher Order Function**, and `sayHello` is the **Callback function**.
- Built-in array methods like `map()`, `filter()`, `reduce()`, and `forEach()` are Higher Order Functions.

**Example:**
```js
function greet(fn) { // HOF
  fn();
}

function sayHello() { // normal function
  console.log("Hello");
}

greet(sayHello);
// greet = Higher Order Function
// sayHello = Callback function

// Built-in HOF Example:
[1, 2, 3].map((n) => n * 2);
// map() = HOF, (n) => n * 2 = Callback
```

**Hindi Summary:**
Higher Order Function (HOF) woh function hota hai jo kisi doosre function ko argument ke roop mein leta hai ya ek function return karta hai — jaise `greet(sayHello)` ya built-in `map()`, `filter()`, `reduce()`.
