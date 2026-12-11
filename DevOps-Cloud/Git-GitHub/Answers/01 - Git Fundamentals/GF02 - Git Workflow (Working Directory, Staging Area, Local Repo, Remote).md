# GF2. Git Workflow (Working Directory, Staging Area, Local Repo, Remote)

**Interview Answer (Simple):**
Git moves code through four main stages. First is the Working Directory, where you edit files on your computer. Second is the Staging Area, where you pick which changes go into the next snapshot using `git add`. Third is the Local Repository, where `git commit` saves that snapshot permanently, and fourth is the Remote Repository like GitHub, where `git push` shares it with your team.

**Key Points:**
- Working Directory: your actual project folder with modified or untracked files.
- Staging Area (Index): a preparation area to review and group changes before committing.
- Local Repository (`.git`): stores all committed snapshots locally on your disk.
- Remote Repository: shared server copy (like `origin` on GitHub) updated via `push` and `pull`.

**Example:**
```bash
# 1. Edit app.js in Working Directory
git add app.js              # 2. Move to Staging Area
git commit -m "Add login"   # 3. Save to Local Repo
git push origin main        # 4. Upload to Remote Repo
```

**Hindi Summary:**
Git mein code chaar stages se guzarta hai: Working Directory mein edit, Staging Area mein `git add`, Local Repo mein `git commit`, aur Remote par `git push`.
Staging area aapko choose karne deta hai ki kaunse changes agle commit mein jaayenge.
