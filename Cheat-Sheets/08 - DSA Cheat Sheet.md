# ⚡ DSA (All Patterns in JS/TS) — Complete Cheat Sheet (45 Q&As)

> Every single question from **DSA (All Patterns in JS/TS)** with its concise interview answer, Hindi recall, and direct link to the full file.

## 01 - Complexity, Arrays and Hashing

### 1. [DA01. Time and Space Complexity (Big-O Notation and JS Operations)](../DSA/Answers/01%20-%20Complexity%2C%20Arrays%20and%20Hashing/DA01%20-%20Time%20and%20Space%20Complexity%20(Big-O%20Notation%20and%20JS%20Operations).md)
**Big-O Notation** measures how an algorithm's **time** or **extra memory (space)** grows as input size $n$ grows—always focusing on the **worst case** and dropping constants ($O(2n) \to O(n)$). Knowing JavaScript's built-in complexities saves you from accidental $O(n^2)$ traps: `arr.push()`/`pop()` and `Map`/`Set` lookups are **$O(1)$**, whereas `arr.shift()`/`unshift()`/`splice()`/`includes()` are **$O(n)$**, and `arr.sort()` is **$O(n \log n)$**.

**Hindi Recall:** Big-O batata hai ki input $n$ badhne par time aur extra memory kitni badhegi. JS mein `Map`/`Set` lookup aur `push`/`pop` $O(1)$ hote hain, lekin `shift`/`unshift`/`includes` $O(n)$ hote hain—loop ke andar `includes` lagane se $O(n^2)$ ho jaata hai!

### 2. [DA02. Two Sum, Contains Duplicate and Valid Anagram (HashMap Pattern)](../DSA/Answers/01%20-%20Complexity%2C%20Arrays%20and%20Hashing/DA02%20-%20Two%20Sum%2C%20Contains%20Duplicate%20and%20Valid%20Anagram%20(HashMap%20Pattern).md)
The **HashMap / HashSet Pattern** trades $O(n)$ extra memory to reduce $O(n^2)$ nested-loop searches down to **$O(n)$** single-pass solutions:
- **Contains Duplicate:** Add numbers to a `Set`; if `set.has(num)` is true, return `true`.
- **Two Sum:** Loop once; for each `num`, check if `target - num` is already in a `Map` (`num -> index`).
- **Valid Anagram:** Count character frequencies of `s` (`+1`) and `t` (`-1`) in a 26-letter array or `Map` and verify all counts equal `0`.

**Hindi Recall:** HashMap/Set use karke nested loop $O(n^2)$ ko $O(n)$ mein badalte hain: Two Sum mein `target - num` Map mein check karte hain, Contains Duplicate mein `Set`, aur Valid Anagram mein frequency count match karte hain.

### 3. [DA03. Group Anagrams, Top K Frequent Elements and Longest Consecutive Sequence](../DSA/Answers/01%20-%20Complexity%2C%20Arrays%20and%20Hashing/DA03%20-%20Group%20Anagrams%2C%20Top%20K%20Frequent%20Elements%20and%20Longest%20Consecutive%20Sequence.md)
- **Group Anagrams:** Two words are anagrams if they share the same sorted string (or 26-char frequency signature). Use a `Map<key, string[]>` to group them in $O(n \cdot k \log k)$ (or $O(n \cdot k)$ with freq key).
- **Top K Frequent Elements:** Count frequencies in a `Map`, then use **Bucket Sort** (`buckets[freq].push(num)`) and walk backwards from `n` to `1` to get Top K in **$O(n)$** time!
- **Longest Consecutive Sequence:** Put all numbers in a `Set`. Only start counting `num + 1, num + 2...` when `!set.has(num - 1)` (the start of a sequence)—giving **$O(n)$** total time!

**Hindi Recall:** Group Anagrams mein sorted/freq key ko Map mein group karte hain. Top K Frequent mein Bucket Sort se $O(n)$ milta hai, aur Longest Consecutive mein `Set` ke andar sirf sequence start (`!set.has(n-1)`) se count shuru karte hain.

### 4. [DA04. Product of Array Except Self and Kadanes Algorithm (Max Subarray)](../DSA/Answers/01%20-%20Complexity%2C%20Arrays%20and%20Hashing/DA04%20-%20Product%20of%20Array%20Except%20Self%20and%20Kadanes%20Algorithm%20(Max%20Subarray).md)
- **Product of Array Except Self (without division):** Do two passes using **Prefix & Suffix** products. First pass (left -> right) stores the product of all elements before `i` in `res[i]`; second pass (right -> left) multiplies by a running `suffix` product—achieving **$O(n)$ time and $O(1)$ extra space**.
- **Kadane's Algorithm (Maximum Subarray Sum):** Track `currSum` as you scan left to right. If `currSum` becomes negative, reset it to `0` (or `Math.max(num, currSum + num)`) because a negative prefix only hurts future sums, and update `maxSum`.

**Hindi Recall:** Product Except Self mein bina division ke Prefix (left-to-right) aur Suffix (right-to-left) multiply karte hain. Kadane's Algorithm mein agar `currSum` negative ho toh reset karke naya subarray start karte hain ($O(n)$).

### 5. [DA05. Merge Intervals, Insert Interval and Meeting Rooms](../DSA/Answers/01%20-%20Complexity%2C%20Arrays%20and%20Hashing/DA05%20-%20Merge%20Intervals%2C%20Insert%20Interval%20and%20Meeting%20Rooms.md)
Almost every **Interval** problem starts by **sorting intervals by start time** (`intervals.sort((a, b) => a[0] - b[0])`).
- **Merge Intervals:** Push the first interval into `res`. For each next interval `[s, e]`, if `s <= res.at(-1)[1]` (overlap!), merge by updating `res.at(-1)[1] = Math.max(res.at(-1)[1], e)`; otherwise push `[s, e]`.
- **Meeting Rooms I / II:** Sort by start time; for Meeting Rooms I, check if any `curr.start < prev.end`. For **Meeting Rooms II** (min rooms needed), use a **Min-Heap of end times** (or sort `starts` and `ends` separately with Two Pointers) in $O(n \log n)$.

**Hindi Recall:** Interval questions mein hamesha pehle `start` time par sort karte hain ($O(n \log n)$). Agar `next.start <= prev.end` ho toh overlap hai—`prev.end = Math.max(prev.end, next.end)` se merge kar dete hain.

## 02 - Two Pointers and Sliding Window

### 6. [DS01. Two Pointers Pattern (Valid Palindrome, Two Sum II, 3Sum)](../DSA/Answers/02%20-%20Two%20Pointers%20and%20Sliding%20Window/DS01%20-%20Two%20Pointers%20Pattern%20(Valid%20Palindrome%2C%20Two%20Sum%20II%2C%203Sum).md)
**Two Pointers** uses two indices (`left` and `right`) moving toward each other (or in the same direction) to achieve **$O(n)$ time and $O(1)$ space** on sorted arrays or strings.
- **Valid Palindrome:** Compare alphanumeric characters at `l` and `r`, moving inward.
- **Two Sum II (Sorted):** If `nums[l] + nums[r] < target`, `l++`; if `> target`, `r--`.
- **3Sum:** Sort the array ($O(n \log n)$), fix `i`, and run Two Sum (`l = i + 1`, `r = n - 1`) for `-nums[i]` while skipping duplicate values—giving **$O(n^2)$** time.

**Hindi Recall:** Two Pointers mein `left` aur `right` pointers use karke sorted arrays par $O(1)$ extra space mein kaam hota hai. **3Sum** mein pehle sort karke ek element fix karte hain aur baaki par Two Sum lagate hain ($O(n^2)$).

### 7. [DS02. Container With Most Water and Trapping Rain Water](../DSA/Answers/02%20-%20Two%20Pointers%20and%20Sliding%20Window/DS02%20-%20Container%20With%20Most%20Water%20and%20Trapping%20Rain%20Water.md)
Both are classic **Two Pointers** problems from opposite ends:
- **Container With Most Water:** Area is `Math.min(h[l], h[r]) * (r - l)`. Move the **shorter** pointer inward (`h[l] < h[r] ? l++ : r--`) because keeping the shorter wall can never give a larger area as width shrinks.
- **Trapping Rain Water:** Water above index `i` is `Math.min(leftMax, rightMax) - h[i]`. Maintain `leftMax` and `rightMax` with Two Pointers (`l = 0, r = n - 1`); whichever side has the smaller bar determines the trapped water in **$O(n)$ time and $O(1)$ space**.

**Hindi Recall:** Container With Most Water aur Trapping Rain Water dono mein Two Pointers lagte hain aur hamesha **chhoti wall wale pointer** ko aage badhate hain ($O(n)$ time, $O(1)$ space).

### 8. [DS03. Sliding Window Pattern (Fixed vs Variable Size and Buy Sell Stock)](../DSA/Answers/02%20-%20Two%20Pointers%20and%20Sliding%20Window/DS03%20-%20Sliding%20Window%20Pattern%20(Fixed%20vs%20Variable%20Size%20and%20Buy%20Sell%20Stock).md)
**Sliding Window** maintains a contiguous subarray/substring between `[l, r]` so you don't recompute sums/counts from scratch ($O(n^2) \to O(n)$):
- **Fixed Window (size `k`):** Expand `r`; once `r - l + 1 === k`, update answer, then slide `l++` (`Max Sum Subarray of size K`).
- **Variable Window:** Expand `r` to include elements; whenever the window becomes **invalid** (or valid, for minimum window), shrink `l++` until the condition is restored.
- **Best Time to Buy and Sell Stock:** Track `minPrice` seen so far (`l`) and maximize `price[r] - minPrice` in one $O(n)$ pass.

**Hindi Recall:** Contiguous subarray/substring wale questions mein **Sliding Window** (`l` aur `r`) lagate hain. Fixed window mein size `k` maintain karte hain, aur variable window mein condition break hone par `l` ko shrink karte hain ($O(n)$).

### 9. [DS04. Longest Substring Without Repeating Characters and Character Replacement](../DSA/Answers/02%20-%20Two%20Pointers%20and%20Sliding%20Window/DS04%20-%20Longest%20Substring%20Without%20Repeating%20Characters%20and%20Character%20Replacement.md)
Both are top **Variable Sliding Window** interview questions:
- **Longest Substring Without Repeating Characters:** Keep a `Map<char, lastIndex>` (or `Set`). As `r` advances, if `s[r]` is already inside the current window (`>= l`), jump `l = map.get(s[r]) + 1`, update `map.set(s[r], r)`, and track `maxLen`.
- **Longest Repeating Character Replacement:** Window `[l..r]` is valid if `(windowLength - maxFreqCharInWindow) <= k`. If it exceeds `k`, shrink `l++`—giving **$O(n)$ time**.

**Hindi Recall:** Longest Substring Without Repeating mein `Map` se duplicate ka last index track karke `l` ko seedha aage jump karwate hain ($O(n)$). Character Replacement mein `(windowLen - maxFreq) <= k` check karte hain.

### 10. [DS05. Minimum Window Substring (Hard Sliding Window Template)](../DSA/Answers/02%20-%20Two%20Pointers%20and%20Sliding%20Window/DS05%20-%20Minimum%20Window%20Substring%20(Hard%20Sliding%20Window%20Template).md)
Given strings `s` and `t`, find the shortest substring of `s` containing all characters of `t` (with frequencies).
1. Build a `need` frequency map of `t` and set `required = need.size`.
2. Expand `r`, updating `window` counts; whenever `window.get(c) === need.get(c)`, increment `have++`.
3. Once `have === required` (valid window!), **shrink `l`** while `have === required` to record the minimum length—stopping as soon as removing `s[l]` breaks `have < required`.

**Hindi Recall:** Minimum Window Substring mein `need` map aur `have === required` counter use karte hain: jab saare required chars window mein aa jayein, tab `l` ko shrink karke shortest valid substring nikalte hain ($O(n)$).

## 03 - Stack, Queue and Linked List

### 11. [DL01. Valid Parentheses, Min Stack and Evaluate Reverse Polish Notation](../DSA/Answers/03%20-%20Stack%2C%20Queue%20and%20Linked%20List/DL01%20-%20Valid%20Parentheses%2C%20Min%20Stack%20and%20Evaluate%20Reverse%20Polish%20Notation.md)
A **Stack (LIFO)** in JavaScript is just an array using `push()` and `pop()` ($O(1)$):
- **Valid Parentheses:** Push opening brackets; on a closing bracket, `pop()` and verify it matches via a `Map`. At the end, `stack.length === 0`.
- **Min Stack ($O(1)$ `getMin`):** Store `[value, currentMin]` pairs (or use a second `minStack`) so popping never loses the previous minimum.
- **Evaluate RPN (Postfix):** Push numbers; on an operator (`+ - * /`), pop `b` then `a` (`a op b`) and push the result.

**Hindi Recall:** JS mein Stack `push`/`pop` se $O(1)$ mein banta hai. Valid Parentheses mein matching brackets check karte hain, aur Min Stack mein har element ke saath `currentMin` store karke $O(1)$ `getMin()` milta hai.

### 12. [DL02. Monotonic Stack Pattern (Daily Temperatures, Next Greater Element, Histogram)](../DSA/Answers/03%20-%20Stack%2C%20Queue%20and%20Linked%20List/DL02%20-%20Monotonic%20Stack%20Pattern%20(Daily%20Temperatures%2C%20Next%20Greater%20Element%2C%20Histogram).md)
A **Monotonic Stack** keeps elements in strictly increasing or decreasing order. Whenever a new element breaks that order, you `pop()` elements from the stack and immediately record their answer—turning $O(n^2)$ "find next greater/smaller" problems into **$O(n)$** because every index is pushed and popped at most once!
- **Daily Temperatures:** Maintain a decreasing stack of **indices**; when `temps[i] > temps[stack.at(-1)]`, pop `idx` and set `ans[idx] = i - idx`.
- **Largest Rectangle in Histogram:** Maintain an increasing stack of `[index, height]`; when a shorter bar arrives, pop taller bars and compute `height * width`.

**Hindi Recall:** Next Greater / Smaller element wale questions mein **Monotonic Stack** lagate hain. Stack mein indices store karte hain aur jab bada element aata hai, pop karke answer fill kar dete hain ($O(n)$).

### 13. [DL03. Linked List Basics (Reverse Linked List, Merge Two Sorted Lists)](../DSA/Answers/03%20-%20Stack%2C%20Queue%20and%20Linked%20List/DL03%20-%20Linked%20List%20Basics%20(Reverse%20Linked%20List%2C%20Merge%20Two%20Sorted%20Lists).md)
Linked List problems test clean pointer manipulation without losing references:
- **Reverse Linked List:** Keep `prev = null`, `curr = head`. In a loop: save `next = curr.next`, point `curr.next = prev`, advance `prev = curr` and `curr = next`. Return `prev` ($O(n)$ time, $O(1)$ space).
- **Merge Two Sorted Lists:** Create a **`dummy` node** (`tail = dummy`). Compare `l1.val` vs `l2.val`, attach the smaller one to `tail.next`, advance, and attach any remaining non-null list at the end. Return `dummy.next`.

**Hindi Recall:** Reverse Linked List mein `prev`, `curr`, `next` pointers flip karte hain ($O(1)$ space). Merge Two Sorted Lists mein `dummy` node use karne se head edge cases clean ho jaate hain.

### 14. [DL04. Fast and Slow Pointers (Cycle Detection, Middle Node, Remove Nth From End)](../DSA/Answers/03%20-%20Stack%2C%20Queue%20and%20Linked%20List/DL04%20-%20Fast%20and%20Slow%20Pointers%20(Cycle%20Detection%2C%20Middle%20Node%2C%20Remove%20Nth%20From%20End).md)
**Floyd's Tortoise & Hare (Fast & Slow Pointers)** solves Linked List problems in **$O(n)$ time and $O(1)$ space**:
- **Detect Cycle:** `slow` moves 1 step, `fast` moves 2 steps. If they ever meet (`slow === fast`), there is a cycle.
- **Find Middle Node:** When `fast` reaches the end (`!fast || !fast.next`), `slow` is right at the middle!
- **Remove Nth Node From End:** Use a `dummy` node, move `fast` `n + 1` steps ahead, then move both `slow` and `fast` 1 step until `fast` hits `null`—`slow.next = slow.next.next` deletes the target in one pass.

**Hindi Recall:** Fast & Slow pointers se $O(1)$ space mein Cycle Detect (`slow === fast`), Middle Node, aur Remove Nth From End (`fast` ko `n` steps aage rakh kar) ek hi pass mein solve ho jaate hain.

### 15. [DL05. LRU Cache Design (Map + Doubly Linked List in O(1))](../DSA/Answers/03%20-%20Stack%2C%20Queue%20and%20Linked%20List/DL05%20-%20LRU%20Cache%20Design%20(Map%20%2B%20Doubly%20Linked%20List%20in%20O(1)).md)
An **LRU (Least Recently Used) Cache** must support `get(key)` and `put(key, val)` in **$O(1)$ time**, evicting the oldest unused key when capacity is full.
- **Classic Data Structure:** **HashMap (`key -> node`)** for $O(1)$ lookup + **Doubly Linked List** (`head` = LRU, `tail` = MRU) for $O(1)$ move-to-front and eviction.
- **JavaScript Shortcut (Interview Bonus!):** JavaScript's built-in **`Map`** preserves insertion order in $O(1)$! Calling `map.delete(key); map.set(key, val)` moves a key to Most Recently Used, and `map.keys().next().value` gives the Least Recently Used key in $O(1)$.

**Hindi Recall:** LRU Cache $O(1)$ mein karne ke liye **HashMap + Doubly Linked List** use karte hain. JavaScript mein built-in `Map` insertion order maintain karta hai, isliye `delete + set` se bhi clean $O(1)$ LRU ban jaata hai.

## 04 - Binary Search and Backtracking

### 16. [DB01. Binary Search Template and Search in Rotated Sorted Array](../DSA/Answers/04%20-%20Binary%20Search%20and%20Backtracking/DB01%20-%20Binary%20Search%20Template%20and%20Search%20in%20Rotated%20Sorted%20Array.md)
**Binary Search** cuts a sorted search space in half every step (**$O(\log n)$ time, $O(1)$ space**). Use `l <= r` and `mid = l + ((r - l) >> 1)` (avoids integer overflow).
In **Search in Rotated Sorted Array** (e.g., `[4,5,6,7,0,1,2]`), at least **one half (`[l..mid]` or `[mid..r]`) is always sorted**! Check which half is sorted (`nums[l] <= nums[mid]`): if `target` lies inside that sorted half, search there; otherwise search the other half.

**Hindi Recall:** Binary Search $O(\log n)$ mein sorted array search karta hai. Rotated Sorted Array mein hamesha kam se kam ek half (`left` ya `right`) sorted hota hai—check karein ki `target` sorted half mein hai ya nahi.

### 17. [DB02. Find Minimum in Rotated Sorted Array and Search 2D Matrix](../DSA/Answers/04%20-%20Binary%20Search%20and%20Backtracking/DB02%20-%20Find%20Minimum%20in%20Rotated%20Sorted%20Array%20and%20Search%202D%20Matrix.md)
- **Find Minimum in Rotated Sorted Array:** Compare `nums[mid]` with `nums[r]`. If `nums[mid] > nums[r]`, the rotation pivot (minimum) must be in the right half (`l = mid + 1`); otherwise the minimum is at `mid` or to the left (`r = mid`). Loop `while (l < r)` and return `nums[l]`.
- **Search a 2D Matrix (fully sorted):** Treat the `m × n` matrix as a single sorted 1D array of length `m * n`. Convert `mid` to 2D coordinates: `row = Math.floor(mid / n)`, `col = mid % n`—running in **$O(\log(m \cdot n))$**.

**Hindi Recall:** Rotated array mein minimum dhoondhne ke liye `nums[mid]` ko `nums[r]` se compare karte hain ($O(\log n)$). Sorted 2D matrix ko `row = mid / cols`, `col = mid % cols` se 1D binary search banate hain.

### 18. [DB03. Binary Search on Answer (Koko Eating Bananas, Ship Packages)](../DSA/Answers/04%20-%20Binary%20Search%20and%20Backtracking/DB03%20-%20Binary%20Search%20on%20Answer%20(Koko%20Eating%20Bananas%2C%20Ship%20Packages).md)
When a problem asks *"Find the **minimum** speed / capacity / days such that a condition is possible"*, you can apply **Binary Search on the Answer Space** (`[minPossible, maxPossible]`) even without a sorted array!
In **Koko Eating Bananas**: speed `k` lies between `1` and `Math.max(...piles)`. For a candidate `mid` speed, write an $O(n)$ helper `canFinish(mid)` to check if total hours $\le h$. If yes, try a smaller speed (`ans = mid; r = mid - 1`); if no, increase speed (`l = mid + 1`).

**Hindi Recall:** Jab "minimum possible speed/capacity" poocha jaye, toh answer range `[low..high]` par **Binary Search on Answer** lagate hain aur `canFinish(mid)` helper se $O(n \log M)$ mein solve karte hain.

### 19. [DB04. Recursion and Backtracking Template (Subsets, Permutations)](../DSA/Answers/04%20-%20Binary%20Search%20and%20Backtracking/DB04%20-%20Recursion%20and%20Backtracking%20Template%20(Subsets%2C%20Permutations).md)
**Backtracking** explores all possible choices as a decision tree using **Choose -> Explore -> Unchoose (Undo)**:
- **Subsets ($O(n \cdot 2^n)$):** At each index `i`, either include `nums[i]` (recurse `i + 1`, then `pop()`) or skip it.
- **Permutations ($O(n \cdot n!)$):** Loop `0..n-1`; if `!used[i]`, mark `used[i] = true`, push `nums[i]`, recurse, then unmark `used[i] = false` and `pop()`.

**Hindi Recall:** Backtracking ka 3-step template: **Choose (`push`) -> Explore (`dfs`) -> Unchoose (`pop`)**. Result mein hamesha `[...path]` copy push karein, aur duplicates avoid karne ke liye pehle sort karke same adjacent elements skip karein.

### 20. [DB05. Combination Sum, Word Search and N-Queens (Backtracking)](../DSA/Answers/04%20-%20Binary%20Search%20and%20Backtracking/DB05%20-%20Combination%20Sum%2C%20Word%20Search%20and%20N-Queens%20(Backtracking).md)
- **Combination Sum:** Same element can be reused unlimited times, so pass `i` (not `i + 1`) to `dfs(i, remain - nums[i])`; prune early if `remain < 0`.
- **Word Search (2D Grid):** Start DFS from cells matching `word[0]`. Mark cell visited in-place (`board[r][c] = "#"`) while exploring 4 directions, then restore `board[r][c]` on backtrack!
- **N-Queens:** Place 1 queen per row; track occupied `cols`, `posDiag (r + c)`, and `negDiag (r - c)` in three `Set`s for **$O(1)$** conflict checks.

**Hindi Recall:** Combination Sum mein reuse allowed hai isliye `dfs(i)` pass karte hain. Word Search mein grid cell ko `"#"` mark karke backtrack par restore karte hain, aur N-Queens mein `cols`, `r+c`, `r-c` Sets se $O(1)$ conflict check hota hai.

## 05 - Trees and Binary Search Trees

### 21. [DT01. Binary Tree Traversals (DFS Pre, In, Post and BFS Level Order)](../DSA/Answers/05%20-%20Trees%20and%20Binary%20Search%20Trees/DT01%20-%20Binary%20Tree%20Traversals%20(DFS%20Pre%2C%20In%2C%20Post%20and%20BFS%20Level%20Order).md)
There are two core ways to traverse a Binary Tree (**$O(n)$ time**):
- **DFS (Depth-First Search — Recursion or Stack):**
  - **Preorder (`Root -> Left -> Right`):** Great for cloning/serializing a tree.
  - **Inorder (`Left -> Root -> Right`):** Gives **sorted order** on a Binary Search Tree (BST)!
  - **Postorder (`Left -> Right -> Root`):** Great for deleting a tree or computing bottom-up heights.
- **BFS (Level Order — Queue):** Process nodes level by level using `const len = queue.length` per level.

**Hindi Recall:** DFS mein Preorder (`Root-L-R`), Inorder (`L-Root-R` — BST mein sorted deta hai), aur Postorder (`L-R-Root`) hote hain. BFS (Level Order) Queue se level-by-level chalta hai ($O(n)$).

### 22. [DT02. Max Depth, Invert Tree, Same Tree and Subtree of Another Tree](../DSA/Answers/05%20-%20Trees%20and%20Binary%20Search%20Trees/DT02%20-%20Max%20Depth%2C%20Invert%20Tree%2C%20Same%20Tree%20and%20Subtree%20of%20Another%20Tree.md)
These four tree classics use clean **post-order / recursive DFS** ($O(n)$):
- **Max Depth:** `if (!root) return 0; return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));`
- **Invert Binary Tree:** Swap `root.left` and `root.right` recursively.
- **Same Tree (`p, q`):** If both `null` -> `true`; if one `null` or `p.val !== q.val` -> `false`; recurse `(p.left, q.left) && (p.right, q.right)`.
- **Subtree of Another Tree:** For each node in `root`, check `isSameTree(root, subRoot) || isSubtree(root.left, subRoot) || isSubtree(root.right, subRoot)`.

**Hindi Recall:** Max Depth, Invert Tree aur Same Tree recursive DFS se 4-5 lines mein $O(n)$ mein solve hote hain. Subtree check karne ke liye har node par `isSameTree` helper chalate hain.

### 23. [DT03. Diameter of Binary Tree, Balanced Tree and Right Side View](../DSA/Answers/05%20-%20Trees%20and%20Binary%20Search%20Trees/DT03%20-%20Diameter%20of%20Binary%20Tree%2C%20Balanced%20Tree%20and%20Right%20Side%20View.md)
- **Diameter of Binary Tree:** Longest path between any two nodes (may not pass through root!). At each node, `leftHeight + rightHeight` is a candidate diameter, while DFS returns `1 + Math.max(leftH, rightH)` to the parent—solving in **$O(n)$** (not $O(n^2)$).
- **Balanced Binary Tree:** Return `-1` immediately if `Math.abs(leftH - rightH) > 1` or a subtree already returned `-1`.
- **Right Side View:** Run BFS Level Order and push the **last** node of each level (`i === size - 1`).

**Hindi Recall:** Diameter aur Balanced Tree ko $O(n)$ mein karne ke liye ek hi bottom-up DFS mein height return karte hain aur `left + right` se max diameter update karte hain. Right Side View BFS level order ke har level ka last node hota hai.

### 24. [DT04. Validate BST, Kth Smallest in BST and Lowest Common Ancestor (LCA)](../DSA/Answers/05%20-%20Trees%20and%20Binary%20Search%20Trees/DT04%20-%20Validate%20BST%2C%20Kth%20Smallest%20in%20BST%20and%20Lowest%20Common%20Ancestor%20(LCA).md)
- **Validate BST:** Don't just check `left.val < root.val < right.val` (fails on deep subtrees!). Pass valid range **`(min, max)`** down recursively: left child gets `(min, root.val)` and right child gets `(root.val, max)`.
- **Kth Smallest in BST:** Since **Inorder traversal** of a BST visits nodes in sorted ascending order, run iterative Inorder and return the $k$-th popped node.
- **Lowest Common Ancestor (LCA):**
  - **In a BST ($O(h)$):** If both `p, q < root`, go left; if both `> root`, go right; otherwise `root` is the split point (LCA)!
  - **In a Binary Tree ($O(n)$):** Recurse left & right; if both return non-null, `root` is LCA; else return whichever side is non-null.

**Hindi Recall:** Validate BST mein har node par `(min, max)` bounds pass karte hain. Kth Smallest Inorder traversal se milta hai, aur BST mein LCA woh pehla node hai jahan `p` aur `q` alag-alag directions mein split hote hain.

### 25. [DT05. Construct Tree from Preorder-Inorder and Serialize-Deserialize Tree](../DSA/Answers/05%20-%20Trees%20and%20Binary%20Search%20Trees/DT05%20-%20Construct%20Tree%20from%20Preorder-Inorder%20and%20Serialize-Deserialize%20Tree.md)
- **Construct Tree from Preorder & Inorder:** The first element of `preorder` is always the `root`. Find that `root.val` in `inorder` (using a pre-built `Map` for $O(1)$ lookup): elements to its left belong to `root.left`, elements to its right belong to `root.right`. Recurse in **$O(n)$ time**.
- **Serialize and Deserialize Binary Tree:** Use **Preorder DFS** (or BFS) pushing `"#"` for `null` nodes into a comma-separated string (`"1,2,#,#,3,#,#"`). To deserialize, read tokens sequentially with an index pointer—if `"#"`, return `null`, else create `TreeNode` and build `.left` then `.right`.

**Hindi Recall:** Preorder ka pehla element hamesha `root` hota hai, aur Inorder `Map` se left/right subtree split milta hai ($O(n)$). Serialize/Deserialize mein Preorder ke saath `null` ke liye `"#"` store karte hain.

## 06 - Heaps, Priority Queue and Tries

### 26. [DH01. Heap (Min-Heap and Max-Heap) Implementation in JavaScript](../DSA/Answers/06%20-%20Heaps%2C%20Priority%20Queue%20and%20Tries/DH01%20-%20Heap%20(Min-Heap%20and%20Max-Heap)%20Implementation%20in%20JavaScript.md)
A **Heap (Priority Queue)** is a complete binary tree stored cleanly inside a flat array: for index `i`, `parent = (i - 1) >> 1`, `left = 2*i + 1`, `right = 2*i + 2`. A **Min-Heap** keeps the smallest element at index `0` (`peek()` in **$O(1)$**), with `push()` (bubble up) and `pop()` (swap root with last, pop, bubble down) both in **$O(\log n)$**. JavaScript doesn't have a built-in `PriorityQueue`, so knowing this 25-line `MinHeap` class is essential for JS interviews!

**Hindi Recall:** JS mein built-in Heap nahi hota, isliye array-based `MinHeap` (`parent = (i-1)>>1`, `left = 2i+1`, `right = 2i+2`) aana zaroori hai. `peek` $O(1)$ aur `push`/`pop` $O(\log n)$ mein chalta hai.

### 27. [DH02. Kth Largest Element and Top K Frequent (Heap vs QuickSelect)](../DSA/Answers/06%20-%20Heaps%2C%20Priority%20Queue%20and%20Tries/DH02%20-%20Kth%20Largest%20Element%20and%20Top%20K%20Frequent%20(Heap%20vs%20QuickSelect).md)
When asked for the **Kth Largest** or **Top K** elements:
- **Min-Heap of size $k$ ($O(n \log k)$):** Push each number into a Min-Heap; whenever `heap.size > k`, `pop()` the smallest. After scanning all $n$ elements, the Min-Heap holds the $k$ largest, and `heap.peek()` is the **Kth Largest**!
- **QuickSelect ($O(n)$ average, $O(n^2)$ worst):** Partition like QuickSort around a random pivot; recurse only into the half containing index `n - k`.

**Hindi Recall:** Kth Largest ke liye size-$k$ ka **Min-Heap** rakhte hain ($O(n \log k)$) — jab size $k$ se badhe toh chhota element pop kar dete hain, end mein top par Kth Largest bachta hai.

### 28. [DH03. Merge K Sorted Lists and Find Median from Data Stream](../DSA/Answers/06%20-%20Heaps%2C%20Priority%20Queue%20and%20Tries/DH03%20-%20Merge%20K%20Sorted%20Lists%20and%20Find%20Median%20from%20Data%20Stream.md)
- **Merge K Sorted Lists:** Push the head of each of the $k$ lists into a **Min-Heap** (keyed by `node.val`). Pop the smallest node, attach it to `tail`, and if `node.next` exists, push `node.next` into the heap—running in **$O(N \log k)$** ($N$ = total nodes).
- **Find Median from Data Stream:** Maintain **two heaps**: a **Max-Heap (`left`)** for the smaller half of numbers and a **Min-Heap (`right`)** for the larger half. Balance their sizes so `left.size === right.size` or `left.size === right.size + 1`. `addNum()` is **$O(\log n)$** and `findMedian()` is **$O(1)$**!

**Hindi Recall:** Merge K Sorted Lists mein $k$ heads ko Min-Heap mein daalte hain ($O(N \log k)$). Median from Data Stream mein **Max-Heap (left half) + Min-Heap (right half)** balance karke $O(1)$ mein median milta hai.

### 29. [DH04. Task Scheduler and K Closest Points to Origin](../DSA/Answers/06%20-%20Heaps%2C%20Priority%20Queue%20and%20Tries/DH04%20-%20Task%20Scheduler%20and%20K%20Closest%20Points%20to%20Origin.md)
- **Task Scheduler (with cooldown `n`):** Always run the **most frequent remaining task** first using a **Max-Heap** + a **Cooldown Queue** (`[count, availableAtTime]`). Or use the $O(N)$ math formula: `Math.max(tasks.length, (maxFreq - 1) * (n + 1) + countOfMaxFreqTasks)`.
- **K Closest Points to Origin (`x^2 + y^2`):** Maintain a **Max-Heap of size $k$** storing `[distSq, point]`; whenever size $> k$, pop the farthest point—leaving the $k$ closest in **$O(n \log k)$**.

**Hindi Recall:** Task Scheduler mein sabse frequent task pehle chalane ke liye **Max-Heap + Cooldown Queue** use karte hain. K Closest Points mein `x*x + y*y` par size-$k$ ka Max-Heap lagate hain ($O(n \log k)$).

### 30. [DH05. Trie (Prefix Tree) Implementation and Word Search II](../DSA/Answers/06%20-%20Heaps%2C%20Priority%20Queue%20and%20Tries/DH05%20-%20Trie%20(Prefix%20Tree)%20Implementation%20and%20Word%20Search%20II.md)
A **Trie (Prefix Tree)** stores strings character-by-character in a tree where each node has `children` (a `Map` or 26-slot object) and `isEnd = boolean`. It supports `insert(word)`, `search(word)`, and `startsWith(prefix)` in **$O(L)$** time ($L$ = word length), independent of how many millions of words are stored!
In **Word Search II**, instead of running DFS on the grid once per word, insert all dictionary words into a **Trie** first, then run **one** grid DFS—pruning immediately whenever the current path is not a valid Trie prefix.

**Hindi Recall:** Trie character-by-character tree hota hai jo `insert`, `search` aur `startsWith` $O(L)$ mein karta hai (Autocomplete aur Word Search II mein use hota hai).

## 07 - Graphs and Shortest Paths

### 31. [DG01. Graph Representation, BFS and DFS (Number of Islands, Clone Graph)](../DSA/Answers/07%20-%20Graphs%20and%20Shortest%20Paths/DG01%20-%20Graph%20Representation%2C%20BFS%20and%20DFS%20(Number%20of%20Islands%2C%20Clone%20Graph).md)
Graphs are represented using an **Adjacency List** (`Map<node, neighbors[]>` — $O(V + E)$ space, best for sparse graphs) or a 2D **Grid**. Always track a **`visited` Set** to avoid infinite loops!
- **Number of Islands (Grid DFS/BFS):** Scan every cell; when you find `'1'`, increment `islands++` and sink the entire connected island (`grid[r][c] = '0'`) via 4-directional DFS/BFS.
- **Clone Graph:** Use a `Map<originalNode, clonedNode>` during DFS/BFS so shared neighbors point to the exact same cloned instance.

**Hindi Recall:** Graphs ke liye Adjacency List + `visited` Set use karte hain ($O(V + E)$). Unweighted shortest path ke liye **BFS** aur connected components / Number of Islands ke liye **DFS/BFS** chalate hain.

### 32. [DG02. Cycle Detection in Directed and Undirected Graphs](../DSA/Answers/07%20-%20Graphs%20and%20Shortest%20Paths/DG02%20-%20Cycle%20Detection%20in%20Directed%20and%20Undirected%20Graphs.md)
Cycle detection differs between undirected and directed graphs:
- **Undirected Graph:** Track `(node, parent)` in DFS (or use Union-Find). If you see a `visited` neighbor that is **not** your immediate `parent`, there is a cycle.
- **Directed Graph:** A single `visited` set isn't enough (a diamond `A -> B -> D`, `A -> C -> D` is NOT a cycle!). Use **3 states** (`0 = unvisited`, `1 = visiting / in current recursion stack`, `2 = done`). Seeing a neighbor in state `1` means a **back-edge (cycle)**!

**Hindi Recall:** Undirected graph mein `neighbor !== parent` se cycle pakadte hain. Directed graph mein `0 (unvisited), 1 (visiting), 2 (done)` 3-state DFS lagate hain—agar state `1` wale node par pahunchein toh cycle hai.

### 33. [DG03. Topological Sort (Kahn BFS Algorithm and Course Schedule I-II)](../DSA/Answers/07%20-%20Graphs%20and%20Shortest%20Paths/DG03%20-%20Topological%20Sort%20(Kahn%20BFS%20Algorithm%20and%20Course%20Schedule%20I-II).md)
**Topological Sort** orders vertices of a **DAG (Directed Acyclic Graph)** so that for every dependency `u -> v`, `u` appears before `v` (used in build systems, package managers, and Course Schedule).
**Kahn's Algorithm (BFS):**
1. Compute `inDegree[v]` (number of prerequisites) for every node.
2. Push all nodes with `inDegree === 0` into a queue.
3. Pop `u`, append to `order`, decrement `inDegree[v]` for each neighbor `v`; whenever `inDegree[v] === 0`, push `v`.
4. If `order.length === numNodes`, return `order`; otherwise there's a **cycle** (impossible)!

**Hindi Recall:** Dependencies / prerequisites wale questions mein **Kahn's Topological Sort (BFS)** lagate hain: `inDegree === 0` wale nodes queue mein daal kar step-by-step process karte hain; agar `order.length < n` toh cycle hai.

### 34. [DG04. Union-Find (Disjoint Set Union - Path Compression and Rank)](../DSA/Answers/07%20-%20Graphs%20and%20Shortest%20Paths/DG04%20-%20Union-Find%20(Disjoint%20Set%20Union%20-%20Path%20Compression%20and%20Rank).md)
**Union-Find (DSU)** tracks dynamic connected components in **$O(\alpha(n)) \approx O(1)$** amortized time per operation—supporting `find(x)` (get root representative) and `union(x, y)` (merge two groups). Two optimizations make it practically $O(1)$:
1. **Path Compression:** Inside `find(x)`, flatten the tree by setting `parent[x] = find(parent[x])`.
2. **Union by Rank / Size:** Always attach the smaller tree under the larger tree's root.

**Hindi Recall:** Union-Find (DSU) connected components aur cycle check ko **Path Compression + Union by Rank** ki madad se lagbhag **$O(1)$** mein karta hai.

### 35. [DG05. Shortest Path Algorithms (Dijkstra and Bellman-Ford)](../DSA/Answers/07%20-%20Graphs%20and%20Shortest%20Paths/DG05%20-%20Shortest%20Path%20Algorithms%20(Dijkstra%20and%20Bellman-Ford).md)
Pick the shortest path algorithm based on edge weights:
- **Unweighted Graph:** Standard **BFS** ($O(V + E)$).
- **Weighted Graph (Non-negative weights):** **Dijkstra's Algorithm**—greedily pop the closest unvisited node from a **Min-Heap** (`[dist, node]`), relax its outgoing edges (`if (d + w < dist[v])`), and push updates ($O(E \log V)$).
- **Negative Edge Weights (or at most $K$ stops):** **Bellman-Ford**—relax all $E$ edges $V - 1$ times ($O(V \cdot E)$); great for *Cheapest Flights Within K Stops*.

**Hindi Recall:** Unweighted graph mein **BFS**, positive weighted graph mein **Dijkstra (Min-Heap)** ($O(E \log V)$), aur negative weights ya "at most K stops" mein **Bellman-Ford** use karte hain.

## 08 - Dynamic Programming and Greedy

### 36. [DP01. Dynamic Programming Intro (Climbing Stairs, House Robber)](../DSA/Answers/08%20-%20Dynamic%20Programming%20and%20Greedy/DP01%20-%20Dynamic%20Programming%20Intro%20(Climbing%20Stairs%2C%20House%20Robber).md)
**Dynamic Programming (DP)** optimizes recursion when a problem has **Overlapping Subproblems** and **Optimal Substructure** by caching results so each state is computed once:
- **Top-Down (Memoization):** Recursive function + `memo` Map/array.
- **Bottom-Up (Tabulation):** Iterative `dp[]` array (often space-optimized to $O(1)$ variables!).
- **Climbing Stairs:** `dp[i] = dp[i - 1] + dp[i - 2]` (Fibonacci).
- **House Robber:** At each house `i`, either rob it (`nums[i] + prev2`) or skip it (`prev1`) -> `curr = Math.max(prev1, nums[i] + prev2)`.

**Hindi Recall:** DP tab lagate hain jab recursion mein same subproblems baar-baar aayein. Top-down mein Memoization aur Bottom-up mein `dp[]` table banti hai—Climbing Stairs aur House Robber $O(n)$ time aur $O(1)$ space mein ho jaate hain.

### 37. [DP02. 1D DP Classics (Coin Change, Longest Increasing Subsequence, Word Break)](../DSA/Answers/08%20-%20Dynamic%20Programming%20and%20Greedy/DP02%20-%201D%20DP%20Classics%20(Coin%20Change%2C%20Longest%20Increasing%20Subsequence%2C%20Word%20Break).md)
- **Coin Change (Min Coins for `amount`):** Initialize `dp = Array(amount + 1).fill(Infinity); dp[0] = 0`. For each `a` from `1..amount` and each `coin`: `dp[a] = Math.min(dp[a], 1 + dp[a - coin])` -> $O(\text{amount} \cdot \text{coins})$.
- **Longest Increasing Subsequence (LIS):** `dp[i] = 1 + max(dp[j])` for all `j < i` where `nums[j] < nums[i]` ($O(n^2)$), OR **$O(n \log n)$** using **Patience Sorting + Binary Search** (`tails[]`).
- **Word Break:** `dp[i]` is `true` if `s[0..i)` can be segmented; check if any `dp[j]` is `true` and `dict.has(s.slice(j, i))`.

**Hindi Recall:** Coin Change par Greedy fail hota hai, isliye Bottom-up `dp[a] = min(1 + dp[a - c])` lagate hain. LIS $O(n^2)$ DP ya $O(n \log n)$ Binary Search se hota hai, aur Word Break `dp[j] && dict.has(s[j..i])` se.

### 38. [DP03. 2D Grid DP (Unique Paths, Minimum Path Sum, Edit Distance)](../DSA/Answers/08%20-%20Dynamic%20Programming%20and%20Greedy/DP03%20-%202D%20Grid%20DP%20(Unique%20Paths%2C%20Minimum%20Path%20Sum%2C%20Edit%20Distance).md)
- **Unique Paths (`m × n` grid):** Ways to reach `(r, c)` = `dp[r-1][c] + dp[r][c-1]` (can be space-optimized to a single 1D array of size `n`!).
- **Minimum Path Sum:** `grid[r][c] += Math.min(grid[r-1][c], grid[r][c-1])`.
- **Edit Distance (Levenshtein — `word1` -> `word2`):** If `word1[i-1] === word2[j-1]`, `dp[i][j] = dp[i-1][j-1]`; else `1 + Math.min(dp[i-1][j] /*delete*/, dp[i][j-1] /*insert*/, dp[i-1][j-1] /*replace*/)`.

**Hindi Recall:** 2D Grid DP mein `(r, c)` cell upar `(r-1, c)` aur left `(r, c-1)` se aata hai (1D array se $O(n)$ space mein ho jaata hai). Edit Distance mein match hone par `dp[i-1][j-1]`, warna `1 + min(insert, delete, replace)` lete hain.

### 39. [DP04. 0-1 Knapsack, Partition Equal Subset Sum and LCS](../DSA/Answers/08%20-%20Dynamic%20Programming%20and%20Greedy/DP04%20-%200-1%20Knapsack%2C%20Partition%20Equal%20Subset%20Sum%20and%20LCS.md)
- **0/1 Knapsack (each item used at most once):** Either skip item `i` or take it (`val[i] + dp[w - wt[i]]`). With a 1D `dp[W]` array, loop capacity **`w` backwards from `W` down to `wt[i]`** so each item isn't reused multiple times!
- **Partition Equal Subset Sum:** Check if `totalSum` is even, then it reduces to Subset Sum (`target = totalSum / 2`) using the exact same backwards 1D boolean `dp[]`!
- **Longest Common Subsequence (LCS):** If `s1[i-1] === s2[j-1]`, `dp[i][j] = 1 + dp[i-1][j-1]`; else `Math.max(dp[i-1][j], dp[i][j-1])`.

**Hindi Recall:** 0/1 Knapsack aur Partition Equal Subset Sum mein 1D `dp` par capacity loop **ulta (`target` se `n` tak)** chalate hain taaki ek item ek hi baar use ho. LCS mein match par `1 + dp[i-1][j-1]`, warna `max(up, left)`.

### 40. [DP05. Greedy Algorithms (Jump Game I-II, Gas Station, Non-Overlapping Intervals)](../DSA/Answers/08%20-%20Dynamic%20Programming%20and%20Greedy/DP05%20-%20Greedy%20Algorithms%20(Jump%20Game%20I-II%2C%20Gas%20Station%2C%20Non-Overlapping%20Intervals).md)
**Greedy Algorithms** make the locally optimal choice at each step in **$O(n)$** (or $O(n \log n)$ if sorting) without backtracking:
- **Jump Game I:** Track `farthest = Math.max(farthest, i + nums[i])`; if `i > farthest`, return `false`.
- **Jump Game II (Min Jumps):** BFS-like greedy—track `curEnd` and `farthest`; when `i === curEnd`, increment `jumps++` and set `curEnd = farthest`.
- **Gas Station:** If `totalGas < totalCost`, impossible (`-1`). Otherwise reset `tank = 0` and `start = i + 1` whenever `tank < 0`.
- **Non-Overlapping Intervals:** Sort by **end time** (`a[1] - b[1]`) and greedily keep the interval that finishes earliest!

**Hindi Recall:** Jump Game mein `farthest` reach track karte hain ($O(n)$). Gas Station mein `tank < 0` hone par `start = i + 1` reset karte hain, aur Non-Overlapping Intervals mein **end time** par sort karke greedy choose karte hain.

## 09 - Bit Manipulation, Strings and Advanced Trees

### 41. [DX01. Bit Manipulation Classics (XOR Single Number, Counting Bits, Power of Two)](../DSA/Answers/09%20-%20Bit%20Manipulation%2C%20Strings%20and%20Advanced%20Trees/DX01%20-%20Bit%20Manipulation%20Classics%20(XOR%20Single%20Number%2C%20Counting%20Bits%2C%20Power%20of%20Two).md)
**Bit Manipulation** solves problems in **$O(1)$ space** using bitwise operators (`&`, `|`, `^`, `<<`, `>>`):
- **Single Number (XOR `^`):** `a ^ a = 0` and `a ^ 0 = a`. XORing all elements cancels every duplicate pair and leaves the unique number in $O(n)$ time, $O(1)$ space!
- **Power of Two:** `n > 0 && (n & (n - 1)) === 0` (since a power of 2 has exactly one `1` bit, `n - 1` flips all trailing bits).
- **Counting Bits (`0..n`):** `dp[i] = dp[i >> 1] + (i & 1)` in $O(n)$ time.
- **Number of 1 Bits (Hamming Weight):** Loop `n &= (n - 1)` to clear the lowest set bit each step.

**Hindi Recall:** Bit Manipulation se $O(1)$ space mein problems solve hote hain: `a ^ a = 0` se Single Number / Missing Number milta hai, aur `(n & (n - 1)) === 0` se Power of Two check hota hai.

### 42. [DX02. String Algorithms (Longest Palindromic Substring, KMP and Rabin-Karp)](../DSA/Answers/09%20-%20Bit%20Manipulation%2C%20Strings%20and%20Advanced%20Trees/DX02%20-%20String%20Algorithms%20(Longest%20Palindromic%20Substring%2C%20KMP%20and%20Rabin-Karp).md)
- **Longest Palindromic Substring:** Use **Expand Around Center** from every index `i` (odd length `l=i, r=i` and even length `l=i, r=i+1`) while `s[l] === s[r]`—running in **$O(n^2)$ time and $O(1)$ space**.
- **KMP (Knuth-Morris-Pratt):** Finds `pattern` in `text` in **$O(n + m)$** worst-case time by precomputing an **LPS (Longest Prefix Suffix)** array so mismatches never backtrack `text`.
- **Rabin-Karp (Rolling Hash):** Computes a rolling hash for each window of length `m` in $O(1)$, matching in $O(n + m)$ average time (great for **multi-pattern** or duplicate substring search).

**Hindi Recall:** Longest Palindromic Substring ke liye **Expand Around Center** ($O(n^2)$ time, $O(1)$ space) best hai. Exact pattern matching ke liye **KMP (LPS array)** $O(n + m)$ worst-case aur **Rabin-Karp** Rolling Hash use karte hain.

### 43. [DX03. Segment Tree and Fenwick Tree (Range Queries and Point Updates)](../DSA/Answers/09%20-%20Bit%20Manipulation%2C%20Strings%20and%20Advanced%20Trees/DX03%20-%20Segment%20Tree%20and%20Fenwick%20Tree%20(Range%20Queries%20and%20Point%20Updates).md)
When an array changes frequently (**Point Updates**) AND you need fast **Range Queries** (`sum(L..R)`, `min(L..R)`), Prefix Sums fail ($O(n)$ per update).
- **Segment Tree:** A binary tree over array intervals (`4 * n` array) supporting **any** associative range query (`sum`, `min`, `max`, `gcd`) and point/range updates (with Lazy Propagation) in **$O(\log n)$**.
- **Fenwick Tree (Binary Indexed Tree — BIT):** A super compact `n + 1` array using `i & -i` (lowest set bit) for **Range Sum** and **Point Update** in **$O(\log n)$** with half the code of a Segment Tree.

**Hindi Recall:** Jab array update bhi ho aur fast range sum/min/max bhi chahiye ho, tab **Segment Tree** ya **Fenwick Tree (BIT)** use karte hain—dono query aur update **$O(\log n)$** mein karte hain.

### 44. [DX04. Matrix and Spiral Traversal (Rotate Image, Set Matrix Zeroes, Spiral Matrix)](../DSA/Answers/09%20-%20Bit%20Manipulation%2C%20Strings%20and%20Advanced%20Trees/DX04%20-%20Matrix%20and%20Spiral%20Traversal%20(Rotate%20Image%2C%20Set%20Matrix%20Zeroes%2C%20Spiral%20Matrix).md)
2D Matrix problems test in-place index manipulation (**$O(m \cdot n)$ time, $O(1)$ space**):
- **Rotate Image (90° Clockwise in-place):** Step 1: **Transpose** (`swap(m[i][j], m[j][i])` for `j > i`). Step 2: **Reverse each row**.
- **Set Matrix Zeroes ($O(1)$ space):** Instead of extra `rowSet`/`colSet`, use **row 0 and col 0** of the matrix itself as markers (plus one `col0` boolean for overlap at `(0,0)`).
- **Spiral Matrix:** Maintain 4 shrinking boundaries (`top`, `bottom`, `left`, `right`) and walk `right -> down -> left -> up` checking boundaries.

**Hindi Recall:** Matrix 90° clockwise rotate karne ke liye **Transpose + Row Reverse** karte hain ($O(1)$ space). Set Matrix Zeroes mein first row/col ko hi marker banate hain, aur Spiral Matrix mein 4 shrinking boundaries use karte hain.

### 45. [DX05. Math, Primes and Shuffling (Pow(x, n), Sieve, Fisher-Yates Shuffle)](../DSA/Answers/09%20-%20Bit%20Manipulation%2C%20Strings%20and%20Advanced%20Trees/DX05%20-%20Math%2C%20Primes%20and%20Shuffling%20(Pow(x%2C%20n)%2C%20Sieve%2C%20Fisher-Yates%20Shuffle).md)
- **Binary Exponentiation (`Pow(x, n)`):** Compute $x^n$ in **$O(\log n)$** by squaring: if `n` is even, `(x*x)^(n/2)`; if odd, `x * (x*x)^((n-1)/2)`. Handle negative `n` as `1 / pow(x, -n)`.
- **Sieve of Eratosthenes (Primes $< N$):** Mark multiples of each prime `p` starting from `p * p` in **$O(n \log \log n)$**.
- **Fisher-Yates Shuffle:** Shuffle an array uniformly in **$O(n)$ time, $O(1)$ space** by looping `i` from `n - 1` down to `1` and swapping `arr[i]` with a random index `j` in `[0..i]`.

**Hindi Recall:** `Pow(x, n)` ko Binary Exponentiation se $O(\log n)$ mein nikalte hain, Primes ke liye Sieve of Eratosthenes lagate hain, aur unbiased array shuffle ke liye **Fisher-Yates** ($O(n)$) use karte hain (`sort(random)` nahi!).

