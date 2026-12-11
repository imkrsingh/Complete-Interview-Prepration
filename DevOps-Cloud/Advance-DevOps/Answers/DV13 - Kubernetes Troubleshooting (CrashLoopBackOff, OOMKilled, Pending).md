# DV13. Kubernetes Troubleshooting (`CrashLoopBackOff`, `OOMKilled`, `ImagePullBackOff`, `Pending`)

**Interview Answer (Simple):**
Common Pod failure states and how to debug them with `kubectl`:
1. **`CrashLoopBackOff`:** Container starts, crashes, and K8s keeps restarting it with exponential backoff. Fix: check `kubectl logs <pod> --previous` for app errors, missing env vars, or failing `livenessProbe`.
2. **`OOMKilled` (Exit Code 137):** Container exceeded its memory `limits`. Fix: inspect memory leaks or increase `resources.limits.memory`.
3. **`ImagePullBackOff` / `ErrImagePull`:** Wrong image tag, typo, or missing `imagePullSecrets` for a private registry.
4. **`Pending`:** Scheduler cannot place the Pod due to insufficient CPU/memory on nodes, node taints, or unbound PVC.

**Example:**
```bash
kubectl describe pod api-pod
kubectl logs api-pod --previous
kubectl get events --sort-by=.metadata.creationTimestamp
```

**Hindi Summary:**
`CrashLoopBackOff` mein app crash ho rahi hoti hai (`kubectl logs --previous` dekhein), `OOMKilled` (Exit 137) memory limit cross hone par aata hai, `ImagePullBackOff` galat image tag/registry auth ki wajah se, aur `Pending` node resources kam hone par aata hai.
