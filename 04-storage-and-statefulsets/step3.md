## Step 3 — Verify Data Persistence

Delete the Pod:

```bash
kubectl delete pod data-pod
```

The Pod is gone — but the PVC and its data are still there:

```bash
kubectl get pvc
```

Create a new Pod using the same PVC:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: data-pod-2
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "sleep 3600"]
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

**Read the file from the new Pod:**

```bash
kubectl exec data-pod-2 -- cat /data/hello.txt
```

The file is still there. The data survived Pod deletion because it was stored on the PersistentVolume, not inside the container.
