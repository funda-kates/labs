## Step 1 — Access the ArgoCD UI

Verify ArgoCD is running:

```bash
kubectl get pods -n argocd
```

All pods should be `Running` or `Completed`. If not, wait another minute.

**Get the initial admin password:**

```bash
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath='{.data.password}' | base64 -d
echo
```

Copy this password.

**Access the ArgoCD UI:**

1. Click **Traffic Port Accessor** in the Killercoda UI
2. Enter port `30080`
3. Log in with username `admin` and the password you just copied

You should see the ArgoCD dashboard with no applications yet.

**Alternatively, use the ArgoCD CLI:**

```bash
# Install the CLI
curl -sSL -o argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x argocd && mv argocd /usr/local/bin/

# Log in
argocd login localhost:30080 --username admin --password $(kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath='{.data.password}' | base64 -d) --insecure
```
