# GB6. Git Branching Strategies (GitFlow vs GitHub Flow vs Trunk-Based)

**Interview Answer (Simple):**
GitFlow uses multiple long-lived branches like `main`, `develop`, `feature`, `release`, and `hotfix`, which fits scheduled software releases like mobile apps. GitHub Flow is much simpler: it only has `main` plus short-lived feature branches merged via Pull Requests, ideal for continuous web deployment. Trunk-Based Development goes even faster by having developers commit small changes directly to `main` (or very short branches) daily using feature flags.

**Key Points:**
- GitFlow: structured with `main` + `develop` + `release`; best for versioned, scheduled releases.
- GitHub Flow: `main` is always deployable; every change uses a feature branch and a PR.
- Trunk-Based: tiny, frequent merges to `main` with strong CI tests and feature flags.
- Most modern web and Node.js teams prefer GitHub Flow or Trunk-Based for speed.

**Example:**
```bash
# GitHub Flow example
git switch -c feat/search
git commit -m "Add search endpoint"
git push -u origin feat/search
# Open PR on GitHub -> Review -> Merge to main
```

**Hindi Summary:**
GitFlow mein `main`, `develop`, `release` jaisi kai branches hoti hain jo scheduled releases ke liye acchi hain.
GitHub Flow aur Trunk-Based zyada simple aur fast hain—jahan `main` hamesha deploy-ready rehta hai aur chhote feature branches PR ke through jaldi merge hote hain.
