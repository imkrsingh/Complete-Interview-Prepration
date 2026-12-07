# JS7. What is the difference between Shallow Copy and Deep Copy?

**Interview Answer (Simple):**
A shallow copy creates a new object, but it only copies the top-level properties—any nested objects inside still share the same memory reference.
So if you change a nested property in the shallow copy, it also changes in the original object.
A deep copy creates a completely independent clone, including all nested objects, so changing one never affects the other.

**Key Points:**
- Shallow copy: `Object.assign({}, obj)` or spread `{ ...obj }`.
- In a shallow copy, nested objects/arrays are still linked by reference.
- Deep copy: `structuredClone(obj)` (modern), `JSON.parse(JSON.stringify(obj))` (has limits), or `lodash.cloneDeep`.
- Deep copy is safer for nested data, though slightly slower for huge objects.

**Example:**
```js
const user = { name: "Raj", address: { city: "Pune" } };
const shallow = { ...user };
shallow.address.city = "Mumbai";
console.log(user.address.city); // "Mumbai" (original changed!)

const deep = structuredClone(user);
deep.address.city = "Goa";
console.log(user.address.city); // "Mumbai" (original safe)
```

**Hindi Summary:**
Shallow copy sirf upar ki properties copy karta hai, andar ke nested objects wahi purana reference share karte hain.
Deep copy andar ke saare nested objects ko bhi naya banata hai, jisse ek mein change karne par doosre par asar nahi padta.
