# GU5. What is git reflog and How to Recover Lost Commits

**Interview Answer (Simple):**
`git reflog` (reference log) is Git's safety net that records every movement of `HEAD` and branch pointers on your local machine—even after a `git reset --hard`, a bad rebase, or deleting a branch. While `git log` only shows commits currently reachable from your branch, `git reflog` shows the recent history of actions with commit hashes. To recover a lost commit, you simply find its hash in `git reflog` and reset or create a new branch at that hash.

**Key Points:**
- `git reflog` tracks local `HEAD` updates (commits, checkouts, resets, rebases).
- Reflog entries are local only (not pushed to GitHub) and kept for ~90 days by default.
- Even after `git reset --hard`, the orphaned commit still exists temporarily in reflog.
- Recover by running `git switch -c rescue <hash>` or `git reset --hard <hash>`.

**Example:**
```bash
git reflog                     # Find lost commit, e.g. HEAD@{2}: a1b2c3d
git switch -c recovered a1b2c3d
# Or restore current branch directly:
git reset --hard HEAD@{2}
```

**Hindi Summary:**
`git reflog` Git ka safety net hai jo aapke local machine par `HEAD` ki har movement record karta hai, chahe aapne `reset --hard` ya galat rebase hi kyun na kar diya ho.
Khoya hua commit wapas laane ke liye `git reflog` se uska hash dhoondhkar us par nayi branch bana lein ya reset kar lein.
