# GU4. What is Interactive Rebase (git rebase -i) for Squashing Commits

**Interview Answer (Simple):**
Interactive rebase (`git rebase -i`) lets you clean up your local commit history before opening a Pull Request. When you run it for the last N commits, Git opens an editor where you can reorder commits, edit messages (`reword`), delete commits (`drop`), or combine multiple messy commits into one (`squash` or `fixup`). Squashing turns commits like "wip" and "fix typo" into one clean, meaningful commit for reviewers.

**Key Points:**
- `git rebase -i HEAD~3`: opens interactive mode for the last 3 commits.
- `pick`: keep the commit as is; `reword`: keep changes but edit commit message.
- `squash` (or `s`): combine into the previous commit and merge messages; `fixup` discards the message.
- Only use interactive rebase on local or private feature branches, never on shared `main`.

**Example:**
```bash
git rebase -i HEAD~3
# In the editor, change 'pick' to 'squash' (or 's'):
# pick   a1b2c3d Add auth route
# squash d4e5f6g WIP fix typo
# squash 7h8i9j0 Remove console.log
```

**Hindi Summary:**
`git rebase -i` (interactive rebase) ki madad se aap PR bhejne se pehle apne chhote-chhote messy commits ko combine (`squash`) karke ek clean commit bana sakte hain.
Isse reviewers ke liye code history padhna bahut aasaan ho jaata hai.
