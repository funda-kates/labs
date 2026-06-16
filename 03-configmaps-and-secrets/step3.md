## Step 3 — Create a Secret

Create a Secret named `app-secret` with a database password:

```bash
kubectl create secret generic app-secret \
  --from-literal=DB_PASSWORD=supersecret123
```

**Inspect it:**

```bash
kubectl describe secret app-secret
```

Notice the value is hidden: `DB_PASSWORD: 9 bytes`. Kubernetes won't show Secret values in `describe`.

**To see the actual value, you need to decode the base64:**

```bash
kubectl get secret app-secret -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
```

> Secrets are base64-encoded (not encrypted) by default. Anyone with RBAC access to `get` Secrets in the namespace can read them. In production, use encryption at rest and tools like Sealed Secrets or Vault.
