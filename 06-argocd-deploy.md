# 06 — ArgoCD Deploy

Register the infra repository with ArgoCD, create the application, and trigger the first build.

---

## 6.1 Log In to ArgoCD via CLI

```bash
argocd login argocd.<YOUR_DOMAIN> \
  --username admin \
  --password <INITIAL_ADMIN_PASSWORD> \
  --grpc-web
```

> Use `--grpc-web` because ArgoCD is behind Nginx Ingress with HTTP (not gRPC) passthrough.

Change the admin password immediately:

```bash
argocd account update-password \
  --current-password <INITIAL_ADMIN_PASSWORD> \
  --new-password <NEW_SECURE_PASSWORD>
```

---

## 6.2 Register the Infra Repository

For a **public** infra repo, no credentials are needed:

```bash
argocd repo add https://github.com/<YOUR_GITHUB_ORG>/<APP_NAME>-infra.git
```

For a **private** infra repo, pass your GitHub PAT:

```bash
argocd repo add https://github.com/<YOUR_GITHUB_ORG>/<APP_NAME>-infra.git \
  --username <YOUR_GITHUB_USERNAME> \
  --password <YOUR_GITHUB_PAT>
```

Verify:

```bash
argocd repo list
```

Expected: status `Successful`

---

## 6.3 Apply the Namespace

```bash
kubectl apply -f namespace.yaml
```

---

## 6.4 Create the ArgoCD Application

Apply the manifest from the infra repo:

```bash
kubectl apply -f argocd/app-<APP_NAME>.yaml
```

Watch ArgoCD detect and sync the application:

```bash
argocd app get <APP_NAME>
```

You can also open `https://argocd.<YOUR_DOMAIN>` in a browser and watch the deployment tree appear.

---

## 6.5 Trigger the First Jenkins Build

The cluster has no image yet — ArgoCD will report `ImagePullBackOff` until Jenkins runs at least once and pushes an image to the registry.

1. Open `https://jenkins.<YOUR_DOMAIN>`.
2. Click your pipeline job.
3. Click **Build Now**.
4. Watch **Console Output** — it should:
   - Build the Docker image.
   - Push `ghcr.io/<YOUR_GITHUB_ORG>/<APP_NAME>:1` and `:latest` to GHCR.
   - Clone the infra repo, update `deployment.yaml` with tag `1`, and push.

---

## 6.6 Watch ArgoCD Sync

Once Jenkins pushes to the infra repo, ArgoCD will detect the change within 3 minutes (its default polling interval) and automatically apply the new deployment.

Force an immediate sync if you do not want to wait:

```bash
argocd app sync <APP_NAME>
```

Watch the rollout:

```bash
kubectl rollout status deployment/<APP_NAME> -n production
```

---

## 6.7 Verify the Application is Live

```bash
kubectl get pods -n production
```

Expected — both pods running:

```
NAME                          READY   STATUS    RESTARTS   AGE
<APP_NAME>-7d9f8b6c4b-abc12   1/1     Running   0          2m
<APP_NAME>-7d9f8b6c4b-xyz34   1/1     Running   0          2m
```

Test the health endpoint (adapt path to your application):

```bash
curl https://api.<YOUR_DOMAIN>/health
```

---

## 6.8 ArgoCD Application Status

```bash
argocd app list
```

Expected:

```
NAME        CLUSTER                         NAMESPACE   PROJECT  STATUS  HEALTH   SYNCPOLICY
<APP_NAME>  https://kubernetes.default.svc  production  default  Synced  Healthy  Auto
```

---

> **Continue with `07-operations.md`.**
