![Sciam Logo](assets/logo.png)

# Deliverable 2: Project Plan and Management

## Document Information

- Project: Sciam
- Document: Project Plan and Management
- Version: 1.0
- Date: 2026-12-09
- Author: [Student Name]

## 1. Purpose of This Document

This document explains how the Sciam project was planned and managed. It covers the development methodology, work breakdown, schedule, milestones, deliverables, resources, roles, communication, risk management, quality control, and change control. It is written so that a supervisor or evaluator can understand how the project was organized from start to finish.

## 2. Project Overview

Sciam is a self-hosted platform made of four main services and two shared libraries:

- sciam-auth: identity and access management service.
- sciam-secret: secret vault service.
- sciam-core: control plane service.
- sciam-agent: host execution agent.
- sciam-sdk: client and authorization SDK.
- sciam-kit: service framework and runtime interfaces.

The project goal is to deliver a working integrated system and a complete academic documentation set.

## 3. Project Management Approach

### 3.1 Methodology

The project uses an iterative and incremental methodology. The work is divided into modules (auth, secret, core, agent, sdk/kit, dev environment) so each module can be designed, implemented, and tested before full integration.

This approach was selected because:

- The system has multiple services with clear boundaries.
- Integration risks are high if all components are built in isolation without checkpoints.
- Security features must be validated early (token checks, encryption, fail-closed behavior).
- A runnable demo is required for defense.

### 3.2 Work Phases

| Phase | Name | Main Activities | Exit Criteria |
|---|---|---|---|
| P1 | Initiation | Problem definition, topic approval, proposal | Proposal approved |
| P2 | Research | Literature review, comparison, tool selection | Review completed |
| P3 | Requirements | Functional/non-functional requirements, use cases | SRS approved |
| P4 | Design | Architecture, data model, interfaces, security design | Design document approved |
| P5 | Implementation | Module coding, migrations, APIs, runtime wiring | Modules build and pass module tests |
| P6 | Integration | Compose stack, service wiring, setup flow, end-to-end flow | Core flow works end to end |
| P7 | Testing | Unit/integration/security/reliability evaluation | Test report completed |
| P8 | Documentation | Manuals, final report, slides | All deliverables complete |
| P9 | Defense | Demo rehearsal, presentation, Q&A preparation | Final defense completed |

## 4. Work Breakdown Structure (WBS)

### 4.1 WBS Level 1

1. Project initiation and planning
2. Research and requirements
3. System design
4. sciam-auth implementation
5. sciam-secret implementation
6. sciam-core implementation
7. sciam-agent implementation
8. sciam-sdk and sciam-kit implementation
9. Integration and deployment
10. Testing and evaluation
11. Documentation and defense

### 4.2 WBS Detail

#### 1. Project Initiation and Planning
- 1.1 Identify problem
- 1.2 Define objectives and scope
- 1.3 Prepare proposal
- 1.4 Create schedule and risk register

#### 2. Research and Requirements
- 2.1 Review identity platforms
- 2.2 Review secret managers
- 2.3 Review control-plane/agent systems
- 2.4 Define functional requirements
- 2.5 Define non-functional requirements
- 2.6 Define use cases and acceptance criteria

#### 3. System Design
- 3.1 Define overall architecture
- 3.2 Define trust boundaries
- 3.3 Define data models
- 3.4 Define API and gRPC contracts
- 3.5 Define security controls
- 3.6 Define deployment topology

#### 4. sciam-auth Implementation
- 4.1 Bootstrap/config/database/Redis
- 4.2 Tenant/user/role/permission modules
- 4.3 OAuth/OIDC flows and token issuance
- 4.4 MFA and federation
- 4.5 Audit, webhooks, email
- 4.6 Console and identity UI integration

#### 5. sciam-secret Implementation
- 5.1 Config and root-key providers
- 5.2 Database schema and migrations
- 5.3 Envelope encryption and key ring
- 5.4 Secret CRUD/versioning APIs
- 5.5 Authz, audit, webhooks
- 5.6 Dynamic credentials and reaper

#### 6. sciam-core Implementation
- 6.1 Config, DB, migrations
- 6.2 Domain models (tenant/project/service/provider/agent/resource/event)
- 6.3 REST API
- 6.4 AgentGateway gRPC
- 6.5 Setup orchestration for auth and secret
- 6.6 Steward and supervision loops

#### 7. sciam-agent Implementation
- 7.1 Config/bootstrap and identity
- 7.2 Enrollment and mTLS
- 7.3 Docker runtime driver
- 7.4 Worker loops (register, heartbeat, pull, reconcile, drift)
- 7.5 State cache and offline supervision
- 7.6 Inbound gRPC and health endpoints

#### 8. sciam-sdk and sciam-kit Implementation
- 8.1 Token verifier and credentials
- 8.2 MRN authz guard
- 8.3 Service bootstrap utilities
- 8.4 Runtime interface

#### 9. Integration and Deployment
- 9.1 Local replace/module wiring
- 9.2 Dockerfiles and compose profiles
- 9.3 Nginx/certs/dev launcher
- 9.4 End-to-end demo flow

#### 10. Testing and Evaluation
- 10.1 Unit tests
- 10.2 Integration tests
- 10.3 Security checks
- 10.4 Failure/recovery checks
- 10.5 Comparative evaluation

#### 11. Documentation and Defense
- 11.1 Write deliverables
- 11.2 Prepare slides and demo script
- 11.3 Rehearse Q&A

## 5. Schedule and Timeline

### 5.1 Gantt-Style Schedule (Planned)

| Task | W1 | W2 | W3 | W4 | W5 | W6 | W7 | W8 | W9 | W10 | W11 | W12 | W13 | W14 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Proposal and approval | X | X |  |  |  |  |  |  |  |  |  |  |  |  |
| Literature review |  | X | X |  |  |  |  |  |  |  |  |  |  |  |
| Requirements (SRS) |  |  | X | X |  |  |  |  |  |  |  |  |  |  |
| Design and architecture |  |  |  | X | X |  |  |  |  |  |  |  |  |  |
| Auth implementation |  |  |  |  | X | X | X |  |  |  |  |  |  |  |
| Secret implementation |  |  |  |  |  | X | X | X |  |  |  |  |  |  |
| Core implementation |  |  |  |  |  |  | X | X | X |  |  |  |  |  |
| Agent/sdk/kit implementation |  |  |  |  |  |  |  | X | X | X |  |  |  |  |
| Integration and dev stack |  |  |  |  |  |  |  |  | X | X | X |  |  |  |
| Testing and evaluation |  |  |  |  |  |  |  |  |  |  | X | X |  |  |
| Final docs and presentation |  |  |  |  |  |  |  |  |  |  |  | X | X | X |

### 5.2 Milestones

| Milestone ID | Milestone | Target Week | Evidence |
|---|---|---:|---|
| M1 | Proposal approved | W2 | Proposal document |
| M2 | Requirements baselined | W4 | SRS |
| M3 | Design approved | W5 | Design document |
| M4 | Auth module working | W7 | Auth service runs, basic flows tested |
| M5 | Secret module working | W8 | Secret create/read/version works |
| M6 | Core + agent control loop working | W10 | Agent pulls work and reports status |
| M7 | Full stack integrated | W11 | Compose/dev stack runs |
| M8 | Testing completed | W12 | Test report |
| M9 | Final submission ready | W14 | All deliverables and demo |

## 6. Deliverables

| ID | Deliverable | Description | Phase |
|---|---|---|---|
| D1 | Project Proposal | Problem, objectives, scope, methodology | P1 |
| D2 | Project Plan and Management | Schedule, WBS, risks, quality plan | P1 |
| D3 | Literature Review and Comparative Analysis | Related systems and justification | P2 |
| D4 | Software Requirements Specification | Functional/non-functional requirements | P3 |
| D5 | System Design and Architecture Document | Architecture, models, interfaces | P4 |
| D6 | Implementation and Technical Documentation | How modules were built | P5-P6 |
| D7 | Testing, Validation and Evaluation Report | Test cases, results, evaluation | P7 |
| D8 | Security, Privacy and Risk Assessment | Threats, controls, residual risk | P7 |
| D9 | User Manual and Deployment Guide | Install/configure/use instructions | P8 |
| D10 | Final Defense Presentation | Slide-style presentation script | P9 |

## 7. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| Student / Developer | Requirements, design, coding, testing, documentation, demo |
| Supervisor | Guidance, reviews, milestone approval, feedback |
| Evaluators/Panel | Review deliverables, attend demo, assess project |
| Test users (optional) | Provide feedback on usability and setup clarity |

For this individual project, the student performs all engineering roles: analyst, designer, backend developer, security engineer, tester, DevOps engineer, and technical writer.

## 8. Resources

### 8.1 Hardware Resources

- Personal computer (Linux workstation)
- Enough CPU/RAM/storage to run Docker containers (Postgres, Redis, auth, secret, core, agent, consoles)

### 8.2 Software Resources

- Go toolchain
- Docker Engine and Docker Compose
- PostgreSQL
- Redis
- Git
- Protobuf/gRPC tools (buf/protoc as used by repos)
- Web browser for console testing
- curl/grpcurl for API testing

### 8.3 Knowledge Resources

- Sciam source code workspace
- OAuth 2.0 / OIDC specifications
- Go documentation
- Docker and PostgreSQL documentation
- Security best practices for secrets and access control

## 9. Communication Plan

| Activity | Participants | Frequency | Output |
|---|---|---:|---|
| Supervisor meeting | Student, supervisor | Weekly/bi-weekly | Feedback and action items |
| Progress log update | Student | Weekly | Logbook entry |
| Milestone review | Student, supervisor | At each milestone | Approval/corrections |
| Demo rehearsal | Student (and peers/supervisor if available) | Before defense | Demo checklist |

## 10. Risk Management Plan

### 10.1 Risk Register

| ID | Risk | Category | Probability | Impact | Mitigation | Owner |
|---|---|---|---|---:|---:|---|---|
| R1 | Scope too large | Schedule | Medium | High | Prioritize end-to-end core flow; modular delivery | Student |
| R2 | Service integration failure | Technical | Medium | High | Use stable contracts, local replaces, integration tests | Student |
| R3 | Security misconfiguration | Security | Medium | High | Fail-closed defaults, env validation, documented setup | Student |
| R4 | Data loss during development | Technical | Low | Medium | Git version control, DB backups/volume management | Student |
| R5 | Docker/runtime environment issues | Environment | Medium | Medium | Dev compose profiles, documented setup steps | Student |
| R6 | Token/auth setup complexity blocks demo | Integration | Medium | High | Prepare scripted demo and known-good config | Student |
| R7 | Documentation falls behind code | Project | Medium | Medium | Update docs per milestone | Student |
| R8 | Defense demo failure | Presentation | Low | High | Local demo script, backup screenshots, rehearsal | Student |

### 10.2 Risk Monitoring

Risks are reviewed at each milestone. Any risk with high impact and medium/high probability is escalated to the supervisor for guidance.

## 11. Quality Management Plan

### 11.1 Quality Objectives

- Correctness: core flows work as specified.
- Security: sensitive data is protected and access is checked.
- Reliability: agent and services handle common failure cases.
- Maintainability: code is modular and documented.
- Usability: setup and operation steps are clear.

### 11.2 Quality Activities

| Activity | When | Measure |
|---|---|---|
| Code review (self-review) | Every module | Issues fixed before merge/commit |
| Unit tests | During implementation | Pass/fail test results |
| Integration checks | After module integration | End-to-end flow success |
| Security checks | Before final demo | No open critical misconfiguration in demo setup |
| Documentation review | Each milestone | Completeness against rubric |
| Demo rehearsal | Before defense | Demo runs within time limit |

## 12. Change Control

Changes are managed using this process:

1. Identify the change (bug, requirement gap, improvement).
2. Record the reason and impact.
3. Assess effect on schedule, scope, and security.
4. Approve change (student and supervisor for major scope changes).
5. Implement and test.
6. Update related documents.

Small bug fixes are handled immediately. Major scope changes (for example adding a new runtime driver) require schedule review.

## 13. Configuration Management

- Source code is managed in Git repositories in the workspace.
- Each service has its own module (`go.mod`) and versioned files.
- Configuration is environment-driven (`.env`/env vars), with examples provided.
- Database schema changes are managed through migration files.
- API contracts are defined in protobuf/OpenAPI files where applicable.
- Documentation deliverables are stored in `/home/iturn/sciam-e`.

## 14. Project Monitoring and Reporting

Progress is measured by milestone completion and working demos.

| Indicator | Target |
|---|---|
| Milestones completed on time | >= 80% |
| Core end-to-end demo working before defense | Yes |
| Critical defects open at defense | 0 |
| Required deliverables submitted | 100% |
| Unit/integration tests for core modules | Passing |

## 15. Conclusion

This plan provides the structure for delivering Sciam as a complete final-year project. The modular plan reduces risk, the milestone schedule makes progress visible, and the quality/risk controls support a reliable defense demo and complete documentation set.
