![Sciam Logo](assets/logo.png)

# Deliverable 10: Final Defense Presentation

## Document Information

- Project: Sciam
- Document: Final Defense Presentation (Slide Script)
- Version: 1.0
- Date: 2026-12-09
- Author: [Student Name]

## How to Use This Document

This is a presentation script in slide format. Each `## Slide` section can be converted to a PowerPoint/Google Slides slide. The "Speaker Notes" under each slide are what I say during presentation.

---

## Slide 1: Title

**Sciam: A Self-Hosted Platform for Identity, Secret Management, and Host Workload Control**

- Student: [Student Name]
- Registration No: [Registration Number]
- Supervisor: [Supervisor Name]
- Department/Institution: [Department Name], [Institution Name]
- Date: [Defense Date]

**Speaker Notes:**
Good morning/afternoon. My name is [Student Name]. I am presenting my final year project titled Sciam, a self-hosted platform for identity, secret management, and host workload control.

---

## Slide 2: Outline

1. Problem and motivation
2. Project objectives
3. Literature and gap
4. Proposed solution (Sciam)
5. Architecture and design
6. Implementation
7. Demo flow
8. Testing and evaluation
9. Security and risk
10. Conclusion and future work

**Speaker Notes:**
I will start with the problem, then show what existing systems do, then explain how Sciam solves the gap, and finish with demo, testing, and lessons.

---

## Slide 3: The Problem

**The real problem:**
- Apps need identity, secrets, and workload control.
- Most setups use separate tools.
- Each tool has different rules, setup, and failure behavior.

**What goes wrong:**
- Inconsistent authorization
- Secrets spread in configs/env files
- Control plane outages affect operations
- Hard integration for small teams

**Speaker Notes:**
In real deployments, teams rarely run only one app. They need login, service tokens, API keys, database passwords, and a way to run workloads. Usually this is solved with separate products, but integration becomes the weak point.

---

## Slide 4: Project Aim and Objectives

**Aim:**
Build a secure, integrated, self-hosted platform for identity, secrets, and workload control.

**Objectives:**
- Build sciam-auth for identity and access
- Build sciam-secret for encrypted secret management
- Build sciam-core for desired-state control
- Build sciam-agent for Docker workload convergence
- Use shared authz/SDK model
- Test, document, and defend the system

**Speaker Notes:**
The project is not just one module. It is an integrated platform with clear components and a working end-to-end flow.

---

## Slide 5: Literature Review (What Exists)

| Area | Existing Tools | Strength | Gap |
|---|---|---|---|
| Identity | Keycloak, Authentik, Zitadel, Ory | Mature IdP features | No integrated secret vault + host control loop |
| Secrets | Vault, Infisical, AWS Secrets Manager | Strong secret storage | No full IdP + control-plane agent integration |
| Orchestration | Kubernetes pattern | Strong reconciliation | Heavy and not this integrated lightweight platform |

**Speaker Notes:**
The existing tools are good, but they are mostly point solutions. Teams must glue them together and keep security rules consistent.

---

## Slide 6: Why Sciam Is Better (For This Problem)

**Sciam is better for a self-hosted integrated platform because:**

1. One platform: identity + secrets + control plane + agent.
2. One trust model: JWKS token verification + MRN authorization.
3. Pull-based agent: core never reaches into hosts.
4. Secure enrollment: one-time join token + local CSR/private key.
5. Offline survival: agent keeps system-tier services running from cache.
6. Safe secret vault: envelope encryption, append-only versions, rewrap.
7. Fail-closed production defaults.

**Speaker Notes:**
I am not claiming Sciam replaces every enterprise tool. The claim is that for this specific problem, Sciam gives a better integrated design with less glue and clearer security boundaries.

---

## Slide 7: Proposed Solution

**Sciam components:**
- `sciam-auth`: OAuth2/OIDC identity authority
- `sciam-secret`: encrypted secret vault
- `sciam-core`: control plane (desired state)
- `sciam-agent`: host executor (Docker)
- `sciam-sdk`: verifier, credentials, authz guard
- `sciam-kit`: service framework

**Speaker Notes:**
The design separates responsibilities but keeps one shared security model.

---

## Slide 8: High-Level Architecture

```text
Users/Admins -> sciam-auth (login/console/tokens)
                    |
              JWKS / Tokens
                    |
      +-------------+-------------+
      |                           |
sciam-secret <--- core uses ---> sciam-core
   (vault)        secrets        (control plane)
                                  |
                            gRPC pull model
                                  |
                             sciam-agent
                                  |
                             Docker Engine
```

**Speaker Notes:**
Auth is the trust anchor. Core is the brain. Agent is the executor. Secret is the vault. The agent pulls work from core.

---

## Slide 9: Design: Control Plane Model

**Resource model:**
- spec (desired)
- status (observed)
- generation
- observed_generation
- state and health

**Flow:**
- create/update spec
- agent pulls work
- agent converges Docker
- agent reports status
- core stores observed state

**Speaker Notes:**
This is a desired-state reconciliation model. Generation numbers prevent confusion between old and new desired state.

---

## Slide 10: Design: Agent Security and Reliability

**Security:**
- Outbound-only to core
- One-time join token enrollment
- Local private key + CSR
- mTLS identity material
- Inbound gRPC guarded by token permissions

**Reliability:**
- Heartbeat loop separate from reconcile
- Bounded concurrency
- Drift detection
- Offline cache for system-tier workloads

**Speaker Notes:**
A key design choice is that the agent keeps critical services alive even when the control plane is down.

---

## Slide 11: Design: Secret Vault

**Envelope encryption:**
- per-version DEK encrypts value
- root KEK wraps DEK
- AES-256-GCM + AAD
- append-only version rows
- checksum for unchanged writes
- rewrap DEKs on root-key rotation

**Providers:**
- env, file, AWS KMS, GCP KMS, Azure Key Vault

**Speaker Notes:**
The vault does not store plaintext values in the secret table. It also avoids rewriting ciphertext during key rotation by rewrapping DEKs.

---

## Slide 12: Implementation Summary

**Tech stack:**
- Go, gRPC, REST, PostgreSQL, Redis, Docker
- OAuth2/OIDC/JWT/JWKS
- OTel, Prometheus

**Codebase layout:**
- separate modules for auth, core, agent, secret, sdk, kit, dev

**Notable implementation details:**
- core setup orchestrates auth then secret
- agent docker driver converges by label + spec hash
- sdk authz uses allowlist + actor checks + MRN checks

**Speaker Notes:**
The implementation is modular. Each module can be tested independently and then integrated.

---

## Slide 13: Demo (What I Will Show)

1. Start core stack
2. Check health/readiness
3. Create tenant/project/resource
4. Agent pulls and runs container
5. Show resource status updated
6. Show container running in Docker

**Commands (summary):**
```bash
./sciam up --profile=sciam -d --build
curl localhost:9080/healthz
# create resource...
docker ps --filter name=sciam-web
```

**Speaker Notes:**
The demo proves the main control loop: desired state goes in, agent converges, observed state comes back.

---

## Slide 14: Testing and Results

**Executed tests:**
- `sciam-sdk`: authz and mrn passed
- `sciam-kit`: authz, runtime, secret passed
- `sciam-agent`: statecache, coreclient, grpcserver, worker, docker driver passed

**Validation areas:**
- functional flow
- security fail-closed behavior
- agent offline/retry behavior
- control-plane readiness

**Speaker Notes:**
The tested packages passed. I also identified coverage gaps, which I include honestly in the testing report.

---

## Slide 15: Security and Risk

**Main controls:**
- JWT/JWKS verification
- MRN authz allowlist
- envelope encryption
- no plaintext secret logging
- mTLS enrollment
- production fail-closed defaults

**Top residual risk:**
- Docker socket access is high privilege

**Mitigation:**
- dedicated service user, restricted files, host hardening, documentation

**Speaker Notes:**
Security was part of the design. The biggest remaining risk is the Docker socket privilege model, which is a known trade-off.

---

## Slide 16: Limitations

- Docker runtime driver implemented now; Kubernetes driver is future work.
- Some packages need more automated tests.
- Full load/security penetration testing is future work.
- Smaller ecosystem than mature products like Keycloak/Vault.

**Speaker Notes:**
Being honest about limitations is important. The core platform works, but there is room for expansion.

---

## Slide 17: Conclusion

Sciam delivers:
- secure identity (auth)
- secure secret vault (secret)
- control plane (core)
- host execution agent (agent)
- shared security model (sdk/kit)

**Result:**
A working, self-hosted, integrated platform with real engineering value.

**Speaker Notes:**
Sciam meets the project aim by connecting identity, secrets, and workload control into one system.

---

## Slide 18: Future Work

- Kubernetes runtime driver
- More automated integration/E2E tests
- Performance benchmarking
- richer policy UI and tenant workflows
- production hardening playbooks
- more runtime drivers and secret integrations

**Speaker Notes:**
The next phase is to expand runtime support and automate testing further.

---

## Slide 19: Q&A Preparation

**Likely questions:**

1. Why not just use Keycloak + Vault + Kubernetes?
2. What happens if core goes down?
3. How are secrets encrypted?
4. How does the agent trust core and core trust agent?
5. What is the main component?

**Short answers:**
- Q1: Sciam reduces integration gaps and gives one trust model for this scope.
- Q2: Agent keeps system-tier workloads running from local cache.
- Q3: Envelope encryption (per-version DEK, root KEK, AES-256-GCM, AAD).
- Q4: TLS/mTLS enrollment, join token, bound subject, JWT verification.
- Q5: Core is the orchestration brain; Auth is the root-of-trust authority.

**Speaker Notes:**
I will answer confidently and point to the relevant design document section when needed.
