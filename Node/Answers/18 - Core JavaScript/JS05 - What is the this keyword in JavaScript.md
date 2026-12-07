# JS5. What is the this keyword in JavaScript?

**Interview Answer (Simple):**
The `this` keyword refers to the object that is currently calling or executing a function.
Its value is not fixed—it changes depending on how a function is called.
When called as a method on an object, `this` points to that object; when called as a standalone function, it points to the global object (or `undefined` in strict mode).

**Key Points:**
- Inside an object method, `this` refers to the object itself.
- In a regular standalone function, `this` is `global`/`window` (or `undefined` in `'use strict'`).
- Arrow functions do not have their own `this`; they inherit it from their surrounding scope.
- You can manually set `this` using `call`, `apply`, or `bind`.

**Example:**
```js
const user = {
  name: "Amit",
  greet() {
    console.log("Hello, " + this.name);
  }
};
user.greet(); // "Hello, Amit" (this = user)
```

**Hindi Summary:**
`this` keyword us object ko refer karta hai jo abhi function ko call kar raha hai.
Iski value is baat par depend karti hai ki function kaise call hua hai, jabki arrow functions apna `this` bahar ke scope se lete hain.
