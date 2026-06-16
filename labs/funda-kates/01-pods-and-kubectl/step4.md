## Step 4 — Exec into the Pod

Open a shell inside the running container:

```bash
kubectl exec -it web -- /bin/bash
```

You're now inside the container. Try a few things:

```bash
# Check the nginx process is running
ps aux

# Make a request to nginx from inside the container
curl localhost
```

You should see the default nginx HTML response.

**Exit the container:**

```bash
exit
```

You're back on the host.

> `kubectl exec` is the equivalent of `docker exec` — useful for debugging, checking environment variables, or inspecting files inside a running container.
