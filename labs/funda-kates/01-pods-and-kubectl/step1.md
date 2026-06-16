## Step 1 — Explore the Cluster

Before deploying anything, let's understand the environment.

**Check the nodes:**

```bash
kubectl get nodes
```

You should see one node in `Ready` state.

**Check the cluster info:**

```bash
kubectl cluster-info
```

**Look at the system components:**

```bash
kubectl get pods -n kube-system
```

These are the control plane Pods — you'll see the API server, controller manager, scheduler, etcd, and CoreDNS.

> The `-n kube-system` flag means "in the kube-system namespace". Without `-n`, kubectl always looks in the `default` namespace.

Once you can see the nodes and the system pods, move on to Step 2.
