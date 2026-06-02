# 09 — DNS Records for the Frontend

Add two DNS A-records so both the apex domain and the `www` subdomain resolve to the VPS. cert-manager will then issue TLS certificates for both.

---

## 9.1 Get the VPS IP

The frontend uses the same VPS already running the backend. Confirm the public IP:

```bash
curl -4 ifconfig.me
```

---

## 9.2 Add the DNS Records

Log in to your DNS provider and add the following two records for your domain:

| Type | Host | Answer | TTL |
|------|------|--------|-----|
| A | `@` | `<VPS_IP>` | 300 |
| A | `www` | `<VPS_IP>` | 300 |

- The `@` host resolves the apex domain (`<YOUR_DOMAIN>`).
- The `www` host resolves `www.<YOUR_DOMAIN>`.
- TTL 300 (5 minutes) is appropriate during initial setup. Raise to 3600 once stable.

> If you already have a wildcard A-record (`* → <VPS_IP>`), it covers `www` automatically. You still need the `@` record for the apex domain.

---

## 9.3 Verify DNS Propagation

Wait 1–5 minutes, then check:

```bash
dig <YOUR_DOMAIN> A +short
dig www.<YOUR_DOMAIN> A +short
```

Both should return your VPS IP before proceeding.

If you do not have `dig`:

```bash
nslookup <YOUR_DOMAIN>
nslookup www.<YOUR_DOMAIN>
```

---

## 9.4 Verify Port 443 Is Reachable

cert-manager uses an HTTP-01 ACME challenge through port 80. Confirm the Ingress ports are still open:

```bash
ss -tlnp | grep -E ':(80|443)'
```

Expected: both ports show a listener (nginx or k3s). These were opened during backend setup (guide 02) and require no changes.

---

## 9.5 No Changes Required to cert-manager

The `letsencrypt-prod` ClusterIssuer from guide 02 is reused. cert-manager will automatically provision TLS certificates for `<YOUR_DOMAIN>` and `www.<YOUR_DOMAIN>` when the Ingress resources are applied in guide 12.

| Host | TLS Secret Name |
|------|----------------|
| `<YOUR_DOMAIN>` | `<APP_NAME>-web-tls` |
| `www.<YOUR_DOMAIN>` | `<APP_NAME>-web-www-tls` |

---

> **Continue with `10-nextjs-dockerfile.md`.**
