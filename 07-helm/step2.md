## Step 2 — Install a Chart

Install the `bitnami/nginx` chart with default values:

```bash
helm install my-nginx bitnami/nginx
```

The format is: `helm install <release-name> <chart>`. The release name is how you'll refer to this installation.

**Check the release:**

```bash
helm list
```

**Check what Kubernetes resources it created:**

```bash
kubectl get all -l app.kubernetes.io/instance=my-nginx
```

Helm created a Deployment, a Service, and possibly other resources — all from a single command.

**Get the installation notes:**

```bash
helm status my-nginx
```

The notes section shows how to access the application (the chart maintainer writes these).
