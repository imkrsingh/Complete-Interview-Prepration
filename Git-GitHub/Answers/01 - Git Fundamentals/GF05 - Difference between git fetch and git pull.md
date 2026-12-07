# GF5. Difference between git fetch and git pull

**Interview Answer (Simple):**
Both commands download updates from a remote repository, but `git fetch` is safe and read-only while `git pull` also modifies your current branch. `git fetch` downloads the latest commits and branches into your local remote-tracking branches without changing your working files. `git pull` actually runs `git fetch` followed by `git merge` (or `rebase`), which immediately updates your current branch.

**Key Points:**
- `git fetch`: downloads remote changes so you can inspect them first; never causes merge conflicts.
- `git pull`: equals `git fetch` + `git merge` into your active branch.
- Use `git fetch` when you want to check what teammates pushed before merging.
- Use `git pull` when you are ready to bring remote changes directly into your branch.

**Example:**
```bash
git fetch origin
git log HEAD..origin/main --oneline   # Inspect incoming commits
git pull origin main                   # Fetch and merge into current branch
```

**Hindi Summary:**
`git fetch` sirf remote se naye changes download karta hai, aapke current code ko touch nahi karta.
`git pull` pehle fetch karta hai aur turant aapke current branch mein merge kar deta hai.
