## Lab 05 Complete

Here's what you did:

- Deployed two Services and routed external traffic to each using a path-based Ingress
- Observed how the nginx Ingress controller handles path rewriting
- Wrote a NetworkPolicy restricting ingress to the `api` Pods
- (Extension) Verified the NetworkPolicy blocks traffic from unlabelled Pods but allows it from labelled ones

**Next up:** Lab 06 — GitOps with ArgoCD. You'll deploy an application by committing manifests to Git and watching ArgoCD sync them automatically.

---

**Commands to remember:**

| Command | What it does |
|---|---|
| `kubectl get ingress` | List Ingress resources |
| `kubectl describe ingress <name>` | Show Ingress rules and backend status |
| `kubectl get networkpolicies` | List NetworkPolicies |
| `kubectl describe networkpolicy <name>` | Show policy rules |
