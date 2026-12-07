# GU6. What is Detached HEAD State and How to Fix It

**Interview Answer (Simple):**
Normally, `HEAD` points to a branch name like `main`, which then points to a commit. A Detached HEAD state happens when `HEAD` points directly to a specific commit hash or tag instead of a branch—for example, after running `git checkout <commit-hash>`. You can inspect code safely in this state, but any new commits you make won't belong to any branch and could get lost when you switch away. To fix it, either switch back to a branch or create a new branch to save your commits.

**Key Points:**
- Normal state: `HEAD -> branch -> commit`; Detached HEAD: `HEAD -> commit`.
- Common causes: checking out a commit SHA, a tag (`v1.0`), or `origin/main` directly.
- If you made no new commits, just run `git switch main` to exit safely.
- If you made commits you want to keep, run `git switch -c my-new-branch` right there.

**Example:**
```bash
git checkout a1b2c3d           # Enters detached HEAD state
# Option 1: Just looking -> go back
git switch main
# Option 2: Made commits -> save them to a branch
git switch -c fix/recovered-work
```

**Hindi Summary:**
Detached HEAD tab hota hai jab `HEAD` kisi branch ke bajay seedha ek commit hash par point kar raha ho.
Agar sirf code dekhna tha toh `git switch main` se wapas aa jayein, aur agar naye commits kar diye hain toh `git switch -c <new-branch>` karke unhe save kar lein.
