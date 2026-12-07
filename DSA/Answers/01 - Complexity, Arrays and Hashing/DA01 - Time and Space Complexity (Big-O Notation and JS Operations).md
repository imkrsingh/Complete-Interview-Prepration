# DA01. Time and Space Complexity (Big-O Notation and JS Operations)

**Interview Answer (Simple):**
**Big-O Notation** measures how an algorithm's **time** or **extra memory (space)** grows as input size $n$ grows—always focusing on the **worst case** and dropping constants ($O(2n) \to O(n)$). Knowing JavaScript's built-in complexities saves you from accidental $O(n^2)$ traps: `arr.push()`/`pop()` and `Map`/`Set` lookups are **$O(1)$**, whereas `arr.shift()`/`unshift()`/`splice()`/`includes()` are **$O(n)$**, and `arr.sort()` is **$O(n \log n)$**.

**Key Points:**
- **Fastest to Slowest:** $O(1) < O(\log n) < O(n) < O(n \log n) < O(n^2) < O(2^n) < O(n!)$.
- **JS Constraint Rule:** For $n = 10^5$, an $O(n^2)$ solution ($10^{10}$ ops) will **TLE (Time Limit Exceeded)**—you need $O(n)$ or $O(n \log n)$.
- **Recursion Space:** Recursive calls use **Call Stack space** ($O(\text{depth})$) even if you don't allocate extra arrays.

**Example:**
```js
// Trap: arr.includes() inside a loop is O(n^2)!
// Fix: Use Set for O(1) lookup -> O(n) total
const seen = new Set(arr);
for (const x of arr) {
  if (seen.has(target - x)) return true; // O(1) lookup
}
```

**Hindi Summary:**
Big-O batata hai ki input $n$ badhne par time aur extra memory kitni badhegi. JS mein `Map`/`Set` lookup aur `push`/`pop` $O(1)$ hote hain, lekin `shift`/`unshift`/`includes` $O(n)$ hote hain—loop ke andar `includes` lagane se $O(n^2)$ ho jaata hai!
