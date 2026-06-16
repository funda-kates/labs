## Step 2 — Create an ArgoCD Application

Replace `<YOUR_GITHUB_USERNAME>` with your GitHub username (you should have forked the template repo before this lab):

```bash
cat <<EOF | kubectl apply -f -
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: lab-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<YOUR_GITHUB_USERNAME>/argocd-lab-app
    targetRevision: HEAD
    path: manifests
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    syncOptions:
    - CreateNamespace=true
EOF
```

**Check the Application in ArgoCD:**

```bash
kubectl get applications -n argocd
```

The status will show `OutOfSync` — ArgoCD has found manifests in the repo but hasn't applied them yet.

**Inspect it in the UI:** You should see `lab-app` listed as `OutOfSync / Healthy (or Missing)` with the full resource tree from the Git repo.
