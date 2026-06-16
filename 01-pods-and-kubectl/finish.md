## Lab 01 Complete

Here's what you did:

- Explored a live Kubernetes cluster with `kubectl`
- Deployed an nginx Pod directly
- Inspected it with `get`, `describe`, and `logs`
- Exec'd into a running container
- (Extension) Observed that naked Pods don't self-heal when deleted

**Next up:** Lab 02 — Deployments & Services. You'll deploy a replicated workload, test self-healing, and access it from outside the cluster.

---

**Commands to remember:**

| Command | What it does |
|---|---|
| `kubectl get nodes` | List cluster nodes |
| `kubectl get pods [-n <ns>]` | List Pods in a namespace |
| `kubectl describe pod <name>` | Detailed info about a Pod |
| `kubectl logs <name>` | View container logs |
| `kubectl exec -it <name> -- /bin/bash` | Open a shell in a container |
| `kubectl delete pod <name>` | Delete a Pod |
