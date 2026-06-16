## Step 1 — Add a Helm Repository

Helm charts are distributed via repositories. Add the Bitnami repository — one of the most widely used public chart collections:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

**Browse available charts:**

```bash
helm search repo bitnami | head -20
```

**Search for a specific chart:**

```bash
helm search repo bitnami/nginx
```

You'll see the chart version and the app version (the nginx version it deploys).

**Inspect a chart before installing:**

```bash
helm show chart bitnami/nginx
helm show values bitnami/nginx | head -40
```

`helm show values` prints the full list of configurable settings and their defaults. This is the reference you'll use when writing your own `values.yaml`.
