## Step 3 — Sync from Git

Trigger a manual sync:

```bash
argocd app sync lab-app
```

Or from the UI: click on `lab-app` → **Sync** → **Synchronize**.

**Watch the sync complete:**

```bash
argocd app wait lab-app --sync
```

**Verify the resources were created:**

```bash
kubectl get all
```

The Deployment, Service, and any other resources defined in the repo's `manifests/` directory should now exist in the cluster.

**Check sync status:**

```bash
argocd app get lab-app
```

The status should now show `Synced` and `Healthy`.

> Synced = cluster matches Git. Healthy = workloads are running correctly. You want both green in production.
