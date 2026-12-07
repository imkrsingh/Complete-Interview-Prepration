# DL03. Linked List Basics (Reverse Linked List, Merge Two Sorted Lists)

**Interview Answer (Simple):**
Linked List problems test clean pointer manipulation without losing references:
- **Reverse Linked List:** Keep `prev = null`, `curr = head`. In a loop: save `next = curr.next`, point `curr.next = prev`, advance `prev = curr` and `curr = next`. Return `prev` ($O(n)$ time, $O(1)$ space).
- **Merge Two Sorted Lists:** Create a **`dummy` node** (`tail = dummy`). Compare `l1.val` vs `l2.val`, attach the smaller one to `tail.next`, advance, and attach any remaining non-null list at the end. Return `dummy.next`.

**Key Points:**
- **Dummy Node Trick:** Eliminates `if (head === null)` edge cases when building or modifying lists.
- **Complexity:** Both run in **$O(n)$ time** and **$O(1)$ extra space**.

**Example:**
```js
function reverseList(head) {
  let prev = null, curr = head;
  while (curr) {
    const next = curr.next;
    curr.next = prev;
    prev = curr;
    curr = next;
  }
  return prev;
}
```

**Hindi Summary:**
Reverse Linked List mein `prev`, `curr`, `next` pointers flip karte hain ($O(1)$ space). Merge Two Sorted Lists mein `dummy` node use karne se head edge cases clean ho jaate hain.
