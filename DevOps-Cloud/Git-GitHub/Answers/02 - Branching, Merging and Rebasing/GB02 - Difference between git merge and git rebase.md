# GB2. Difference between git merge and git rebase

**Interview Answer (Simple):**
Both `git merge` and `git rebase` combine changes from one branch into another, but they handle history differently. `git merge` keeps all original commits and creates a new merge commit, preserving the exact timeline. `git rebase` replays your feature commits on top of the latest target branch, creating a clean, linear history—but it rewrites commit hashes, so you should never rebase a shared public branch.

**Key Points:**
- `git merge`: non-destructive, preserves full branching history, adds a merge commit.
- `git rebase`: rewrites commit history to look straight and linear without extra merge commits.
- Golden rule: never rebase shared branches like `main` that others have already pulled.
- Use `merge` for integrating finished PRs; use `rebase` to update your private feature branch.

**Example:**
```bash
# Merge main into feature
git switch feature
git merge main

# Rebase feature onto latest main
git switch feature
git rebase main
```

**Hindi Summary:**
`git merge` dono branches ki history ko preserve karke ek naya merge commit banata hai.
`git rebase` aapke commits ko `main` ke upar linear tarike se shift kar deta hai, par shared branch par rebase nahi karna chahiye kyunki yeh history rewrite karta hai.
