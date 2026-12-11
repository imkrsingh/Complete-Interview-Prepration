# AP04. Zero-Downtime Deployment Strategies (Blue-Green and Rolling)

**Interview Answer (Simple):**
In a **Rolling Deployment** (default in ECS), AWS gradually replaces old containers/instances with new ones in batches—checking health checks before shifting traffic—so the app stays online throughout. In a **Blue-Green Deployment** (using CodeDeploy with ECS or Route 53 weighted DNS), you spin up a full **Green** environment running the new version alongside the live **Blue** environment, test it, and then switch 100% of ALB traffic instantaneously—allowing a 1-click rollback if anything breaks.

**Key Points:**
- **Rolling Update:** Cost-efficient (no double fleet), slower rollback (must redeploy old image).
- **Blue-Green:** Instant traffic switch and instant rollback, but temporarily doubles compute cost during deploy.
- **Canary Deployment:** Shift 10% traffic to Green first, monitor 5xx errors in CloudWatch, then shift 100%.
- **Database Rule:** Always make DB migrations **backward-compatible** (Expand-Contract pattern) so Blue and Green code both work on the same DB.

**Example:**
```text
Blue-Green on ALB:
ALB Listener (443) ──[100% -> 0%]──> Blue Target Group (v1)
                   ──[0% -> 100%]──> Green Target Group (v2)
```

**Hindi Summary:**
Rolling deployment mein purane servers/containers batch-by-batch naye se replace hote hain. Blue-Green mein poora naya (Green) environment ready karke ek saath traffic shift karte hain—jisse agar bug aaye toh turant Blue par rollback ho sakta hai.
