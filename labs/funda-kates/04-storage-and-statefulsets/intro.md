# Lab 04 — Storage & StatefulSets

Container filesystems are ephemeral — data written inside a container is gone when the Pod restarts. This lab teaches you to attach persistent storage and explores when to use StatefulSets instead of Deployments.

**What you'll do:**

- Create a PersistentVolumeClaim to request storage from the cluster
- Deploy a Pod that writes data to the persistent volume
- Delete the Pod and verify the data is still there when it restarts

**Extension (optional):** Deploy a StatefulSet, observe the ordered pod naming, and scale it up and down.

---

**Environment:** A single-node Kubernetes cluster is ready. The cluster has a default StorageClass that provisions volumes automatically.
