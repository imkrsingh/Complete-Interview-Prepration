# GS2. Committed to main instead of feature branch (or bad commit pushed)

**Interview Answer (Simple):**
If I committed locally to `main` and haven't pushed yet, I create a new feature branch from the current state, then reset `main` back to `origin/main`. If a bad commit is already pushed to a shared branch like `main`, I never rewrite history; instead I use `git revert` to safely create a new commit that undoes the changes. That keeps team history clean and safe.

**Key Points:**
- Local only: branch off (`git branch feat/fix`), then `git reset --hard origin/main` on `main`.
- Already pushed to shared branch: use `git revert <commit-hash>` (safe, no force push).
- Personal feature branch: `git reset --soft HEAD~1` and `git push --force-with-lease` is okay.
- Always protect `main` with branch protection rules on GitHub.

**Example:**
```bash
# Local commit on main (not pushed)
git checkout -b feature/my-work
git checkout main
git reset --hard origin/main

# Bad commit already pushed to main
git revert <bad-commit-hash>
git push origin main
```

**Hindi Summary:**
Agar push nahi kiya hai toh naya feature branch bana kar `main` ko `origin/main` pe reset kar do. Agar push ho chuka hai toh `git revert` use karo taaki shared history kharab na ho.
