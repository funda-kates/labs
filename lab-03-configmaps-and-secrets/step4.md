## Step 4 — Consume Secret as a Volume Mount

Mount the Secret as files inside a Pod (one file per key):

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: app-with-secret
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "cat /etc/secrets/DB_PASSWORD && sleep 3600"]
    volumeMounts:
    - name: secret-vol
      mountPath: /etc/secrets
      readOnly: true
  volumes:
  - name: secret-vol
    secret:
      secretName: app-secret
  restartPolicy: Never
EOF
```

**Check the output:**

```bash
kubectl logs app-with-secret
```

You should see `supersecret123` printed. The Secret value was decoded from base64 before being written to the file.

**Exec in and browse the mount:**

```bash
kubectl exec -it app-with-secret -- sh
ls /etc/secrets
cat /etc/secrets/DB_PASSWORD
exit
```
