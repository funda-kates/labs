# Lab 02 — Deployments & Services

In this lab you will deploy a replicated workload using a Deployment, observe self-healing in action, and expose it to external traffic via a Service.

**What you'll do:**

- Create a Deployment with 3 replicas
- Delete a Pod and watch the Deployment replace it automatically
- Expose the Deployment with a NodePort Service
- Access the running application via the Killercoda traffic port accessor

**Extension (optional):** Trigger a rolling update by changing the image tag, then roll back to the previous version.

---

**Environment:** A single-node Kubernetes cluster is ready. No setup needed.
