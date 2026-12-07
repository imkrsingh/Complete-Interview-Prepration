# DA05. Merge Intervals, Insert Interval and Meeting Rooms

**Interview Answer (Simple):**
Almost every **Interval** problem starts by **sorting intervals by start time** (`intervals.sort((a, b) => a[0] - b[0])`).
- **Merge Intervals:** Push the first interval into `res`. For each next interval `[s, e]`, if `s <= res.at(-1)[1]` (overlap!), merge by updating `res.at(-1)[1] = Math.max(res.at(-1)[1], e)`; otherwise push `[s, e]`.
- **Meeting Rooms I / II:** Sort by start time; for Meeting Rooms I, check if any `curr.start < prev.end`. For **Meeting Rooms II** (min rooms needed), use a **Min-Heap of end times** (or sort `starts` and `ends` separately with Two Pointers) in $O(n \log n)$.

**Key Points:**
- **Always sort first:** Sorting takes $O(n \log n)$ and makes overlaps adjacent.
- **Overlap Condition:** Two intervals `[s1, e1]` and `[s2, e2]` overlap iff `Math.max(s1, s2) <= Math.min(e1, e2)`.

**Example:**
```js
function merge(intervals) {
  intervals.sort((a, b) => a[0] - b[0]);
  const res = [intervals[0]];
  for (let i = 1; i < intervals.length; i++) {
    const last = res[res.length - 1];
    if (intervals[i][0] <= last[1]) last[1] = Math.max(last[1], intervals[i][1]);
    else res.push(intervals[i]);
  }
  return res;
}
```

**Hindi Summary:**
Interval questions mein hamesha pehle `start` time par sort karte hain ($O(n \log n)$). Agar `next.start <= prev.end` ho toh overlap hai—`prev.end = Math.max(prev.end, next.end)` se merge kar dete hain.
