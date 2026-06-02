# 05 — GitOps Infra Repository

Create the `<APP_NAME>-infra` repository on GitHub and populate it with all Kubernetes manifests. ArgoCD watches this repository and applies every change to the cluster automatically.

---

## 5.1 Create the Repository on GitHub

1. Go to your GitHub organization/account → **New repository**.
2. Name: `<APP_NAME>-infra`
3. Visibility: **Public** (ArgoCD can pull without credentials; see `06-argocd-deploy.md` for private repo setup).
4. Do not initialise with a README.
5. Click **Create repository**.

---

## 5.2 Repository Structure

```
<APP_NAME>-infra/
├── namespace.yaml
├── apps/
│   └── <APP_NAME>/
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── hpa.yaml
│       └── ingress.yaml
├── argocd/
│   └── app-<APP_NAME>.yaml
└── scripts/
    └── create-secrets.sh
```

Clone locally and create the structure:

```bash
git clone https://github.com/<YOUR_GITHUB_ORG>/<APP_NAME>-infra.git
cd <APP_NAME>-infra
mkdir -p apps/<APP_NAME> argocd scripts
```

---

## 5.3 namespace.yaml

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
```

---

## 5.4 apps/\<APP_NAME\>/deployment.yaml

> Jenkins automatically rewrites the `image:` tag on every build. Do not edit the tag manually after the initial setup.

Replace `<APP_NAME>`, `<APP_PORT>`, and env var names with values matching your application.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: <APP_NAME>
  namespace: production
  labels:
    app: <APP_NAME>
spec:
  replicas: 2
  selector:
    matchLabels:
      app: <APP_NAME>
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: <APP_NAME>
    spec:
      imagePullSecrets:
        - name: ghcr-secret
      containers:
        - name: <APP_NAME>
          image: ghcr.io/<YOUR_GITHUB_ORG>/<APP_NAME>:latest
          ports:
            - containerPort: <APP_PORT>
          env:
            # Non-sensitive config — set directly
            - name: APP_ENVIRONMENT
              value: "production"
            - name: PORT
              value: "<APP_PORT>"

            # Sensitive config — loaded from Kubernetes Secret
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: <APP_NAME>-secret
                  key: DATABASE_URL
            - name: DATABASE_USERNAME
              valueFrom:
                secretKeyRef:
                  name: <APP_NAME>-secret
                  key: DATABASE_USERNAME
            - name: DATABASE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: <APP_NAME>-secret
                  key: DATABASE_PASSWORD
            - name: JWT_SECRET
              valueFrom:
                secretKeyRef:
                  name: <APP_NAME>-secret
                  key: JWT_SECRET
            # Add all other env vars your application needs, following the same pattern.

            # Optional: rotating API keys from a separate secret
            - name: API_KEY_0
              valueFrom:
                secretKeyRef:
                  name: <APP_NAME>-api-keys
                  key: API_KEY_0
            - name: API_KEY_1
              valueFrom:
                secretKeyRef:
                  name: <APP_NAME>-api-keys
                  key: API_KEY_1

          # Optional: mount a credentials JSON file (e.g., service account key)
          volumeMounts:
            - name: app-credentials
              mountPath: /app/credentials
              readOnly: true

          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              cpu: "2"
              memory: "2Gi"

          # Adapt health check paths to your application's actual endpoints.
          # Spring Boot: /actuator/health/liveness and /actuator/health/readiness
          # Express/Fastify: /health or /healthz
          # Django: a dedicated /health/ view
          livenessProbe:
            httpGet:
              path: /health/live
              port: <APP_PORT>
            initialDelaySeconds: 60
            periodSeconds: 30
            timeoutSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /health/ready
              port: <APP_PORT>
            initialDelaySeconds: 30
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 3

      volumes:
        - name: app-credentials
          secret:
            secretName: <APP_NAME>-credentials-secret
            items:
              - key: credentials.json
                path: credentials.json
```

> Remove the `volumeMounts` and `volumes` blocks if you do not use file-based credentials.

---

## 5.5 apps/\<APP_NAME\>/service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: <APP_NAME>
  namespace: production
  labels:
    app: <APP_NAME>
spec:
  type: ClusterIP
  selector:
    app: <APP_NAME>
  ports:
    - name: http
      port: 80
      targetPort: <APP_PORT>
      protocol: TCP
```

---

## 5.6 apps/\<APP_NAME\>/hpa.yaml

Autoscale between 2 and 4 pods based on CPU and memory utilisation.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: <APP_NAME>-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: <APP_NAME>
  minReplicas: 2
  maxReplicas: 4
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
        - type: Pods
          value: 1
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Pods
          value: 1
          periodSeconds: 120
```

---

## 5.7 apps/\<APP_NAME\>/ingress.yaml

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: <APP_NAME>-ingress
  namespace: production
  annotations:
    kubernetes.io/ingress.class: "nginx"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "300"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "300"
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "60"
    nginx.ingress.kubernetes.io/proxy-buffer-size: "16k"
spec:
  tls:
    - hosts:
        - api.<YOUR_DOMAIN>
      secretName: <APP_NAME>-tls
  rules:
    - host: api.<YOUR_DOMAIN>
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: <APP_NAME>
                port:
                  number: 80
```

---

## 5.8 argocd/app-\<APP_NAME\>.yaml

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: <APP_NAME>
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<YOUR_GITHUB_ORG>/<APP_NAME>-infra.git
    targetRevision: main
    path: apps/<APP_NAME>
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - ApplyOutOfSyncOnly=true
```

---

## 5.9 scripts/create-secrets.sh

A helper script to recreate all secrets — useful when rotating credentials. **Fill in your values and keep this file outside of version control (add to `.gitignore`).**

```bash
#!/usr/bin/env bash
set -euo pipefail

NAMESPACE="production"

# Recreate main application secret
kubectl delete secret <APP_NAME>-secret -n "$NAMESPACE" --ignore-not-found

kubectl create secret generic <APP_NAME>-secret \
  --namespace="$NAMESPACE" \
  --from-literal=DATABASE_URL='FILL_IN' \
  --from-literal=DATABASE_USERNAME='FILL_IN' \
  --from-literal=DATABASE_PASSWORD='FILL_IN' \
  --from-literal=JWT_SECRET='FILL_IN'
  # Add all other keys your application needs

echo "Application secret created."

# Recreate rotating API keys secret (optional)
kubectl delete secret <APP_NAME>-api-keys -n "$NAMESPACE" --ignore-not-found

kubectl create secret generic <APP_NAME>-api-keys \
  --namespace="$NAMESPACE" \
  --from-literal=API_KEY_0='FILL_IN' \
  --from-literal=API_KEY_1='FILL_IN'

echo "API keys secret created."

# Recreate file-based credentials secret (optional)
kubectl delete secret <APP_NAME>-credentials-secret -n "$NAMESPACE" --ignore-not-found

kubectl create secret generic <APP_NAME>-credentials-secret \
  --namespace="$NAMESPACE" \
  --from-file=credentials.json="$(dirname "$0")/../credentials.json"

echo "Credentials file secret created."

# Recreate GHCR pull secret
kubectl delete secret ghcr-secret -n "$NAMESPACE" --ignore-not-found

kubectl create secret docker-registry ghcr-secret \
  --namespace="$NAMESPACE" \
  --docker-server=ghcr.io \
  --docker-username='FILL_IN_GITHUB_USERNAME' \
  --docker-password='FILL_IN_GITHUB_PAT'

echo "GHCR pull secret created."
echo "All secrets recreated successfully."
```

---

## 5.10 Push the Infra Repository

```bash
cd <APP_NAME>-infra
git init
git add .
git commit -m "chore: initial infra setup"
git branch -M main
git remote add origin https://github.com/<YOUR_GITHUB_ORG>/<APP_NAME>-infra.git
git push -u origin main
```

---

> **Continue with `06-argocd-deploy.md`.**
