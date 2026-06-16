## Extension — Create Your Own Chart

> This step is optional. Complete it if you have time.

Create a new chart scaffold:

```bash
helm create my-app
ls my-app/
```

Helm generates the full chart structure: `Chart.yaml`, `values.yaml`, and a `templates/` directory with example manifests.

**Simplify it** — delete the generated templates and replace with the manifests from Lab 02:

```bash
rm -rf my-app/templates/*

# Deployment
cat <<EOF > my-app/templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-web
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}-web
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}-web
    spec:
      containers:
      - name: nginx
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        ports:
        - containerPort: 80
EOF

# Service
cat <<EOF > my-app/templates/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-web
spec:
  type: {{ .Values.service.type }}
  selector:
    app: {{ .Release.Name }}-web
  ports:
  - port: 80
    targetPort: 80
EOF

# Values
cat <<EOF > my-app/values.yaml
replicaCount: 2

image:
  repository: nginx
  tag: latest

service:
  type: NodePort
EOF
```

**Validate the templates render correctly:**

```bash
helm template my-app ./my-app
```

**Install it:**

```bash
helm install my-app ./my-app
kubectl get all
```

**Override a value at install time:**

```bash
helm install my-app-prod ./my-app --set replicaCount=5 --set service.type=ClusterIP
```
