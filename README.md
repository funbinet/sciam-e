![Sciam Banner](assets/banner.png)

# Sciam Project Documentation

## Overview

This repository contains the full project documentation set for **Sciam**.

Sciam is a self-hosted platform that brings three capabilities into one system:

1. **Identity and access management** (who a user or service is, and what they are allowed to do).
2. **Secret management** (how sensitive values like API keys and database passwords are stored, encrypted, versioned, and delivered).
3. **Host workload control** (how desired workloads are assigned to a host and converged to a running state).

The documents in this repository are written as source-of-truth project documents. They are meant to be readable by someone with no prior knowledge of Sciam.

## Repository Structure

```text
.
├── README.md
├── assets/
│   ├── banner.png
│   └── logo.png
└── docs/
    ├── 01-project-proposal.md
    ├── 02-project-plan-and-management.md
    ├── 03-literature-review-and-comparative-analysis.md
    ├── 04-software-requirements-specification.md
    ├── 05-system-design-and-architecture.md
    ├── 06-implementation-and-technical-documentation.md
    ├── 07-testing-validation-and-evaluation.md
    ├── 08-security-privacy-and-risk-assessment.md
    ├── 09-user-manual-and-deployment-guide.md
    └── 10-final-defense-presentation.md
```

## What Sciam Is (Concrete Summary)

Sciam is built as a set of Go services and shared libraries that work together.

### Core Services

| Component | Role | What it actually does |
|---|---|---|
| `sciam-auth` | Identity and access authority | Issues OAuth 2.0 / OpenID Connect tokens, manages tenants/users/roles/permissions/clients/sessions/MFA/federation, exposes admin console and identity UI, publishes JWKS for token verification. |
| `sciam-secret` | Secret vault | Stores secrets in PostgreSQL using envelope encryption (per-version DEK encrypted by a root KEK), keeps append-only secret versions, enforces MRN-based authorization, records audit/webhook events. |
| `sciam` (sciam-core) | Control plane | Stores desired state for tenants/projects/services/providers/agents/resources/events, exposes REST API and gRPC AgentGateway, orchestrates setup of auth and secret, runs steward and supervision loops. |
| `sciam-agent` | Host executor | Runs on a host, dials out to core (pull model), enrolls with join token + CSR, pulls work, converges Docker workloads by ownership label + spec hash, reports observed status, and keeps system-tier workloads alive from local cache when core is unreachable. |

### Shared Libraries

| Component | Role | Why it matters |
|---|---|---|
| `sciam-sdk` | Client/verification/enforcement SDK | Provides JWT/JWKS token verification, credential helpers (client credentials, private-key JWT), and MRN-aware authorization guard used by services. |
| `sciam-kit` | Service framework | Provides shared config/log/server/setup/runtime primitives used by Sciam services. |

### Development/Deployment Harness

| Component | Role |
|---|---|
| `sciam-dev` | Local Docker Compose environment, launcher (`./sciam`), nginx/certs/scripts for running the platform stack. |

## How Sciam Works (End-to-End)

1. **Auth establishes trust**: sciam-auth issues signed JWTs (RS256) and exposes JWKS. Other services verify tokens using issuer/audience/JWKS.
2. **Core stores desired state**: an operator creates a resource (for example a container spec) in sciam-core. The resource has `spec`, `status`, `generation`, `observed_generation`, and state.
3. **Agent pulls work**: sciam-agent connects outbound to core's AgentGateway (`Enroll`, `Register`, `Heartbeat`, `PullWork`, `ReportStatus`). Core never needs to dial into the host.
4. **Agent converges runtime**: the docker driver ensures the workload matches the spec. It uses `sciam.resource` label and `sciam.spec-hash` to decide keep/restart/replace.
5. **Agent reports observed state**: core updates resource status/state/health/observed generation.
6. **Secrets are handled separately**: sensitive values are stored in sciam-secret (encrypted, versioned, audited), not as plaintext control-plane records.
7. **Offline survival**: if core becomes unreachable past the offline threshold, the agent keeps supervising cached system-tier workloads (auth/secret/core) from local state.

## Main Control-Plane Contract (Core to Agent)

The AgentGateway gRPC service (`core.v1`) exposes:

- `Enroll`: exchange one-time join token + CSR for client certificate material.
- `Register`: announce agent identity/capabilities.
- `Heartbeat`: keep agent liveness fresh.
- `PullWork`: lease resources needing reconciliation.
- `ReportStatus`: report observed state back to core.

This pull model is a key design decision: it works behind NAT/firewalls and keeps the host boundary tight.

## Security Model (Concrete)

- **Token verification**: JWTs verified with JWKS, issuer, and audience.
- **Authorization**: MRN-aware permission checks and actor-kind checks (user vs service) using `sciam-sdk/authz`.
- **Fail-closed production posture**: missing critical security config causes refusal/unavailable behavior outside development.
- **Agent identity**: one-time join token, local key/CSR generation, mTLS cert material stored locally, subject binding.
- **Secret encryption**: AES-256-GCM envelope encryption with per-version DEK and root KEK; AAD bound to immutable coordinates; append-only version history.
- **No secret leakage in logs**: redacted plaintext handling and redacting logger in secret service.

## Deliverables

| No. | File | Document | Purpose |
|---|---|---|---|
| 1 | `docs/01-project-proposal.md` | Project Proposal | Defines the problem, aim, objectives, scope, methodology, and expected outcomes. |
| 2 | `docs/02-project-plan-and-management.md` | Project Plan and Management | Covers WBS, schedule, milestones, risks, quality plan, and change control. |
| 3 | `docs/03-literature-review-and-comparative-analysis.md` | Literature Review and Comparative Analysis | Reviews related systems and explains how Sciam compares and where it is better for the target problem. |
| 4 | `docs/04-software-requirements-specification.md` | Software Requirements Specification (SRS) | Lists functional and non-functional requirements, interfaces, and acceptance criteria. |
| 5 | `docs/05-system-design-and-architecture.md` | System Design and Architecture | Describes architecture, components, data model, interfaces, and key design decisions. |
| 6 | `docs/06-implementation-and-technical-documentation.md` | Implementation and Technical Documentation | Explains how each module was implemented and how the system works internally. |
| 7 | `docs/07-testing-validation-and-evaluation.md` | Testing, Validation and Evaluation Report | Contains test strategy, executed test results, test cases, and evaluation. |
| 8 | `docs/08-security-privacy-and-risk-assessment.md` | Security, Privacy and Risk Assessment | Documents threats, controls, privacy considerations, and risk treatment. |
| 9 | `docs/09-user-manual-and-deployment-guide.md` | User Manual and Deployment Guide | Provides setup, configuration, usage, troubleshooting, and demo steps. |
| 10 | `docs/10-final-defense-presentation.md` | Final Defense Presentation | Slide-style presentation script with speaker notes and Q&A preparation. |

## Suggested Reading Order

For a first-time reader:

1. [Project Proposal](docs/01-project-proposal.md)
2. [Literature Review and Comparative Analysis](docs/03-literature-review-and-comparative-analysis.md)
3. [Software Requirements Specification](docs/04-software-requirements-specification.md)
4. [System Design and Architecture](docs/05-system-design-and-architecture.md)
5. [Implementation and Technical Documentation](docs/06-implementation-and-technical-documentation.md)
6. [Testing, Validation and Evaluation Report](docs/07-testing-validation-and-evaluation.md)
7. [Security, Privacy and Risk Assessment](docs/08-security-privacy-and-risk-assessment.md)
8. [User Manual and Deployment Guide](docs/09-user-manual-and-deployment-guide.md)
9. [Final Defense Presentation](docs/10-final-defense-presentation.md)

[Project Plan and Management](docs/02-project-plan-and-management.md) can be read at any point when project process and schedule details are needed.

## Source of Truth

These documents are based on the Sciam source workspace at `/home/iturn/sciam`, including:

- `sciam-auth`
- `sciam` (core control plane)
- `sciam-agent`
- `sciam-secret`
- `sciam-sdk`
- `sciam-kit`
- `sciam-dev`

## Assets

- `assets/banner.png`: Sciam banner used at the top of the documentation files.
- `assets/logo.png`: Sciam logo asset.
