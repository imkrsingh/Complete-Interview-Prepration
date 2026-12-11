# DV07. CI/CD Deployment Strategies (Blue-Green, Canary, Rolling & Rollbacks)

**Interview Answer (Simple):**
1. **Rolling Update:** Replaces old instances/Pods with new ones gradually (zero downtime, low extra cost, slower rollback).
2. **Blue-Green Deployment:** Runs two identical environments (`Blue` = live, `Green` = new). Test `Green`, then switch Load Balancer traffic 100% to `Green` (instant rollback by switching back to `Blue`).
3. **Canary Deployment:** Routes a small percentage (e.g., `5%`) of live traffic to the new version first, monitors errors/latency, then gradually increases to `100%`.
4. **Recreate:** Stops all old instances before starting new ones (causes downtime; only for non-prod/migrations).

**Example:**
```text
Blue-Green: LB -> 100% Blue  ==> switch ==> LB -> 100% Green
Canary:     LB -> 95% v1 + 5% v2 ==> healthy ==> 100% v2
```

**Hindi Summary:**
**Rolling Update** dheere-dheere instances replace karta hai; **Blue-Green** mein 2 identical environments hote hain aur traffic switch hota hai (instant rollback); **Canary** mein pehle 5–10% users ko naya version dikhakar monitor karte hain aur fir 100% rollout karte hain.
