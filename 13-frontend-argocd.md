# 13 — ArgoCD Application for the Frontend

Register the frontend application in ArgoCD so it watches `apps/<APP_NAME>-web/` in the infra repository and applies every change to the cluster automatically.

---

## 13.1 Add the ArgoCD Application Manifest

Create `argocd/app-<APP_NAME>-web.yaml` in the infra repository:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: <APP_NAME>-web
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<YOUR_GITHUB_ORG>/<APP_NAME>-infra.git
    targetRevision: main
    path: apps/<APP_NAME>-web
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

Commit and push:

```bash
git add argocd/app-<APP_NAME>-web.yaml
git commit -m "feat: add ArgoCD application for <APP_NAME>-web"
git push origin main
```

---

## 13.2 Apply the Application to the Cluster

SSH into the VPS and apply the manifest:

```bash
kubectl apply -f argocd/app-<APP_NAME>-web.yaml
```

Alternatively, use the ArgoCD CLI:

```bash
argocd app create \
  --name <APP_NAME>-web \
  --repo https://github.com/<YOUR_GITHUB_ORG>/<APP_NAME>-infra.git \
  --path apps/<APP_NAME>-web \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace production \
  --sync-policy automated \
  --auto-prune \
  --self-heal
```

---

## 13.3 Trigger the First Sync

In the ArgoCD UI at `https://argocd.<YOUR_DOMAIN>`:

1. Find the `<APP_NAME>-web` application card.
2. Click **Sync** → **Synchronize**.

ArgoCD will apply all five manifests from `apps/<APP_NAME>-web/`:
- `deployment.yaml`
- `service.yaml`
- `hpa.yaml`
- `ingress.yaml`
- `www-redirect-ingress.yaml`

---

## 13.4 Expected Sync State

After the first sync succeeds:

| Resource | Kind | Expected Status |
|----------|------|-----------------|
| `<APP_NAME>-web` | Deployment | Healthy |
| `<APP_NAME>-web` | Service | Healthy |
| `<APP_NAME>-web-hpa` | HorizontalPodAutoscaler | Healthy |
| `<APP_NAME>-web-ingress` | Ingress | Healthy |
| `<APP_NAME>-web-www-redirect` | Ingress | Healthy |

Overall application status should be **Synced** and **Healthy**.

---

## 13.5 Monitor TLS Certificate Issuance

cert-manager automatically requests TLS certificates from Let's Encrypt for both `<YOUR_DOMAIN>` and `www.<YOUR_DOMAIN>`. This takes 1–3 minutes.

```bash
kubectl get certificate -n production
kubectl describe certificate <APP_NAME>-web-tls -n production
kubectl describe certificate <APP_NAME>-web-www-tls -n production
```

Wait until `READY = True` for both before testing in a browser.

If a certificate is stuck in `False` after 5 minutes, check the challenge:

```bash
kubectl get challenge -n production
kubectl describe challenge -n production
```

The most common cause is DNS not yet propagated. Confirm:

```bash
dig <YOUR_DOMAIN> A +short
dig www.<YOUR_DOMAIN> A +short
```

---

## 13.6 Watch the Pod Rollout

```bash
kubectl rollout status deployment/<APP_NAME>-web -n production
```

Expected:

```
deployment "<APP_NAME>-web" successfully rolled out
```

Check pods:

```bash
kubectl get pods -n production -l app=<APP_NAME>-web
```

Both pods should show `Running` with `READY 1/1`.

---

> **Continue with `14-frontend-verify.md`.**
