## Lab 03 Complete

Here's what you did:

- Created a ConfigMap and injected its values as environment variables
- Created a Secret and mounted it as files via a volume
- Observed that Secret values are base64-encoded and hidden in `describe`
- (Extension) Discovered that ConfigMaps and Secrets are namespace-scoped

**Next up:** Lab 04 — Storage & StatefulSets. You'll attach a persistent volume to a Pod and verify data survives a restart.

---

**Commands to remember:**

| Command | What it does |
|---|---|
| `kubectl create configmap <name> --from-literal=K=V` | Create a ConfigMap |
| `kubectl create secret generic <name> --from-literal=K=V` | Create a Secret |
| `kubectl describe configmap <name>` | View ConfigMap contents |
| `kubectl describe secret <name>` | View Secret metadata (values hidden) |
| `kubectl get secret <name> -o jsonpath='{.data.<key>}' \| base64 -d` | Decode a Secret value |
| `kubectl create namespace <name>` | Create a Namespace |
