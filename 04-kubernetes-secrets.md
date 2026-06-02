# 04 — Kubernetes Secrets and Container Registry Auth

Create all Kubernetes secrets the application needs and configure k3s to pull images from a private container registry.

---

## 4.1 Create the Production Namespace

```bash
kubectl create namespace production
```

---

## 4.2 Create the Container Registry Pull Secret

k3s needs credentials to pull private images from GHCR. Replace the placeholders with your GitHub username and PAT.

```bash
kubectl create secret docker-registry ghcr-secret \
  --namespace=production \
  --docker-server=ghcr.io \
  --docker-username=<YOUR_GITHUB_USERNAME> \
  --docker-password=<YOUR_GITHUB_PAT>
```

Verify:

```bash
kubectl get secret ghcr-secret -n production
```

> If you use a different registry (Docker Hub, AWS ECR, GCP Artifact Registry), update `--docker-server` accordingly.

---

## 4.3 Create the Application Secret

This secret holds all sensitive environment variables the application reads at runtime. Adapt the key names to match your application's actual configuration.

Fill in every value before running — do not leave any placeholder.

```bash
kubectl create secret generic <APP_NAME>-secret \
  --namespace=production \
  --from-literal=DATABASE_URL='<YOUR_DB_CONNECTION_STRING>' \
  --from-literal=DATABASE_USERNAME='<YOUR_DB_USER>' \
  --from-literal=DATABASE_PASSWORD='<YOUR_DB_PASSWORD>' \
  --from-literal=REDIS_HOST='<YOUR_REDIS_HOST>' \
  --from-literal=REDIS_PORT='<YOUR_REDIS_PORT>' \
  --from-literal=REDIS_PASSWORD='<YOUR_REDIS_PASSWORD>' \
  --from-literal=JWT_SECRET='<YOUR_JWT_SECRET>' \
  --from-literal=THIRD_PARTY_API_KEY='<YOUR_API_KEY>'
  # Add all env vars your application needs
```

> Generate a strong JWT secret: `openssl rand -base64 64`

Verify:

```bash
kubectl get secret <APP_NAME>-secret -n production
```

---

## 4.4 Create a Secret for Multiple Rotating API Keys (Optional)

If your application rotates through a pool of API keys (e.g., to work around rate limits), store them in a separate secret:

```bash
kubectl create secret generic <APP_NAME>-api-keys \
  --namespace=production \
  --from-literal=API_KEY_0='<KEY_0>' \
  --from-literal=API_KEY_1='<KEY_1>' \
  --from-literal=API_KEY_2='<KEY_2>'
  # Add as many keys as needed
```

Each key maps to a separate environment variable in the pod, allowing the application to cycle through them.

---

## 4.5 Create a File-Based Credentials Secret (Optional)

Some SDKs (e.g., Firebase Admin, Google Cloud) read credentials from a JSON file rather than environment variables. Mount the file into the container via a secret.

```bash
kubectl create secret generic <APP_NAME>-credentials-secret \
  --namespace=production \
  --from-file=credentials.json=/path/to/your/credentials.json
```

The deployment manifest mounts this as a file at `/app/credentials/credentials.json` (see `05-gitops-repo.md`).

---

## 4.6 Verify All Secrets Exist

```bash
kubectl get secrets -n production
```

Expected output (your secret names will vary):

```
NAME                           TYPE                             DATA
ghcr-secret                    kubernetes.io/dockerconfigjson   1
<APP_NAME>-secret              Opaque                           8
<APP_NAME>-api-keys            Opaque                           3
<APP_NAME>-credentials-secret  Opaque                           1
```

---

## 4.7 Test Registry Login from the Server

Confirm Docker can authenticate with GHCR directly:

```bash
echo "<YOUR_GITHUB_PAT>" | docker login ghcr.io -u <YOUR_GITHUB_USERNAME> --password-stdin
```

Expected: `Login Succeeded`

---

## 4.8 Secret Rotation

When you need to update a credential:

```bash
# Delete and recreate the secret
kubectl delete secret <APP_NAME>-secret -n production
kubectl create secret generic <APP_NAME>-secret \
  --namespace=production \
  --from-literal=DATABASE_URL='<NEW_VALUE>' \
  # ... all other keys

# Restart pods to pick up the new secret
kubectl rollout restart deployment/<APP_NAME> -n production
```

Keep a local `create-secrets.sh` script with your keys (never commit it) to make recreation fast. See the helper script in `05-gitops-repo.md`.

---

> **Continue with `05-gitops-repo.md`.**
