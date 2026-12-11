# JS22. this Keyword, call(), apply(), bind() and Polyfills

**Interview Answer (Simple):**
- **`this` keyword:** `this` is a keyword that refers to the object that is currently calling the function.
  - **Why use `this`?** We use `this` to identify the current execution context and make functions reusable and dynamic.
- **`call()`, `apply()`, and `bind()`:** Used to explicitly control/change the value of `this` while calling a function:
  - **`call()`:** Calls a function immediately. Passes arguments **one by one**.
  - **`apply()`:** Calls a function immediately. Passes arguments **as an array**.
  - **`bind()`:** Does **not** call immediately. Returns a new function; arguments can be passed later.

**Key Points:**
- Arrow functions do **not** have their own `this`—they inherit `this` from their outer lexical scope.
- **Polyfills:** A polyfill is a piece of code (usually JS) that implements a modern feature/method (like `Function.prototype.bind` or `Array.prototype.map`) in older environments that don't support it natively.

**Example:**
```js
const user = { name: "Raj" };
function greet(city, role) {
  console.log(`${this.name} from ${city} (${role})`);
}

greet.call(user, "Delhi", "SDE");       // runs immediately, args one by one
greet.apply(user, ["Delhi", "SDE"]);    // runs immediately, args as array
const bound = greet.bind(user, "Delhi"); // returns new function
bound("SDE");

// Polyfill for Function.prototype.bind
Function.prototype.myBind = function (context, ...presetArgs) {
  const fn = this;
  return function (...laterArgs) {
    return fn.apply(context, [...presetArgs, ...laterArgs]);
  };
};
```

**Hindi Summary:**
`this` us object ko refer karta hai jo function ko call kar raha hai. `call()`, `apply()`, aur `bind()` se hum `this` ki value control karte hain (`call` = ek-ek arg, `apply` = array args, `bind` = naya function return karta hai). **Polyfill** purane browsers mein modern JS methods (jaise `bind`, `map`) ki fallback implementation dene ke liye likha jaata hai.
