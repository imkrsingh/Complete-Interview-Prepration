# JS13. What is Destructuring?

**Interview Answer (Simple):**
Destructuring is an ES6 syntax that lets you unpack values from arrays or properties from objects into distinct variables in a single, concise statement. Array destructuring matches values by position, while object destructuring matches properties by key name. It also supports default values, variable renaming, and nested extraction.

**Key Points:**
- **Array Destructuring:** Extracts values by index (`const [a, b] = arr`).
- **Object Destructuring:** Extracts properties by key (`const { name, age } = user`).
- Supports default values (`const { role = "guest" } = user`) and renaming (`{ name: userName }`).
- Commonly used for function parameters, React props, and API response handling.

**Example:**
```js
const user = { id: 1, name: "Riya", city: "Delhi" };
const { name, country = "India" } = user;

const coords = [28.6, 77.2];
const [lat, lng] = coords;
console.log(name, country, lat, lng);
```

**Hindi Summary:**
Destructuring ek ES6 feature hai jisse hum array ke elements ya object ki properties ko seedhe alag-alag variables mein nikal sakte hain. Isme default values, renaming, aur nested values nikalne ka support hota hai, jo code ko kaafi clean banata hai.
