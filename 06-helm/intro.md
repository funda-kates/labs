# Lab 07 — Helm

Writing Kubernetes manifests for every environment by hand gets repetitive fast. Helm is the Kubernetes package manager — it lets you install pre-built charts from public repositories and template your own manifests for reuse.

**What you'll do:**

- Add a public Helm chart repository
- Install a chart with default values
- Override values with a custom `values.yaml`
- Upgrade the release

**Extension (optional):** Convert the Deployment and Service from Lab 02 into a reusable Helm chart and install it with `helm install`.

---

**Environment:** A single-node Kubernetes cluster with Helm pre-installed is ready.

Confirm Helm is available:

```bash
helm version
```
