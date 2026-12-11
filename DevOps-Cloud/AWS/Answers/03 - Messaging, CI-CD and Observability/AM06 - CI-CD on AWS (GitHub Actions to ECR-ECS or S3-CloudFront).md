# AM06. CI-CD on AWS (GitHub Actions to ECR-ECS or S3-CloudFront)

**Interview Answer (Simple):**
In a modern AWS CI/CD pipeline using **GitHub Actions**, pushing to `main` triggers tests and linting, then authenticates to AWS securely using **OIDC (OpenID Connect)**—so you don't even store long-lived AWS access keys in GitHub Secrets. For a **Node.js backend**, the workflow builds a Docker image, pushes it to **ECR**, and updates the **ECS** service. For a **React/Next.js frontend**, it runs `npm run build`, syncs `dist/` to **S3**, and invalidates the **CloudFront** cache.

**Key Points:**
- **OIDC Federation:** GitHub Actions assumes a short-lived IAM Role directly—much safer than static `AWS_ACCESS_KEY_ID`.
- **Backend Flow:** Test -> `docker build` -> `docker push` to ECR -> `aws ecs update-service --force-new-deployment`.
- **Frontend Flow:** `npm run build` -> `aws s3 sync ./dist s3://my-bucket --delete` -> `aws cloudfront create-invalidation`.
- **AWS Native Alternative:** CodePipeline + CodeBuild + CodeDeploy (useful inside strict enterprise AWS accounts).

**Example:**
```yaml
- name: Sync Frontend to S3 & Invalidate CloudFront
  run: |
    aws s3 sync ./dist s3://${{ vars.S3_BUCKET }} --delete
    aws cloudfront create-invalidation --distribution-id ${{ vars.CF_ID }} --paths "/*"
```

**Hindi Summary:**
GitHub Actions mein OIDC se bina static keys ke AWS IAM Role assume karte hain. Backend ke liye Docker image ECR mein push karke ECS update karte hain, aur Frontend ke liye build ko S3 par sync karke CloudFront cache invalidate karte hain.
