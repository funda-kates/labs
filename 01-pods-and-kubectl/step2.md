## Step 2 — Deploy a Pod

Run nginx as a bare Pod named `web`:

```bash
kubectl run web --image=nginx --restart=Never
```

The `--restart=Never` flag creates a Pod directly, not a Deployment. This is intentional — you'll see why in the extension task.

**Confirm it's running:**

```bash
kubectl get pods
```

If the status shows `ContainerCreating`, Kubernetes is pulling the image. Wait a few seconds and run the command again.

Once the status is `Running`, move on to Step 3.
