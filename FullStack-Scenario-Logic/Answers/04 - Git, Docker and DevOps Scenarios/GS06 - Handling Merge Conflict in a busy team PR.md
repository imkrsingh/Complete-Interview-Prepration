# GS6. Handling Merge Conflict in a busy team PR

**Interview Answer (Simple):**
When my PR has merge conflicts, I fetch the latest `main` branch and merge or rebase it into my feature branch locally. Then I open the conflicted files in VS Code, review both changes carefully, and talk to the teammate if I'm unsure whose logic should stay. After resolving, I run tests to make sure nothing broke, commit, and push to update the PR.

**Key Points:**
- Never resolve complex conflicts blindly in the GitHub web editor.
- Pull latest `main` locally and merge/rebase into your feature branch.
- Check with the teammate who wrote the conflicting code before deleting their lines.
- Always run the app and tests after resolving before pushing.

**Example:**
```bash
git checkout feature/payment
git fetch origin
git merge origin/main
# Resolve <<<<<<< HEAD conflicts in editor
git add .
git commit -m "Resolve merge conflicts with main"
git push origin feature/payment
```

**Hindi Summary:**
Conflict aane par local mein `origin/main` fetch karke apne feature branch mein merge ya rebase karo. Editor mein dono changes dhyan se dekho, zaroorat ho toh teammate se confirm karo, aur test chalane ke baad hi push karo.
