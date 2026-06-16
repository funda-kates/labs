## Step 4 — Write a NetworkPolicy

By default, all Pods in a cluster can communicate with each other freely. NetworkPolicies let you restrict this.

Write a policy that allows the `api` Pods to only receive traffic from Pods with the label `app-tier=frontend`:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-ingress-policy
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app-tier: frontend
EOF
```

**Inspect the policy:**

```bash
kubectl describe networkpolicy api-ingress-policy
```

The policy says: *"For Pods with label `app=api`, only allow incoming traffic from Pods with label `app-tier=frontend`. Block everything else."*

> NetworkPolicies are enforced by the CNI plugin (e.g., Calico, Cilium). If the cluster's CNI doesn't support NetworkPolicies, they will be created but not enforced — always verify enforcement.
