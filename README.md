# Production Deployment: k3s + Jenkins + ArgoCD

A complete GitOps CI/CD guide for deploying containerized applications to a VPS using **k3s** (lightweight Kubernetes), **Jenkins** (CI), **ArgoCD** (GitOps), and **GitHub Container Registry (GHCR)**.

Covers two independent deployment series:
- **Part 1** — Any backend API or service (7 guides)
- **Part 2** — A Next.js frontend app on the same cluster (7 guides)

---

## Architecture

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
│                            │  ├── <APP_NAME> (HPA: 2–4 pods)   │  │
│                            │  └── <APP_NAME>-web (HPA: 2–3)    │  │
│                            │                                     │  │
│                            │  Nginx Ingress + cert-manager       │  │
│                            │  (ports 80/443 on host)             │  │
│                            └─────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
         │
         │ HTTPS (Let's Encrypt)
         ▼
  api.<YOUR_DOMAIN>          → Backend API pods
  <YOUR_DOMAIN>              → Frontend web pods
  www.<YOUR_DOMAIN>          → 302 redirect → https://<YOUR_DOMAIN>
  jenkins.<YOUR_DOMAIN>      → Jenkins CI
  argocd.<YOUR_DOMAIN>       → ArgoCD GitOps
```

## CI/CD Flow

```
Developer pushes to main branch
         │
         ▼
  GitHub webhook fires
         │
         ▼
  Jenkins pulls code
  Jenkins: docker build → docker push to GHCR
  Jenkins: clone <APP_NAME>-infra
  Jenkins: update deployment.yaml with new image tag
  Jenkins: push to <APP_NAME>-infra
         │
         ▼
  ArgoCD detects <APP_NAME>-infra changed
  ArgoCD applies deployment.yaml to k3s
  k3s pulls new image from GHCR
  k3s performs rolling update (zero downtime)
         │
         ▼
  https://api.<YOUR_DOMAIN> → new version live
```

---

## Part 1 — Backend / API Service

| Step | Guide | What It Covers |
|------|-------|----------------|
| 1 | `01-server-setup.md` | VPS prep, k3s, Docker, Jenkins, ArgoCD, Nginx Ingress, cert-manager |
| 2 | `02-dns-and-tls.md` | DNS A-records, Nginx Ingress routes, Let's Encrypt TLS |
| 3 | `03-jenkins-setup.md` | Jenkins plugins, credentials, pipeline job, GitHub webhook |
| 4 | `04-kubernetes-secrets.md` | Container registry pull secret, application secrets |
| 5 | `05-gitops-repo.md` | Create `<APP_NAME>-infra` repo with all Kubernetes manifests |
| 6 | `06-argocd-deploy.md` | Register repo, create ArgoCD application, first deploy |
| 7 | `07-operations.md` | Verification, monitoring, rollback, daily ops, troubleshooting |

## Part 2 — Next.js Frontend (add after Part 1 is live)

| Step | Guide | What It Covers |
|------|-------|----------------|
| 8 | `08-frontend-overview.md` | Updated architecture, design decisions |
| 9 | `09-frontend-dns.md` | DNS A-records for apex and www |
| 10 | `10-nextjs-dockerfile.md` | Next.js Dockerfile + standalone output mode |
| 11 | `11-frontend-jenkins.md` | Jenkins credentials, pipeline job, Jenkinsfile |
| 12 | `12-frontend-manifests.md` | Kubernetes deployment, service, HPA, ingress, www-redirect |
| 13 | `13-frontend-argocd.md` | ArgoCD application, first sync, TLS monitoring |
| 14 | `14-frontend-verify.md` | Smoke tests, redirect check, rollback, ops |

---

## Prerequisites

- A VPS running Ubuntu 22.04+ with at least 8 GB RAM and a public IPv4 address
- A domain name you control (any registrar)
- A GitHub account and a container registry (GHCR is used throughout; adapt for other registries)
- Basic familiarity with Linux, Docker, and Kubernetes concepts

## Resource Sizing Reference

| Component | Typical RAM |
|-----------|------------|
| k3s system | ~800 MB |
| ArgoCD | ~500 MB |
| Jenkins (Docker container) | ~1.5–2 GB |
| Nginx Ingress + cert-manager | ~256 MB |
| App pods (2× at limit) | scales with your app |

> On a 12 GB VPS, a backend (2 GB/pod limit) + frontend (1 GB/pod limit) each at 2 replicas leaves ~2–3 GB headroom for HPA scale-up. Size accordingly.

## Repository Layout Convention

These guides assume two GitHub repositories:

| Repository | Purpose |
|------------|---------|
| `<YOUR_GITHUB_ORG>/<APP_NAME>` | Application source code |
| `<YOUR_GITHUB_ORG>/<APP_NAME>-infra` | GitOps Kubernetes manifests (ArgoCD watches this) |

The infra repository is public by default so ArgoCD can pull without credentials. If you make it private, see `06-argocd-deploy.md` for credential setup.

---

> **Start with `01-server-setup.md`.**
