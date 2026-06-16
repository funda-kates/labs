## Extension — Scale the StatefulSet

> This step is optional. Complete it if you have time.

**Scale down to 1 replica:**

```bash
kubectl scale statefulset web --replicas=1
```

**Watch the shutdown order:**

```bash
kubectl get pods --watch
```

Pods are terminated in reverse order: `web-2` first, then `web-1`. StatefulSets always scale down in reverse to protect data.

Press `Ctrl+C` once only `web-0` remains.

**Scale back up to 3:**

```bash
kubectl scale statefulset web --replicas=3
kubectl get pods --watch
```

Pods start again in order: `web-1` before `web-2`.

**Check that the PVCs were preserved:**

```bash
kubectl get pvc
```

The PVCs for `web-1` and `web-2` were not deleted when you scaled down — StatefulSets preserve PVCs to protect data. In production you would clean them up manually when decommissioning a StatefulSet.
