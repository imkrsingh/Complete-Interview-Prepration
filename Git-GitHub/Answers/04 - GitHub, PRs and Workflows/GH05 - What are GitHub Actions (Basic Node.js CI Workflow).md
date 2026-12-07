# GH5. What are GitHub Actions (Basic Node.js CI Workflow)

**Interview Answer (Simple):**
GitHub Actions is GitHub's built-in CI/CD platform that automates tasks like running tests, linting, and deploying whenever events happen in your repository, such as pushing code or opening a Pull Request. Workflows are defined as YAML files inside the `.github/workflows/` folder. Each workflow runs jobs on virtual machines (runners like `ubuntu-latest`) using reusable steps called actions.

**Key Points:**
- Stored as `.yml` files in `.github/workflows/` inside your repository.
- Triggered by events (`on: push`, `on: pull_request`, `workflow_dispatch`).
- Runs one or more `jobs` on a virtual runner (`ubuntu-latest`, `windows-latest`).
- Uses `actions/checkout` to pull code and `actions/setup-node` to install Node.js.

**Example:**
```yaml
name: Node CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci && npm test
```

**Hindi Summary:**
GitHub Actions GitHub ka built-in CI/CD tool hai jo code push ya PR aane par automatically tests aur builds run karta hai.
Iski configuration `.github/workflows/` folder mein ek YAML file ke andar likhi jaati hai.
