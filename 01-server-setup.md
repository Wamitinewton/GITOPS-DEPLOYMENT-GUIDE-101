# 01 — Server Setup

Prepare the VPS, install k3s, Docker, Jenkins, ArgoCD, Nginx Ingress Controller, and cert-manager.

**Tested on:** Ubuntu 22.04 LTS

---

## 1.1 SSH Into the Server

```bash
ssh root@<VPS_IP>
```

---

## 1.2 System Update and Required Packages

```bash
apt update && apt upgrade -y

apt install -y curl wget git apt-transport-https ca-certificates \
  software-properties-common jq ufw
```

---

## 1.3 Configure the Firewall

```bash
ufw allow 22/tcp       # SSH
ufw allow 80/tcp       # Nginx Ingress HTTP
ufw allow 443/tcp      # Nginx Ingress HTTPS
ufw allow 6443/tcp     # k3s API server
ufw allow 8080/tcp     # Jenkins (direct access during initial setup)
ufw enable
```

> After DNS and TLS are configured (guide 02), all traffic enters via ports 80/443. Port 8080 can be closed once `jenkins.<YOUR_DOMAIN>` is working.

---

## 1.4 Configure Kernel Networking (required for k3s)

```bash
cat <<EOF >> /etc/sysctl.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
fs.inotify.max_user_watches = 524288
fs.inotify.max_user_instances = 512
EOF

sysctl --system
```

---

## 1.5 Install Docker

Jenkins runs as a Docker container outside k3s so it has native Docker socket access for building and pushing images.

```bash
curl -fsSL https://get.docker.com | sh
systemctl enable docker
systemctl start docker
```

Verify:

```bash
docker --version
```

---

## 1.6 Install k3s

k3s is a lightweight Kubernetes distribution. Traefik is disabled because Nginx Ingress Controller handles all traffic routing.

```bash
curl -sfL https://get.k3s.io | sh -s - \
  --write-kubeconfig-mode 644 \
  --disable traefik
```

Wait ~30 seconds, then verify:

```bash
kubectl get nodes
```

Expected:

```
NAME     STATUS   ROLES                  AGE   VERSION
<host>   Ready    control-plane,master   1m    v1.29.x+k3s1
```

Export the kubeconfig permanently:

```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
echo 'export KUBECONFIG=/etc/rancher/k3s/k3s.yaml' >> ~/.bashrc
```

---

## 1.7 Run Jenkins as a Docker Container

```bash
docker run -d \
  --name jenkins \
  --restart=unless-stopped \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /usr/bin/docker:/usr/bin/docker \
  jenkins/jenkins:lts-jdk21
```

> `-v /var/run/docker.sock:/var/run/docker.sock` gives Jenkins the ability to build and push Docker images from inside the container.

Fix Docker socket permissions:

```bash
docker exec -u root jenkins chmod 666 /var/run/docker.sock
```

Get the initial admin password:

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Open `http://<VPS_IP>:8080` in a browser:
1. Paste the admin password.
2. Click **Install suggested plugins**.
3. Create your admin user.
4. Click **Save and Finish**.

Verify Jenkins can run Docker:

```bash
docker exec jenkins docker ps
```

---

## 1.8 Give Jenkins Access to kubectl

Jenkins needs to communicate with the k3s cluster:

```bash
docker exec -u root jenkins mkdir -p /root/.kube
cp /etc/rancher/k3s/k3s.yaml /tmp/k3s.yaml
sed -i "s/127.0.0.1/<VPS_IP>/g" /tmp/k3s.yaml
docker cp /tmp/k3s.yaml jenkins:/root/.kube/config
docker exec -u root jenkins chmod 600 /root/.kube/config
```

---

## 1.9 Install ArgoCD

ArgoCD runs inside k3s and watches the GitOps infra repository.

```bash
kubectl create namespace argocd

kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait for all ArgoCD pods to be ready:

```bash
kubectl wait --for=condition=ready pod \
  --all \
  -n argocd \
  --timeout=180s
```

Disable ArgoCD's internal TLS so Nginx Ingress can handle SSL termination:

```bash
kubectl patch deployment argocd-server -n argocd \
  --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--insecure"}]'
```

Get the initial ArgoCD admin password (save this):

```bash
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath="{.data.password}" | base64 -d
echo
```

Install the ArgoCD CLI:

```bash
curl -sSL -o /usr/local/bin/argocd \
  https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64

chmod +x /usr/local/bin/argocd
```

---

## 1.10 Install Nginx Ingress Controller

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.1/deploy/static/provider/cloud/deploy.yaml
```

Wait for it to be ready:

```bash
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

Verify it is listening on ports 80 and 443:

```bash
kubectl get svc -n ingress-nginx
```

Expected:

```
NAME                       TYPE           CLUSTER-IP     EXTERNAL-IP   PORT(S)
ingress-nginx-controller   LoadBalancer   10.43.x.x      <VPS_IP>      80:xxxxx/TCP,443:xxxxx/TCP
```

---

## 1.11 Install cert-manager

cert-manager automatically provisions and renews Let's Encrypt TLS certificates.

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml
```

Wait for it to be ready:

```bash
kubectl wait --namespace cert-manager \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/instance=cert-manager \
  --timeout=120s
```

---

> **Continue with `02-dns-and-tls.md`.**
