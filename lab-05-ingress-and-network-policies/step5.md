## Extension — Verify Policy Enforcement

> This step is optional. Complete it if you have time.

Deploy a test Pod that does *not* have the `app-tier=frontend` label:

```bash
kubectl run test-pod --image=busybox --restart=Never -- sleep 3600
```

**Get the IP of one of the api Pods:**

```bash
kubectl get pods -l app=api -o wide
```

**Try to reach the api Pod from the test Pod (should be blocked):**

```bash
kubectl exec test-pod -- wget -qO- --timeout=3 http://<API_POD_IP>
```

The request should time out — the NetworkPolicy is blocking it.

**Now try from a frontend Pod (should succeed):**

```bash
# Get a frontend pod name
kubectl get pods -l app=frontend

# Exec into it and try to reach the api pod
kubectl exec -it <FRONTEND_POD_NAME> -- wget -qO- --timeout=3 http://<API_POD_IP>
```

This should succeed because the frontend Pods have the `app-tier=frontend` label that the policy allows.

**Clean up:**

```bash
kubectl delete pod test-pod
```
