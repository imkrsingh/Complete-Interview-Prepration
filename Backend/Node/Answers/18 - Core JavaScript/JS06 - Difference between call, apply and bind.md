# JS6. What is the difference between call, apply, and bind?

**Interview Answer (Simple):**
`call`, `apply`, and `bind` are methods used to manually set what `this` points to inside a function.
`call` and `apply` run the function right away—the only difference is that `call` takes arguments one by one, while `apply` takes them as an array.
`bind` does not run the function immediately; instead, it returns a new function with `this` permanently attached so you can call it later.

**Key Points:**
- `call(thisArg, arg1, arg2)`: invokes immediately with comma-separated arguments.
- `apply(thisArg, [arg1, arg2])`: invokes immediately with arguments in an array.
- `bind(thisArg, arg1, arg2)`: returns a new bound function to execute later.
- Useful for borrowing methods from another object or fixing `this` in callbacks.

**Example:**
```js
function greet(city, role) {
  console.log(`${this.name} from ${city} (${role})`);
}
const person = { name: "Riya" };

greet.call(person, "Delhi", "Dev");      // runs now
greet.apply(person, ["Delhi", "Dev"]);   // runs now
const fn = greet.bind(person, "Delhi", "Dev");
fn();                                    // runs later
```

**Hindi Summary:**
`call`, `apply`, aur `bind` teeno function ke andar `this` ki value set karne ke kaam aate hain.
`call` aur `apply` turant function chalate hain (bas arguments alag tarah se lete hain), jabki `bind` ek naya function return karta hai jise baad mein chala sakte hain.
