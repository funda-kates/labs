## Extension — Naked Pod Behaviour

> This step is optional. Complete it if you have time.

You deployed `web` as a bare Pod with no Deployment managing it. Delete it and observe what happens:

```bash
kubectl delete pod web
```

**Watch whether it comes back:**

```bash
kubectl get pods --watch
```

Press `Ctrl+C` after a few seconds.

The Pod is gone and stays gone. Nothing recreated it because there is no controller watching for it.

**Why this matters:**

- In production, Pods always run under a controller — almost always a Deployment
- A Deployment tells Kubernetes: *"I want N replicas of this Pod running at all times"*
- If a Pod dies, the Deployment controller creates a replacement immediately
- Naked Pods like the one you just deleted have no such protection

This is exactly why Session 02 introduces Deployments.
