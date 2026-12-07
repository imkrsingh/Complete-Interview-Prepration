# GH3. SSH Keys vs HTTPS and Personal Access Tokens (PAT)

**Interview Answer (Simple):**
GitHub supports two main ways to authenticate when pushing or pulling code: HTTPS and SSH. With HTTPS, you use a repository URL starting with `https://` and authenticate using a Personal Access Token (PAT) instead of your GitHub password. With SSH, you generate a public/private key pair on your machine, add the public key to GitHub, and connect without typing credentials every time.

**Key Points:**
- GitHub removed password authentication for Git CLI; HTTPS now requires a Personal Access Token (PAT).
- HTTPS is easy behind corporate firewalls/proxies and works with credential managers.
- SSH uses cryptographic key pairs (`id_ed25519` + `id_ed25519.pub`) for passwordless authentication.
- Fine-grained PATs let you limit token access to specific repos and expiration dates.

**Example:**
```bash
# Generate SSH key and test connection
ssh-keygen -t ed25519 -C "you@example.com"
ssh -T git@github.com
# Clone via SSH vs HTTPS
git clone git@github.com:user/repo.git
```

**Hindi Summary:**
GitHub par HTTPS use karne par ab password ki jagah Personal Access Token (PAT) lagta hai.
SSH mein aap ek public/private key pair banakar public key GitHub par add kar dete hain, jisse baar-baar token ya password nahi daalna padta.
