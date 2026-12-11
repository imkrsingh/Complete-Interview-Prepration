# ⚡ Git & GitHub — Complete Cheat Sheet (24 Q&As)

> Every single question from **Git & GitHub** with its concise interview answer, Hindi recall, and direct link to the full file.

## 01 - Git Fundamentals

### 1. [GF1. Difference between Git and GitHub](../DevOps-Cloud/Git-GitHub/Answers/01%20-%20Git%20Fundamentals/GF01%20-%20Difference%20between%20Git%20and%20GitHub.md)
Git is a free, local version control tool installed on your computer that tracks code changes over time. GitHub is an online cloud platform that hosts Git repositories so teams can share code and collaborate. In short, Git is the engine that manages history locally, while GitHub is the website where you back up and review code together. You can use Git completely offline without GitHub, but GitHub depends on Git.

**Hindi Recall:** Git ek local tool hai jo aapke laptop par code ki history aur versions track karta hai.
GitHub ek online platform hai jahan aap apna Git repo host karke team ke saath share aur review kar sakte hain.

### 2. [GF2. Git Workflow (Working Directory, Staging Area, Local Repo, Remote)](../DevOps-Cloud/Git-GitHub/Answers/01%20-%20Git%20Fundamentals/GF02%20-%20Git%20Workflow%20(Working%20Directory%2C%20Staging%20Area%2C%20Local%20Repo%2C%20Remote).md)
Git moves code through four main stages. First is the Working Directory, where you edit files on your computer. Second is the Staging Area, where you pick which changes go into the next snapshot using `git add`. Third is the Local Repository, where `git commit` saves that snapshot permanently, and fourth is the Remote Repository like GitHub, where `git push` shares it with your team.

**Hindi Recall:** Git mein code chaar stages se guzarta hai: Working Directory mein edit, Staging Area mein `git add`, Local Repo mein `git commit`, aur Remote par `git push`.
Staging area aapko choose karne deta hai ki kaunse changes agle commit mein jaayenge.

### 3. [GF3. Basic Git Commands (init, clone, add, commit, status, log)](../DevOps-Cloud/Git-GitHub/Answers/01%20-%20Git%20Fundamentals/GF03%20-%20Basic%20Git%20Commands%20(init%2C%20clone%2C%20add%2C%20commit%2C%20status%2C%20log).md)
`git init` creates a brand-new local repository, while `git clone` downloads an existing one from a remote URL. `git status` shows which files are modified, staged, or untracked right now. Once ready, `git add` puts files into the staging area, `git commit` saves them as a snapshot, and `git log` displays the commit history.

**Hindi Recall:** Naya repo banane ke liye `git init` aur existing repo download karne ke liye `git clone` use hota hai.
`git status` se current state dekhte hain, `git add` aur `git commit` se save karte hain, aur `git log` se history check karte hain.

### 4. [GF4. What is .gitignore and how to stop tracking an already committed file](../DevOps-Cloud/Git-GitHub/Answers/01%20-%20Git%20Fundamentals/GF04%20-%20What%20is%20.gitignore%20and%20how%20to%20stop%20tracking%20an%20already%20committed%20file.md)
`.gitignore` is a plain text file that tells Git which files or folders not to track, such as `node_modules`, `.env`, or log files. However, if a file was already committed before adding it to `.gitignore`, Git will keep tracking it. To stop tracking it without deleting it from your computer, you remove it from Git's index using `git rm --cached` and commit that change.

**Hindi Recall:** `.gitignore` file Git ko batati hai ki `node_modules` ya `.env` jaisi files ko track nahi karna hai.
Agar koi file pehle se commit ho chuki hai, toh `git rm --cached <file>` chalakar usse Git se untrack karte hain bina disk se delete kiye.

### 5. [GF5. Difference between git fetch and git pull](../DevOps-Cloud/Git-GitHub/Answers/01%20-%20Git%20Fundamentals/GF05%20-%20Difference%20between%20git%20fetch%20and%20git%20pull.md)
Both commands download updates from a remote repository, but `git fetch` is safe and read-only while `git pull` also modifies your current branch. `git fetch` downloads the latest commits and branches into your local remote-tracking branches without changing your working files. `git pull` actually runs `git fetch` followed by `git merge` (or `rebase`), which immediately updates your current branch.

**Hindi Recall:** `git fetch` sirf remote se naye changes download karta hai, aapke current code ko touch nahi karta.
`git pull` pehle fetch karta hai aur turant aapke current branch mein merge kar deta hai.

### 6. [GF6. What is git diff and git show](../DevOps-Cloud/Git-GitHub/Answers/01%20-%20Git%20Fundamentals/GF06%20-%20What%20is%20git%20diff%20and%20git%20show.md)
`git diff` shows line-by-line changes between two states, such as your working directory and the staging area, or between two branches. By default, `git diff` only shows unstaged changes, while `git diff --staged` shows what is ready to be committed. `git show` is used to inspect one specific commit, showing its author, commit message, and the exact code changes it introduced.

**Hindi Recall:** `git diff` do states ke beech line-by-line changes dikhata hai, jaise unstaged ya staged files ka difference.
`git show <commit>` kisi ek specific commit ki details aur usmein hue code changes dikhata hai.

## 02 - Branching, Merging and Rebasing

### 7. [GB1. What is Git Branching and checkout vs switch](../DevOps-Cloud/Git-GitHub/Answers/02%20-%20Branching%2C%20Merging%20and%20Rebasing/GB01%20-%20What%20is%20Git%20Branching%20and%20checkout%20vs%20switch.md)
A Git branch is simply a lightweight pointer to a specific commit that lets you work on a new feature or bug fix without touching `main`. Historically, `git checkout` was used both to switch branches and to restore files, which confused beginners. In Git 2.23, `git switch` was introduced specifically for changing and creating branches, while `git restore` handles file restoration.

**Hindi Recall:** Git branch ek lightweight pointer hota hai jisse aap `main` code ko disturb kiye bina naye features par kaam kar sakte hain.
Purana `git checkout` branch badalne aur file restore karne dono ke liye tha, jabki naya `git switch` sirf branches ke liye bana hai.

### 8. [GB2. Difference between git merge and git rebase](../DevOps-Cloud/Git-GitHub/Answers/02%20-%20Branching%2C%20Merging%20and%20Rebasing/GB02%20-%20Difference%20between%20git%20merge%20and%20git%20rebase.md)
Both `git merge` and `git rebase` combine changes from one branch into another, but they handle history differently. `git merge` keeps all original commits and creates a new merge commit, preserving the exact timeline. `git rebase` replays your feature commits on top of the latest target branch, creating a clean, linear history—but it rewrites commit hashes, so you should never rebase a shared public branch.

**Hindi Recall:** `git merge` dono branches ki history ko preserve karke ek naya merge commit banata hai.
`git rebase` aapke commits ko `main` ke upar linear tarike se shift kar deta hai, par shared branch par rebase nahi karna chahiye kyunki yeh history rewrite karta hai.

### 9. [GB3. What is Fast-Forward vs 3-Way Merge vs Squash Merge](../DevOps-Cloud/Git-GitHub/Answers/02%20-%20Branching%2C%20Merging%20and%20Rebasing/GB03%20-%20What%20is%20Fast-Forward%20vs%203-Way%20Merge%20vs%20Squash%20Merge.md)
A Fast-Forward merge happens when the target branch has no new commits since you branched off, so Git simply moves the branch pointer forward without a merge commit. A 3-Way Merge happens when both branches have new commits, so Git combines them using their common ancestor and creates a new merge commit. A Squash Merge combines all commits from your feature branch into one single commit on the target branch.

**Hindi Recall:** Fast-Forward mein agar `main` par koi naya commit nahi hai toh pointer seedha aage badh jaata hai.
3-Way Merge tab hota hai jab dono branches par naye commits hon, aur Squash Merge saare feature commits ko milakar ek single clean commit bana deta hai.

### 10. [GB4. How to Resolve Merge Conflicts Step by Step](../DevOps-Cloud/Git-GitHub/Answers/02%20-%20Branching%2C%20Merging%20and%20Rebasing/GB04%20-%20How%20to%20Resolve%20Merge%20Conflicts%20Step%20by%20Step.md)
A merge conflict happens when two branches edit the same lines in the same file, or one deletes a file the other modified, so Git cannot decide which version to keep. To fix it, first run `git status` to see which files have conflicts. Open each file, look for the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`), edit the code to keep what you want and remove the markers, then run `git add` and `git commit` to finish the merge.

**Hindi Recall:** Jab do branches ek hi file ki same lines change karti hain toh merge conflict aata hai.
File kholkar `<<<<<<<`, `=======`, `>>>>>>>` markers hatayein, sahi code rakhein, aur phir `git add` aur `git commit` karke merge complete karein.

### 11. [GB5. What is git cherry-pick and when to use it](../DevOps-Cloud/Git-GitHub/Answers/02%20-%20Branching%2C%20Merging%20and%20Rebasing/GB05%20-%20What%20is%20git%20cherry-pick%20and%20when%20to%20use%20it.md)
`git cherry-pick` lets you copy one specific commit from another branch and apply it onto your current branch, without merging the whole branch. It is most useful when a bug fix was committed on a development or feature branch and you need that exact fix on `main` or a production release branch immediately. Since it creates a new commit with a new hash, use it selectively to avoid duplicate commits later.

**Hindi Recall:** `git cherry-pick` kisi doosri branch ka sirf ek specific commit uthakar current branch par apply karne ke kaam aata hai.
Yeh tab bahut useful hai jab aapko poori branch merge kiye bina koi urgent bug fix `main` par chahiye ho.

### 12. [GB6. Git Branching Strategies (GitFlow vs GitHub Flow vs Trunk-Based)](../DevOps-Cloud/Git-GitHub/Answers/02%20-%20Branching%2C%20Merging%20and%20Rebasing/GB06%20-%20Git%20Branching%20Strategies%20(GitFlow%20vs%20GitHub%20Flow%20vs%20Trunk-Based).md)
GitFlow uses multiple long-lived branches like `main`, `develop`, `feature`, `release`, and `hotfix`, which fits scheduled software releases like mobile apps. GitHub Flow is much simpler: it only has `main` plus short-lived feature branches merged via Pull Requests, ideal for continuous web deployment. Trunk-Based Development goes even faster by having developers commit small changes directly to `main` (or very short branches) daily using feature flags.

**Hindi Recall:** GitFlow mein `main`, `develop`, `release` jaisi kai branches hoti hain jo scheduled releases ke liye acchi hain.
GitHub Flow aur Trunk-Based zyada simple aur fast hain—jahan `main` hamesha deploy-ready rehta hai aur chhote feature branches PR ke through jaldi merge hote hain.

## 03 - Undoing Changes and History

### 13. [GU1. Difference between git reset (--soft, --mixed, --hard) and git revert](../DevOps-Cloud/Git-GitHub/Answers/03%20-%20Undoing%20Changes%20and%20History/GU01%20-%20Difference%20between%20git%20reset%20(--soft%2C%20--mixed%2C%20--hard)%20and%20git%20revert.md)
`git reset` moves the branch pointer backward to erase local commits, while `git revert` safely undoes a commit by creating a brand-new commit with the opposite changes. With `reset --soft`, your changes stay staged; with `--mixed` (the default), they stay in your working directory unstaged; and with `--hard`, all uncommitted and reset changes are permanently deleted. Because `revert` does not rewrite history, always use `revert` on shared branches like `main`.

**Hindi Recall:** `git reset` local branch pointer ko peeche le jaakar commits hatata hai—`--soft` mein changes staged rehte hain, `--mixed` mein unstaged, aur `--hard` mein delete ho jaate hain.
Shared branch par hamesha `git revert` use karein kyunki yeh history delete kiye bina ek naya undo commit banata hai.

### 14. [GU2. What is git stash and how to use it](../DevOps-Cloud/Git-GitHub/Answers/03%20-%20Undoing%20Changes%20and%20History/GU02%20-%20What%20is%20git%20stash%20and%20how%20to%20use%20it.md)
`git stash` temporarily saves your uncommitted changes in a hidden stack and cleans your working directory so you can switch branches right away. This is super handy when you are mid-feature and suddenly need to switch to `main` to fix an urgent bug without making a messy half-finished commit. Once you return to your branch, you can bring the saved work back with `git stash pop`.

**Hindi Recall:** `git stash` aapke adhure kaam ko temporarily save karke working directory ko clean kar deta hai taaki aap bina commit kiye branch switch kar sakein.
Kaam khatam hone par wapas aakar `git stash pop` se apna code waapas la sakte hain.

### 15. [GU3. How to Change the Last Commit Message or Add Files (amend)](../DevOps-Cloud/Git-GitHub/Answers/03%20-%20Undoing%20Changes%20and%20History/GU03%20-%20How%20to%20Change%20the%20Last%20Commit%20Message%20or%20Add%20Files%20(amend).md)
If you just made a commit and realized you had a typo in the message or forgot to include a file, you can fix it using `git commit --amend`. To add a forgotten file, stage it first with `git add` and then run `git commit --amend --no-edit` to keep the same message. Note that amending replaces the last commit with a new commit hash, so avoid amending commits you have already pushed to a shared branch.

**Hindi Recall:** Agar last commit ke message mein galti ho ya koi file add karna bhool gaye hon, toh `git commit --amend` se usse update kar sakte hain.
Bas dhyan rakhein ki yeh naya commit hash banata hai, toh already pushed shared commits ko amend na karein.

### 16. [GU4. What is Interactive Rebase (git rebase -i) for Squashing Commits](../DevOps-Cloud/Git-GitHub/Answers/03%20-%20Undoing%20Changes%20and%20History/GU04%20-%20What%20is%20Interactive%20Rebase%20(git%20rebase%20-i)%20for%20Squashing%20Commits.md)
Interactive rebase (`git rebase -i`) lets you clean up your local commit history before opening a Pull Request. When you run it for the last N commits, Git opens an editor where you can reorder commits, edit messages (`reword`), delete commits (`drop`), or combine multiple messy commits into one (`squash` or `fixup`). Squashing turns commits like "wip" and "fix typo" into one clean, meaningful commit for reviewers.

**Hindi Recall:** `git rebase -i` (interactive rebase) ki madad se aap PR bhejne se pehle apne chhote-chhote messy commits ko combine (`squash`) karke ek clean commit bana sakte hain.
Isse reviewers ke liye code history padhna bahut aasaan ho jaata hai.

### 17. [GU5. What is git reflog and How to Recover Lost Commits](../DevOps-Cloud/Git-GitHub/Answers/03%20-%20Undoing%20Changes%20and%20History/GU05%20-%20What%20is%20git%20reflog%20and%20How%20to%20Recover%20Lost%20Commits.md)
`git reflog` (reference log) is Git's safety net that records every movement of `HEAD` and branch pointers on your local machine—even after a `git reset --hard`, a bad rebase, or deleting a branch. While `git log` only shows commits currently reachable from your branch, `git reflog` shows the recent history of actions with commit hashes. To recover a lost commit, you simply find its hash in `git reflog` and reset or create a new branch at that hash.

**Hindi Recall:** `git reflog` Git ka safety net hai jo aapke local machine par `HEAD` ki har movement record karta hai, chahe aapne `reset --hard` ya galat rebase hi kyun na kar diya ho.
Khoya hua commit wapas laane ke liye `git reflog` se uska hash dhoondhkar us par nayi branch bana lein ya reset kar lein.

### 18. [GU6. What is Detached HEAD State and How to Fix It](../DevOps-Cloud/Git-GitHub/Answers/03%20-%20Undoing%20Changes%20and%20History/GU06%20-%20What%20is%20Detached%20HEAD%20State%20and%20How%20to%20Fix%20It.md)
Normally, `HEAD` points to a branch name like `main`, which then points to a commit. A Detached HEAD state happens when `HEAD` points directly to a specific commit hash or tag instead of a branch—for example, after running `git checkout <commit-hash>`. You can inspect code safely in this state, but any new commits you make won't belong to any branch and could get lost when you switch away. To fix it, either switch back to a branch or create a new branch to save your commits.

**Hindi Recall:** Detached HEAD tab hota hai jab `HEAD` kisi branch ke bajay seedha ek commit hash par point kar raha ho.
Agar sirf code dekhna tha toh `git switch main` se wapas aa jayein, aur agar naye commits kar diye hain toh `git switch -c <new-branch>` karke unhe save kar lein.

## 04 - GitHub, PRs and Workflows

### 19. [GH1. What is a Pull Request (PR) and Code Review Best Practices](../DevOps-Cloud/Git-GitHub/Answers/04%20-%20GitHub%2C%20PRs%20and%20Workflows/GH01%20-%20What%20is%20a%20Pull%20Request%20(PR)%20and%20Code%20Review%20Best%20Practices.md)
A Pull Request (PR) is a GitHub feature where you ask teammates to review your branch's changes before merging them into `main`. It acts as a collaboration checkpoint for discussing code quality, catching bugs early, and running automated tests. Good PR practices include keeping PRs small and focused, writing a clear description of what changed and why, and giving constructive, respectful review feedback.

**Hindi Recall:** Pull Request (PR) ek tarika hai jisse aap apni branch ke changes `main` mein merge karne se pehle team se review karwate hain.
Acchi PR practice yeh hai ki PR chhota rakhein, clear description likhein, aur tests pass hone ke baad hi review ke liye bhejein.

### 20. [GH2. Difference between Fork and Clone](../DevOps-Cloud/Git-GitHub/Answers/04%20-%20GitHub%2C%20PRs%20and%20Workflows/GH02%20-%20Difference%20between%20Fork%20and%20Clone.md)
A `fork` creates an independent copy of someone else's repository under your own GitHub account on the server. A `clone` downloads a repository from GitHub onto your local computer so you can edit files and run code. In open-source projects where you don't have write access, you first fork the repo on GitHub, clone your fork locally, push changes to your fork, and then open a Pull Request to the original repo.

**Hindi Recall:** Fork karne se kisi aur ke repository ki ek copy aapke GitHub account par ban jaati hai, jabki Clone karne se repo aapke laptop par download hota hai.
Open-source mein contribute karne ke liye pehle repo ko Fork karte hain, phir apne laptop par Clone karke PR bhejte hain.

### 21. [GH3. SSH Keys vs HTTPS and Personal Access Tokens (PAT)](../DevOps-Cloud/Git-GitHub/Answers/04%20-%20GitHub%2C%20PRs%20and%20Workflows/GH03%20-%20SSH%20Keys%20vs%20HTTPS%20and%20Personal%20Access%20Tokens%20(PAT).md)
GitHub supports two main ways to authenticate when pushing or pulling code: HTTPS and SSH. With HTTPS, you use a repository URL starting with `https://` and authenticate using a Personal Access Token (PAT) instead of your GitHub password. With SSH, you generate a public/private key pair on your machine, add the public key to GitHub, and connect without typing credentials every time.

**Hindi Recall:** GitHub par HTTPS use karne par ab password ki jagah Personal Access Token (PAT) lagta hai.
SSH mein aap ek public/private key pair banakar public key GitHub par add kar dete hain, jisse baar-baar token ya password nahi daalna padta.

### 22. [GH4. Branch Protection Rules and CI Checks on GitHub](../DevOps-Cloud/Git-GitHub/Answers/04%20-%20GitHub%2C%20PRs%20and%20Workflows/GH04%20-%20Branch%20Protection%20Rules%20and%20CI%20Checks%20on%20GitHub.md)
Branch Protection Rules are GitHub settings that prevent accidental or broken code from reaching important branches like `main`. They let teams block direct pushes, require at least one or two Pull Request approvals, and enforce passing CI status checks (like tests and linters) before merging. This ensures `main` always stays stable, reviewed, and ready for deployment.

**Hindi Recall:** Branch Protection Rules `main` branch ko safe rakhne ke liye lagaye jaate hain taaki koi seedha broken code push na kar sake.
Isse aap rule set kar sakte hain ki PR par kam se kam ek approval aur saare CI tests pass hone par hi merge ho.

### 23. [GH5. What are GitHub Actions (Basic Node.js CI Workflow)](../DevOps-Cloud/Git-GitHub/Answers/04%20-%20GitHub%2C%20PRs%20and%20Workflows/GH05%20-%20What%20are%20GitHub%20Actions%20(Basic%20Node.js%20CI%20Workflow).md)
GitHub Actions is GitHub's built-in CI/CD platform that automates tasks like running tests, linting, and deploying whenever events happen in your repository, such as pushing code or opening a Pull Request. Workflows are defined as YAML files inside the `.github/workflows/` folder. Each workflow runs jobs on virtual machines (runners like `ubuntu-latest`) using reusable steps called actions.

**Hindi Recall:** GitHub Actions GitHub ka built-in CI/CD tool hai jo code push ya PR aane par automatically tests aur builds run karta hai.
Iski configuration `.github/workflows/` folder mein ek YAML file ke andar likhi jaati hai.

### 24. [GH6. Git Common Interview Scenarios and Cheat Sheet](../DevOps-Cloud/Git-GitHub/Answers/04%20-%20GitHub%2C%20PRs%20and%20Workflows/GH06%20-%20Git%20Common%20Interview%20Scenarios%20and%20Cheat%20Sheet.md)
In Git interviews, practical scenarios matter more than memorizing rare flags. Common questions include fixing a commit on the wrong branch (use `cherry-pick` or `reset` + `switch`), undoing a pushed commit safely (`git revert`), recovering a deleted commit (`git reflog`), and cleaning messy local commits before a PR (`git rebase -i`). Knowing which commands rewrite history locally versus which are safe for shared branches shows real production experience.

**Hindi Recall:** Interview mein aksar practical scenarios pooche jaate hain: pushed commit undo karne ke liye `git revert`, lost commit wapas laane ke liye `git reflog`, aur messy commits combine karne ke liye `git rebase -i`.
Bas yaad rakhein ki local branch par history clean kar sakte hain, par shared `main` par kabhi history rewrite nahi karni chahiye.

