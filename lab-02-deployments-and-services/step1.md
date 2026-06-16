## Step 1 — Create a Deployment

Create a Deployment called `web` running nginx with 3 replicas:

```bash
kubectl create deployment web --image=nginx --replicas=3
```

**Check the Deployment:**

```bash
kubectl get deployments
```

Wait until you see `3/3` under `READY`.

**Check the Pods it created:**

```bash
kubectl get pods
```

You'll see three Pods with names like `web-<replicaset-id>-<pod-id>`. These are managed by the Deployment.

**Look at the ReplicaSet in between:**

```bash
kubectl get replicasets
```

The Deployment manages a ReplicaSet, which manages the Pods. You'll rarely interact with ReplicaSets directly — Deployments wrap them and add rollout/rollback capabilities.
