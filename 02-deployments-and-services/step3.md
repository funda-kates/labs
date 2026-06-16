## Step 3 — Expose with a Service

Create a NodePort Service to expose the Deployment:

```bash
kubectl expose deployment web --type=NodePort --port=80
```

**Check the Service:**

```bash
kubectl get svc web
```

The output will look like this:

```
NAME   TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
web    NodePort   10.96.xx.xxx   <none>        80:3xxxx/TCP   5s
```

The `3xxxx` number is the NodePort — Kubernetes assigned a random port in the 30000–32767 range. Note it down for the next step.

**How does the Service know which Pods to route to?**

```bash
kubectl describe svc web
```

Look at the `Selector` field. The Service uses `app=web` to find Pods — the same label the Deployment put on them. A selector mismatch is the most common reason a Service doesn't work.
