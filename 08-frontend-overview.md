# 08 — Frontend Deployment Overview

Deploy a Next.js frontend to `https://<YOUR_DOMAIN>` on the same VPS and k3s cluster already running the backend. `www.<YOUR_DOMAIN>` issues a **302 redirect** to `https://<YOUR_DOMAIN>`.

Complete **guides 01–07** (backend running) before starting this series.

---

## Guides in This Series

| Step | Guide | What It Covers |
|------|-------|----------------|
| 9 | `09-frontend-dns.md` | Add apex and www DNS A-records |
| 10 | `10-nextjs-dockerfile.md` | Production Dockerfile + standalone output mode |
| 11 | `11-frontend-jenkins.md` | Jenkins credentials, pipeline job, Jenkinsfile |
| 12 | `12-frontend-manifests.md` | Kubernetes deployment, service, HPA, ingress, www-redirect |
| 13 | `13-frontend-argocd.md` | ArgoCD application, first sync, TLS monitoring |
| 14 | `14-frontend-verify.md` | Smoke tests, redirect check, rollback, ops |

---

## Updated Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         VPS (Ubuntu)                                │
│                                                                     │
│  ┌────────────────────┐   ┌─────────────────────────────────────┐  │
│  │    Docker Engine   │   │          k3s Cluster                │  │
│  │  ┌──────────────┐  │   │                                     │  │
│  │  │   Jenkins    │  │   │  Namespace: argocd                  │  │
│  │  │  (port 8080) │  │   │  └── ArgoCD Server                 │  │
│  │  └──────────────┘  │   │                                     │  │
│  └────────────────────┘   │  Namespace: production              │  │
│                            │  ├── <APP_NAME> (HPA 2–4 pods)    │  │
│                            │  │    backend port                 │  │
│                            │  └── <APP_NAME>-web (HPA 2–3)     │  │
│                            │       port 3000                    │  │
│                            │                                     │  │
│                            │  Nginx Ingress + cert-manager       │  │
│                            └─────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
         │
         │ HTTPS
         ▼
  api.<YOUR_DOMAIN>          → Backend API pods
  <YOUR_DOMAIN>              → Next.js frontend pods (port 3000)
  www.<YOUR_DOMAIN>          → 302 redirect → https://<YOUR_DOMAIN>
  jenkins.<YOUR_DOMAIN>      → Jenkins CI
  argocd.<YOUR_DOMAIN>       → ArgoCD GitOps
```

---

## CI/CD Flow for the Frontend

```
Developer pushes to main branch of the web repository
         │
         ▼
  GitHub webhook fires to Jenkins
         │
         ▼
  Jenkins: docker build (with NEXT_PUBLIC_* build args) → push to GHCR
  Jenkins: clone <APP_NAME>-infra
  Jenkins: update apps/<APP_NAME>-web/deployment.yaml with new tag
  Jenkins: push to <APP_NAME>-infra
         │
         ▼
  ArgoCD detects infra change
  ArgoCD applies apps/<APP_NAME>-web/ to k3s
  k3s pulls new image, performs rolling update (zero downtime)
         │
         ▼
  https://<YOUR_DOMAIN> → new version live
```

---

## Updated Infra Repository Structure

```
<APP_NAME>-infra/
├── namespace.yaml
├── apps/
│   ├── <APP_NAME>/                ← existing backend (unchanged)
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── hpa.yaml
│   │   └── ingress.yaml
│   └── <APP_NAME>-web/            ← NEW — frontend
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── hpa.yaml
│       ├── ingress.yaml
│       └── www-redirect-ingress.yaml
├── argocd/
│   ├── app-<APP_NAME>.yaml        ← existing (unchanged)
│   └── app-<APP_NAME>-web.yaml   ← NEW
└── scripts/
    └── create-secrets.sh
```

---

## Key Design Decisions

| Decision | Choice | Reason |
|----------|--------|--------|
| `NEXT_PUBLIC_*` handling | Baked at build time via `--build-arg` | Next.js inlines these into the JS bundle at compile time; they cannot be injected at runtime without a custom server |
| Build-arg secrets | Jenkins Secret Text credentials | Keeps values out of Dockerfiles and git history |
| www redirect type | 302 (temporary) | Change to `permanent-redirect` annotation for 301 if you want browsers to cache the redirect permanently |
| TLS for `www.<YOUR_DOMAIN>` | cert-manager issues a separate certificate | Browsers validate the cert before following the redirect; a missing cert on www shows a security error before the redirect fires |
| Standalone Next.js | `output: 'standalone'` in next.config.js | Produces a minimal self-contained server — much smaller image, no `node_modules` in the runner stage |

---

> **Start with `09-frontend-dns.md`.**
