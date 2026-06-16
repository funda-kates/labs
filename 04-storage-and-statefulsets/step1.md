## Step 1 — Create a PersistentVolumeClaim

A PersistentVolumeClaim (PVC) is a request for storage. Kubernetes binds it to a PersistentVolume (PV) automatically using the default StorageClass.

Create a PVC requesting 100Mi:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 100Mi
EOF
```

**Check its status:**

```bash
kubectl get pvc
```

It may start as `Pending` while the volume is being provisioned. Once it shows `Bound`, a PersistentVolume has been created and attached.

**Look at the PV that was created:**

```bash
kubectl get pv
```

> `ReadWriteOnce` means the volume can only be mounted by one node at a time. Other access modes: `ReadOnlyMany` (many nodes, read-only) and `ReadWriteMany` (many nodes, read-write — requires a network filesystem like NFS or EFS).
