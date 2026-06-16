## Step 4 — Make a Change and Watch It Sync

Go to your forked GitHub repository in a browser tab. Edit a manifest — for example, change the replica count in the Deployment from `1` to `2` and commit the change to `main`.

**Enable auto-sync so ArgoCD picks up the change automatically:**

```bash
argocd app set lab-app --sync-policy automated --self-heal
```

**Watch for the sync:**

```bash
watch argocd app get lab-app
```

Within a few minutes (ArgoCD polls Git every 3 minutes by default), the status will briefly show `OutOfSync` then flip back to `Synced` as ArgoCD applies your change.

Press `Ctrl+C` when you see the sync complete.

**Verify the replica change was applied:**

```bash
kubectl get deployments
```

The Deployment should now show 2 replicas.

> To force an immediate sync rather than waiting for the polling interval: `argocd app sync lab-app`
