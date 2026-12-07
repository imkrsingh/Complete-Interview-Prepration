# ES03. Workplace Writing (Slack Updates, PR Comments and Tech Emails)

**Interview Answer (Simple):**
In remote/hybrid tech teams, **80% of daily communication is written** (Slack/Teams, Jira, GitHub PRs, and emails). Great engineering writing is **BLUF (Bottom Line Up Front)**—put the conclusion or blocker in the very first line, use bullet points, and never write a wall of text:
- **Daily Standup / Slack Update:** Done -> Next -> Blocker (3 short bullets).
- **Asking for Help on Slack:** Share *What I'm trying*, *What I tried*, *Exact error/logs*—never just `"Hey, it's not working"`.
- **PR Review Comments:** Critique the **code**, never the person; phrase feedback as questions or suggestions (`"Nit: could we extract this into a helper?"`).

**Key Points:**
- **BLUF Rule:** Lead with the decision or question (`"Blocked on DB migration — need read access to staging"`).
- **Async Clarity:** Include links, screenshots, or trace IDs so teammates don't have to ask 3 follow-up questions.

**Example:**
```text
Good Slack Help Message:
"Hi team, I'm getting a 502 on `/api/orders` in staging after deploying PR #42.
Already checked: container is running and DB connects locally.
CloudWatch shows: `keepAliveTimeout` reset. Link to logs: <url>. Any ideas?"
```

**Hindi Summary:**
Slack, PR reviews aur emails mein **BLUF (Bottom Line Up Front)** follow karein—main baat pehli line mein likhein, bullets use karein, aur help maangte waqt error + jo aapne already try kiya woh saath bhejein.
