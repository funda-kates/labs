# Lab 03 — ConfigMaps & Secrets

Hardcoding configuration into container images makes them inflexible and unsafe. This lab teaches you to decouple configuration using ConfigMaps and store sensitive values using Secrets.

**What you'll do:**

- Create a ConfigMap and inject its values as environment variables
- Create a Secret and mount it as a file
- Observe how changes to a ConfigMap propagate

**Extension (optional):** Deploy the same application into a second Namespace and verify that Secrets and ConfigMaps don't cross namespace boundaries.

---

**Environment:** A single-node Kubernetes cluster is ready.
