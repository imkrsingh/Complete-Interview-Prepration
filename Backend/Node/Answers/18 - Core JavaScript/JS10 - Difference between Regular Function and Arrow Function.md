# JS10. What is the difference between Regular Function and Arrow Function?

**Interview Answer (Simple):**
Arrow functions are a shorter syntax for writing functions, introduced in ES6, and they behave differently from regular functions around `this` and `arguments`.
A regular function gets its own `this` based on how it is called, while an arrow function has no `this` of its own and inherits it from the surrounding scope.
Also, regular functions can be used as constructors with `new` and are hoisted, whereas arrow functions cannot be used with `new`.

**Key Points:**
- `this` binding: regular functions have dynamic `this`; arrow functions use lexical (parent) `this`.
- `arguments` object: available in regular functions, not in arrow functions (use rest `...args` instead).
- Constructors: regular functions work with `new`; arrow functions throw a `TypeError`.
- Hoisting: regular function declarations are hoisted; arrow functions assigned to variables are not.

**Example:**
```js
const obj = {
  name: "Sara",
  regular: function () { console.log(this.name); },
  arrow: () => { console.log(this.name); }
};
obj.regular(); // "Sara"
obj.arrow();   // undefined (inherits outer `this`)
```

**Hindi Summary:**
Arrow function likhne mein chhota hota hai aur iska apna `this` ya `arguments` object nahi hota—ye bahar ke scope se `this` leta hai.
Regular function ko `new` ke saath constructor ki tarah use kar sakte hain, par arrow function ko nahi.
