## Step 4 — Explore a StatefulSet

StatefulSets are like Deployments but for stateful workloads. Each Pod gets a stable, predictable name and its own PVC.

Create a simple StatefulSet:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  selector:
    matchLabels:
      app: web
  serviceName: web
  replicas: 3
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Mi
EOF
```

**Watch the Pods come up:**

```bash
kubectl get pods --watch
```

Notice they are created in order: `web-0` first, then `web-1`, then `web-2`. They won't start until the previous one is `Running`.

Press `Ctrl+C` when all three are running.

**Check the PVCs:**

```bash
kubectl get pvc
```

Each Pod got its own PVC (`data-web-0`, `data-web-1`, `data-web-2`). These are not shared.
