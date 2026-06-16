## Step 4 — Upgrade the Release

Change a value in `my-values.yaml` — reduce the replica count:

```bash
cat <<EOF > my-values.yaml
replicaCount: 1

service:
  type: NodePort

resources:
  limits:
    cpu: 100m
    memory: 128Mi
EOF
```

Apply the upgrade:

```bash
helm upgrade my-nginx bitnami/nginx -f my-values.yaml
```

**Verify:**

```bash
kubectl get deployments
helm history my-nginx
```

You should now be on revision 3 (install, first upgrade, this upgrade).

**Roll back to revision 2:**

```bash
helm rollback my-nginx 2
kubectl get deployments
```

The replica count is back to 3.

**Clean up:**

```bash
helm uninstall my-nginx
kubectl get all
```

All the resources Helm created are gone. This is one of Helm's key advantages — `helm uninstall` removes everything the chart installed.
