# GB4. How to Resolve Merge Conflicts Step by Step

**Interview Answer (Simple):**
A merge conflict happens when two branches edit the same lines in the same file, or one deletes a file the other modified, so Git cannot decide which version to keep. To fix it, first run `git status` to see which files have conflicts. Open each file, look for the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`), edit the code to keep what you want and remove the markers, then run `git add` and `git commit` to finish the merge.

**Key Points:**
- `<<<<<<< HEAD` marks your current branch's code; `>>>>>>> branch` marks incoming code.
- Use `git status` to list all unmerged/conflicted files.
- After editing and removing markers, run `git add <file>` to mark it resolved.
- Finish with `git commit` (or `git rebase --continue` if resolving during a rebase).
- You can cancel anytime with `git merge --abort`.

**Example:**
```bash
git merge main                 # Conflict occurs in app.js
git status                     # Check conflicted files
# Edit app.js, remove <<<< ==== >>>> markers
git add app.js
git commit                     # Complete the merge
```

**Hindi Summary:**
Jab do branches ek hi file ki same lines change karti hain toh merge conflict aata hai.
File kholkar `<<<<<<<`, `=======`, `>>>>>>>` markers hatayein, sahi code rakhein, aur phir `git add` aur `git commit` karke merge complete karein.
