# T8. What is CI/CD?

**Interview Answer (Simple):**
CI stands for Continuous Integration, which means every time you push code or open a pull request, an automated pipeline installs dependencies, checks linting, and runs all tests. This catches bugs before broken code gets merged into the main branch. CD stands for Continuous Delivery or Continuous Deployment, which automatically builds and ships verified code to staging or production. In Continuous Delivery, production release needs a manual approval click, while Continuous Deployment releases automatically.

**Key Points:**
- **CI (Continuous Integration):** automatically runs `npm ci`, linting, and tests on every push or PR.
- **Continuous Delivery:** automates builds and staging deploys, with a manual approval step for production.
- **Continuous Deployment:** ships every passing commit on `main` straight to production automatically.
- Common tools include GitHub Actions, GitLab CI, Jenkins, and CircleCI.
- Store keys in CI Secrets and block merges if any test fails.

**Example:**
```yaml
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps: [uses: actions/checkout@v4, run: npm ci && npm test]
```

**Hindi Summary:**
CI (Continuous Integration) ka matlab har code push ya PR par automatically lint aur tests chalna hai taaki bug merge hone se pehle pakda jaaye.
CD ka matlab pass hua code automatically staging ya production par deploy hona hai.
Delivery mein production release ke liye manual approval hota hai, jabki Deployment mein sab kuch automatic hota hai.
