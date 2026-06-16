## Extension — Rolling Update & Rollback

> This step is optional. Complete it if you have time.

**Trigger a rolling update** by changing the nginx image tag:

```bash
kubectl set image deployment/web nginx=nginx:1.25
```

**Watch the rollout:**

```bash
kubectl rollout status deployment/web
```

Kubernetes is creating a new ReplicaSet with the updated image and scaling down the old one — zero downtime.

**Confirm the new image is running:**

```bash
kubectl describe deployment web | grep Image
```

**Roll back to the previous version:**

```bash
kubectl rollout undo deployment/web
```

**Confirm the image reverted:**

```bash
kubectl describe deployment web | grep Image
```

You should see the original `nginx:latest` image restored.

> Rollbacks work because Kubernetes keeps the old ReplicaSet around. Run `kubectl rollout history deployment/web` to see the revision history.
