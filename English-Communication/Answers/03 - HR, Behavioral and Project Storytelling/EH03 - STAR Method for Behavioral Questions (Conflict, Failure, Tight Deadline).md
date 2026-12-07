# EH03. STAR Method for Behavioral Questions (Conflict, Failure, Tight Deadline)

**Interview Answer (Simple):**
For behavioral questions (*"Tell me about a time you disagreed with a teammate / broke production / met a tight deadline"*), answer using **STAR**:
- **S — Situation (15%):** Brief context (1–2 lines).
- **T — Task (15%):** What was your responsibility?
- **A — Action (50%):** What **you** specifically did (the most important part!).
- **R — Result (20%):** Outcome + what you learned.

**Key Points:**
- **Never badmouth teammates or past managers:** In conflict stories, focus on **data and trade-offs**, not ego.
- **Own mistakes in Failure stories:** Show what safeguard you added afterward (tests, alerts, PR checks) so it never happened again.
- **Prepare 3 versatile stories:** 1) Tough production bug, 2) Technical disagreement resolved with data, 3) Tight deadline delivery.

**Example:**
```text
Q: "Tell me about a disagreement with a teammate."
S/T: "We were building an analytics dashboard and disagreed on running live SQL aggregations vs pre-computing in Redis."
A:   "Instead of arguing, I benchmarked both on 1M rows using EXPLAIN ANALYZE and shared the p95 latency numbers (1.8s vs 12ms)."
R:   "We agreed on Redis + background refresh, and the dashboard launched on time with sub-50ms loads."
```

**Hindi Summary:**
Behavioral questions ke liye **STAR (Situation, Task, Action, Result)** use karein. Conflict mein kisi ki burai na karein—data se resolve karna dikhayein, aur Failure story mein batayein ki aapne aage ke liye kya fix/test lagaya.
