# 07 — Operations

Verification checklist, daily operational commands, scaling, rollback, secret rotation, and troubleshooting.

---

## 7.1 Access Points

| Service | URL |
|---------|-----|
| API | `https://api.<YOUR_DOMAIN>/` |
| Health | `https://api.<YOUR_DOMAIN>/health` |
| Jenkins | `https://jenkins.<YOUR_DOMAIN>` |
| ArgoCD | `https://argocd.<YOUR_DOMAIN>` |

---

## 7.2 Full Verification Checklist

Run these after initial deployment and after any major change:

```bash
# Pods are running
kubectl get pods -n production

# Service exists
kubectl get svc -n production

# Ingress has an address
kubectl get ingress -n production

# TLS certificate is ready
kubectl get certificate <APP_NAME>-tls -n production

# HPA is active
kubectl get hpa -n production

# ArgoCD is in sync
argocd app get <APP_NAME>

# Health check
curl https://api.<YOUR_DOMAIN>/health
```

---

## 7.3 The Full GitOps Loop

1. Push a change to any file in the application repository.
2. GitHub webhook triggers Jenkins automatically.
3. Jenkins builds a new Docker image tagged with the build number and pushes to GHCR.
4. Jenkins updates `apps/<APP_NAME>/deployment.yaml` in the infra repo with the new tag.
5. ArgoCD detects the infra repo change and rolls out the new pods with zero downtime.
6. Hit `https://api.<YOUR_DOMAIN>` — the update is live.

Typical time from push to live: **3–5 minutes**.

---

## 7.4 Useful Day-to-Day Commands

```bash
# Watch pods in real time
kubectl get pods -n production -w

# Stream application logs
kubectl logs -n production deployment/<APP_NAME> -f

# Stream logs from a specific pod
kubectl logs -n production <POD_NAME> -f

# Describe a pod (useful for debugging startup failures)
kubectl describe pod -n production -l app=<APP_NAME>

# Check HPA status and current replica count
kubectl get hpa <APP_NAME>-hpa -n production

# Check events in the production namespace (sorted by time)
kubectl get events -n production --sort-by='.lastTimestamp'

# Force ArgoCD to sync immediately
argocd app sync <APP_NAME>

# Check ArgoCD sync history
argocd app history <APP_NAME>

# Trigger a rolling restart (re-pulls secrets, picks up config changes)
kubectl rollout restart deployment/<APP_NAME> -n production

# Check rollout status
kubectl rollout status deployment/<APP_NAME> -n production

# View Jenkins container logs
docker logs jenkins --tail=100 -f

# Restart Jenkins container
docker restart jenkins

# Check k3s system logs
journalctl -u k3s -f

# Check all TLS certificates across namespaces
kubectl get certificates -A

# Check Nginx Ingress logs
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller -f
```

---

## 7.5 Manual Scaling

The HPA handles automatic scaling, but you can override it:

```bash
# Scale to 3 pods immediately
kubectl scale deployment/<APP_NAME> -n production --replicas=3
```

The HPA will take back control after the stabilisation window (5 minutes for scale-down by default).

---

## 7.6 Rolling Back a Deployment

**Option A — Roll back to the previous Kubernetes revision (fast):**

```bash
kubectl rollout undo deployment/<APP_NAME> -n production
```

**Option B — Roll back via GitOps (recommended — keeps Git as source of truth):**

1. Edit `apps/<APP_NAME>/deployment.yaml` in the infra repo.
2. Change the `image:` tag back to the previous build number.
3. Commit and push.
4. ArgoCD deploys the previous version automatically within ~3 minutes.

You can also use the ArgoCD UI: **History and Rollback → select revision → Rollback**.

---

## 7.7 Rotating a Secret

When you need to update a credential:

```bash
# Delete the old secret
kubectl delete secret <APP_NAME>-secret -n production

# Recreate with new values (keep scripts/create-secrets.sh up to date)
bash scripts/create-secrets.sh

# Restart pods to pick up the new secret
kubectl rollout restart deployment/<APP_NAME> -n production
```

---

## 7.8 Monitoring Resource Usage

```bash
# Node resource usage
kubectl top nodes

# Pod resource usage
kubectl top pods -n production

# Check if HPA has reached max replicas
kubectl describe hpa <APP_NAME>-hpa -n production
```

---

## 7.9 Cleanup

Remove all components from the cluster:

```bash
# Remove the application
kubectl delete namespace production

# Remove ArgoCD
kubectl delete namespace argocd

# Stop Jenkins
docker stop jenkins && docker rm jenkins

# Uninstall k3s completely
/usr/local/bin/k3s-uninstall.sh
```

---

## 7.10 Troubleshooting Reference

| Symptom | Diagnostic Command | Common Cause |
|---------|-------------------|--------------|
| Pods in `Pending` | `kubectl describe pod -n production <pod>` | Insufficient CPU/memory on the node |
| Pods in `CrashLoopBackOff` | `kubectl logs -n production <pod> --previous` | Bad env var, missing secret, application startup error |
| `ImagePullBackOff` | `kubectl describe pod -n production <pod>` | Registry pull secret wrong, or image not pushed yet |
| ArgoCD `OutOfSync` | `argocd app diff <APP_NAME>` | Manual change made directly in cluster; let ArgoCD self-heal |
| Certificate `READY=False` | `kubectl describe cert <APP_NAME>-tls -n production` | DNS not propagated, or port 80 blocked for HTTP-01 challenge |
| Jenkins webhook not firing | GitHub repo → Settings → Webhooks → check recent delivery | Firewall blocking inbound webhook, wrong URL, or missing trailing slash on `/github-webhook/` |
| HPA not scaling | `kubectl describe hpa -n production` | metrics-server not running, or resource requests not set in deployment |
