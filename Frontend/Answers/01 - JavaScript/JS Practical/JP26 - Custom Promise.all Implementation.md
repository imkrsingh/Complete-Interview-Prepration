# JP26. Custom `Promise.all` Implementation

**Interview Answer (Simple):**
Return a new `Promise` that tracks a `results` array and `completed` counter. Wrap each item in `Promise.resolve(p)`: store its value at the original index `i`, resolve when `completed === promises.length`, and reject immediately if any promise fails.

**Code:**
```javascript
function myPromiseAll(promises) {
  return new Promise((resolve, reject) => {
    if (promises.length === 0) return resolve([]);

    let results = [];
    let completed = 0;

    promises.forEach((p, index) => {
      Promise.resolve(p)
        .then((val) => {
          results[index] = val;
          completed++;
          if (completed === promises.length) {
            resolve(results);
          }
        })
        .catch(reject);
    });
  });
}

myPromiseAll([Promise.resolve(1), Promise.resolve(2)]).then(console.log); // [1, 2]
```

**Hindi Summary:**
Har promise ko `Promise.resolve()` se chalakar uska result original index par save karte hain; jab sab complete ho jaayein toh `results` resolve karte hain, aur koi ek fail ho toh turant `reject` kar dete hain.
