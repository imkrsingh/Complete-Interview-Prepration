# GB5. What is git cherry-pick and when to use it

**Interview Answer (Simple):**
`git cherry-pick` lets you copy one specific commit from another branch and apply it onto your current branch, without merging the whole branch. It is most useful when a bug fix was committed on a development or feature branch and you need that exact fix on `main` or a production release branch immediately. Since it creates a new commit with a new hash, use it selectively to avoid duplicate commits later.

**Key Points:**
- Applies the changes of a single commit (by its SHA hash) onto the current branch.
- Creates a brand-new commit hash on the target branch.
- Great for urgent production hotfixes or rescuing a commit from an abandoned branch.
- Overusing it can cause duplicate commits and conflicts during future merges.

**Example:**
```bash
git log --oneline                  # Find commit hash, e.g. 9f3c2a1
git switch main
git cherry-pick 9f3c2a1            # Apply only that commit to main
```

**Hindi Summary:**
`git cherry-pick` kisi doosri branch ka sirf ek specific commit uthakar current branch par apply karne ke kaam aata hai.
Yeh tab bahut useful hai jab aapko poori branch merge kiye bina koi urgent bug fix `main` par chahiye ho.
