![Sciam Logo](assets/logo.png)

# Deliverable 3: Literature Review and Comparative Analysis

## Document Information

- Project: Sciam
- Document: Literature Review and Comparative Analysis
- Version: 1.0
- Date: 2026-12-09
- Author: [Student Name]

## 1. Introduction

This document reviews existing systems and technologies related to Sciam. The review covers three areas that Sciam combines: identity and access management, secret management, and control-plane/agent workload management. The purpose is to understand what already exists, where the gaps are, and why Sciam is designed the way it is.

Sciam is not trying to replace every enterprise tool. The goal is to provide a self-hosted, integrated platform where identity, secrets, and host workload control share one trust model. This review therefore compares systems both by category and by the integration problem.

## 2. Review Method

The review used the following sources:

- Official project documentation and repositories for the compared systems.
- Product comparison articles and technical reviews (2025/2026 sources).
- OAuth 2.0 / OpenID Connect standards and common security practices.
- The Sciam source code and module READMEs in the workspace.

Comparison criteria:

1. Primary purpose
2. Self-hosting model
3. Identity/protocol support
4. Authorization model
5. Secret management capability
6. Workload/control-plane capability
7. Operational complexity
8. Licensing/openness
9. Integration effort when used together
10. Fit for a small self-hosted platform

## 3. Related Work: Identity and Access Management

### 3.1 Keycloak

Keycloak is a widely used open-source identity and access management system. It supports OpenID Connect, OAuth 2.0, and SAML 2.0, and provides user federation, admin console, and enterprise integration features.

Strengths:
- Mature and widely adopted.
- Strong protocol coverage (OIDC/OAuth2/SAML).
- Good fit for enterprise SSO and legacy integration.
- Large community and documentation.

Limitations in the context of Sciam's problem:
- It is mainly an identity provider; it does not provide a secret vault or a host workload control plane.
- It is Java-based and can be heavy to operate for small deployments.
- Authorization enforcement in downstream services still needs to be implemented consistently by those services.
- Extending it into a full platform control system requires additional products and glue.

Sources: Keycloak project docs; "The State of Open-Source Identity in 2025: Authentik vs Authelia vs Keycloak vs Zitadel" (HouseOfFoss, 2025, https://blog.houseoffoss.com/post/the-state-of-open-source-identity-in-2025-authentik-vs-authelia-vs-keycloak-vs-zitadel); "Open-source IAM compared: Keycloak, Zitadel, authentik" (DeployOpen, https://deployopen.com/comparisons/identity-and-access/compared/open-source-iam-compared).

### 3.2 Authentik

Authentik is an open-source identity provider focused on usability and flexible authentication flows. It supports OIDC/OAuth2/SAML and has a modern UI.

Strengths:
- Easier setup for many teams.
- Flexible flow-based configuration.
- Good fit for SMB and self-hosted environments.

Limitations:
- Primarily identity-focused.
- Smaller ecosystem than Keycloak for some enterprise cases.
- Does not solve secret storage or host workload convergence as part of the same platform.

Sources: HouseOfFoss 2025 comparison; "Best Open Source SSO Providers in 2025: Keycloak vs Authentik vs Zitadel" (HouseOfFoss, https://blog.houseoffoss.com/post/best-open-source-sso-providers-in-2025-keycloak-vs-authentik-vs-zitadel).

### 3.3 Zitadel

Zitadel is a cloud-native identity platform written in Go, with an API-first and event-sourced design. It supports OIDC/OAuth2/SAML and has strong multi-tenancy features.

Strengths:
- Modern API-first design.
- Strong multi-tenancy and B2B orientation.
- Good audit/event model.

Limitations:
- Still focused on identity, not an integrated secret vault + host control plane.
- Licensing/operational model needs review depending on use (AGPL components noted by comparisons).
- Event-sourced model can be more complex than needed for a small platform.

Sources: HouseOfFoss 2025; DeployOpen Keycloak vs Zitadel vs Ory (https://deployopen.com/comparisons/identity-and-access/keycloak/keycloak-vs-zitadel-vs-ory); Open-source IAM compared (DeployOpen).

### 3.4 Ory (Kratos/Hydra/Keto/Oathkeeper)

Ory provides modular identity and authorization components. Hydra handles OAuth2/OIDC, Kratos handles identity, Keto handles permissions, and other components cover access proxy use cases.

Strengths:
- Modular and API-first.
- Good for teams building custom login and identity flows.
- Apache 2.0 core components.

Limitations:
- Requires assembling multiple components and building your own UI/flows in many cases.
- Some enterprise B2B features (depending on component/edition) are outside open-source core according to comparisons.
- Not an integrated secret vault and workload control plane.

Sources: DeployOpen Keycloak vs Zitadel vs Ory; SuperTokens "Top Open Source SSO Providers in 2026" (https://supertokens.com/blog/sso-providers).

### 3.5 Managed IAM (Auth0, Okta, AWS Cognito)

Managed identity services provide strong features and reduce operational burden.

Strengths:
- Managed availability and scaling.
- Mature enterprise features.

Limitations:
- Not self-hosted in the same way.
- Vendor lock-in and usage cost.
- Do not provide a local integrated secret vault plus host workload agent under one self-hosted control plane.

Source: IAM Deep Dive comparison matrix (https://kiriz.github.io/idp-research/decision-guide/comparison/).

## 4. Related Work: Secret Management

### 4.1 HashiCorp Vault

Vault is a widely known secrets and encryption platform. It supports static secrets, dynamic secrets, leasing, transit encryption, multiple auth methods, and many integrations.

Strengths:
- Powerful feature set.
- Dynamic secrets and broad plugin ecosystem.
- Strong enterprise adoption.

Limitations:
- Operational complexity is high (cluster, unseal, policies, backend management).
- BSL license (source-available, not OSI open-source) since 2023 change.
- Often needs dedicated expertise.
- Not an identity-provider-plus-host-control-plane platform by itself.

Sources: Infisical "AWS Secrets Manager vs HashiCorp Vault" (https://infisical.com/blog/aws-secrets-manager-vs-hashicorp-vault); Pulumi "17 Secrets Management Tools Compared for 2027" (https://www.pulumi.com/blog/secrets-management-tools-guide/); Kyle.au secrets managers notes (https://kyle.au/notes/technology/privacy-and-security/secrets-managers).

### 4.2 Infisical

Infisical is a modern secrets management platform with open-source core and cloud/self-host options. It supports integrations, syncs, dynamic secrets, and developer-friendly workflows.

Strengths:
- Good developer experience.
- Open-source core and self-host option.
- Strong integrations and sync capabilities.

Limitations:
- Focused on secrets/platform secrets workflows, not full IdP + control-plane host agent in one system.
- Self-hosted deployments commonly depend on PostgreSQL/Redis and product-specific architecture.
- Authorization model is product-specific, not a shared MRN control-plane model across a separate core/agent platform.

Sources: Infisical AWS Secrets Manager alternatives (https://infisical.com/blog/aws-secrets-manager-alternatives); Infisical vs AWS Secrets Manager (https://infisical.com/compare/infisical-vs-aws-secrets-manager).

### 4.3 AWS Secrets Manager

AWS Secrets Manager is a managed AWS service for storing and rotating secrets.

Strengths:
- Deep AWS integration.
- Managed service, easy for AWS-only workloads.

Limitations:
- AWS-centric.
- Costs and secret sprawl across accounts/regions.
- Limited rotation outside supported targets without custom Lambda work.
- No self-hosted integrated identity/control-plane/agent model.

Sources: Infisical alternatives article; AWS Secrets Manager vs HashiCorp Vault (Infisical).

### 4.4 SOPS / GitOps Secret Tools

SOPS and similar tools encrypt secrets for files/GitOps workflows.

Strengths:
- Good for GitOps and declarative config.
- Simple model for encrypted files.

Limitations:
- Not a full runtime secret service with API authorization, dynamic credentials, reaper, and audit workflows.
- Not an identity/control-plane platform.

Source: Kyle.au comparison table.

## 5. Related Work: Control Plane and Agent Systems

### 5.1 Kubernetes Control Loop Pattern

Kubernetes popularized the desired-state control loop: declare desired state, controllers reconcile actual state, and status is reported back.

Strengths:
- Proven model for reconciliation.
- Strong ecosystem.

Limitations for this project's target:
- Operationally heavy for a small single-platform deployment.
- Not focused on this specific integrated identity + secret + host Docker agent product.
- Requires Kubernetes knowledge and cluster operations.

Sciam borrows the useful idea (desired state, generation/observed generation, reconciliation, supervision) but applies it to a lighter host-agent model.

### 5.2 Lightweight Agent / Secret-Agent Patterns

Projects such as Gatehouse (secrets vault for AI agents) and Cipherlatch (agent credential brokering) show a growing need for machine/agent identity and controlled secret access.

Strengths:
- Good focus on agent credential safety.
- Practical for specific agent workflows.

Limitations relative to Sciam:
- They do not provide a full OAuth/OIDC identity platform plus general control plane for host resource convergence.
- Their scope is narrower (agent secret proxy/brokering), while Sciam targets platform-wide identity, secrets, and workload control.

Sources: Gatehouse README (https://github.com/bshandley/gatehouse/blob/main/README.md); Cipherlatch README (https://github.com/cipherlatch/broker).

## 6. Related Integrated Attempts

Some newer systems combine parts of identity, secrets, and machine/agent access (for example AuthSec, trstctl, Soma Control, Ianua). They show the market direction: one control plane for human and machine identity.

Observed limits/gaps compared to Sciam's target:
- Many are agent-first or SaaS-oriented, not the same as Sciam's host workload control loop with Docker convergence and offline system-tier cache.
- Some are early-stage/alpha or have different licensing models.
- They may not expose the same explicit pull-model AgentGateway contract (Enroll/Register/Heartbeat/PullWork/ReportStatus) and resource generation model used by Sciam.
- Their secret models differ (some proxy credentials for agents; Sciam-secret is a versioned envelope-encrypted vault with KEK providers, rewrap, MRN permissions, and setup/control integration).

Sources: AuthSec platform (https://authsec.ai/platform); trstctl docs (https://docs.trstctl.com/readme); Soma Control OSS (https://github.com/chaitugsk07/soma-control-oss); Ianua intro (https://ianuaidp.github.io/ianua/start/introduction/).

## 7. Comparative Analysis

### 7.1 Category Comparison

| System | Identity (OIDC/OAuth2) | Secret Vault | Control Plane + Host Agent | Self-Hosted | Integrated Trust Model | Main Gap for Sciam Problem |
|---|---|---|---|---|---|---|
| Keycloak | Yes | No | No | Yes | Partial (identity only) | No secrets/control-plane/agent |
| Authentik | Yes | No | No | Yes | Partial | No secrets/control-plane/agent |
| Zitadel | Yes | No | No | Yes | Partial | No secrets/control-plane/agent |
| Ory stack | Yes (modular) | No | No | Yes | Partial (assembled) | Assembly effort; no integrated platform control loop |
| HashiCorp Vault | No (not IdP) | Yes | No | Yes | Partial | No IdP, no workload control plane |
| Infisical | No (not full IdP) | Yes | No | Yes | Partial | No IdP/control-plane host agent |
| AWS Secrets Manager | No | Managed secrets | No | No | AWS-specific | Vendor lock-in, AWS-only |
| Kubernetes | No (not IdP product) | Partial (etcd secrets, not full vault product) | Yes | Yes | Complex | Heavy; not integrated IdP+vault product for this use case |
| Gatehouse/Cipherlatch style tools | Limited/specific | Specific | Agent-specific | Usually yes | Narrow | Narrow scope |
| Sciam | Yes (sciam-auth) | Yes (sciam-secret) | Yes (sciam-core + sciam-agent) | Yes | Yes (shared token/MRN model) | Smaller ecosystem (young project) |

### 7.2 What Makes Sciam Better for the Target Problem

The "better" claim is scoped: Sciam is better for teams that need a self-hosted, integrated identity + secret + host-control platform with consistent security rules.

#### 1. One platform, three core capabilities

Most alternatives solve one layer. Keycloak solves identity. Vault solves secrets. Kubernetes solves orchestration. Sciam combines the three layers that small platform operators need most: identity, secrets, and controlled workload execution.

Benefit: fewer integration gaps, fewer trust-model mismatches, one deployment story.

#### 2. Shared security model across services

Sciam uses a common model:
- tokens verified against Auth JWKS/issuer/audience;
- MRN-aware authorization in sdk/authz (`Principal.Allows`, permission maps, allowlists);
- actor-kind checks (user vs service) before permission checks;
- fail-closed behavior outside development.

Benefit: a service does not invent its own ad hoc authorization logic; the same rules are applied consistently.

#### 3. Pull-based agent with secure enrollment

The agent dials out to core. Core never reaches into hosts. Enrollment uses a one-time join token and CSR; the private key is generated locally and never sent to core. The agent identity can be bound to a verified subject (first-writer-wins).

Benefit: safer host connectivity model, better fit for NAT/firewalled hosts, reduced control-plane attack surface.

#### 4. Offline survival for system-tier workloads

The agent caches system-tier work (auth, secret, core) locally and keeps supervising it when core is unreachable after the offline threshold. Heartbeats are decoupled from reconcile work.

Benefit: the platform can keep critical services alive during control-plane outages. A control-plane restart does not automatically mean identity/secret services disappear.

#### 5. Secret vault designed for safe operation

sciam-secret uses envelope encryption (per-version DEK, KEK root of trust), AAD binding to immutable coordinates, append-only version rows, checksum for change detection, redacted plaintext objects, and root-key rotation by DEK rewrap (without rewriting ciphertext). It also self-tests cloud KMS providers at boot.

Benefit: strong practical secret hygiene and safer failure behavior (missing key is a boot error outside dev, not silent bad state).

#### 6. Control-plane safety checks

sciam-core refuses deployment-mode drift (docker vs kubernetes stamped mode), resolves auth guards before serving, separates liveness/readiness, and treats auth/secret setup as converging dependencies.

Benefit: prevents dangerous runtime mismatches and makes dependency state visible.

#### 7. Self-hosted and understandable

Sciam runs as Go services with Postgres/Redis/Docker and a dev compose stack. Auth ships as an all-in-one image; services are modular.

Benefit: suitable for institutions, labs, and small teams that need control without managed SaaS lock-in.

#### 8. Honest limitations (important for evaluation)

Sciam is not better in every dimension:
- Keycloak/Zitadel have larger ecosystems and more mature IAM community adoption.
- Vault has broader secret engine ecosystem and enterprise features.
- Kubernetes has far richer orchestration.
- Sciam is younger and currently implements Docker runtime driver (Kubernetes driver planned by interface).

The correct claim is: Sciam is better for the specific integrated problem it targets.

## 8. Gap Analysis

| Gap in existing common setups | How Sciam closes it |
|---|---|
| Separate IdP and service authz logic | Shared sdk verifier + MRN authz guard |
| Secrets passed as plain env/config | Dedicated secret vault with envelope encryption and API access control |
| Control plane can lose host control during outage | Agent offline cache + system-tier supervision |
| Core can silently run in wrong runtime mode | Immutable deployment-mode stamp check |
| Agent control surfaces exposed without guard | Inbound guarded gRPC, health-only/dev-open rules, fail-closed outside dev |
| Complex multi-product integration | One platform with common contracts and dev stack |

## 9. Conclusion

The review shows that strong tools exist in each category, but most are point solutions. Keycloak, Authentik, Zitadel, and Ory focus on identity. Vault, Infisical, and AWS Secrets Manager focus on secrets. Kubernetes focuses on orchestration but is heavy and not an integrated IdP+vault+light host agent product.

Sciam's value is the integration: one trust model, one control model, and one platform workflow from identity to secret to workload execution. That makes it a suitable and defensible final-year project with real engineering depth.

## 10. References

1. Keycloak Documentation. https://www.keycloak.org/documentation
2. HouseOfFoss. "The State of Open-Source Identity in 2025: Authentik vs Authelia vs Keycloak vs Zitadel." 2025. https://blog.houseoffoss.com/post/the-state-of-open-source-identity-in-2025-authentik-vs-authelia-vs-keycloak-vs-zitadel
3. HouseOfFoss. "Best Open Source SSO Providers in 2025: Keycloak vs Authentik vs Zitadel." 2025. https://blog.houseoffoss.com/post/best-open-source-sso-providers-in-2025-keycloak-vs-authentik-vs-zitadel
4. DeployOpen. "Keycloak vs Zitadel vs Ory." https://deployopen.com/comparisons/identity-and-access/keycloak/keycloak-vs-zitadel-vs-ory
5. DeployOpen. "Open-source IAM compared: Keycloak, Zitadel, authentik." https://deployopen.com/comparisons/identity-and-access/compared/open-source-iam-compared
6. SuperTokens. "Top Open Source SSO Providers in 2026." https://supertokens.com/blog/sso-providers
7. Infisical. "AWS Secrets Manager Alternatives." 2025. https://infisical.com/blog/aws-secrets-manager-alternatives
8. Infisical. "AWS Secrets Manager vs HashiCorp Vault." 2025. https://infisical.com/blog/aws-secrets-manager-vs-hashicorp-vault
9. Infisical. "Infisical vs. AWS Secrets Manager." https://infisical.com/compare/infisical-vs-aws-secrets-manager
10. Pulumi. "17 Secrets Management Tools Compared for 2027." 2025/2026 update. https://www.pulumi.com/blog/secrets-management-tools-guide/
11. Kyle.au. "Secrets Managers." 2025. https://kyle.au/notes/technology/privacy-and-security/secrets-managers
12. Gatehouse. "Gatehouse README." https://github.com/bshandley/gatehouse/blob/main/README.md
13. Cipherlatch Broker. https://github.com/cipherlatch/broker
14. AuthSec Platform. https://authsec.ai/platform
15. trstctl docs. https://docs.trstctl.com/readme
16. Soma Control OSS. https://github.com/chaitugsk07/soma-control-oss
17. Ianua Introduction. https://ianuaidp.github.io/ianua/start/introduction/
18. Sciam source code workspace. `/home/iturn/sciam` (sciam-auth, sciam, sciam-agent, sciam-secret, sciam-sdk, sciam-kit, sciam-dev).
