# DX05. Math, Primes and Shuffling (Pow(x, n), Sieve, Fisher-Yates Shuffle)

**Interview Answer (Simple):**
- **Binary Exponentiation (`Pow(x, n)`):** Compute $x^n$ in **$O(\log n)$** by squaring: if `n` is even, `(x*x)^(n/2)`; if odd, `x * (x*x)^((n-1)/2)`. Handle negative `n` as `1 / pow(x, -n)`.
- **Sieve of Eratosthenes (Primes $< N$):** Mark multiples of each prime `p` starting from `p * p` in **$O(n \log \log n)$**.
- **Fisher-Yates Shuffle:** Shuffle an array uniformly in **$O(n)$ time, $O(1)$ space** by looping `i` from `n - 1` down to `1` and swapping `arr[i]` with a random index `j` in `[0..i]`.

**Key Points:**
- **Why not `arr.sort(() => Math.random() - 0.5)`?** It is **biased** and $O(n \log n)$—always use **Fisher-Yates**!
- **GCD (Euclidean Algorithm):** `gcd(a, b) = b === 0 ? a : gcd(b, a % b)` in $O(\log(\min(a, b)))$.

**Example:**
```js
function shuffle(arr) {
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [arr[i], arr[j]] = [arr[j], arr[i]];
  }
  return arr;
}
```

**Hindi Summary:**
`Pow(x, n)` ko Binary Exponentiation se $O(\log n)$ mein nikalte hain, Primes ke liye Sieve of Eratosthenes lagate hain, aur unbiased array shuffle ke liye **Fisher-Yates** ($O(n)$) use karte hain (`sort(random)` nahi!).
