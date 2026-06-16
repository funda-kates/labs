## Step 2 — Create an Ingress

Write an Ingress that routes traffic by path:
- `/web` → frontend Service
- `/api` → api Service

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /web
        pathType: Prefix
        backend:
          service:
            name: frontend
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api
            port:
              number: 80
EOF
```

**Check the Ingress:**

```bash
kubectl get ingress
kubectl describe ingress app-ingress
```

The `ADDRESS` field shows the IP of the Ingress controller. It may take a moment to populate.
