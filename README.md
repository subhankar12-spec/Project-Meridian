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

## Architecture governance

The phase documents are not independent specifications. Where a cross-phase inventory or decision differs, the relevant architecture owner must approve one canonical answer and update all affected chapters together. In particular, review:

- Account inventory and the distinction between initial landing-zone accounts and mature sandbox expansion (Phases 1 and 15).
- EKS management-cluster topology (Phases 5, 9, 10, 12 and 15).
- Aurora cluster count and service-to-database ownership, including wishlist (Phases 6 and 17).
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
