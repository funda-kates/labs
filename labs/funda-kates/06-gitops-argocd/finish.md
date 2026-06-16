## Lab 06 Complete

Here's what you did:

- Installed and logged into ArgoCD
- Created an ArgoCD Application pointing to a GitHub repository
- Performed a manual sync and confirmed the resources were deployed
- Enabled auto-sync, pushed a change to Git, and watched ArgoCD apply it
- (Extension) Created cluster drift and watched ArgoCD self-heal by reverting to the Git state

**Next up:** Lab 07 — Helm. You'll install a chart from a public repository, customise it with a values file, and package your own manifests as a reusable chart.

---

**Commands to remember:**

| Command | What it does |
|---|---|
| `argocd app list` | List all ArgoCD Applications |
| `argocd app get <name>` | Show Application sync/health status |
| `argocd app sync <name>` | Trigger a manual sync |
| `argocd app set <name> --sync-policy automated` | Enable auto-sync |
| `argocd app set <name> --self-heal` | Enable drift correction |
| `kubectl get applications -n argocd` | List Applications via kubectl |
