# GU2. What is git stash and how to use it

**Interview Answer (Simple):**
`git stash` temporarily saves your uncommitted changes in a hidden stack and cleans your working directory so you can switch branches right away. This is super handy when you are mid-feature and suddenly need to switch to `main` to fix an urgent bug without making a messy half-finished commit. Once you return to your branch, you can bring the saved work back with `git stash pop`.

**Key Points:**
- `git stash` (or `git stash push -m "msg"`): saves tracked modified/staged changes.
- `git stash -u`: includes untracked new files as well.
- `git stash list`: shows all saved stashes (`stash@{0}`, `stash@{1}`, etc.).
- `git stash pop`: restores the latest stash and removes it from the stash list (`apply` keeps it).

**Example:**
```bash
git stash push -m "WIP login form"
git switch main                  # Handle urgent fix
git switch feature/login
git stash pop                    # Restore WIP changes
```

**Hindi Summary:**
`git stash` aapke adhure kaam ko temporarily save karke working directory ko clean kar deta hai taaki aap bina commit kiye branch switch kar sakein.
Kaam khatam hone par wapas aakar `git stash pop` se apna code waapas la sakte hain.
