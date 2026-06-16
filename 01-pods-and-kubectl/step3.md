## Step 3 — Inspect the Pod

**Quick overview — add `-o wide` to see the node and IP:**

```bash
kubectl get pods -o wide
```

**Detailed description:**

```bash
kubectl describe pod web
```

Scroll through the output. Key fields to notice:
- `Node` — which node the Pod scheduled onto
- `Containers` → `Image` — the image being run
- `Events` — what happened during startup (image pull, container creation, start)

**View the logs:**

```bash
kubectl logs web
```

Nginx logs its startup output. You'll see a few lines ending with `start worker processes`. The container is healthy.
