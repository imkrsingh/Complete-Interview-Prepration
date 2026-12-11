# DV16. Jenkins Pipeline (`Jenkinsfile`) & GitLab CI Basics

**Interview Answer (Simple):**
- **Jenkins (`Jenkinsfile`):** Open-source CI/CD automation server supporting **Declarative** (structured `pipeline { agent any; stages { ... } }`, recommended) and **Scripted** (Groovy-based `node { ... }`) pipelines. Supports shared libraries, agents/workers, and credentials binding.
- **GitLab CI (`.gitlab-ci.yml`):** Built-in CI/CD using stages (`build`, `test`, `deploy`), Docker-based runners, artifacts, and environment rules.
- **Key CI/CD Best Practices:** Cache dependencies (`node_modules`), fail fast on lint/unit tests, run security scans (Trivy), and require manual approval for production deploys.

**Example:**
```groovy
pipeline {
  agent any
  stages {
    stage('Test') {
      steps { sh 'npm ci && npm test' }
    }
    stage('Build & Push') {
      steps { sh 'docker build -t my-api:${BUILD_NUMBER} .' }
    }
  }
}
```

**Hindi Summary:**
**Jenkins** mein `Jenkinsfile` (Declarative `pipeline {}` ya Scripted Groovy) ke through Build, Test, aur Deploy stages automate hote hain, aur **GitLab CI** mein `.gitlab-ci.yml` ke through runners par stages run kiye jaate hain.
