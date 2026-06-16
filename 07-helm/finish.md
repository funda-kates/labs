## Lab 07 Complete

Here's what you did:

- Added a public Helm chart repository and explored available charts
- Installed a chart with default values using a single command
- Overrode default values with a custom `values.yaml`
- Upgraded and rolled back a release using Helm's revision history
- (Extension) Created a chart from scratch, templated the manifests, and installed it

**What's next:** Session 08 is the Capstone Workshop. You'll deploy a complete two-tier application using everything from the programme: Kubernetes manifests, a Helm chart, and ArgoCD for GitOps delivery. Your instructor will share the application images and brief before the session.

---

**Commands to remember:**

| Command | What it does |
|---|---|
| `helm repo add <name> <url>` | Add a chart repository |
| `helm search repo <term>` | Search available charts |
| `helm show values <chart>` | View all configurable values |
| `helm install <release> <chart>` | Install a chart |
| `helm install <release> <chart> -f values.yaml` | Install with custom values |
| `helm upgrade <release> <chart> -f values.yaml` | Upgrade a release |
| `helm history <release>` | View revision history |
| `helm rollback <release> <revision>` | Roll back to a revision |
| `helm uninstall <release>` | Remove a release and all its resources |
| `helm create <name>` | Scaffold a new chart |
| `helm template <release> <chart>` | Render templates locally without installing |
