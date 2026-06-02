# 02 — DNS and TLS

Point your domain at the VPS and issue Let's Encrypt certificates via cert-manager.

---

## 2.1 Add DNS A-Records

Log in to your DNS provider and add the following **A records** for your domain, all pointing to your VPS's public IP:

| Host | Type | Value | TTL |
|------|------|-------|-----|
| `api` | A | `<VPS_IP>` | 300 |
| `jenkins` | A | `<VPS_IP>` | 300 |
| `argocd` | A | `<VPS_IP>` | 300 |

> These create `api.<YOUR_DOMAIN>`, `jenkins.<YOUR_DOMAIN>`, and `argocd.<YOUR_DOMAIN>`. Adapt subdomain names to your preference — just keep them consistent throughout the remaining guides.

Wait 2–5 minutes for DNS to propagate, then verify from the server:

```bash
dig +short api.<YOUR_DOMAIN>
dig +short jenkins.<YOUR_DOMAIN>
dig +short argocd.<YOUR_DOMAIN>
```

All three should return your VPS IP.

---

## 2.2 Create the Let's Encrypt ClusterIssuer

This tells cert-manager which ACME server to use and which email to associate with certificates. Replace `<YOUR_EMAIL>` with your real address — Let's Encrypt uses it only to send expiry warnings.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: <YOUR_EMAIL>
    privateKeySecretRef:
      name: letsencrypt-prod-key
    solvers:
      - http01:
          ingress:
            class: nginx
EOF
```

Verify the issuer is ready:

```bash
kubectl get clusterissuer letsencrypt-prod
```

Expected: `READY = True`

---

## 2.3 Create the Ingress for ArgoCD

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: argocd-ingress
  namespace: argocd
  annotations:
    kubernetes.io/ingress.class: "nginx"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "300"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "300"
spec:
  tls:
    - hosts:
        - argocd.<YOUR_DOMAIN>
      secretName: argocd-tls
  rules:
    - host: argocd.<YOUR_DOMAIN>
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: argocd-server
                port:
                  number: 80
EOF
```

---

## 2.4 Expose Jenkins Through Nginx Ingress

Jenkins runs as a Docker container on the host, not inside k3s. Route traffic to it by creating a Kubernetes Service backed by a manual Endpoints object pointing to the host's internal IP.

Get the node's internal IP:

```bash
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
echo "Node IP: $NODE_IP"
```

Create the `tools` namespace, Service, Endpoints, and Ingress:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: tools
---
apiVersion: v1
kind: Service
metadata:
  name: jenkins
  namespace: tools
spec:
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
---
apiVersion: v1
kind: Endpoints
metadata:
  name: jenkins
  namespace: tools
subsets:
  - addresses:
      - ip: $NODE_IP
    ports:
      - port: 8080
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: jenkins-ingress
  namespace: tools
  annotations:
    kubernetes.io/ingress.class: "nginx"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/proxy-body-size: "100m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "600"
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "600"
spec:
  tls:
    - hosts:
        - jenkins.<YOUR_DOMAIN>
      secretName: jenkins-tls
  rules:
    - host: jenkins.<YOUR_DOMAIN>
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: jenkins
                port:
                  number: 80
EOF
```

---

## 2.5 Verify Certificate Issuance

cert-manager issues certificates automatically after the Ingress resources are created. It may take 2–3 minutes.

```bash
kubectl get certificate -n argocd
kubectl get certificate -n tools
```

Both should show `READY = True`. If either stays `False`, check events:

```bash
kubectl describe certificate argocd-tls -n argocd
kubectl describe certificate jenkins-tls -n tools
```

Common causes of failure:
- DNS not yet propagated (wait longer, re-check with `dig`)
- Port 80 blocked by a firewall rule (cert-manager uses HTTP-01 challenge)

---

## 2.6 Verify HTTPS Access

```bash
curl -I https://argocd.<YOUR_DOMAIN>
curl -I https://jenkins.<YOUR_DOMAIN>
```

Both should return `HTTP/2 200` (or a login redirect). Browsers should show a valid Let's Encrypt certificate.

---

> **Continue with `03-jenkins-setup.md`.**
