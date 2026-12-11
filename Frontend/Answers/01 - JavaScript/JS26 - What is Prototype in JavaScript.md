# JS26. What is Prototype in JavaScript?

**Interview Answer (Simple):**
Prototype is a mechanism by which JavaScript objects can access properties and methods of another object.

**Key Points:**
- Every JS object has an internal link (`[[Prototype]]`, accessed via `Object.getPrototypeOf(obj)`) pointing to its prototype object.
- When you access `obj.toString()`, JS checks `obj` first; if not found, it walks up the **Prototype Chain** until `Object.prototype` -> `null`.
- ES6 `class` syntax is syntactic sugar over JavaScript's prototypal inheritance.

**Example:**
```js
const animal = {
  eat() { console.log("Eating..."); }
};

const dog = Object.create(animal); // dog's prototype is animal
dog.eat(); // "Eating..." (inherited via prototype chain)
```

**Hindi Summary:**
Prototype ek aisa mechanism hai jiske zariye JavaScript objects kisi doosre object ki properties aur methods ko access kar sakte hain (Prototype Chain ke through).
