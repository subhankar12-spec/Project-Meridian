# Project Meridian — Production AWS Platform Blueprint

Project Meridian is a reference architecture and learning blueprint for designing, implementing and operating a production-oriented AWS commerce platform. It is organised as 18 documentation phases, numbered Phase 0 through Phase 17.

> **Important status statement:** this repository documents a proposed reference design. Documentation completion does not mean that AWS resources have been deployed, code has been executed, controls have been audited, load tests have passed or the platform is production-ready. Treat capacity, cost, scale, retention and recovery figures as planning assumptions until independently measured and approved.

## Goals

- Establish a governed multi-account AWS landing zone and security foundation.
- Design repeatable network, Terraform and EKS platform patterns.
- Define data, container, CI/CD, GitOps and progressive-delivery practices.
- Specify observability, disaster recovery, FinOps and production operations.
- Provide an end-to-end walkthrough and troubleshooting reference.

## Phase guide

| Phase | Chapter | Primary outcome |
|---:|---|---|
| 0 | [Project Planning and Requirements](Phase-0-Project-Planning-and-Requirements.md) | Scope, requirements, service tiers, assumptions and architecture decisions |
| 1 | [AWS Account Architecture and Governance](Phase-1-AWS-Account-Architecture-and-Governance.md) | Organizations, OUs, Control Tower and account vending |
| 2 | [IAM and Security Foundation](Phase-2-IAM-and-Security-Foundation.md) | Identity, workload access, secrets and security controls |
| 3 | [Network Architecture](Phase-3-Network-Architecture.md) | VPCs, subnets, routing, inspection and connectivity |
| 4 | [Terraform Foundation](Phase-4-Terraform-Foundation.md) | IaC repositories, state, modules and deployment workflow |
| 5 | [Compute Platform — EKS](Phase-5-Compute-Platform-EKS.md) | Kubernetes cluster and node-platform design |
| 6 | [Database and Data Infrastructure](Phase-6-Database-and-Data-Infrastructure.md) | Datastores, messaging, caching and data ownership |
| 7 | [Containerisation](Phase-7-Containerisation.md) | Image standards, build and registry practices |
| 8 | [CI Pipeline](Phase-8-CI-Pipeline.md) | Secure continuous integration and artifact production |
| 9 | [Application Deployment Architecture](Phase-9-Application-Deployment-Architecture.md) | Application packaging and Kubernetes deployment standards |
| 10 | [CD and GitOps](Phase-10-CD-and-GitOps.md) | Argo CD, progressive delivery and release promotion |
| 11 | [Observability](Phase-11-Observability.md) | Metrics, logs, traces, SLOs, alerting and operational dashboards |
| 12 | [High Availability and Disaster Recovery](Phase-12-High-Availability-and-Disaster-Recovery.md) | Resilience, recovery objectives and failover |
| 13 | [Cost Optimisation and FinOps](Phase-13-Cost-Optimisation-FinOps.md) | Cost allocation, optimisation and financial governance |
| 14 | [Production Operations](Phase-14-Production-Operations.md) | On-call, incident response, change and operational ownership |
| 15 | [End-to-End Implementation Roadmap](Phase-15-End-to-End-Implementation-Roadmap.md) | Dependency-ordered delivery and go-live gates |
| 16 | [Production Troubleshooting Wiki](Phase-16-Production-Troubleshooting-Wiki.md) | Diagnostic workflows and operational recovery |
| 17 | [Complete End-to-End Project Walkthrough](Phase-17-Complete-End-to-End-Project-Walkthrough.md) | Example change from development through deployment |

## How to use this repository

1. Start with Phase 0 and understand the scope, assumptions, non-functional requirements and decision status.
2. Read the phases in dependency order. Later chapters rely on earlier architecture decisions.
3. Treat proposed configurations and commands as examples until they have been validated against the selected AWS Region, provider versions, account controls and operational requirements.
4. Keep implementation evidence separate from design statements: link pull requests, test reports, load results, security reviews, restore exercises and cost measurements.
5. Resolve cross-phase decisions in a single ADR register before implementing conflicting alternatives.

## Production-scale implementation reference

The [Meridian Production-Scale AWS Implementation](Meridian-Production-Scale-Implementation.md) is the no-deploy, implementation-level companion to the PDF. It preserves the target multi-account, two-Region, EKS, data, CI/CD, GitOps, observability and DR scale. It is not a Kind demo. It contains configuration patterns and static validation guidance; no AWS resources are created and production readiness is not claimed.

## Practical implementation scope

This repository intentionally keeps implementation guidance inside the existing Markdown phase files. It does not require a new Terraform monorepo, a separate application repository or a large collection of generated manifests to begin learning.

Use two clearly separated targets:

- **Practical lab:** one AWS sandbox account, one Region, one small application, one EKS cluster only when needed, one database, one CI workflow and one Argo CD instance. Prefer local Docker/Kind for repeatable tests before creating billable AWS resources. Build one complete service path before expanding.
- **Meridian production target:** the multi-account, multi-Region design in the PDF. Its account separation, payments boundary, warm-standby Region, two Argo CD hubs and service-specific data boundaries are target architecture, not prerequisites for the first lab.

Every implementation example in a phase must say which target it belongs to, list prerequisites, provide commands/configuration, show a safe validation command and state the expected result. Mark destructive or billable steps clearly. Never label a lab shortcut as production-standard.

**Implementation status today:** the repository contains the PDF and Markdown documentation only. It does not currently contain Terraform modules, Kubernetes manifests, Helm charts, application source, CI workflows or test automation. Therefore the project is currently a detailed design/implementation guide, not an implementation-heavy code repository.

## Architecture governance

The phase documents are not independent specifications. Where a cross-phase inventory or decision differs, the relevant architecture owner must approve one canonical answer and update all affected chapters together. In particular, review:

- Account inventory and the distinction between initial landing-zone accounts and mature sandbox expansion (Phases 1 and 15).
- EKS management-cluster topology: the PDF's EKS inventory names one `platform-hub` (Section 6, page 37), while its GitOps section describes two hubs (`mgmt-nonprod` and `mgmt-prod`; Section 10, pages 62–63). The practical lab uses one `platform-hub`; the production target uses separate `mgmt-nonprod` and `mgmt-prod` management clusters. Together with seven workload clusters, that is a nine-cluster production target. The management-cluster Region and capacity must be approved before provisioning (Phases 5, 9, 10, 12 and 15).
- Aurora inventory: the PDF's summary table says four clusters (page 17), while its detailed workload table lists five contexts including payments (pages 44–45). Use the five named contexts as the planning inventory, with a formal ADR before production provisioning; wishlist remains unresolved (Phases 6 and 17).
- Service-tier latency objectives and SLO definitions (Phases 0 and 11).
- Canary telemetry contracts and fail-closed behaviour (Phases 10 and 11).

Each ADR should have a unique ID, context, options considered, decision, consequences, status, owner, approval date and review date. Proposed decisions must not be represented as accepted.

## Validation and production-readiness boundary

Before adopting this architecture, validate at minimum:

- AWS account, IAM, network and security controls in a non-production environment.
- Terraform plans, provider/module versions, state recovery and policy checks.
- EKS capacity, AZ-failure behaviour, upgrades, pod security and network policy.
- Database consistency, migrations, backups, restore and failover.
- CI provenance, artifact immutability, signing and GitOps permissions.
- SLOs, alert delivery, telemetry privacy, collector failure and observability cost.
- DR RTO/RPO through timed exercises and a documented failback.
- Operational ownership, on-call coverage, runbooks and formal go-live approval.

No phase is production-accepted merely because its documentation status says complete.

## Scope and contribution

This repository is a reference-design/documentation project. Before changing an architecture decision, identify dependent phases and update them consistently. Prefer small reviewed pull requests with explicit rationale and evidence. Do not commit credentials, account identifiers that should remain private, customer data, payment data, Terraform state or generated secrets.

## Licence

No licence is declared in this README. Do not assume the contents are licensed for reuse until the repository owner adds an explicit licence.
