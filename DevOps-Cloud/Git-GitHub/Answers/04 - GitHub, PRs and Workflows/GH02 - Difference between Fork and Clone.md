# GH2. Difference between Fork and Clone

**Interview Answer (Simple):**
A `fork` creates an independent copy of someone else's repository under your own GitHub account on the server. A `clone` downloads a repository from GitHub onto your local computer so you can edit files and run code. In open-source projects where you don't have write access, you first fork the repo on GitHub, clone your fork locally, push changes to your fork, and then open a Pull Request to the original repo.

**Key Points:**
- Fork: a GitHub server-side operation; creates your own remote copy of another user's repo.
- Clone: a Git CLI operation (`git clone`); downloads a remote repo to your local machine.
- Use `fork` when contributing to open-source or external repos without push permission.
- `upstream` is commonly added as a remote pointing to the original repo to sync updates.

**Example:**
```bash
# 1. Fork repo on GitHub UI, then clone your fork:
git clone https://github.com/your-user/project.git
# 2. Link original repo as upstream to stay synced:
git remote add upstream https://github.com/original-owner/project.git
git fetch upstream && git merge upstream/main
```

**Hindi Summary:**
Fork karne se kisi aur ke repository ki ek copy aapke GitHub account par ban jaati hai, jabki Clone karne se repo aapke laptop par download hota hai.
Open-source mein contribute karne ke liye pehle repo ko Fork karte hain, phir apne laptop par Clone karke PR bhejte hain.
