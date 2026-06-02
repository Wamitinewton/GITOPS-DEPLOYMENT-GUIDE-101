# 10 — Next.js Production Dockerfile

Create a production-optimised multi-stage Dockerfile for the Next.js frontend and enable the `standalone` output mode required by the runner stage.

---

## 10.1 Enable Standalone Output in next.config.js

Open `next.config.js` (or `next.config.ts`) in the website repository root and add `output: 'standalone'`:

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'standalone',
  // ...rest of your existing config
};

module.exports = nextConfig;
```

**Why this matters:** `standalone` makes Next.js produce a self-contained `server.js` with only the files it actually needs. The Docker runner stage copies only that output — no `node_modules`, no source code. The final image is typically 200–400 MB instead of 1+ GB.

Commit this change before running any Docker build.

---

## 10.2 Dockerfile

Place this file at the root of the website repository alongside `package.json`.

The builder stage accepts `NEXT_PUBLIC_*` values as build arguments. Jenkins injects them at CI time (see guide 11) — never hard-code sensitive values here.

```dockerfile
# ─── Stage 1: dependencies ───────────────────────────────────────────────────
FROM node:20-alpine AS deps
WORKDIR /app

COPY package.json package-lock.json* ./
RUN npm ci --frozen-lockfile

# ─── Stage 2: builder ────────────────────────────────────────────────────────
FROM node:20-alpine AS builder
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Declare every NEXT_PUBLIC_* variable your app needs.
# Values are injected by Jenkins at build time; never hard-code secrets here.
ARG NEXT_PUBLIC_API_URL
ARG NEXT_PUBLIC_APP_ENV
# Add more ARGs here as your application requires them.

ENV NEXT_PUBLIC_API_URL=$NEXT_PUBLIC_API_URL
ENV NEXT_PUBLIC_APP_ENV=$NEXT_PUBLIC_APP_ENV
# Mirror each ARG as an ENV var so Next.js picks it up during build.

ENV NEXT_TELEMETRY_DISABLED=1

RUN npm run build

# ─── Stage 3: runner ─────────────────────────────────────────────────────────
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

RUN addgroup --system --gid 1001 nodejs && \
    adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public

COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

CMD ["node", "server.js"]
```

---

## 10.3 Add .dockerignore

Place this at the repository root to keep the build context small:

```
node_modules
.next
.git
.gitignore
*.md
.env
.env.*
Dockerfile
.dockerignore
```

---

## 10.4 Verify the Build Locally (Optional)

Test the Docker build on your local machine before pushing to CI. Use placeholder values — the goal is to confirm the build succeeds, not that the app functions end-to-end.

```bash
docker build \
  --build-arg NEXT_PUBLIC_API_URL=https://api.example.com \
  --build-arg NEXT_PUBLIC_APP_ENV=production \
  -t <APP_NAME>-web:local-test .
```

Run the image and confirm the app starts on port 3000:

```bash
docker run --rm -p 3000:3000 <APP_NAME>-web:local-test
```

Visit `http://localhost:3000`. If the page loads, the Dockerfile is correct.

---

## 10.5 Commit to the Website Repository

```bash
git add Dockerfile .dockerignore next.config.js
git commit -m "chore: add production Dockerfile and standalone output"
git push origin main
```

---

## 10.6 GHCR Image Path

The website image will be published to:

```
ghcr.io/<YOUR_GITHUB_ORG>/<APP_NAME>-web:<build-number>
ghcr.io/<YOUR_GITHUB_ORG>/<APP_NAME>-web:latest
```

The Kubernetes deployment references the build-number tag (not `latest`) so ArgoCD can track exact versions.

---

## 10.7 Troubleshooting Build Issues

**`npm ci` fails with peer dependency errors**

Add `--legacy-peer-deps` to the `npm ci` command in the deps stage:
```dockerfile
RUN npm ci --frozen-lockfile --legacy-peer-deps
```

**`.next/standalone` directory missing**

The runner stage `COPY` fails with "file not found". Ensure `next.config.js` has `output: 'standalone'` committed and pushed before triggering the build.

**Docker build runs out of memory**

The Next.js compiler is memory-intensive. If the build OOMs on a constrained VPS, increase the Node.js heap in the builder stage:
```dockerfile
ENV NODE_OPTIONS="--max-old-space-size=4096"
RUN npm run build
```

---

> **Continue with `11-frontend-jenkins.md`.**
