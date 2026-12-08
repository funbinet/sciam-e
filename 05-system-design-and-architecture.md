![Sciam Logo](assets/logo.png)

# Deliverable 5: System Design and Architecture Document

## Document Information

- Project: Sciam
- Document: System Design and Architecture
- Version: 1.0
- Date: 2026-12-09
- Author: [Student Name]

## 1. Introduction

This document describes the design of Sciam. It explains the architecture, components, data design, interfaces, security design, and key decisions. It is intended to show how the requirements in the SRS are implemented.

## 2. Design Goals

The design follows these goals:

1. Clear separation of responsibilities.
2. Secure by default in production.
3. Consistent trust and authorization model.
4. Reliable control loop with observable state.
5. Self-hosted deployment with manageable complexity.
6. Extensibility (for example runtime drivers and secret providers).

## 3. High-Level Architecture

Sciam is a service-oriented platform with four runtime services and two shared libraries.

```text
+--------------------+        +--------------------+
|  Admin / Operator  |        |      End User      |
+---------+----------+        +---------+----------+
          |                             |
          v                             v
+--------------------+        +--------------------+
|  sciam-auth        |<------>|  sciam-auth        |
|  Console (UI)      |        |  Identity (UI)     |
+---------+----------+        +---------+----------+
          |                             |
          +-------------+---------------+
                        v
              +----------------------+
              |     sciam-auth       |
              |  (Identity/AuthZ)    |
              |  REST/OIDC/gRPC      |
              +----+-----------+-----+
                   |           |
         JWKS/Token verify     Setup/Control RPC
                   |           |
        +----------+--+     +--+-------------------+
        |             |     |                      |
        v             v     v                      v
+---------------+  +---------------+      +------------------+
| sciam-secret  |  |  sciam-core   |<---->|  sciam-agent     |
|  Vault API    |  | Control Plane | gRPC |  Host Executor   |
|  gRPC/HTTP    |  | REST + gRPC   | pull |  Docker Driver   |
+-------+-------+  +-------+-------+      +--------+---------+
        |                  |                       |
        v                  v                       v
+---------------+  +---------------+      +------------------+
| PostgreSQL    |  | PostgreSQL    |      | Docker Engine    |
+---------------+  +---------------+      | + local state    |
                                          +------------------+

Shared libraries:
- sciam-sdk: token verification, credentials, authz guard, MRN, secret client
- sciam-kit: config/log/server/setup/runtime primitives
```

## 4. Component Design

### 4.1 sciam-auth

Responsibility: identity authority and access control.

Main subcomponents:
- Config/bootstrap (`cmd/server`, `internal/platform/config`)
- Database and migrations (GORM/Postgres)
- Redis client/cache/rate-limit support
- JWT key management and JWKS
- OAuth2/OIDC handlers
- User/tenant/role/permission/policy services
- MFA, federation, session management
- Audit logging and webhooks
- Setup and gRPC services
- Console and identity web assets (embedded)

Design notes:
- Auth is the token issuer; other services verify tokens using JWKS.
- Setup flow is used for first-time bootstrap.
- In production, security settings are enforced by config.

### 4.2 sciam-secret

Responsibility: secure secret storage and delivery.

Main subcomponents:
- Config and logging (redacting handler)
- Root key provider and key ring (`internal/crypto`)
- Postgres store and migrations
- Secret service (CRUD/versioning/scope)
- HTTP and gRPC APIs
- Authz guard (sdk/authz permission map)
- Audit and webhook notifier
- Dynamic credential provisioner and reaper
- Setup service

Design notes:
- Plaintext values are handled as redacted objects.
- Version rows are append-only.
- AAD binds ciphertext to tenant/secret/version.

### 4.3 sciam-core

Responsibility: control plane and desired-state management.

Main subcomponents:
- Config, telemetry, logging
- Postgres pool (pgx) and goose migrations
- Domain services: tenant/project/service/provider/agent/resource/event
- REST server
- AgentGateway gRPC server
- Setup orchestrators (auth and secret)
- Steward runner (catalog convergence)
- Supervisor loop (availability)
- Secret client integration

Design notes:
- Core stores desired state and observed state.
- Core does not execute workloads directly; agent does.
- Readiness exposes dependency state.

### 4.4 sciam-agent

Responsibility: host-side reconciliation.

Main subcomponents:
- Config and bootstrap
- Docker runtime driver (`internal/runtime/docker`)
- Core client (AgentGateway)
- Enrollment (join token + CSR)
- Worker loops (register, heartbeat, pull/reconcile, drift)
- State cache
- Inbound AgentService gRPC
- HTTP health/ready server

Design notes:
- Outbound-only to core.
- System-tier workloads cached locally for offline survival.
- Bounded reconcile concurrency.

### 4.5 sciam-sdk

Responsibility: shared client-side and enforcement primitives.

Packages:
- `auth`: verifier, claims, middleware, discovery.
- `authz`: guard, permissions map, MRN checks, actor-kind enforcement.
- `secret`: secret client.
- `mrn`: MRN parsing/helpers.
- root: SDK wiring and credentials/token sources.

### 4.6 sciam-kit

Responsibility: shared service framework.

Packages:
- `config`, `log`, `server`, `authz`, `setup`, `secret`, `runtime`.

The `runtime.Runtime` interface is the contract used by the agent docker driver.

## 5. Data Design

### 5.1 Auth Data (Conceptual)

Main entities:
- Tenant
- User
- Role
- Permission
- RolePermission
- Client/Application
- Session/Refresh token
- Signing key metadata
- Federation identity/link
- Audit event
- Webhook config/event delivery

### 5.2 Secret Data (Conceptual)

Main entities:
- Tenant (mirror reference)
- Project
- Environment
- Folder (materialized path)
- Secret (metadata/current pointer)
- SecretVersion (append-only encrypted payload)
- RootKey
- Audit/Webhook records

Secret version fields (conceptual): secret_id, version, kek_id, nonce, ciphertext, checksum, created metadata.

### 5.3 Core Data (Conceptual)

Main entities:
- ControlPlane (install/deployment mode)
- Tenant
- Project
- Service
- Provider
- Agent (uuid, tenant, status, endpoint, version, capabilities, join token hash, bound subject, last seen)
- Resource (uuid, project, kind, name, mrn fields, spec, status, state, generation, observed_generation, health)
- Event

### 5.4 MRN Design

MRN (Managed Resource Name) identifies resources in a stable, policy-friendly form.

Example shape (conceptual):
```text
mrn:<service>:<tenant>:<project>:<resource-type>/<resource-path>
```

Uses:
- secret scoping and permission checks
- resource identity in control plane
- consistent authorization decisions

## 6. Interface Design

### 6.1 AgentGateway (Core gRPC)

Service: `AgentGatewayService` (`proto/sciam/core/v1/core.proto`)

Methods:
- `Enroll(EnrollRequest) returns (EnrollResponse)`
- `Register(RegisterRequest) returns (RegisterResponse)`
- `Heartbeat(HeartbeatRequest) returns (HeartbeatResponse)`
- `PullWork(PullWorkRequest) returns (PullWorkResponse)`
- `ReportStatus(ReportStatusRequest) returns (ReportStatusResponse)`

Why this interface:
- small and explicit
- supports pull model
- separates enrollment from steady-state operations
- carries only needed work/status fields

### 6.2 Core REST

Core exposes REST endpoints for tenant/project/service/provider/agent/resource/event/setup/steward/capabilities/health.
The router composes handlers and applies the authz guard.

### 6.3 Secret APIs

Secret exposes HTTP and gRPC APIs for setup, scope management, secret CRUD/version operations, and admin operations. Access is guarded by sdk/authz permission map.

### 6.4 Auth Interfaces

Auth exposes OIDC discovery and OAuth2 endpoints, management APIs, and setup/service gRPC interfaces used by core.

## 7. Key Runtime Flows

### 7.1 Platform Bootstrap Flow

```text
Admin/Dev starts stack
  -> auth starts (DB/Redis/migrations/keys)
  -> core starts (DB/migrations/guards)
  -> secret starts (root key/DB/migrations/guard)
  -> core orchestrates auth setup (if enabled)
  -> core orchestrates secret setup (after auth ready)
  -> core runs steward convergence
  -> core/agent become ready for workload flow
```

### 7.2 Agent Enrollment and Control Loop

```text
Admin creates agent in core
  -> core returns agent_uuid + one-time join token
Agent starts with join token
  -> generates key + CSR locally
  -> Enroll(join_token, csr) to core
  -> receives cert + CA, stores locally
  -> Register/Heartbeat loop
  -> PullWork
  -> Ensure workload via Docker driver
  -> ReportStatus
Core updates observed state
```

### 7.3 Resource Reconciliation Flow

```text
Operator creates/updates resource spec
  -> core stores spec, generation++, state pending
  -> agent pulls work item
  -> agent parses workload spec envelope
  -> docker driver Ensure()
     - no container: create/start
     - same spec hash: keep/start if needed
     - different hash: stop/remove/recreate
  -> agent reports state/health/observed_generation
  -> core stores status
```

### 7.4 Secret Write/Read Flow

```text
Client -> Secret API (authorized)
  -> validate request + permission/MRN
  -> generate DEK
  -> encrypt value with AES-256-GCM (AAD bound)
  -> wrap DEK with root KEK
  -> store version row (append-only)
  -> audit/webhook

Read:
Client -> Secret API (authorized)
  -> fetch current version
  -> unwrap DEK
  -> decrypt ciphertext
  -> return redacted-handled plaintext response
  -> audit
```

## 8. Security Design

### 8.1 Trust Boundaries

- Public/user boundary: browser to auth UI/OIDC endpoints.
- Admin boundary: console/API to management endpoints.
- Service boundary: service-to-service calls with bearer tokens.
- Host boundary: agent to core (outbound) and agent to local Docker engine.
- Data boundary: DB/KMS/Redis/storage.

### 8.2 Security Controls

| Control | Design |
|---|---|
| Token verification | JWKS + issuer + audience checks |
| Authorization | sdk/authz maps + MRN checks + actor kind checks |
| Fail closed | prod mode rejects missing critical security config |
| Agent enrollment | one-time join token + local CSR/private key |
| Agent identity binding | subject bound first-writer-wins |
| Transport security | TLS/mTLS support; plaintext only limited dev cases |
| Secret encryption | per-version DEK + root KEK, AES-256-GCM, AAD |
| Secret logging safety | redacting logger, redacted plaintext type |
| Auditability | auth and secret audit records; core events/status |
| Availability safety | agent offline system-tier cache |

### 8.3 Failure Modes (Designed)

- Missing root key outside dev: secret refuses to start.
- Missing auth config outside dev: guarded APIs fail closed/unavailable.
- Missing CORE_ADDR outside dev: agent refuses to start.
- Missing AGENT_UUID outside dev when core configured: agent refuses to start.
- Core unreachable: agent enters offline supervision for system tier.
- Deployment mode mismatch: core refuses to boot.

## 9. Deployment Design

### 9.1 Local Dev (sciam-dev)

Profiles:
- `sciam`: core + agent + secret + DBs + secret console
- `all`: adds auth
- `all-observed`: adds observability stack

Deployment characteristics:
- Docker Compose orchestrates services.
- nginx provides local TLS routing/hostnames.
- agent mounts host Docker socket and state volume.

### 9.2 Production-Oriented Design

- Separate DBs/storage per service.
- TLS everywhere.
- Secrets in manager/env files with strict permissions.
- Control plane and management endpoints not exposed publicly except intended surfaces.
- systemd for agent on host (docker mode).

## 10. Design Decisions and Trade-offs

| Decision | Reason | Trade-off |
|---|---|---|
| Separate services (auth/secret/core/agent) | Clear boundaries and security domains | More integration work |
| Pull-model agent | Works behind NAT; no inbound host control | Requires heartbeat/pull loops |
| Docker driver first | Simple, common runtime | K8s not yet implemented |
| MRN authz in SDK | Consistent enforcement | Requires careful permission mapping |
| Envelope encryption in secret | Safe key rotation and crypto hygiene | More complexity than plain DB encryption |
| Offline system-tier cache | Platform survives control-plane outage | Cache consistency rules needed |
| Multi-repo with replaces | Module separation | Local build wiring complexity |

## 11. Conclusion

The design of Sciam provides a practical balance between security, clarity, and operability. It uses proven patterns (token-based identity, desired-state reconciliation, envelope encryption) and applies them in an integrated way. The result is a platform that can be explained, deployed, tested, and defended as a complete system.
