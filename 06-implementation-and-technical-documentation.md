![Sciam Logo](assets/logo.png)

# Deliverable 6: Implementation and Technical Documentation

## Document Information

- Project: Sciam
- Document: Implementation and Technical Documentation
- Version: 1.0
- Date: 2026-12-09
- Author: [Student Name]

## 1. Introduction

This document explains how Sciam was implemented. It covers the workspace structure, module responsibilities, key code components, data flows, configuration, and build/development setup. It is written as a technical handover document.

## 2. Workspace Structure

The project is organized as sibling repositories/modules under one workspace:

```text
/home/iturn/sciam/
  sciam-auth/     Identity and access platform (Go + web consoles)
  sciam/          Core control plane (Go)
  sciam-agent/    Host agent (Go)
  sciam-secret/   Secret vault service (Go)
  sciam-sdk/      Shared SDK (Go)
  sciam-kit/      Shared service kit (Go)
  sciam-dev/      Local development/deployment harness
  docs/           Shared assets/notes
```

Each module has its own `go.mod`. Local development uses `replace` directives to sibling modules.

## 3. Technology Stack

| Layer | Technology |
|---|---|
| Language | Go |
| Service APIs | REST (JSON), gRPC (protobuf) |
| Auth protocols | OAuth 2.0, OIDC, JWT (RS256), JWKS |
| Databases | PostgreSQL |
| Cache/state | Redis (auth) |
| Container runtime | Docker Engine |
| Local orchestration | Docker Compose, nginx |
| Crypto | AES-256-GCM, SHA-256, TLS/mTLS, RSA/ECDSA keys |
| Observability | OpenTelemetry, Prometheus, structured logs (`slog`) |
| Migrations | goose (core/secret), GORM migration runner (auth) |

## 4. sciam-auth Implementation

### 4.1 Entry Point

- `cmd/server/main.go`: minimal entry point; calls `run()`.
- `cmd/server/bootstrap.go`: orchestrates startup.

### 4.2 Bootstrap Sequence

Implemented order in `run()`:

1. Initialize bootstrap logger.
2. Load config (`config.Init()`).
3. Initialize OTel logging provider.
4. Rebuild configured logger.
5. Log production/development security posture.
6. Initialize telemetry/tracing/metrics.
7. Initialize JWT keys from env (if configured).
8. Initialize DB and Redis.
9. Run migrations.
10. Run seeders (idempotent baseline permissions/roles/templates/branding).
11. Wire app (`app.NewApp`) and server application.
12. Bootstrap email config from env (only if missing active config).
13. Ensure DB-backed signing key when env key absent.
14. Configure JTI checker (Redis denylist + DB revocation store).
15. Start background workers.
16. Start REST server.

### 4.3 Key Implementation Areas

- `internal/app/`: domain wiring/adapters.
- `internal/oauth/`: OAuth/OIDC logic.
- `internal/platform/jwt`: JWT key handling.
- `internal/platform/crypto`: encryption utilities.
- `internal/platform/runner`: migrations/seeders.
- `internal/platform/security`: rate limiter.
- `internal/platform/telemetry`: OTel.
- `internal/server`: HTTP server and routes.
- `web/console`, `web/identity`: frontend SPAs (embedded in release build).
- `migrations/`: database schema.

### 4.4 Important Runtime Behavior

- Production mode is default and enforces stricter security.
- JTI revocation uses Redis for fast path and DB for authoritative revocation.
- Email SMTP bootstrap is idempotent and encrypts stored password.

## 5. sciam-secret Implementation

### 5.1 Entry Point

- `cmd/secretd/main.go`: calls `run()`.
- `cmd/secretd/bootstrap.go`: startup sequence.

### 5.2 Bootstrap Sequence

1. Load and validate config.
2. Setup redacting logger.
3. Apply API limits.
4. Construct root key provider (before DB).
5. Build key ring.
6. Connect DB and run migrations.
7. Register active root key in DB.
8. Ensure default scope (optional).
9. Resolve authz guard (sdk/authz).
10. Build auditor, notifier/webhook dispatcher, app service.
11. Configure reaper/rotation loops as enabled.
12. Serve HTTP and gRPC.

### 5.3 Crypto Implementation

- `internal/crypto`: root key providers and key ring.
- Per-version DEK encrypts secret value with AES-256-GCM.
- AAD binds `(tenant UUID, secret UUID, version)`.
- KEK wraps DEK.
- Cloud KMS providers include config validation and boot self-test (wrap+unwrap probe).
- Plaintext values use redacted type to avoid accidental logging.

### 5.4 Data and API

- `internal/store`: repository and service (Postgres).
- `internal/httpapi`: REST API.
- `internal/grpcserver`: gRPC API.
- `internal/api`: DTO/limits/business interface.
- `migrations/`: schema.

### 5.5 Supporting Features

- Audit (`internal/audit`)
- Webhooks (`internal/webhook`)
- Dynamic credential provisioning/reaping (`internal/dynamic`)
- Setup mode (`internal/setup`)
- Leader election for background loops (`internal/leader`)

## 6. sciam-core Implementation

### 6.1 Entry Point

- `cmd/server/main.go`: handles `readyz` probe mode and normal run.
- `cmd/server/bootstrap.go`: startup orchestration.

### 6.2 Bootstrap Sequence

1. Load config and initialize telemetry/logging.
2. Create signal-aware context.
3. Connect Postgres pool and run migrations.
4. Verify immutable deployment mode stamp.
5. Resolve verifier/guards (HTTP and gRPC).
6. Wire app domain services.
7. Start dependency convergence loop.
8. Start auth setup orchestrator (if enabled).
9. Start secret setup orchestrator (gated on auth completion).
10. Start steward runner.
11. Start supervisor loop.
12. Serve REST and AgentGateway gRPC concurrently.

### 6.3 Domain Modules

- `internal/tenant`, `project`, `service`, `provider`, `agent`, `resource`, `event`.
- `internal/setup`: setup orchestration.
- `internal/authctrl` and `internal/steward`: control catalog convergence.
- `internal/secretctrl`: secret integration.
- `internal/supervisor`: availability supervision.
- `internal/grpcserver`: AgentGateway service.
- `internal/server`: REST router/server.

### 6.4 Resource Model

Resource contains:
- identity (UUID, MRN fields)
- kind/name
- spec (desired state JSON)
- status (observed JSON)
- state and health
- generation and observed_generation
- metadata/timestamps

`UpdateSpec` validates spec, increments generation, and re-arms reconciliation.
`UpdateStatus` stores agent-reported observed state.

### 6.5 AgentGateway

Proto: `proto/sciam/core/v1/core.proto`

RPCs:
- Enroll
- Register
- Heartbeat
- PullWork
- ReportStatus

This is the core-to-agent contract for pull-based execution.

## 7. sciam-agent Implementation

### 7.1 Entry Point

- `cmd/agentd/main.go`: calls `run()`.
- `cmd/agentd/bootstrap.go`: full bootstrap.

### 7.2 Bootstrap Sequence

1. Load config and logging.
2. Require control plane address outside dev.
3. Require agent UUID outside dev when core is configured.
4. Build docker runtime driver and ping engine.
5. Resolve core transport credentials (TLS/plain-dev rule).
6. Ensure enrollment (join token + CSR) when needed.
7. Load/build outbound credentials (private-key JWT preferred).
8. Resolve inbound gRPC guard.
9. Start gRPC service, HTTP health server, and worker loops.

### 7.3 Docker Driver

File: `internal/runtime/docker/driver.go`

Key behavior:
- Implements `kit/runtime.Runtime`.
- `Ensure()` uses ownership label (`sciam.resource`) and spec hash (`sciam.spec-hash`).
- Creates/starts missing workload.
- Keeps matching workload; restarts if exited.
- Replaces workload when spec hash changes.
- `List()` is label-scoped only; refuses empty label filter.
- `Remove()` can remove named volumes only when explicitly requested.
- Registry credentials are resolved from env refs, not from spec payload.

### 7.4 Worker

File: `internal/worker/worker.go`

Loops:
- Registration loop with backoff.
- Heartbeat loop (independent ticker).
- Pull/reconcile loop.
- Drift loop.

Offline behavior:
- Tracks consecutive pull failures.
- After threshold enters offline mode.
- Supervises cached system-tier work.
- On recovery, re-registers and resumes normal flow.

### 7.5 Spec Envelope

Work item spec format:

```json
{"workload": { /* runtime.WorkloadSpec */ }, "tier": "system", "teardown": false}
```

Legacy bare workload spec is accepted for compatibility.

## 8. sciam-sdk Implementation

### 8.1 Auth Package

- Verifier fetches JWKS and validates JWT signature/issuer/audience.
- Claims expose subject/tenant/scopes.
- Middleware injects claims into context.

### 8.2 Authz Package

- Guard supports `enforced`, `dev-open`, `unavailable` modes.
- Maps routes/methods to required permissions.
- Applies actor-kind constraint before permission check.
- Uses action check or MRN-level `Allows()` when resource resolved.
- Exposes stable denial codes.

### 8.3 Credentials and Secret Client

- Supports static token, client credentials, private-key JWT.
- Provides secret service client wiring.

## 9. sciam-kit Implementation

Packages:
- `config`: env config loading.
- `log`: structured logging setup.
- `server`: HTTP/gRPC bootstrap and run.
- `authz`: middleware/interceptor PEP.
- `setup`: setup gating/state.
- `secret`: secret-provider abstraction.
- `runtime`: runtime interface (`WorkloadSpec`, `WorkloadStatus`, `Runtime`).

## 10. sciam-dev Implementation

Key files:
- `sciam`: launcher script.
- `docker-compose.yml`: profiles and services.
- `build/Dockerfile`, `build/Dockerfile.dockerignore`: multi-repo build.
- `nginx/`: local routing/TLS.
- `scripts/`: helper scripts.

Profiles:
- `sciam` (core stack)
- `all` (auth + core)
- `all-observed` (adds observability)

## 11. Configuration and Secrets

Configuration is environment-driven. Representative variables:

- Auth/Core/Secret DB settings (`DB_*`)
- Auth settings (`AUTH_JWKS_URL`, `AUTH_ISSUER`, `AUTH_AUDIENCE`, token URL)
- Secret root key settings (`SECRET_ROOT_KEY_PROVIDER`, key vars)
- Core settings (`CORE_ADDR`, setup vars, secret base URL)
- Agent settings (`AGENT_UUID`, `CORE_ADDR`, join token/cert paths, intervals)

Sensitive values are passed via env/secret files and never hardcoded.

## 12. Build and Run (Developer)

Example local commands:

```bash
# core stack
./sciam up --profile=sciam -d --build

# auth + core
./sciam up --profile=all -d --build

# stop
./sciam down
```

Module tests (examples executed during documentation):

```bash
cd sciam-sdk && go test ./...
cd sciam-kit && go test ./...
cd sciam-agent && go test ./internal/statecache ./internal/coreclient ./internal/grpcserver ./internal/worker ./internal/runtime/docker -count=1
```

## 13. Implementation Challenges and Solutions

| Challenge | Solution |
|---|---|
| Multi-repo dependency wiring | Local `replace` directives and dev Docker build context strategy |
| Secure service trust | Shared JWKS verification + authz guard |
| Secret leakage risk | Envelope encryption, redacted plaintext type, no secrets in logs |
| Agent liveness during reconcile | Separate heartbeat loop |
| Control-plane outage | Offline cache and system-tier supervision |
| Setup dependency ordering | Core orchestrates auth first, then secret (gated) |

## 14. Conclusion

The implementation delivers the planned Sciam components with clear boundaries and working integration paths. The codebase is modular, testable, and deployable in a local environment, and it includes the key security and reliability controls required by the project objectives.
