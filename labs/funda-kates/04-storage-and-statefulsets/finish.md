## Lab 04 Complete

Here's what you did:

- Created a PersistentVolumeClaim to request storage from the cluster
- Deployed a Pod that wrote data to the persistent volume
- Deleted the Pod and confirmed the data survived on a new Pod
- Created a StatefulSet and observed its ordered startup, per-Pod PVCs, and reverse-order shutdown
- (Extension) Scaled the StatefulSet and observed lifecycle ordering

**Next up:** Lab 05 — Ingress & Network Policies. You'll route external traffic across multiple Services and restrict Pod-to-Pod communication.

---

**Commands to remember:**

| Command | What it does |
|---|---|
| `kubectl get pvc` | List PersistentVolumeClaims |
| `kubectl get pv` | List PersistentVolumes |
| `kubectl get statefulsets` | List StatefulSets |
| `kubectl scale statefulset <name> --replicas=N` | Scale a StatefulSet |
