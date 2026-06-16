## Step 3 — Verify Path-Based Routing

Get the Ingress controller's address:

```bash
kubectl get ingress app-ingress -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

If that's empty, get the NodePort of the Ingress controller Service instead:

```bash
kubectl get svc -n ingress-nginx ingress-nginx-controller
```

**Test the routing:**

```bash
# Should reach the frontend (nginx-demos/hello)
curl http://<INGRESS_IP>/web

# Should reach the API (httpd default page)
curl http://<INGRESS_IP>/api
```

The responses should be different, confirming the Ingress is routing to the correct backend based on the path.

> The `rewrite-target: /` annotation in the Ingress strips the `/web` and `/api` prefix before forwarding to the backend Service, so the backend receives a request to `/` rather than `/web`.
