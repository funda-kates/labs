## Extension — Drift Detection & Self-Heal

> This step is optional. Complete it if you have time.

With `--self-heal` enabled, ArgoCD will correct any manual changes to the cluster that deviate from Git.

**Create drift** by manually scaling the Deployment outside of Git:

```bash
kubectl scale deployment <YOUR_DEPLOYMENT_NAME> --replicas=5
```

**Watch ArgoCD detect and fix it:**

```bash
watch kubectl get deployment <YOUR_DEPLOYMENT_NAME>
```

Within a minute, ArgoCD will detect that the cluster state (5 replicas) doesn't match Git (2 replicas) and will scale it back down.

**In the ArgoCD UI:** Click on `lab-app` and watch the status briefly show `OutOfSync` before returning to `Synced`. The event log on the Application will show the self-heal trigger.

**What self-heal means in practice:**

This is the key GitOps guarantee — Git is the single source of truth. Manual cluster changes are not just discouraged, they are automatically undone. All changes must go through Git.
