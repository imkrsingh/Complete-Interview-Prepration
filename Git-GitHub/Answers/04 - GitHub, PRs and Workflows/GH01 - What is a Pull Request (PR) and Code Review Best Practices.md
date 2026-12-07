# GH1. What is a Pull Request (PR) and Code Review Best Practices

**Interview Answer (Simple):**
A Pull Request (PR) is a GitHub feature where you ask teammates to review your branch's changes before merging them into `main`. It acts as a collaboration checkpoint for discussing code quality, catching bugs early, and running automated tests. Good PR practices include keeping PRs small and focused, writing a clear description of what changed and why, and giving constructive, respectful review feedback.

**Key Points:**
- Keep PRs small and single-purpose so reviewers can spot bugs easily.
- Write a clear title, summary, and screenshots/test steps in the PR description.
- Self-review your diff and ensure CI tests/linting pass before requesting review.
- Give kind, actionable feedback focused on the code, not the developer.

**Example:**
```bash
git switch -c feat/user-profile
git commit -m "Add user profile endpoint"
git push -u origin feat/user-profile
# Open PR on GitHub -> Pass CI -> Get 1+ Approval -> Squash & Merge
```

**Hindi Summary:**
Pull Request (PR) ek tarika hai jisse aap apni branch ke changes `main` mein merge karne se pehle team se review karwate hain.
Acchi PR practice yeh hai ki PR chhota rakhein, clear description likhein, aur tests pass hone ke baad hi review ke liye bhejein.
