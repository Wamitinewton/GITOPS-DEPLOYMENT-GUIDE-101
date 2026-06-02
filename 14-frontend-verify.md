# 14 — Frontend Verification and Operations

Confirm the website is live, TLS works, the www redirect fires correctly, and the end-to-end CI/CD pipeline is functioning.

---

## 14.1 DNS and TLS Checklist

```bash
# Both must return your VPS IP
dig <YOUR_DOMAIN> A +short
dig www.<YOUR_DOMAIN> A +short

# TLS cert must be valid and issued by Let's Encrypt
curl -v https://<YOUR_DOMAIN> 2>&1 | grep -E 'subject|issuer|expire'
curl -v https://www.<YOUR_DOMAIN> 2>&1 | grep -E 'subject|issuer|expire'
```

Expected issuer: `C = US, O = Let's Encrypt`

---

## 14.2 Verify the 302 Redirect

```bash
curl -I https://www.<YOUR_DOMAIN>
```

Expected response:

```
HTTP/2 302
location: https://<YOUR_DOMAIN>
```

Also test the plain HTTP path (Nginx Ingress redirects HTTP → HTTPS by default):

```bash
curl -I http://www.<YOUR_DOMAIN>
```

Expected:

```
HTTP/1.1 301 Moved Permanently
location: https://www.<YOUR_DOMAIN>/
```

Then the HTTPS → 302 redirect chain completes to `https://<YOUR_DOMAIN>`.

---

## 14.3 Smoke Test the Website

```bash
# Should return HTTP 200
curl -o /dev/null -s -w "%{http_code}" https://<YOUR_DOMAIN>
```

Open `https://<YOUR_DOMAIN>` in a browser and verify:
- [ ] Page loads without console errors.
- [ ] No mixed-content warnings (all resources served over HTTPS).
- [ ] Authentication flows complete (sign-in, OAuth, etc.).
- [ ] API calls reach `https://api.<YOUR_DOMAIN>` (check the Network tab in DevTools).
- [ ] WebSocket connections establish if the app uses them.

---

## 14.4 Verify Pod Health

```bash
# Both pods should be Running
kubectl get pods -n production -l app=<APP_NAME>-web

# No unexpected restarts or OOMKilled events
kubectl describe pods -n production -l app=<APP_NAME>-web | grep -E 'Restart|OOM|State'

# HPA shows current/desired replicas
kubectl get hpa <APP_NAME>-web-hpa -n production
```

---

## 14.5 End-to-End CI/CD Test

Push a trivial visible change to the website `main` branch (e.g. a comment in a component file):

1. Jenkins `<APP_NAME>-web` job starts within seconds.
2. Docker build completes (faster with layer cache after the first build).
3. `ghcr.io/<YOUR_GITHUB_ORG>/<APP_NAME>-web:<new-tag>` appears in GHCR packages.
4. `apps/<APP_NAME>-web/deployment.yaml` in the infra repo is updated with the new tag.
5. ArgoCD detects the infra change and triggers a rolling update.
6. New pods come up, old pods terminate — zero downtime.
7. Hard-refresh `https://<YOUR_DOMAIN>` — the change is live.

---

## 14.6 View Application Logs

```bash
# Tail logs from all frontend pods
kubectl logs -n production -l app=<APP_NAME>-web --tail=100 -f

# Logs from a single pod
kubectl get pods -n production -l app=<APP_NAME>-web
kubectl logs -n production <POD_NAME> --tail=100
```

---

## 14.7 Roll Back a Bad Deploy

**Via ArgoCD UI (recommended):**

1. Open `https://argocd.<YOUR_DOMAIN>` → `<APP_NAME>-web`.
2. Click **History and Rollback**.
3. Find the last known-good revision and click **Rollback**.

**Via kubectl:**

```bash
kubectl rollout undo deployment/<APP_NAME>-web -n production
kubectl rollout status deployment/<APP_NAME>-web -n production
```

**Pin a specific build tag (permanent):**

Edit `apps/<APP_NAME>-web/deployment.yaml` in the infra repo, replace the image tag with the known-good build number, commit, and push. ArgoCD applies it automatically.

---

## 14.8 Force a Rebuild Without a Code Change

To produce a new Docker image and deploy without touching source code:

1. Jenkins → `<APP_NAME>-web` → **Build Now**.

This generates a new image tag, updates the infra manifest, and triggers a rollout.

---

## 14.9 Update a `NEXT_PUBLIC_*` Environment Variable

Because `NEXT_PUBLIC_*` values are baked into the image at build time, updating one requires a new build:

1. Update the relevant credential in **Jenkins → Manage Jenkins → Credentials**.
2. Trigger a new build of `<APP_NAME>-web` (manually or by pushing a commit).
3. The new image contains the updated value.

---

## 14.10 Resource and Scaling

```bash
# Current replica count
kubectl get deployment <APP_NAME>-web -n production

# HPA scaling activity
kubectl describe hpa <APP_NAME>-web-hpa -n production

# Resource usage per pod
kubectl top pods -n production -l app=<APP_NAME>-web
```

---

## 14.11 Full Domain Summary

| URL | Behaviour |
|-----|-----------|
| `https://<YOUR_DOMAIN>` | Frontend — serves the Next.js app |
| `https://www.<YOUR_DOMAIN>` | 302 redirect → `https://<YOUR_DOMAIN>` |
| `http://<YOUR_DOMAIN>` | 301 redirect → `https://<YOUR_DOMAIN>` (Nginx Ingress default) |
| `http://www.<YOUR_DOMAIN>` | 301 → `https://www.<YOUR_DOMAIN>` → 302 → `https://<YOUR_DOMAIN>` |
| `https://api.<YOUR_DOMAIN>` | Backend API (existing, unchanged) |
| `https://jenkins.<YOUR_DOMAIN>` | Jenkins CI (existing, unchanged) |
| `https://argocd.<YOUR_DOMAIN>` | ArgoCD GitOps (existing, unchanged) |

---

> **Deployment complete. Your application is live.**
