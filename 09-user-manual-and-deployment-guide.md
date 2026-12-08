![Sciam Logo](assets/logo.png)

# Deliverable 9: User Manual and Deployment Guide

## Document Information

- Project: Sciam
- Document: User Manual and Deployment Guide
- Version: 1.0
- Date: 2026-12-09
- Author: [Student Name]

## 1. Introduction

This document explains how to deploy, configure, use, and troubleshoot Sciam. It is written for an operator or evaluator with basic Linux and Docker knowledge. It covers local development/demo deployment and production-oriented guidance.

## 2. System Overview

Sciam has four main services:

- sciam-auth: identity and access platform (login, tokens, admin console).
- sciam-secret: secret vault (encrypted secrets API).
- sciam-core: control plane (resources/agents API and AgentGateway).
- sciam-agent: host agent (pulls work and runs Docker workloads).

Supporting modules:
- sciam-sdk and sciam-kit: libraries used by services.
- sciam-dev: local compose/launcher environment.

## 3. Prerequisites

### 3.1 Hardware

- 4 CPU cores recommended
- 8 GB RAM minimum (more comfortable for full stack)
- 10+ GB free disk space

### 3.2 Software

- Linux OS
- Docker Engine and Docker Compose plugin
- Go 1.26+ (for building/testing from source)
- curl and jq
- Git

### 3.3 Network/Local DNS

For local demo with hostnames, add entries to `/etc/hosts` as instructed by the sciam-dev setup (for example `console.sciam.local`, `console.secret.sciam.local`, auth hosts in quickstart).

## 4. Workspace Layout

```text
/home/iturn/sciam/
  sciam-auth/
  sciam/
  sciam-agent/
  sciam-secret/
  sciam-sdk/
  sciam-kit/
  sciam-dev/
```

## 5. Quick Demo (Core Control Loop)

This demo runs the core stack (core + agent + secret + DBs) and shows a container being converged.

### 5.1 Start the Stack

```bash
cd /home/iturn/sciam/sciam-dev
./sciam up --profile=sciam -d --build
```

### 5.2 Check Services

```bash
docker compose --profile sciam ps
curl localhost:9080/healthz
curl localhost:9080/readyz | jq
```

Expected:
- health returns `{"status":"ok"}` (or equivalent healthy response)
- readiness shows dependency status

### 5.3 Create a Resource

```bash
B=http://localhost:9080/api/v1
TEN=$(curl -s -XPOST $B/tenants  -d '{"name":"system","is_system":true}' | jq -r .data.tenant_uuid)
PRJ=$(curl -s -XPOST $B/projects -d "{\"tenant_uuid\":\"$TEN\",\"name\":\"default\"}" | jq -r .data.project_uuid)
RES=$(curl -s -XPOST $B/resources -d "{\"project_uuid\":\"$PRJ\",\"kind\":\"container\",\"name\":\"web\",\"spec\":{\"image\":\"nginx:alpine\",\"name\":\"sciam-web\"}}" | jq -r .data.resource_uuid)
```

### 5.4 Verify Convergence

```bash
sleep 8
curl -s $B/resources/$RES | jq '.data | {state, observed_generation, status}'
docker ps --filter name=sciam-web
```

Expected:
- resource state becomes `running`
- container `sciam-web` is running on the host Docker engine

### 5.5 Stop the Stack

```bash
./sciam down
```

To remove volumes too:

```bash
./sciam clean
```

## 6. Full Local Platform (Auth + Core)

### 6.1 Start

```bash
cd /home/iturn/sciam/sciam-dev
./sciam up --profile=all -d --build
```

### 6.2 Access Consoles

- Core console: `https://console.sciam.local`
- Secret console: `https://console.secret.sciam.local`

(Requires local hosts/certs as configured by sciam-dev.)

### 6.3 Observed Profiles

- `sciam`: core + agent + secret only
- `all`: adds auth
- `all-observed`: adds Prometheus/Grafana/SigNoz

## 7. sciam-auth Quickstart (Standalone Local)

From `sciam-auth/README.md` quickstart flow:

1. Download quickstart files (`docker-compose.yml`, `.env.example`, `nginx.conf`, `setup.sh`).
2. Prepare env and certs:

```bash
cp .env.example .env
chmod +x setup.sh && ./setup.sh
```

3. Add hosts entries (example):

```text
127.0.0.1 console.auth.sciam.local identity.auth.sciam.local console-api.auth.sciam.local identity-api.auth.sciam.local
```

4. Start:

```bash
docker compose up -d
```

5. Open setup wizard:

- `https://console.auth.sciam.local/setup/tenant`

Create first tenant and admin.

## 8. Configuration Guide

### 8.1 Common Environment Variables

#### Auth (examples)
- `APP_ENV` (`production` or `development`)
- `DB_*` (database connection)
- Redis settings
- `JWT_PRIVATE_KEY` / related key settings (or DB key generation)
- `AUTH_JWKS_URL`, `AUTH_ISSUER`, `AUTH_AUDIENCE` (for services verifying tokens)

#### Core
- `DB_*`
- `AUTH_JWKS_URL`, `AUTH_ISSUER`, `AUTH_AUDIENCE`, `AUTH_TOKEN_URL`
- `SECRET_BASE_URL`
- setup-related variables (`SETUP_ENABLED`, token/client settings)
- `DEPLOYMENT_MODE` (immutable once stamped)

#### Secret
- DB settings
- `SECRET_ROOT_KEY_PROVIDER` and provider-specific key settings
- `AUTH_JWKS_URL`, `AUTH_ISSUER`, `AUTH_AUDIENCE`
- webhook/reaper/rotation settings

#### Agent
- `APP_ENV`
- `CORE_ADDR`
- `AGENT_UUID`
- `AGENT_JOIN_TOKEN` (first enrollment only)
- `AGENT_CLIENT_CERT_FILE`, `AGENT_CLIENT_KEY_FILE`, `AGENT_CLIENT_CA_FILE`
- `CORE_TLS_CA_FILE`, `CORE_TLS_SERVER_NAME`
- `AUTH_JWKS_URL`, `AUTH_ISSUER`, `AUTH_AUDIENCE`
- `AUTH_TOKEN_URL`, `AGENT_CLIENT_ID`, `AGENT_CLIENT_PRIVATE_KEY_FILE` or `AGENT_CLIENT_SECRET`
- `POLL_INTERVAL`, `HEARTBEAT_INTERVAL`, `DRIFT_INTERVAL`, `OFFLINE_THRESHOLD`

### 8.2 Secret Handling Rules

- Do not commit `.env` files with real secrets.
- Use file permissions `0600` for secret env files and private keys.
- Do not pass join tokens on command line.
- Delete `AGENT_JOIN_TOKEN` after successful enrollment.

## 9. Agent Setup (Systemd Style)

This is the production-oriented host setup summary.

1. Create service user and docker group membership:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin sciam
sudo usermod -aG docker sciam
```

2. Install binary and unit file (from packaging assets).

3. Create env file:

```bash
sudo install -d -m 0755 /etc/sciam
sudo install -m 0600 agent.env.example /etc/funbinet/sciam-agent.env
sudo editor /etc/funbinet/sciam-agent.env
```

4. Set required values (`AGENT_UUID`, `CORE_ADDR`, enrollment/auth settings).

5. Start service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now sciam-agent
```

6. Check logs:

```bash
journalctl -u sciam-agent -f
```

## 10. Using Sciam (Operator Tasks)

### 10.1 Create Tenant and Project (Core API)

Use POST requests to:
- `/api/v1/tenants`
- `/api/v1/projects`
- `/api/v1/resources`

### 10.2 Create a Resource

Example container resource spec:

```json
{
  "project_uuid": "<project-uuid>",
  "kind": "container",
  "name": "web",
  "spec": {
    "image": "nginx:alpine",
    "name": "sciam-web"
  }
}
```

### 10.3 Check Resource State

```bash
curl -s http://localhost:9080/api/v1/resources/<resource_uuid> | jq
```

Look for:
- `state` (pending/running/failed etc.)
- `observed_generation`
- `health`
- `status`

### 10.4 Create and Read Secrets (Secret API)

Use the secret service API/UI (authorized) to:
- create project/environment/folder
- create secret
- read/reveal secret
- rotate/update version

(Exact endpoint paths depend on deployed API routes; use OpenAPI/console for discovery.)

## 11. Monitoring and Health Checks

### 11.1 Core
- `GET /healthz` (liveness)
- `GET /readyz` (readiness, dependencies)

### 11.2 Agent
- `GET :8091/healthz`
- `GET :8091/readyz`

### 11.3 Auth
- health/metrics endpoints (per auth config)
- OIDC discovery endpoint

## 12. Troubleshooting

| Problem | Possible Cause | What to Check |
|---|---|---|
| Agent starts but does nothing | `CORE_ADDR` missing (dev) or misconfigured | agent logs, env file, `APP_ENV` |
| Agent refuses to start (prod) | missing `CORE_ADDR` or `AGENT_UUID` | systemd env, logs |
| Agent cannot enroll | bad/missing join token or CA/TLS config | token validity, cert paths, core logs |
| Core not ready | auth/secret/db dependency failing | `/readyz` output, service logs |
| Secret service fails at boot | missing/invalid root key | `SECRET_ROOT_KEY_PROVIDER` and key vars |
| Resource stays pending | no agent, no matching work pull, bad spec | agent logs, core resource status, docker engine |
| Docker container not created | Docker engine unreachable | `docker ps`, agent permissions/docker group |
| Auth email not sent | SMTP config/network blocked | SMTP settings, port connectivity, logs |
| Permission denied API calls | missing/invalid token or scope/permission | token claims, authz mapping, audience/issuer |

## 13. Backup and Recovery (Basic)

### 13.1 Backup

- Backup PostgreSQL databases for auth, secret, and core.
- Backup agent state dir (`/var/lib/sciam-agent`) if needed (contains identity/cache).
- Backup config/env files securely.

### 13.2 Recovery

- Restore databases.
- Restore config and certs.
- Start services in order or let core converge.
- Verify `/healthz` and `/readyz`.

## 14. Production Recommendations

- Use `APP_ENV=production`.
- Enforce TLS and DB SSL.
- Keep management/control ports internal.
- Use secret manager/KMS for root keys.
- Restrict env file permissions.
- Monitor logs and readiness.
- Run regular backup/restore drills.

## 15. Conclusion

This manual provides the practical steps to run and demonstrate Sciam. The core demo proves the main control loop, while the full stack enables identity and secret integration. For defense, the recommended demo is: start stack, show health/readiness, create resource, show agent convergence, show resource status update.
