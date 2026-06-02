# 12 — Frontend Kubernetes Manifests

Add the frontend manifests to the `<APP_NAME>-infra` GitOps repository. ArgoCD watches this path and applies every change automatically.

---

## 12.1 Create the Directory

```bash
cd <APP_NAME>-infra
mkdir -p apps/<APP_NAME>-web
```

---

## 12.2 apps/\<APP_NAME\>-web/deployment.yaml

> Jenkins rewrites the `image:` tag on every build. Do not edit the tag manually after the first push.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: <APP_NAME>-web
  namespace: production
  labels:
    app: <APP_NAME>-web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: <APP_NAME>-web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: <APP_NAME>-web
    spec:
      imagePullSecrets:
        - name: ghcr-secret
      containers:
        - name: <APP_NAME>-web
          image: ghcr.io/<YOUR_GITHUB_ORG>/<APP_NAME>-web:latest
          ports:
            - containerPort: 3000
          env:
            - name: NODE_ENV
              value: "production"
            - name: PORT
              value: "3000"
            - name: HOSTNAME
              value: "0.0.0.0"
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            limits:
              cpu: "1"
              memory: "1Gi"
          livenessProbe:
            httpGet:
              path: /
              port: 3000
            initialDelaySeconds: 30
            periodSeconds: 30
            timeoutSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /
              port: 3000
            initialDelaySeconds: 15
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 3
```

---

## 12.3 apps/\<APP_NAME\>-web/service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: <APP_NAME>-web
  namespace: production
  labels:
    app: <APP_NAME>-web
spec:
  type: ClusterIP
  selector:
    app: <APP_NAME>-web
  ports:
    - name: http
      port: 80
      targetPort: 3000
      protocol: TCP
```

---

## 12.4 apps/\<APP_NAME\>-web/hpa.yaml

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: <APP_NAME>-web-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: <APP_NAME>-web
  minReplicas: 2
  maxReplicas: 3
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

## 12.5 apps/\<APP_NAME\>-web/ingress.yaml

Serves `https://<YOUR_DOMAIN>` and handles TLS via cert-manager.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: <APP_NAME>-web-ingress
  namespace: production
  annotations:
    kubernetes.io/ingress.class: "nginx"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "60"
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "10"
    nginx.ingress.kubernetes.io/configuration-snippet: |
      more_set_headers "X-Frame-Options: SAMEORIGIN";
      more_set_headers "X-Content-Type-Options: nosniff";
      more_set_headers "X-XSS-Protection: 1; mode=block";
      more_set_headers "Referrer-Policy: strict-origin-when-cross-origin";
spec:
  tls:
    - hosts:
        - <YOUR_DOMAIN>
      secretName: <APP_NAME>-web-tls
  rules:
    - host: <YOUR_DOMAIN>
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: <APP_NAME>-web
                port:
                  number: 80
```

---

## 12.6 apps/\<APP_NAME\>-web/www-redirect-ingress.yaml

Issues a **302 redirect** for every request to `www.<YOUR_DOMAIN>` → `https://<YOUR_DOMAIN>`. cert-manager issues a real TLS certificate for `www.<YOUR_DOMAIN>` so browsers never show a security warning before following the redirect.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: <APP_NAME>-web-www-redirect
  namespace: production
  annotations:
    kubernetes.io/ingress.class: "nginx"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/temporal-redirect: "https://<YOUR_DOMAIN>"
    nginx.ingress.kubernetes.io/temporal-redirect-code: "302"
    # Change to permanent-redirect and remove the code annotation for a 301
spec:
  tls:
    - hosts:
        - www.<YOUR_DOMAIN>
      secretName: <APP_NAME>-web-www-tls
  rules:
    - host: www.<YOUR_DOMAIN>
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: <APP_NAME>-web
                port:
                  number: 80
```

> The `backend.service` block is required by the Ingress spec even though Nginx redirects before proxying. Use the web service as the placeholder target.

---

## 12.7 Commit and Push the Manifests

```bash
cd <APP_NAME>-infra

git add apps/<APP_NAME>-web/
git commit -m "feat: add <APP_NAME>-web manifests"
git push origin main
```

ArgoCD will detect the push and sync automatically. The deployment will fail until the image exists — Jenkins must successfully build and push (guide 11) before pods can start.

---

## 12.8 Validate the Manifests (Dry Run)

Pre-validate the YAML before ArgoCD syncs:

```bash
kubectl apply --dry-run=client -f apps/<APP_NAME>-web/ -n production
```

Expected: each resource prints `configured (dry run)` with no errors.

---

> **Continue with `13-frontend-argocd.md`.**
