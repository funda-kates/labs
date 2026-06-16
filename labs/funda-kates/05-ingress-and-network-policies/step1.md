## Step 1 — Deploy Two Services

Deploy a frontend and an API, each as a Deployment with a ClusterIP Service:

```bash
# Frontend
kubectl create deployment frontend --image=nginxdemos/hello --replicas=2
kubectl expose deployment frontend --port=80

# API (using a different image to distinguish responses)
kubectl create deployment api --image=httpd --replicas=2
kubectl expose deployment api --port=80
```

**Verify both are running:**

```bash
kubectl get deployments
kubectl get svc
```

Both Services are `ClusterIP` — they're only reachable from inside the cluster right now. The Ingress will provide external access via a single entrypoint.

**Label the deployments for easy selection later:**

```bash
kubectl label deployment frontend app-tier=frontend
kubectl label deployment api app-tier=api
```
