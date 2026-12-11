# JP35. Custom Polyfills for `call`, `apply` and `bind`

**Interview Answer (Simple):**
Attach the function temporarily as a property on the `context` object (`context.fn = this`), invoke it with the arguments, delete the temporary property, and return the result.

**Code:**
```javascript
Function.prototype.myCall = function (context = globalThis, ...args) {
  const fnKey = Symbol();
  context[fnKey] = this;
  const result = context[fnKey](...args);
  delete context[fnKey];
  return result;
};

Function.prototype.myApply = function (context = globalThis, args = []) {
  const fnKey = Symbol();
  context[fnKey] = this;
  const result = context[fnKey](...args);
  delete context[fnKey];
  return result;
};

Function.prototype.myBind = function (context = globalThis, ...preset) {
  const fn = this;
  return function (...later) {
    return fn.myApply(context, [...preset, ...later]);
  };
};
```

**Hindi Summary:**
`context` par temporary `Symbol` key se function attach karke call karte hain aur fir key delete kar dete hain; `myBind` ek naya function return karta hai jo baad mein args ke saath chalta hai.
