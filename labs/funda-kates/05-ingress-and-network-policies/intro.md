# Lab 05 — Ingress & Network Policies

NodePort Services expose one port per Service. Ingress is a smarter entrypoint — one resource that routes traffic to multiple Services based on hostname or path. This lab also introduces NetworkPolicies to control which Pods can talk to each other.

**What you'll do:**

- Deploy two Services (a frontend and an API)
- Write an Ingress resource that routes `/api` and `/web` to the correct Service
- Verify traffic is routed correctly

**Extension (optional):** Write a NetworkPolicy that restricts a Pod to only accept traffic from specific Pods, then verify it is enforced.

---

**Environment:** A single-node Kubernetes cluster with the nginx Ingress controller pre-installed is ready.

> If the Ingress controller is not yet ready, wait 60 seconds and run `kubectl get pods -n ingress-nginx` to check.
