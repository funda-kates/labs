## Lab 02 Complete

Here's what you did:

- Created a Deployment with 3 replicas and explored the ReplicaSet it manages
- Deleted a Pod and watched the Deployment replace it immediately (self-healing)
- Exposed the Deployment with a NodePort Service using label selectors
- Accessed the running application from outside the cluster
- (Extension) Triggered a rolling update and rolled back to the previous version

**Next up:** Lab 03 — ConfigMaps & Secrets. You'll decouple application configuration from your container images.

---

**Commands to remember:**

| Command | What it does |
|---|---|
| `kubectl create deployment <name> --image=<img> --replicas=N` | Create a Deployment |
| `kubectl get deployments` | List Deployments |
| `kubectl get replicasets` | List ReplicaSets |
| `kubectl expose deployment <name> --type=NodePort --port=80` | Create a NodePort Service |
| `kubectl get svc <name>` | Get Service details including NodePort |
| `kubectl rollout status deployment/<name>` | Watch a rollout |
| `kubectl rollout undo deployment/<name>` | Roll back to previous version |
