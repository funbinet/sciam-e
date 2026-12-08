![Sciam Logo](assets/logo.png)

# Deliverable 8: Security, Privacy, and Risk Assessment

## Document Information

- Project: Sciam
- Document: Security, Privacy, and Risk Assessment
- Version: 1.0
- Date: 2026-12-09
- Author: [Student Name]

## 1. Introduction

This document assesses security, privacy, and operational risks for Sciam. It identifies assets, threats, controls, and residual risks. The goal is to show that security was considered in design and implementation, not added after.

## 2. Scope

The assessment covers:

- sciam-auth (identity, tokens, sessions, admin access)
- sciam-secret (secret storage, crypto, access control)
- sciam-core (control plane, agent gateway, setup orchestration)
- sciam-agent (enrollment, workload convergence, local state)
- sciam-sdk/kit (verification and enforcement primitives)
- local deployment model (dev/prod-oriented)

## 3. Assets

| Asset | Why it matters |
|---|---|
| User identities and credentials | Account takeover risk |
| Signing keys / JWKS | Token forgery risk |
| Access/refresh tokens | Unauthorized API access |
| Secret values (DB passwords, API keys) | Direct system compromise |
| Root KEK / KMS config | Vault decryption capability |
| Agent join tokens and mTLS keys | Host takeover/control-plane abuse |
| Resource specs and status | Operational integrity |
| Audit logs | Forensics and accountability |
| PostgreSQL/Redis data | Core system state |

## 4. Trust Boundaries

1. Browser to auth UI/OIDC endpoints.
2. Admin/operator to management APIs.
3. Service to service (token-authenticated).
4. Agent to core (outbound gRPC, enrolled identity).
5. Agent to local Docker engine (privileged local socket).
6. Services to databases/Redis/KMS/SMTP providers.

## 5. Threat Model Summary

### 5.1 STRIDE-Oriented View

| Threat | Example | Primary Components |
|---|---|---|
| Spoofing | Stolen token used to call API | all services |
| Tampering | Modified resource spec or secret record | core, secret, DB |
| Repudiation | Admin action without trace | auth, secret, core |
| Information disclosure | Secret leaked in logs or unauthorized read | secret, auth, agent |
| Denial of service | Control-plane outage, agent overload | core, agent |
| Elevation of privilege | User token used on service-only/admin surface | all APIs |

## 6. Security Controls in Sciam

### 6.1 Identity and Access Controls

- OAuth2/OIDC token issuance by sciam-auth.
- JWT verification using JWKS, issuer, audience (sdk/auth verifier).
- MRN-aware authorization guard (sdk/authz) with allowlist route/method maps.
- Actor-kind checks (user/service/any) before permission checks.
- Console access requires explicit permission (`console:access`).
- Setup flow locks after initial bootstrap.

### 6.2 Secret Protection Controls

- Envelope encryption: per-version DEK, root KEK wrapping.
- AES-256-GCM for payload encryption.
- AAD binds ciphertext to tenant/secret/version.
- Append-only secret_versions table (no rewrite history).
- Checksum (SHA-256) for integrity/change detection.
- Redacted plaintext type to prevent accidental logging/serialization.
- Root key must come from external source; missing/invalid outside dev is boot error.
- Cloud KMS providers self-tested at boot.

### 6.3 Agent and Control-Plane Controls

- Agent dials out to core (no inbound core-to-host requirement).
- Enrollment uses one-time join token and CSR; private key generated locally.
- mTLS identity material stored in protected state directory.
- Agent binds to verified subject (first-writer-wins).
- Agent refuses anonymous core dialing outside dev.
- Agent refuses missing CORE_ADDR / AGENT_UUID in production posture.
- Heartbeat independent from reconcile loop.
- Offline cache keeps system-tier workloads supervised.

### 6.4 Transport and Configuration Controls

- TLS/mTLS supported; production mode enforces stricter transport/security config.
- gRPC reflection disabled in production where applicable.
- Secrets/config loaded from env/secret providers.
- Sensitive files (env/identity keys) expected with restricted permissions.

### 6.5 Audit and Observability

- Auth audit logging for security events.
- Secret audit records for secret operations.
- Core events and resource status/health tracking.
- Structured logs and OpenTelemetry support.

## 7. Privacy Considerations

### 7.1 Personal Data Processed

Depending on deployment and configuration, sciam-auth may process:
- names, emails, usernames
- login identifiers and session metadata
- MFA enrollment metadata (not raw TOTP secrets in plaintext form)
- IP/device metadata in logs (deployment-dependent)

### 7.2 Privacy Controls

- Tenant isolation in auth/core/secret models.
- Access control on admin APIs.
- Audit logging for accountability.
- Secret values and keys are not logged.
- SMTP and identity flows configurable by operator.
- Production TLS protects data in transit.

### 7.3 Privacy Risks and Mitigations

| Privacy Risk | Mitigation |
|---|---|
| Excessive log data | Configure log levels and retention; avoid sensitive payload logging |
| Unauthorized admin access to personal data | RBAC, console access permission, audit |
| Data exposure over insecure transport | TLS in production |
| Weak account protection | MFA, password policies, lockout/rate limits |

## 8. Risk Assessment Matrix

Risk rating method: `Risk = Likelihood x Impact` (Low=1, Medium=2, High=3).

| ID | Risk | L | I | Score | Existing Controls | Residual Risk |
|---|---|---:|---:|---:|---|---|
| SR-01 | Token stolen and reused | 2 | 3 | 6 | TLS, short-lived tokens, revocation/JTI checks, audience/issuer checks | Medium |
| SR-02 | Missing prod config exposes weak mode | 2 | 3 | 6 | Fail-closed checks in core/agent/secret/auth posture | Low/Medium |
| SR-03 | Secret leaked via logs/error | 1 | 3 | 3 | Redacted plaintext, redacting logger, no secret in errors | Low |
| SR-04 | Unauthorized secret read | 2 | 3 | 6 | Authz guard, MRN/action checks, actor checks | Medium |
| SR-05 | Agent impersonation | 2 | 3 | 6 | Join token one-time, CSR local key, mTLS cert, subject binding | Medium |
| SR-06 | Control-plane outage causes service loss | 2 | 3 | 6 | Agent offline cache, system-tier supervision | Low/Medium |
| SR-07 | DB compromise | 1 | 3 | 3 | DB hardening, encrypted secret payloads, external KEK | Medium |
| SR-08 | KMS/IAM misconfiguration | 2 | 3 | 6 | Boot self-test, config validation, least privilege docs | Medium |
| SR-09 | Docker socket abuse on agent host | 2 | 3 | 6 | Host hardening, service user, systemd restrictions (limited) | High |
| SR-10 | Insider misuse of admin access | 2 | 2 | 4 | RBAC, audit logs, least privilege | Medium |
| SR-11 | Replay/signature abuse on webhooks | 1 | 2 | 2 | HMAC signatures, replay protections (auth) | Low |
| SR-12 | Supply-chain dependency risk | 2 | 2 | 4 | Module versioning, review, scanning in CI (where configured) | Medium |

## 9. Detailed Risk Treatments

### SR-09: Docker Socket Abuse (Highest Residual Risk)

The agent needs Docker API access to converge workloads. Membership/access to the Docker socket is effectively high privilege on the host.

Treatment:
- run agent as dedicated user
- keep state dir restricted
- limit host access
- document the risk clearly
- future: stronger runtime isolation/alternative runtime model

Residual reason: this is an inherent trade-off of Docker-socket-based control.

### SR-04: Unauthorized Secret Read

Treatment:
- enforce authn and authz on every non-exempt surface
- use exact route rules for sensitive operations (reveal, delete, etc.)
- audit all reads/writes
- apply least-privilege scopes to service credentials

### SR-01: Token Theft

Treatment:
- TLS only in production
- short token lifetimes (deployment policy)
- revocation/JTI denylist
- audience/issuer validation
- MFA for human admins

## 10. Security Test Checklist

| Check | Status |
|---|---|
| Authz package tests pass (sdk/kit) | Pass |
| Agent gRPC guard tests pass | Pass |
| Agent refuses no CORE_ADDR outside dev | Pass (code/design) |
| Agent refuses no AGENT_UUID outside dev | Pass (code/design) |
| Secret boot fails without root key outside dev | Pass (code/design) |
| Secret plaintext redaction implemented | Pass (code/design) |
| Core deployment-mode mismatch blocked | Pass (code/design) |

## 11. Compliance and Good Practice Mapping (Informal)

| Practice | Sciam Alignment |
|---|---|
| Least privilege | RBAC/MRN permissions, scoped credentials |
| Defense in depth | TLS + token verify + authz + audit + encryption |
| Secure defaults | production fail-closed posture |
| Auditability | auth/secret audit logs, events |
| Secret hygiene | envelope encryption, no plaintext logs |
| Availability | agent offline supervision for system tier |

This is an informal mapping for academic evaluation, not a formal certification claim.

## 12. Recommendations

1. Add automated security tests (SAST/DAST/dependency scanning in CI).
2. Add integration tests for deny/allow authz cases across services.
3. Add rate limiting and anomaly alerts for sensitive endpoints.
4. Implement key/cert rotation runbooks and drills.
5. Add mTLS everywhere in production deployment profiles.
6. Add formal backup/restore test for auth/secret/core databases.
7. Consider runtime isolation improvements for agent host privilege.

## 13. Conclusion

Sciam has a solid security baseline for a final-year platform project. The most important controls are present: token verification, MRN authorization, fail-closed production behavior, envelope-encrypted secrets, and agent enrollment/offline safety. The main residual risk is the host-level privilege implied by Docker socket access, which is documented and manageable with host hardening and future runtime improvements.
