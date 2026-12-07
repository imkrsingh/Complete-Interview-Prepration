# SL02. Essential Design Patterns (Singleton, Factory, Strategy, Observer, Adapter)

**Interview Answer (Simple):**
In LLD and Node.js/TypeScript interviews, 5 design patterns appear 90% of the time:
- **Singleton:** Ensures only **one** shared instance exists (e.g., PostgreSQL connection pool or Redis client).
- **Factory:** Centralizes object creation logic (`createStorageClient("s3" | "azure")`) so callers don't write `new` everywhere.
- **Strategy:** Swaps algorithms/behaviors at runtime behind a common interface (e.g., `StripeStrategy` vs `RazorpayStrategy`, or discount strategies).
- **Observer (Pub/Sub):** Notifies multiple listeners when an event occurs (Node.js `EventEmitter`, React state subscriptions).
- **Adapter:** Wraps an incompatible third-party API behind your app's clean interface.

**Key Points:**
- **Strategy Pattern** eliminates ugly `switch/if-else` blocks and satisfies the Open/Closed Principle.
- **Decorator / Middleware Pattern:** Express.js middleware (`app.use(auth)`) is a classic chain-of-responsibility / decorator pattern.

**Example:**
```ts
// Strategy Pattern for Discounts
interface DiscountStrategy { apply(price: number): number; }
const vipDiscount: DiscountStrategy = { apply: (p) => p * 0.8 };
const noDiscount: DiscountStrategy = { apply: (p) => p };
```

**Hindi Summary:**
Top 5 Design Patterns: **Singleton** (ek DB/Redis pool instance), **Factory** (object creation hide karna), **Strategy** (runtime par algorithm/payment swap karna), **Observer** (`EventEmitter`/Pub-Sub), aur **Adapter** (third-party SDK ko wrap karna).
