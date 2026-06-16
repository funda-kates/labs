## Extension — Namespace Isolation

> This step is optional. Complete it if you have time.

Create a second Namespace:

```bash
kubectl create namespace staging
```

Try to reference the `app-config` ConfigMap from the default namespace inside the `staging` namespace:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: staging-app
  namespace: staging
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "env | grep APP && sleep 3600"]
    envFrom:
    - configMapRef:
        name: app-config
  restartPolicy: Never
EOF
```

**Check what happens:**

```bash
kubectl get pods -n staging
kubectl describe pod staging-app -n staging
```

The Pod will fail with `configmap "app-config" not found`. ConfigMaps and Secrets are namespace-scoped — they don't cross namespace boundaries.

**Fix it** by creating the ConfigMap in the `staging` namespace too:

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=staging \
  --from-literal=APP_LOG_LEVEL=debug \
  -n staging
```

Delete and recreate the Pod, then confirm it starts successfully.
