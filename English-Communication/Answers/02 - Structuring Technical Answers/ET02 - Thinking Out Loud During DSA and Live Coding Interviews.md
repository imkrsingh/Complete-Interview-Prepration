# ET02. Thinking Out Loud During DSA and Live Coding Interviews

**Interview Answer (Simple):**
In a live coding round, **silence is your biggest enemy**. Even if you know the optimal solution, narrate your thought process in 4 clear stages so the interviewer feels like they're pairing with a great teammate:
1. **Clarify:** `"Before I code, let me confirm constraints—can the array be empty or have negative numbers?"`
2. **Brute Force First:** `"A brute-force approach with nested loops would take O(n²). Let's see if we can optimize it."`
3. **Optimal Idea:** `"If I use a HashMap / Sliding Window, I can do this in one O(n) pass. Does that sound good before I start coding?"`
4. **Dry Run:** Trace 1 example line-by-line out loud after writing the code.

**Key Points:**
- **Buy Thinking Time Politely:** `"Give me 20 seconds to trace this edge case."`
- **If Stuck:** Describe what you know (`"I know we need O(n log n) or better, maybe sorting or a Heap helps here..."`)—interviewers often drop hints when you think out loud!

**Example:**
```text
"Let me walk through an example [2, 7, 11] with target 9.
At index 0, value is 2, so we need 7. Map is empty, so I store 2 -> 0.
At index 1, value is 7, we need 2, which is in the Map—so I return [0, 1]."
```

**Hindi Summary:**
Live coding mein chup mat rahein! Pehle constraints clarify karein, phir Brute Force batayein, phir Optimal approach approve karwake code likhein, aur end mein ek test case **bolkar dry-run** karein.
