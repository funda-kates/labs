## Step 2 — Consume ConfigMap as Environment Variables

Create a Pod that reads all keys from `app-config` as environment variables:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: app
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

**Wait for it to start, then check the logs:**

```bash
kubectl logs app
```

You should see `APP_ENV=production` and `APP_LOG_LEVEL=info` printed.

**Exec in and check directly:**

```bash
kubectl exec -it app -- sh
echo $APP_ENV
exit
```

> Note: If you update the ConfigMap after the Pod starts, environment variables are *not* updated — the Pod must be restarted to pick up changes. Volume-mounted ConfigMaps update automatically (covered in Step 4).
