# DL04. Fast and Slow Pointers (Cycle Detection, Middle Node, Remove Nth From End)

**Interview Answer (Simple):**
**Floyd's Tortoise & Hare (Fast & Slow Pointers)** solves Linked List problems in **$O(n)$ time and $O(1)$ space**:
- **Detect Cycle:** `slow` moves 1 step, `fast` moves 2 steps. If they ever meet (`slow === fast`), there is a cycle.
- **Find Middle Node:** When `fast` reaches the end (`!fast || !fast.next`), `slow` is right at the middle!
- **Remove Nth Node From End:** Use a `dummy` node, move `fast` `n + 1` steps ahead, then move both `slow` and `fast` 1 step until `fast` hits `null`—`slow.next = slow.next.next` deletes the target in one pass.

**Key Points:**
- **Find Cycle Start (Linked List Cycle II):** Once `slow === fast`, reset `slow = head` and move both 1 step at a time—where they meet is the cycle entry!
- **Also solves:** Happy Number and Find the Duplicate Number (without modifying the array).

**Example:**
```js
function hasCycle(head) {
  let slow = head, fast = head;
  while (fast && fast.next) {
    slow = slow.next;
    fast = fast.next.next;
    if (slow === fast) return true;
  }
  return false;
}
```

**Hindi Summary:**
Fast & Slow pointers se $O(1)$ space mein Cycle Detect (`slow === fast`), Middle Node, aur Remove Nth From End (`fast` ko `n` steps aage rakh kar) ek hi pass mein solve ho jaate hain.
