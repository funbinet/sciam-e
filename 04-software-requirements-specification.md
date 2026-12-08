![Sciam Logo](assets/logo.png)

# Deliverable 4: Software Requirements Specification (SRS)

## Document Information

- Project: Sciam
- Document: Software Requirements Specification
- Version: 1.0
- Date: 2026-12-09
- Author: [Student Name]

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification describes the functional and non-functional requirements for Sciam. It is intended for the developer, supervisor, evaluator, and any technical reader who needs to understand what the system must do.

### 1.2 Product Scope

Sciam is a self-hosted platform composed of:

- sciam-auth: identity and access management (OAuth2/OIDC, users, tenants, roles, policies, sessions, MFA, federation).
- sciam-secret: secret vault (encrypted secrets, versions, access control, audit).
- sciam-core: control plane (desired-state resources, agents, setup orchestration, supervision).
- sciam-agent: host agent (enrollment, pull work, Docker convergence, status reporting, offline cache).
- sciam-sdk: client and authorization SDK.
- sciam-kit: service framework.

### 1.3 Definitions, Acronyms, and Abbreviations

| Term | Meaning |
|---|---|
| IAM | Identity and Access Management |
| OAuth2 | Open Authorization 2.0 framework |
| OIDC | OpenID Connect |
| JWT | JSON Web Token |
| JWKS | JSON Web Key Set |
| RS256 | RSA Signature with SHA-256 |
| MFA | Multi-Factor Authentication |
| RBAC | Role-Based Access Control |
| MRN | Managed Resource Name |
| PEP | Policy Enforcement Point |
| PDP | Policy Decision Point (authority side) |
| mTLS | Mutual Transport Layer Security |
| CSR | Certificate Signing Request |
| KEK | Key Encryption Key |
| DEK | Data Encryption Key |
| AAD | Additional Authenticated Data |
| TLS | Transport Layer Security |
| gRPC | Google Remote Procedure Call |
| REST | Representational State Transfer |
| SRS | Software Requirements Specification |

### 1.4 References

- Sciam source workspace `/home/iturn/sciam`
- OAuth 2.0 RFC 6749
- OAuth 2.0 PKCE RFC 7636
- OpenID Connect Core 1.0
- RFC 7009 Token Revocation
- RFC 7523 JWT Client Assertion
- Project proposal and literature review documents

### 1.5 Document Overview

This SRS describes overall product context, users, constraints, functional requirements, non-functional requirements, interface requirements, data requirements, and acceptance criteria.

## 2. Overall Description

### 2.1 Product Perspective

Sciam is a new integrated platform. It is designed as independent services that cooperate through APIs and shared contracts.

High-level interaction:

- Users/admins interact with sciam-auth console and identity UI.
- Services and agents obtain/verify tokens issued by sciam-auth.
- sciam-core stores desired state and exposes AgentGateway to agents.
- sciam-agent pulls work from core and manages Docker workloads.
- sciam-core and other services store/fetch sensitive credentials through sciam-secret.

### 2.2 Product Functions (Summary)

- Authenticate users and services.
- Issue and validate tokens.
- Manage tenants, roles, permissions, and access policies.
- Store and version encrypted secrets.
- Register and manage agents.
- Define and reconcile desired-state resources.
- Supervise system availability.
- Provide audit and operational visibility.

### 2.3 User Classes and Characteristics

| User Class | Description | Technical Level |
|---|---|---|
| Platform Administrator | Configures tenants, users, roles, clients, settings | Medium to high |
| Security Administrator | Manages MFA, policies, secrets access, audit review | High |
| Developer/Operator | Integrates apps, deploys services, manages resources | High |
| End User | Signs in to applications through identity UI | Low |
| Service/Workload (machine) | Uses service credentials/tokens to call APIs | N/A (machine) |
| Agent (machine) | Pulls work and reports status to core | N/A (machine) |

### 2.4 Operating Environment

- Linux server/workstation (development tested on Arch Linux)
- Docker Engine for agent runtime and containerized deployment
- PostgreSQL 16+ (or compatible project-supported version)
- Redis for auth runtime state
- Network access between services
- Browser for console/identity UI

### 2.5 Design and Implementation Constraints

- Go language for backend services.
- Self-hosted deployment.
- Local module replaces for multi-repo development.
- Production mode must fail closed for missing critical security config.
- Database migrations must be applied before service use.
- Docker driver is the implemented runtime for agent.

### 2.6 Assumptions and Dependencies

- DNS/hostnames or local hosts entries are configured for local demo.
- TLS certificates are provided for secure local/prod setup.
- Operators keep secrets (DB passwords, tokens, keys) out of source control.
- Auth is reachable for services that require token verification.

## 3. System Features and Functional Requirements

### 3.1 sciam-auth (Identity and Access Management)

#### FR-AUTH-01: Tenant Management
The system shall allow creation and management of tenants as isolation boundaries.

#### FR-AUTH-02: User Management
The system shall allow creation, update, disable, and retrieval of user accounts within a tenant.

#### FR-AUTH-03: Authentication
The system shall authenticate users through configured identity flows and issue tokens according to OAuth2/OIDC rules.

#### FR-AUTH-04: OAuth2/OIDC Support
The system shall support OAuth2/OIDC flows required by the platform, including authorization code with PKCE and client credentials, and expose OIDC discovery metadata.

#### FR-AUTH-05: Token Issuance and Signing
The system shall issue JWT access/identity tokens signed with RS256 keys and publish JWKS for verification.

#### FR-AUTH-06: Key Rotation
The system shall support signing key management and rotation without breaking active verification.

#### FR-AUTH-07: MFA
The system shall support multi-factor authentication methods (TOTP, WebAuthn/passkeys, SMS OTP, backup codes as configured).

#### FR-AUTH-08: Federation
The system shall support external identity federation (OIDC/OAuth2/SAML providers as configured) and account linking/JIT provisioning rules.

#### FR-AUTH-09: RBAC and Permissions
The system shall support roles and permissions and enforce console/API access based on permissions.

#### FR-AUTH-10: Sessions
The system shall manage sessions and refresh-token lifecycle, including rotation and revocation controls.

#### FR-AUTH-11: Audit Logging
The system shall record security-relevant events (sign-in, admin actions, token-related events) for audit.

#### FR-AUTH-12: Webhooks
The system shall support webhook delivery for configured auth events with signature protection.

#### FR-AUTH-13: Setup Bootstrap
The system shall provide an initial setup flow for first tenant/admin creation and lock setup after completion.

#### FR-AUTH-14: Setup gRPC for Core
The system shall expose a setup/control interface usable by sciam-core to provision required control-plane integration.

### 3.2 sciam-secret (Secret Vault)

#### FR-SEC-01: Scope Management
The system shall support tenant/project/environment/folder organization for secrets.

#### FR-SEC-02: Secret Creation
The system shall create secrets with metadata and encrypted value storage.

#### FR-SEC-03: Secret Retrieval
The system shall return decrypted secret values only through authorized API calls.

#### FR-SEC-04: Versioning
The system shall store secret values as append-only versions and track current version.

#### FR-SEC-05: Envelope Encryption
The system shall encrypt each version with a per-version DEK and protect the DEK with a root KEK.

#### FR-SEC-06: Root Key Providers
The system shall support configured root key providers (env, file, AWS KMS, GCP KMS, Azure Key Vault).

#### FR-SEC-07: Key Rotation/Rewrap
The system shall support root-key rewrap of DEKs without rewriting ciphertext payloads.

#### FR-SEC-08: Secret Update
The system shall create a new version when value changes and avoid unnecessary version growth when checksum is unchanged.

#### FR-SEC-09: Delete/Recovery Policy
The system shall support deletion behavior consistent with configured recovery/retention policy.

#### FR-SEC-10: Access Control
The system shall enforce MRN-based permissions and actor constraints on secret APIs.

#### FR-SEC-11: Audit
The system shall record secret operations for audit.

#### FR-SEC-12: Webhooks
The system shall emit webhook notifications for selected secret events when enabled.

#### FR-SEC-13: Setup Mode
The system shall support setup/bootstrap mode and lock behavior as designed.

#### FR-SEC-14: Dynamic Credentials
The system shall support dynamic credential issuance where configured, including lease expiry handling.

#### FR-SEC-15: Reaper
The system shall run a reaper/cleanup process for expired dynamic leases when enabled.

### 3.3 sciam-core (Control Plane)

#### FR-CORE-01: Tenant/Project Management
The system shall manage tenants and projects.

#### FR-CORE-02: Service/Provider Catalog
The system shall manage service and provider records.

#### FR-CORE-03: Agent Registration Records
The system shall create agent records and issue one-time join tokens.

#### FR-CORE-04: Agent Gateway Enroll
The system shall allow an agent to enroll with join token and CSR and return signed certificate material.

#### FR-CORE-05: Agent Gateway Register/Heartbeat
The system shall accept agent registration and heartbeat updates.

#### FR-CORE-06: Work Pull
The system shall return work items to an authenticated, bound agent based on resources needing reconciliation.

#### FR-CORE-07: Status Report
The system shall accept status reports and update observed resource state.

#### FR-CORE-08: Resource Desired State
The system shall store resources with spec, status, state, generation, and observed generation.

#### FR-CORE-09: Resource Spec Update
The system shall increment generation and mark resource for reconciliation when spec changes.

#### FR-CORE-10: Setup Orchestration
The system shall orchestrate setup of auth and secret dependencies in the correct order.

#### FR-CORE-11: Steward Convergence
The system shall converge control catalog/policies in auth through regular permissioned APIs.

#### FR-CORE-12: Supervision
The system shall run supervision to detect stale/offline agents and handle system availability concerns.

#### FR-CORE-13: Readiness/Liveness
The system shall expose health and readiness endpoints with dependency state.

#### FR-CORE-14: Authorization Guard
The system shall enforce token verification and route/method permission checks outside development.

#### FR-CORE-15: Deployment Mode Safety
The system shall refuse startup when configured deployment mode conflicts with immutable stored mode.

### 3.4 sciam-agent (Host Executor)

#### FR-AGENT-01: Outbound Connection
The agent shall dial core outbound; core shall not be required to dial the agent.

#### FR-AGENT-02: Enrollment
The agent shall enroll using a join token and local CSR generation, storing issued identity material locally.

#### FR-AGENT-03: Core Authentication
The agent shall attach credentials/tokens to core calls as configured.

#### FR-AGENT-04: Registration and Heartbeat
The agent shall register with core and send periodic heartbeats.

#### FR-AGENT-05: Work Pull and Reconcile
The agent shall pull work items and reconcile local runtime state.

#### FR-AGENT-06: Docker Runtime Convergence
The agent shall create/start/replace/remove Docker workloads based on spec and ownership labels/hash.

#### FR-AGENT-07: Drift Detection
The agent shall detect drift and report state transitions.

#### FR-AGENT-08: Status Reporting
The agent shall report observed state, health, and generation.

#### FR-AGENT-09: Offline System-Tier Cache
The agent shall cache system-tier work and continue supervising it when core is unavailable.

#### FR-AGENT-10: Inbound Guard
The agent shall protect its own gRPC surface with token verification and permission mapping outside development.

#### FR-AGENT-11: Health Endpoints
The agent shall expose unauthenticated health/readiness endpoints for local probes.

#### FR-AGENT-12: Runtime-Only Restriction
The agent shall refuse runtime-only mode outside development when no core address is configured.

### 3.5 sciam-sdk and sciam-kit

#### FR-SDK-01: Token Verification
The SDK shall verify JWTs using JWKS, issuer, and audience.

#### FR-SDK-02: Credentials
The SDK shall provide credential helpers for static token, client credentials, and private-key JWT.

#### FR-SDK-03: Authz Guard
The SDK shall provide an HTTP/gRPC guard with route/method permission mapping and MRN checks.

#### FR-SDK-04: Actor Checks
The SDK shall support actor-kind restrictions (user/service/any).

#### FR-KIT-01: Service Bootstrap
The kit shall provide reusable config/log/server/setup/runtime primitives for services.

## 4. External Interface Requirements

### 4.1 User Interfaces

- sciam-auth console web UI (admin).
- sciam-auth identity web UI (end-user login/setup flows).
- sciam-secret console (dev stack).
- sciam-core console (dev stack).

UI requirements:
- Clear login/setup flows.
- Error messages must not expose secrets.
- Console actions map to authorized API operations.

### 4.2 API Interfaces

- sciam-auth: REST management/data-plane endpoints and OIDC endpoints; gRPC setup service.
- sciam-secret: HTTP API and gRPC (including setup).
- sciam-core: REST API (`/api/v1/...`) and gRPC AgentGateway (`core.v1`).
- sciam-agent: gRPC AgentService (`Ping`, `Info`) and HTTP `/healthz`, `/readyz`.

### 4.3 Hardware Interfaces

- Docker Engine socket/local API for agent Docker driver.
- Host filesystem for agent state directory and identity files.

### 4.4 Software Interfaces

- PostgreSQL for auth, secret, core.
- Redis for auth.
- DNS/hosts/local TLS for dev domains.
- External IdPs/KMS providers when configured.

### 4.5 Communication Interfaces

- HTTPS/HTTP (dev controlled) for REST endpoints.
- gRPC over TLS where configured.
- OIDC/JWKS HTTP fetches.
- SMTP for email delivery (auth).

## 5. Non-Functional Requirements

### 5.1 Security Requirements

- NFR-SEC-01: Production mode shall fail closed for missing critical auth/TLS/secret config.
- NFR-SEC-02: Secrets at rest shall be encrypted (envelope encryption in secret service).
- NFR-SEC-03: Tokens shall be verified by signature, issuer, and audience where configured.
- NFR-SEC-04: Unauthorized requests shall be denied with safe error messages.
- NFR-SEC-05: Secret values and keys shall not appear in logs/errors.
- NFR-SEC-06: Agent shall not expose unauthenticated control operations.
- NFR-SEC-07: Agent enrollment private key shall be generated locally.

### 5.2 Reliability and Availability

- NFR-REL-01: Agent heartbeat shall be independent from reconciliation workload.
- NFR-REL-02: Agent shall continue system-tier supervision during core outage after threshold.
- NFR-REL-03: Services shall expose health/readiness endpoints.
- NFR-REL-04: Core shall report dependency readiness separately.

### 5.3 Performance

- NFR-PERF-01: Auth token verification shall use cached JWKS.
- NFR-PERF-02: Agent shall bound reconcile concurrency.
- NFR-PERF-03: Secret list operations shall not return plaintext values.
- NFR-PERF-04: Control-plane loops shall use bounded intervals/timeouts.

### 5.4 Maintainability

- NFR-MAIN-01: Services shall be modular with clear package boundaries.
- NFR-MAIN-02: Database schema changes shall be versioned migrations.
- NFR-MAIN-03: Contracts shall be defined in proto/OpenAPI where applicable.

### 5.5 Portability

- NFR-PORT-01: Services shall run on Linux containers.
- NFR-PORT-02: Local dev stack shall run with Docker Compose profiles.

### 5.6 Usability

- NFR-USE-01: Setup flow shall guide first-time admin bootstrap.
- NFR-USE-02: Documentation shall include step-by-step deployment instructions.

### 5.7 Auditability

- NFR-AUD-01: Security-sensitive actions shall be auditable.
- NFR-AUD-02: Agent and core state transitions shall be observable through logs/status.

## 6. Data Requirements

### 6.1 Logical Data Areas

- Auth DB: tenants, users, credentials, roles, permissions, clients, sessions, tokens/keys metadata, audit events, webhooks.
- Secret DB: tenants, projects, environments, folders, secrets, secret_versions, root_keys, audit/webhook records.
- Core DB: control_plane, tenants, projects, services, providers, agents, resources, events.

### 6.2 Data Retention and Integrity

- Secret versions are append-only.
- Audit records are retained per configured policy.
- Soft-delete/recovery behavior follows service policy.
- Resource generation/observed generation must be consistent.

### 6.3 Data Protection

- Sensitive fields encrypted at rest where required.
- Plaintext secret values redacted in runtime objects/logs.
- Database credentials and keys loaded from secure config sources.

## 7. Use Cases (Selected)

### UC-01: Bootstrap Platform
Actor: Administrator
Flow: start stack, configure auth/core/secret, run setup, create admin.
Result: platform ready.

### UC-02: Authenticate User
Actor: End user
Flow: user accesses identity login, authenticates, receives token/session.
Result: access granted.

### UC-03: Store Secret
Actor: Operator/Service
Flow: authorized client calls secret API to create secret.
Result: encrypted version stored.

### UC-04: Register Agent
Actor: Agent/Core admin
Flow: core creates agent record with join token; agent enrolls and registers.
Result: agent online.

### UC-05: Deploy Resource
Actor: Operator
Flow: create resource in core; agent pulls work; docker container runs; agent reports status.
Result: resource running.

### UC-06: Core Outage Survival
Actor: System
Flow: core becomes unreachable; agent enters offline mode; system-tier workloads remain supervised.
Result: critical services continue.

## 8. Acceptance Criteria

- AC-01: All services build from source in the workspace.
- AC-02: Auth setup can be completed and admin can sign in.
- AC-03: Secret can be created, versioned, and retrieved with authorization.
- AC-04: Agent enrolls/registers and heartbeats to core.
- AC-05: A resource created in core is converged by agent to Docker.
- AC-06: Agent reports running state back to core.
- AC-07: Unauthorized requests are rejected.
- AC-08: Documentation deliverables are complete.

## 9. Appendices

### Appendix A: Priority Labels

- Must Have: required for passing core demo.
- Should Have: important but can be limited.
- Could Have: improvement if time allows.

### Appendix B: Requirement Priority Map

| Requirement Group | Priority |
|---|---|
| Auth basic tenant/user/token | Must Have |
| Secret encryption/versioning | Must Have |
| Core resource/agent control loop | Must Have |
| Agent offline system-tier survival | Must Have |
| Full federation/MFA breadth | Should Have |
| Advanced dynamic secrets/rotation depth | Should Have |
| Kubernetes runtime driver | Could Have |
