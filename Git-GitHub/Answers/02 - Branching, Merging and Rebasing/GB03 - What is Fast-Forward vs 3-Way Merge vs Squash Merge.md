# GB3. What is Fast-Forward vs 3-Way Merge vs Squash Merge

**Interview Answer (Simple):**
A Fast-Forward merge happens when the target branch has no new commits since you branched off, so Git simply moves the branch pointer forward without a merge commit. A 3-Way Merge happens when both branches have new commits, so Git combines them using their common ancestor and creates a new merge commit. A Squash Merge combines all commits from your feature branch into one single commit on the target branch.

**Key Points:**
- Fast-Forward: clean linear pointer move; no merge commit created (`--ff-only` enforces this).
- 3-Way Merge: compares two branch tips plus their common base commit; creates a merge commit.
- Squash Merge: bundles messy feature commits (`wip`, `fix typo`) into one clean commit.
- GitHub PRs commonly offer all three options: Merge commit, Squash and merge, and Rebase and merge.

**Example:**
```bash
git merge feature                  # Fast-forward if possible, else 3-way
git merge --no-ff feature          # Force a 3-way merge commit
git merge --squash feature         # Combine all feature commits into one
git commit -m "Add payment flow"
```

**Hindi Summary:**
Fast-Forward mein agar `main` par koi naya commit nahi hai toh pointer seedha aage badh jaata hai.
3-Way Merge tab hota hai jab dono branches par naye commits hon, aur Squash Merge saare feature commits ko milakar ek single clean commit bana deta hai.
