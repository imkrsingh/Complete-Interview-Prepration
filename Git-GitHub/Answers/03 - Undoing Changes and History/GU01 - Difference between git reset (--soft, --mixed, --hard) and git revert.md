# GU1. Difference between git reset (--soft, --mixed, --hard) and git revert

**Interview Answer (Simple):**
`git reset` moves the branch pointer backward to erase local commits, while `git revert` safely undoes a commit by creating a brand-new commit with the opposite changes. With `reset --soft`, your changes stay staged; with `--mixed` (the default), they stay in your working directory unstaged; and with `--hard`, all uncommitted and reset changes are permanently deleted. Because `revert` does not rewrite history, always use `revert` on shared branches like `main`.

**Key Points:**
- `git reset --soft HEAD~1`: undoes commit, keeps changes in Staging Area.
- `git reset --mixed HEAD~1`: undoes commit and unstages, keeps changes in Working Directory.
- `git reset --hard HEAD~1`: undoes commit AND deletes local file changes (dangerous).
- `git revert <hash>`: creates a new inverse commit; safe for pushed/shared branches.

**Example:**
```bash
git reset --soft HEAD~1     # Undo last commit, keep staged
git reset --hard HEAD~1     # Discard last commit & changes
git revert a1b2c3d          # Safe undo on shared main branch
```

**Hindi Summary:**
`git reset` local branch pointer ko peeche le jaakar commits hatata hai—`--soft` mein changes staged rehte hain, `--mixed` mein unstaged, aur `--hard` mein delete ho jaate hain.
Shared branch par hamesha `git revert` use karein kyunki yeh history delete kiye bina ek naya undo commit banata hai.
