## Step 1 — Create a ConfigMap

Create a ConfigMap named `app-config` with two key/value pairs:

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=production \
  --from-literal=APP_LOG_LEVEL=info
```

**Inspect it:**

```bash
kubectl get configmap app-config
kubectl describe configmap app-config
```

Notice the values are stored in plain text — ConfigMaps are not encrypted. Never put passwords or tokens in a ConfigMap.

**View the full YAML:**

```bash
kubectl get configmap app-config -o yaml
```

This is also the format you would use to define the ConfigMap in a manifest file.
