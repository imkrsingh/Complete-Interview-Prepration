# JP37. Flatten a Nested Object

**Interview Answer (Simple):**
Use recursion passing a `prefix` key. For each key, build `newKey = prefix ? prefix + "." + key : key`; if the value is a nested plain object, recurse, otherwise assign `result[newKey] = value`.

**Code:**
```javascript
function flattenObject(obj, prefix = "", result = {}) {
  for (let key in obj) {
    if (Object.prototype.hasOwnProperty.call(obj, key)) {
      let newKey = prefix ? `${prefix}.${key}` : key;
      if (obj[key] !== null && typeof obj[key] === "object" && !Array.isArray(obj[key])) {
        flattenObject(obj[key], newKey, result);
      } else {
        result[newKey] = obj[key];
      }
    }
  }
  return result;
}

console.log(flattenObject({ a: { b: { c: 1 } }, d: 2 })); // { "a.b.c": 1, d: 2 }
```

**Hindi Summary:**
Recursion aur `prefix` key ki madad se nested objects ko dot-notation keys (jaise `"a.b.c": 1`) mein flatten karte hain.
