# GF6. What is git diff and git show

**Interview Answer (Simple):**
`git diff` shows line-by-line changes between two states, such as your working directory and the staging area, or between two branches. By default, `git diff` only shows unstaged changes, while `git diff --staged` shows what is ready to be committed. `git show` is used to inspect one specific commit, showing its author, commit message, and the exact code changes it introduced.

**Key Points:**
- `git diff`: compares Working Directory vs Staging Area (unstaged changes).
- `git diff --staged`: compares Staging Area vs last commit (what will be committed).
- `git diff branch1..branch2`: compares differences between two branches.
- `git show <commit-hash>`: displays metadata and diff for a single commit or tag.

**Example:**
```bash
git diff                    # Unstaged changes
git diff --staged           # Staged changes
git show a1b2c3d            # Details + diff of one commit
```

**Hindi Summary:**
`git diff` do states ke beech line-by-line changes dikhata hai, jaise unstaged ya staged files ka difference.
`git show <commit>` kisi ek specific commit ki details aur usmein hue code changes dikhata hai.
