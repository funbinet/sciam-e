![Sciam Logo](assets/logo.png)

# Deliverable 1: Project Proposal

## Project Title

Sciam: A Self-Hosted Platform for Identity, Secret Management, and Host Workload Control

## Student Details

- Project Name: Sciam
- Project Type: Software Engineering / Systems Security / Platform Engineering
- Document Type: Project Proposal
- Version: 1.0
- Date: 2026-12-09
- Prepared By: [Student Name]
- Registration Number: [Registration Number]
- Supervisor: [Supervisor Name]
- Department: [Department Name]
- Institution: [Institution Name]

## 1. Introduction

Organizations that run their own applications need three things to work together: a trusted way to identify users and services, a safe way to store and deliver secrets, and a reliable way to control workloads running on machines. In many setups these needs are solved with separate products that are configured independently. That approach works, but it creates gaps. Each product has its own identity model, its own permission rules, its own deployment steps, and its own failure behavior. The result is a system that is hard to secure consistently and hard to operate when one part fails.

This project proposes and delivers Sciam, a self-hosted platform that combines identity and access management, secret management, and host workload control into one coherent system. Sciam is built as a set of Go services and shared libraries: sciam-auth (identity authority), sciam-secret (secret vault), sciam-core (control plane), sciam-agent (host executor), plus sciam-sdk and sciam-kit (shared libraries). The services share a common security model based on token verification and MRN (Managed Resource Name) permission enforcement.

The purpose of this proposal is to define the problem, justify the project, set clear objectives and scope, describe the methodology, and present the expected outcomes and work plan.

## 2. Background and Problem Statement

### 2.1 Background

Modern applications are no longer single programs running on one server. Even small institutional or business systems often include a web console, APIs, background workers, databases, and third-party integrations. These parts need to authenticate users, authorize service-to-service calls, store credentials such as database passwords and API keys, and run or update workloads on hosts.

Common practice is to combine tools such as an identity provider (for example Keycloak or Authentik), a secrets manager (for example HashiCorp Vault or a cloud secrets service), and an orchestration or configuration mechanism (for example Kubernetes, scripts, or manual Docker management). Each tool is strong in its own area, but integration is left to the operator.

### 2.2 Problem Statement

The core problem addressed by this project is the lack of a small, self-hosted, integrated platform where identity, secrets, and workload control share one trust model and can be operated as one system.

The specific problems are:

1. Fragmented trust: identity systems issue tokens, but downstream services often implement authorization differently, which leads to inconsistent access control.
2. Secret handling risk: application credentials are often passed through environment files, ad hoc scripts, or control-plane records without a consistent envelope-encryption and auditing model.
3. Operational fragility: when the control plane is unavailable, host agents may stop converging or fail silently, leaving critical services unmanaged.
4. Complex setup: many existing enterprise solutions are powerful but heavy to deploy and operate for a small team or a student/organization environment.
5. Weak integration between control and execution: systems that manage desired state do not always provide a clear, secure pull-based execution model with host identity, offline survival, and observed-state reporting.

### 2.3 Proposed Solution

Sciam addresses these problems by providing:

- A dedicated identity authority (sciam-auth) that issues OAuth 2.0 / OpenID Connect tokens and manages users, tenants, roles, permissions, and service identities.
- A dedicated secret vault (sciam-secret) that stores secrets with envelope encryption, versioning, auditability, and controlled access.
- A control plane (sciam-core) that stores desired state for resources and coordinates agents through a pull-based gRPC AgentGateway.
- A host agent (sciam-agent) that authenticates to core, pulls work, converges Docker workloads, reports observed state, and keeps system-tier services running from local cache when core is unreachable.
- Shared libraries (sciam-sdk and sciam-kit) that enforce consistent token verification and authorization rules across services.

## 3. Project Aim

The aim of this project is to design, implement, test, and document Sciam as a working self-hosted platform that provides secure identity, secure secret storage, and reliable host workload control under one consistent security and operational model.

## 4. Objectives

The project objectives are:

1. To design an integrated architecture for identity, secret management, and workload control.
2. To implement sciam-auth as an OAuth 2.0 / OpenID Connect identity and access management service with multi-tenancy, RBAC, MFA, federation, and audit logging.
3. To implement sciam-secret as a secret vault with envelope encryption, versioned storage, root-key management, access control, and audit support.
4. To implement sciam-core as a control plane that manages desired state and coordinates agents using a pull-model AgentGateway.
5. To implement sciam-agent as a host executor that converges Docker workloads, reports status, and survives control-plane outages for system-tier workloads.
6. To implement shared SDK/kit components for consistent authentication, authorization, and service bootstrapping.
7. To secure service-to-service and agent-to-control-plane communication using token verification, enrollment, mTLS identity material, and fail-closed checks outside development mode.
8. To evaluate the system through functional, security, reliability, and comparison-based tests.
9. To produce complete project documentation for proposal, design, implementation, testing, deployment, and defense.

## 5. Scope

### 5.1 In Scope

The project covers the following:

- Identity and access management: tenant, user, role, permission, client, session, token, OAuth/OIDC flows, MFA, federation, audit logging, webhooks.
- Secret management: projects, environments, folders, secrets, secret versions, encryption, decryption, root-key providers, rewrap, access control, webhooks, audit, dynamic credential handling.
- Control plane: tenants, projects, services, providers, agents, resources, events, setup orchestration, steward convergence, supervision, REST API, AgentGateway gRPC.
- Agent execution: enrollment, registration, heartbeat, pull work, report status, Docker runtime convergence, drift detection, offline system-tier cache.
- Shared libraries: token verification, credential helpers, MRN authz guard, service framework utilities.
- Local deployment and development environment using Docker Compose profiles and the sciam-dev launcher.
- Documentation and evaluation.

### 5.2 Out of Scope

The following are outside the current project scope:

- A full Kubernetes runtime driver for the agent (the interface is prepared, Docker driver is implemented).
- A production-grade multi-cluster management interface.
- Full enterprise support processes and commercial hosting.
- Replacing all external identity providers or cloud KMS systems; Sciam integrates with them where designed.
- Formal third-party certification (for example ISO certification) within the project period.

### 5.3 Assumptions

- The system will be deployed on Linux hosts with Docker available for the agent runtime.
- PostgreSQL is available for services that require persistent relational storage.
- Redis is available for sciam-auth runtime features that require it.
- Operators can provide required environment configuration and TLS material for production mode.
- The evaluator has access to the source code and documentation in the project workspace.

### 5.4 Constraints

- Time is limited to the academic project schedule.
- The system must run as a self-hosted project without paid managed dependencies.
- Security defaults must not be weakened for convenience in production mode.
- The project must remain understandable and demonstrable on a local machine.

## 6. Significance of the Project

This project is significant for the following reasons:

- It demonstrates a full platform engineering system, not only a single CRUD application.
- It applies security concepts in a practical way: OAuth/OIDC, JWT verification, RBAC, MRN-based authorization, mTLS enrollment, envelope encryption, audit logging, and fail-closed defaults.
- It solves a real operational problem: keeping identity, secrets, and host control consistent.
- It produces a reusable open-source style codebase and deployment model.
- It provides a strong basis for evaluation because each component has clear responsibilities and observable behavior.

## 7. Methodology

The project follows an iterative engineering methodology with documentation at each stage.

### 7.1 Methods

1. Problem analysis: study the operational and security gaps in fragmented identity, secrets, and workload control setups.
2. Literature and tool review: compare existing systems (Keycloak, Authentik, Zitadel, Ory, HashiCorp Vault, Infisical, AWS Secrets Manager, Kubernetes-style control loops).
3. Requirements specification: define functional and non-functional requirements for each service and the integrated platform.
4. Architecture and design: define service boundaries, data models, trust boundaries, interfaces, and control flows.
5. Implementation: build services and libraries in Go, with SQL migrations, protobuf contracts, Docker packaging, and web consoles where applicable.
6. Testing and evaluation: perform unit tests, integration checks, security checks, failure-mode checks, and comparative evaluation.
7. Documentation and defense: prepare report, manuals, and presentation materials.

### 7.2 Tools and Technologies

- Programming language: Go (Go modules, multi-repo workspace)
- Identity protocols: OAuth 2.0, OpenID Connect, JWT (RS256), JWKS
- API styles: REST (JSON), gRPC (protobuf)
- Databases: PostgreSQL
- Cache/rate-limit store: Redis (auth)
- Runtime: Docker Engine (agent driver), Docker Compose (dev environment)
- Security/crypto: TLS, mTLS, AES-256-GCM envelope encryption, SHA-256 checksums, HMAC-SHA256 webhook signatures
- Observability: OpenTelemetry, Prometheus metrics, structured logs
- Build/dev tools: Make, Dockerfiles, nginx, shell scripts
- Version control: Git

## 8. Expected Outcomes

At the end of the project, the following outcomes are expected:

1. A working Sciam platform with auth, secret, core, and agent services running together.
2. A secure identity service capable of issuing and validating tokens for users and services.
3. A secret vault capable of storing and retrieving versioned encrypted secrets under access control.
4. A control plane capable of registering agents, assigning work, and recording observed resource state.
5. An agent capable of converging Docker workloads and maintaining system-tier workloads during control-plane outages.
6. A complete documentation set covering proposal, plan, literature review, requirements, design, implementation, testing, security, user manual, and defense presentation.
7. A comparative evaluation showing where Sciam improves over using disconnected tools.

## 9. Project Schedule (High Level)

| Phase | Activity | Duration | Output |
|---|---|---:|---|
| 1 | Problem identification and proposal | 2 weeks | Approved proposal |
| 2 | Literature review and requirements | 2 weeks | Review and SRS |
| 3 | Architecture and design | 2 weeks | Design document |
| 4 | Core implementation (auth, secret, core, agent, sdk/kit) | 6 weeks | Working modules |
| 5 | Integration and deployment setup | 2 weeks | Running platform stack |
| 6 | Testing and evaluation | 2 weeks | Test and evaluation report |
| 7 | Final documentation and defense preparation | 2 weeks | Final report and presentation |

## 10. Risks and Mitigation

| Risk | Impact | Mitigation |
|---|---|---|
| Wide project scope across multiple services | Delays or incomplete integration | Use modular milestones and prioritize end-to-end core flow |
| Security misconfiguration | Token or secret exposure | Fail-closed defaults, validation, redaction, documented configuration |
| Integration issues between repos/services | Services fail to work together | Shared contracts (proto/sdk), local replace wiring, dev compose environment |
| Control-plane outage affecting workloads | Managed services stop or drift | Agent offline cache and system-tier supervision |
| Time pressure near defense | Weak presentation/demo | Maintain docs during development and keep a runnable demo script |

## 11. Resources Required

- Development machine capable of running Docker and Go toolchain.
- Linux environment (Arch Linux used in development).
- PostgreSQL and Redis containers/services.
- Docker Engine for agent runtime.
- Internet access for dependency downloads and reference research.
- Source repositories in the Sciam workspace.

## 12. Conclusion

Sciam is a practical and technically rich project that addresses a real systems problem: secure, consistent management of identity, secrets, and host workloads. The project is feasible within a final-year scope because it is modular, already structured into clear components, and can be demonstrated through an end-to-end control loop. The expected result is a working platform and a complete engineering document set that shows design, implementation, security, and evaluation.
