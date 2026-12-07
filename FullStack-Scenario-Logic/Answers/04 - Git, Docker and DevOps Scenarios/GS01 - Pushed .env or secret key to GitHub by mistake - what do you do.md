# GS1. Pushed .env or secret key to GitHub by mistake - what do you do

**Interview Answer (Simple):**
First, I immediately rotate or revoke the exposed key because once it hits GitHub, I treat it as compromised. Next, I remove `.env` from git tracking, add it to `.gitignore`, and rewrite the git history using `git filter-repo` or BFG so the secret is gone from past commits. Finally, I force-push the cleaned branch and inform the team to re-clone or rebase.

**Key Points:**
- Revoke and regenerate the leaked API key or password first.
- Add `.env` to `.gitignore` and remove it from git cache (`git rm --cached`).
- Clean commit history with `git filter-repo` or BFG Repo-Cleaner.
- Force push (`git push --force-with-lease`) and enable GitHub secret scanning.

**Example:**
```bash
git rm --cached .env
echo ".env" >> .gitignore
git filter-repo --path .env --invert-paths
git push origin main --force-with-lease
```

**Hindi Summary:**
Sabse pehle leaked key ko revoke aur rotate karo kyunki git history se hatane mein time lagta hai. Phir `.env` ko `.gitignore` mein daal kar `git filter-repo` se purani history clean karo aur force push kar do.
