## Step 2 — Deploy a Pod with Persistent Storage

Create a Pod that mounts the PVC and writes a file to it:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: data-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "echo 'hello from pod' > /data/hello.txt && sleep 3600"]
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: data-pvc
  restartPolicy: Never
EOF
```

**Wait for it to start:**

```bash
kubectl get pod data-pod --watch
```

Press `Ctrl+C` once status is `Running`.

**Verify the file was written:**

```bash
kubectl exec data-pod -- cat /data/hello.txt
```

You should see `hello from pod`.
