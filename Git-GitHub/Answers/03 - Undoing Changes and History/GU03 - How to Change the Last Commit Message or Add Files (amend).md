# GU3. How to Change the Last Commit Message or Add Files (amend)

**Interview Answer (Simple):**
If you just made a commit and realized you had a typo in the message or forgot to include a file, you can fix it using `git commit --amend`. To add a forgotten file, stage it first with `git add` and then run `git commit --amend --no-edit` to keep the same message. Note that amending replaces the last commit with a new commit hash, so avoid amending commits you have already pushed to a shared branch.

**Key Points:**
- `git commit --amend -m "New message"`: replaces the last commit's message.
- `git add <file>` + `git commit --amend --no-edit`: adds forgotten changes to the last commit.
- Amending rewrites the last commit's SHA hash.
- Never amend commits already pushed to a shared branch (or use `--force-with-lease` only on your own PR branch).

**Example:**
```bash
git add forgotten-file.js
git commit --amend --no-edit
# Or change only the message:
git commit --amend -m "Fix user validation"
```

**Hindi Summary:**
Agar last commit ke message mein galti ho ya koi file add karna bhool gaye hon, toh `git commit --amend` se usse update kar sakte hain.
Bas dhyan rakhein ki yeh naya commit hash banata hai, toh already pushed shared commits ko amend na karein.
