# GB1. What is Git Branching and checkout vs switch

**Interview Answer (Simple):**
A Git branch is simply a lightweight pointer to a specific commit that lets you work on a new feature or bug fix without touching `main`. Historically, `git checkout` was used both to switch branches and to restore files, which confused beginners. In Git 2.23, `git switch` was introduced specifically for changing and creating branches, while `git restore` handles file restoration.

**Key Points:**
- Branches in Git are cheap pointers to commits, not full folder copies.
- `git checkout <branch>` switches branches OR restores files if given a file path.
- `git switch <branch>` only switches branches (safer and clearer).
- `git switch -c <new-branch>` creates and switches to a new branch (like `git checkout -b`).

**Example:**
```bash
git switch -c feature/auth     # Create and switch (modern)
git switch main                # Switch back to main
git checkout -b hotfix/typo    # Older equivalent
```

**Hindi Summary:**
Git branch ek lightweight pointer hota hai jisse aap `main` code ko disturb kiye bina naye features par kaam kar sakte hain.
Purana `git checkout` branch badalne aur file restore karne dono ke liye tha, jabki naya `git switch` sirf branches ke liye bana hai.
