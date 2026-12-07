# GH6. Git Common Interview Scenarios and Cheat Sheet

**Interview Answer (Simple):**
In Git interviews, practical scenarios matter more than memorizing rare flags. Common questions include fixing a commit on the wrong branch (use `cherry-pick` or `reset` + `switch`), undoing a pushed commit safely (`git revert`), recovering a deleted commit (`git reflog`), and cleaning messy local commits before a PR (`git rebase -i`). Knowing which commands rewrite history locally versus which are safe for shared branches shows real production experience.

**Key Points:**
- Committed to `main` by mistake (unpushed): `git switch -c feat` then `git switch main && git reset --hard HEAD~1`.
- Undo a pushed commit safely: `git revert <hash>` (never `reset --hard` + force push on `main`).
- Committed `.env` by mistake: `git rm --cached .env`, add to `.gitignore`, and rotate secrets immediately.
- Recover lost commit after `reset --hard`: find SHA in `git reflog`, then `git switch -c rescue <sha>`.

**Example:**
```bash
git status -s                  # Quick status check
git log --oneline -n 5         # Last 5 commits
git restore <file>             # Discard unstaged edits in a file
git switch -                   # Jump back to previous branch
```

**Hindi Summary:**
Interview mein aksar practical scenarios pooche jaate hain: pushed commit undo karne ke liye `git revert`, lost commit wapas laane ke liye `git reflog`, aur messy commits combine karne ke liye `git rebase -i`.
Bas yaad rakhein ki local branch par history clean kar sakte hain, par shared `main` par kabhi history rewrite nahi karni chahiye.
