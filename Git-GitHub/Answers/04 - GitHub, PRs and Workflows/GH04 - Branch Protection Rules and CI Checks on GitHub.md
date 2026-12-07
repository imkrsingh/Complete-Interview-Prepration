# GH4. Branch Protection Rules and CI Checks on GitHub

**Interview Answer (Simple):**
Branch Protection Rules are GitHub settings that prevent accidental or broken code from reaching important branches like `main`. They let teams block direct pushes, require at least one or two Pull Request approvals, and enforce passing CI status checks (like tests and linters) before merging. This ensures `main` always stays stable, reviewed, and ready for deployment.

**Key Points:**
- Block direct pushes and force-pushes (`git push --force`) to `main` or `release`.
- Require Pull Requests with 1+ approving reviews (and dismiss stale approvals on new commits).
- Require status checks (GitHub Actions tests, build, lint) to pass before merging.
- Optionally require branches to be up-to-date with `main` or restrict who can merge.

**Example:**
```yaml
# Typical rules enabled on `main` in GitHub Settings -> Branches:
# - Require a pull request before merging (1 approval)
# - Require status checks to pass: [build, test, lint]
# - Do not allow bypassing the above settings
# - Block force pushes and branch deletions
```

**Hindi Summary:**
Branch Protection Rules `main` branch ko safe rakhne ke liye lagaye jaate hain taaki koi seedha broken code push na kar sake.
Isse aap rule set kar sakte hain ki PR par kam se kam ek approval aur saare CI tests pass hone par hi merge ho.
