## Step 4 — Access the Application

You now have a Service with a NodePort. To access it in your browser:

1. Click **Traffic Port Accessor** in the Killercoda UI (top of the terminal panel)
2. Enter the NodePort number from the previous step (the `3xxxx` value)
3. Click **Access**

You should see the default nginx welcome page.

**Alternatively, from the terminal:**

```bash
# Get the NodePort
NODE_PORT=$(kubectl get svc web -o jsonpath='{.spec.ports[0].nodePort}')

# Get the node IP
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[0].address}')

# Curl the application
curl http://$NODE_IP:$NODE_PORT
```

You should see the nginx HTML response.
