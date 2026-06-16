## Step 3 — Override Values

Create a `values.yaml` file to customise the chart:

```bash
cat <<EOF > my-values.yaml
replicaCount: 3

service:
  type: NodePort

resources:
  limits:
    cpu: 100m
    memory: 128Mi
EOF
```

Upgrade the existing release with your custom values:

```bash
helm upgrade my-nginx bitnami/nginx -f my-values.yaml
```

**Verify the changes were applied:**

```bash
kubectl get deployments
kubectl get svc my-nginx
```

The Deployment should now have 3 replicas and the Service should be `NodePort`.

**Check the revision history:**

```bash
helm history my-nginx
```

Helm tracks every install and upgrade as a revision — this is how rollbacks work.
