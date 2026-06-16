## Step 2 — Test Self-Healing

Pick one of the Pods from `kubectl get pods` and delete it:

```bash
kubectl delete pod <pod-name>
```

Replace `<pod-name>` with the actual name, for example `web-7d9f5c4b8-xr9kv`.

**Watch what happens:**

```bash
kubectl get pods --watch
```

You'll see:
1. The deleted Pod entering `Terminating`
2. A new Pod immediately appearing in `ContainerCreating`
3. The new Pod reaching `Running`

The Deployment controller detected that actual state (2 Pods) didn't match desired state (3 replicas) and created a replacement.

Press `Ctrl+C` to stop watching.

> This is the core of Kubernetes: you declare what you want, and the control plane continuously reconciles reality towards it.
