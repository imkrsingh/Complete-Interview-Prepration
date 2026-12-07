# SL01. SOLID Principles in TypeScript and Node.js (with Examples)

**Interview Answer (Simple):**
**SOLID** is a set of 5 OOP/design principles that keep code maintainable and testable as projects grow:
- **S — Single Responsibility:** One class/module should have one reason to change (e.g., separate `UserController`, `UserService`, and `EmailService`).
- **O — Open/Closed:** Open for extension, closed for modification—add a new payment gateway (`Razorpay`) by implementing a `PaymentProvider` interface instead of editing `if/else` chains everywhere.
- **L — Liskov Substitution:** Subtypes must work wherever the base type is expected without breaking behavior.
- **I — Interface Segregation:** Prefer small, focused interfaces over one giant fat interface.
- **D — Dependency Inversion:** High-level business logic (`OrderService`) should depend on abstractions/interfaces (`PaymentGateway`), not concrete classes (`StripeClient`), making unit testing easy with mocks.

**Key Points:**
- **Most Asked in Node/TS:** **Single Responsibility** (don't put SQL + HTTP + email inside one Express route) and **Dependency Inversion** (inject repositories/clients via constructor).

**Example:**
```ts
// Open/Closed + Dependency Inversion
interface PaymentProvider { pay(amount: number): Promise<void>; }

class OrderService {
  constructor(private payment: PaymentProvider) {} // Injected abstraction
  checkout(total: number) { return this.payment.pay(total); }
}
```

**Hindi Summary:**
SOLID ke 5 rules: **S** (ek class = ek kaam), **O** (`if/else` badle bina naya feature extend karna), **L** (child class parent ko safely replace kare), **I** (chhote focused interfaces), aur **D** (concrete class ke bajay interface inject karna—testing easy hoti hai).
