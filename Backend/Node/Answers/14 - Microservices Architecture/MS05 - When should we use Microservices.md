# MS5. When should we use Microservices?

**Interview Answer (Simple):**
You should use microservices only when your app and team are big enough that a monolith starts slowing everyone down. They make sense when different parts of the app need to scale differently, when multiple teams want to release features independently, or when different tasks need different tech stacks. For a startup, small team, or simple app, it is much better to start with a clean monolith and split later if needed.

**Key Points:**
- **Use when:** Multiple teams keep stepping on each other's code in one big repo.
- **Use when:** One feature gets huge traffic spikes (like Checkout or Video) while others stay quiet.
- **Avoid when:** You have a small team, tight deadline, or are still building an early MVP.
- **Best rule:** Start with a modular monolith first, and split out services only when you hit a real bottleneck.
- **Analogy:** Do not buy 10 delivery trucks on day one of a bakery — start with 1 van and expand when orders explode.

**Example:**
```text
Small team / MVP        -> Monolith (move fast, low complexity)
Large teams / High load -> Microservices (scale & deploy separately)
```

**Hindi Summary:**
Microservices tab use karo jab team badi ho, alag features ko alag scale chahiye ho, aur teams ko independent deploy karna ho.
Chhoti team ya naye startup ke liye hamesha simple monolith se shuru karna best rehta hai.
