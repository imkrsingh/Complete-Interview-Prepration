# GF3. Basic Git Commands (init, clone, add, commit, status, log)

**Interview Answer (Simple):**
`git init` creates a brand-new local repository, while `git clone` downloads an existing one from a remote URL. `git status` shows which files are modified, staged, or untracked right now. Once ready, `git add` puts files into the staging area, `git commit` saves them as a snapshot, and `git log` displays the commit history.

**Key Points:**
- `git init`: initializes a hidden `.git` folder in the current directory.
- `git clone <url>`: copies a remote repo and sets up `origin` automatically.
- `git status`: checks current branch and file states before committing.
- `git add` & `git commit -m`: stages changes and records a permanent snapshot.
- `git log --oneline`: shows a clean, one-line-per-commit history.

**Example:**
```bash
git init
git status
git add .
git commit -m "Initial commit"
git log --oneline
```

**Hindi Summary:**
Naya repo banane ke liye `git init` aur existing repo download karne ke liye `git clone` use hota hai.
`git status` se current state dekhte hain, `git add` aur `git commit` se save karte hain, aur `git log` se history check karte hain.
