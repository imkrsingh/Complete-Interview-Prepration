# JP21. Deep Clone an Object (Custom Recursion)

**Interview Answer (Simple):**
If the value is `null` or not an object, return it as-is. Otherwise create a new array or object and recursively clone each key/property.

**Code:**
```javascript
function deepClone(obj) {
  if (obj === null || typeof obj !== "object") {
    return obj;
  }

  let copy = Array.isArray(obj) ? [] : {};
  for (let key in obj) {
    if (Object.prototype.hasOwnProperty.call(obj, key)) {
      copy[key] = deepClone(obj[key]);
    }
  }
  return copy;
}

const original = { name: "Raj", skills: { js: true } };
const cloned = deepClone(original);
cloned.skills.js = false;
console.log(original.skills.js); // true (unchanged)
```

**Hindi Summary:**
Primitive ya `null` value ko seedha return karte hain, aur object/array ke liye nayi copy banakar har property ko recursively `deepClone` karte hain taaki nested reference share na ho.
