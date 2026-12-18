# Phase 0 – Project Planning and Requirements

**Project:** Meridian Commerce Platform (reference architecture)  
**Document status:** COMPLETED – reference-design planning baseline  
**Version:** 2.0  
**Last updated:** 2026-12-18  
**Primary source:** *Production AWS Platform Blueprint: Infra and DevOps for a 10M-User Commerce Company*  
**Decision authority for this reference design:** Project CTO / Chief Architect role

---

## 1. Executive decision

We will design a production-oriented AWS platform for **Meridian**, a fictional North American multi-vendor commerce marketplace. The platform will be treated as a credible enterprise reference architecture that can later be adapted to a real company.

I am setting the initial requirements and architecture direction now rather than blocking progress on company-specific discovery. These are **reference-design decisions**, not claims about an unidentified real company's needs.

The project has two distinct layers:

1. **Meridian reference baseline:** a consistent, internally coherent architecture using the supplied blueprint and the decisions in this handbook.
2. **Real-company adaptation:** a controlled validation exercise before any real deployment. Geography, data residency, legal obligations, traffic measurements, budget, recovery commitments, team capability and vendor constraints must be confirmed by the adopting company.

No production infrastructure will be deployed as part of this planning phase.

## 2. Decision labels

Every important statement in this handbook uses one of these labels:

- **[Blueprint]** Explicitly stated in the uploaded Meridian blueprint.
- **[CTO decision]** A decision selected for this reference architecture.
- **[Best practice]** A generally applicable engineering or operational practice.
- **[Validate]** A value or obligation that must be confirmed before real-company adoption or production approval.

Blueprint capacity and cost figures are planning inputs, not measured facts or guarantees.

## 3. Business context and product scope

### 3.1 Business model

**[Blueprint]** Meridian is a fictional North American marketplace selling physical goods through a mobile application and website. It connects buyers with approximately 120,000 third-party sellers.

### 3.2 Business capabilities in scope

**[CTO decision]** The reference platform must support these business capabilities:

1. Customer registration, authentication and profile management.
2. Seller onboarding and seller profile management.
3. Product catalogue and listing lifecycle.
4. Product discovery, search and browse.
5. Shopping cart and checkout orchestration.
6. Order creation, status tracking and order history.
7. Payment-provider integration without storing raw payment-card data in Meridian systems.
8. Seller order fulfilment and operational workflows.
9. Customer and seller notifications.
10. Administrative operations, support and audit trails.
11. Marketplace event processing and analytical data export.

The detailed product rules, API contracts and application implementation are outside the infrastructure blueprint and will be treated as application-team inputs.

### 3.3 Explicit exclusions from this platform baseline

**[CTO decision]** The first reference design does not attempt to fully design:

- Machine-learning model training and online recommendation ranking.
- A complete enterprise data warehouse or lakehouse analytics programme.
- Mobile app-store publishing and mobile-device management.
- Payment-provider internals or card-network infrastructure.
- Seller ERP integrations beyond the platform's integration boundary.
- Detailed business process, tax, accounting or legal policy.

These may integrate with the platform but require separate product and domain designs.

## 4. Workload and scale baseline

The following values are adopted from the blueprint as the starting design envelope.

| Metric | Reference value | Classification / interpretation |
|---|---:|---|
| Registered users | 10 million | [Blueprint] Planning assumption |
| Daily active users | 2.5 million | [Blueprint] Planning assumption |
| Monthly active users | 6 million | [Blueprint] Planning assumption |
| Third-party sellers | 120,000 | [Blueprint] Planning assumption |
| Active listings | 8 million | [Blueprint] Planning assumption |
| Normal daily orders | 150,000 | [Blueprint] Planning assumption |
| Black Friday daily orders | 450,000 | [Blueprint] 3× event assumption |
| Average order value | USD 55 | [Blueprint] Planning assumption |
| Sessions per DAU per day | 1.6 | [Blueprint] Planning assumption |
| API calls per session | 35 | [Blueprint] Planning assumption |
| API calls per day | Approximately 140 million | [Blueprint] Derived planning estimate |
| Average API rate | Approximately 1,620 requests/second | [Blueprint] Derived planning estimate |
| Normal peak API rate | 6,000 requests/second | [Blueprint] Design target |
| Event peak API rate | 18,000 requests/second | [Blueprint] Design target |
| Search peak | 1,500 requests/second normal; 4,500 event | [Blueprint] Design target |
| Checkout calls | 40 requests/second normal; 120 event | [Blueprint] Design target |
| Application pods | Approximately 550 normal peak; 1,600 event peak | [Blueprint] Estimated capacity |
| Worker nodes | Approximately 70 normal peak; 170 event peak | [Blueprint] Estimated capacity |
| Kafka events | 15,000 events/second normal; 45,000 event peak | [Blueprint] Design estimate |
| Compressed clickstream | 60 GB/day normal; 150 GB/day event | [Blueprint] Planning estimate |
| Monthly cloud budget | USD 450,000 | [Blueprint] Estimate; not an approved budget |

### 4.1 Capacity decisions

**[CTO decision]**

- The platform must be designed for the **18,000 requests/second event peak** as the initial reference envelope.
- Normal and event traffic must be modelled separately. We will not keep all resources permanently provisioned at event-peak size without a cost justification.
- Stateless application capacity should scale horizontally, with tested scale-out and scale-in behaviour.
- Stateful services must be sized using workload-specific storage, IOPS, connection, throughput, partition, replication and recovery analysis; pod counts alone are not sufficient.
- Load tests must validate the full request path, not only an isolated service.
- Capacity headroom, scaling delay, quota limits, dependency limits and failure-mode capacity must be included in later engineering phases.

**[Validate]** The blueprint's pod and node estimates are not accepted as final Kubernetes sizing. They must be recalculated from measured CPU/memory requests, workload profiles, pod density, AZ distribution, node types, disruption budgets, autoscaling delay and service-specific constraints.

### 4.2 Required workload test profiles

**[CTO decision]** Later implementation and performance testing must include:

1. Baseline steady traffic.
2. Normal daily peak.
3. Event peak at the stated 18,000 requests/second envelope.
4. Sudden traffic ramp-up and flash-sale burst.
5. Sustained peak over a representative event duration.
6. Dependency degradation (database, cache, search or messaging).
7. Partial AZ impairment.
8. Recovery after load subsides.

The test plan must capture throughput, p50/p95/p99 latency, error rate, saturation, queue lag, throttling, autoscaling reaction time and cost per transaction.

## 5. Functional and non-functional requirements

### 5.1 Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Support customer-facing web and mobile API workloads | Must |
| FR-02 | Support seller-facing and administrative workloads | Must |
| FR-03 | Support catalogue, listing, browse and search workloads | Must |
| FR-04 | Support cart, checkout, order and payment-provider integration workflows | Must |
| FR-05 | Support asynchronous event-driven communication between services | Must |
| FR-06 | Support operational notifications and background workers | Should |
| FR-07 | Export operational and clickstream data to durable object storage for downstream use | Should |
| FR-08 | Provide auditable administrative and privileged operations | Must |

### 5.2 Non-functional requirements

| Domain | Reference requirement | Design response |
|---|---|---|
| Scalability | Handle the 18,000 requests/second event design envelope | Horizontal scaling, load testing, quota planning and bottleneck testing |
| Availability | Use service-tier targets in Section 6 | Multi-AZ primary-region design and service-specific resilience |
| Latency | Meet tier-specific latency objectives | Measure end-to-end and dependency latency; do not infer API latency from infrastructure alone |
| Security | Least privilege and identity-based access | Multi-account boundaries, federation, workload identity, encryption and audit |
| Data protection | Protect data in transit and at rest | TLS, managed encryption keys, controlled secrets and data classification |
| Durability | Protect critical business and audit data | Backups, replication where justified, restore testing and retention policies |
| Recoverability | Meet the tier-specific RPO/RTO targets | Documented recovery plans and tested failover/restore |
| Operability | Detect, diagnose and recover from failures | Metrics, logs, traces, alerting, runbooks and incident processes |
| Deployability | Deliver changes safely and repeatably | Automated CI, immutable artifacts, GitOps and progressive delivery |
| Cost control | Make cost visible and attributable | Tags, budgets, cost allocation, workload-level unit economics |
| Auditability | Produce evidence of privileged actions and platform changes | Centralized audit logging, change history and access reviews |

### 5.3 Security baseline

**[CTO decision]**

- No permanent IAM access keys for human or CI/CD access where federation/OIDC is supported.
- Human access must be federated and role-based, with privileged access separated from routine work.
- Workloads must use short-lived workload identities rather than embedded cloud credentials.
- Secrets must not be committed to source control, container images, Terraform state in plaintext, or application configuration repositories.
- Encryption in transit and at rest is mandatory for sensitive and business-critical data.
- Production and non-production environments must have strong isolation.
- Administrative actions and security-relevant events must be centrally auditable.
- Security controls must be tested continuously in CI and in the deployed environment.

These are architecture requirements; detailed IAM policies, KMS key design, network controls and security services are covered in their dedicated phases.

## 6. Service tiers, SLOs and recovery objectives

The blueprint defines four service tiers. We adopt these as initial reference objectives.

| Tier | Availability objective | Latency objective | RPO | RTO | Typical classification |
|---|---:|---:|---:|---:|---|
| Tier 0 | 99.95% | p99 1.5 seconds | 1 minute | 30 minutes | Critical revenue and transaction paths |
| Tier 1 | 99.9% | p99 800 ms | 5 minutes | 2 hours | Important customer and seller capabilities |
| Tier 2 | 99.5% | p99 1.5 seconds | 1 hour | 8 hours | Important but less time-critical services |
| Tier 3 | 99% | Best effort | 24 hours | 24 hours | Non-critical or internal workloads |

**[CTO decision]** Assign initial service tiers as follows, subject to service-owner review:

- Tier 0: checkout orchestration, order acceptance, payment-provider integration boundary, critical identity/authentication dependencies.
- Tier 1: catalogue read path, cart, seller order operations, core customer account functions.
- Tier 2: search indexing and non-critical browse enrichment, notifications, selected background workflows.
- Tier 3: internal reporting, non-critical administrative analytics and development tooling.

**Important:** Search is customer-visible and may deserve Tier 1 in a real service decomposition. Its initial Tier 2 placement is a planning classification only; the service owner must confirm business impact and dependencies.

Availability SLOs are not the same as infrastructure uptime. They must be measured from user-observable service indicators, with defined measurement windows, exclusions and error-budget policy.

**[Validate]** The business must approve whether these SLOs are commercially meaningful and fundable. RPO and RTO must be tested against actual data stores and business processes, not merely documented.

## 7. Geographic and regional strategy

**[Blueprint]**

- Primary AWS Region: `us-east-1`.
- Disaster recovery Region: `us-west-2`.
- Primary-region architecture spans three Availability Zones.

**[CTO decision]** Retain this Region pair for the Meridian reference design to preserve blueprint consistency. Design the primary environment for Multi-AZ resilience and the secondary Region for recovery capability appropriate to each service tier.

**[Validate before real-company adoption]**

- Customer and seller locations.
- Data residency and cross-border transfer requirements.
- Applicable privacy, consumer protection, financial and sector-specific obligations.
- Regional service availability and quotas.
- Latency requirements for customer populations.
- DR-region independence and recovery feasibility.
- Contractual requirements and provider availability.

The estimated location of a project participant is not a basis for changing Meridian's North American reference geography.

## 8. Compliance and payment-data boundary

**[Blueprint]** The reference design mentions PCI DSS 4.0 (SAQ A-EP scope), SOC 2 Type II and CCPA/CPRA. It also states that Meridian does not store PAN and that card data remains with the payment processor.

**[CTO decision]**

- Treat payment processing as an integration with a specialized payment provider.
- Keep raw PAN and sensitive authentication data out of Meridian application services, logs, traces, analytics and support tooling.
- Use provider-hosted or provider-controlled payment collection flows where appropriate to the selected integration model.
- Store only the minimum provider tokens, transaction references and payment metadata needed for business operations, subject to security and legal review.
- Maintain explicit data-flow diagrams and a data inventory before claiming a compliance scope.

**[Validate]** A qualified compliance assessor and legal counsel must determine the actual PCI scope and applicable obligations. This document does not certify PCI DSS, SOC 2 or privacy compliance. SAQ eligibility depends on the real payment integration and environment and must not be assumed from the blueprint label alone.

## 9. Reference architecture decisions

The following choices preserve the supplied blueprint's technical direction. Detailed implementation and version validation belong to later phases.

| Architecture area | Meridian baseline decision | Rationale |
|---|---|---|
| Organization and governance | AWS Organizations, Control Tower and AFT; approximately 14 accounts | Account isolation, standardized account vending and guardrails |
| Payments isolation | Dedicated payments account and dedicated EKS cluster as described by the blueprint | Reduce blast radius and separate sensitive payment integration workloads |
| Compute | Amazon EKS with Karpenter | Kubernetes platform and flexible node provisioning for the microservice estate |
| Infrastructure as Code | Terraform with Terragrunt | Repeatable, reviewable and modular infrastructure management |
| CI | GitHub Actions | Standardized source-driven build and validation pipeline |
| Container registry | Amazon ECR | Managed image storage and integration with AWS runtime |
| CD/GitOps | Argo CD and Argo Rollouts | Declarative reconciliation and progressive delivery |
| Relational data | Amazon Aurora PostgreSQL | Transactional relational workloads |
| Key-value / NoSQL | Amazon DynamoDB | Managed high-scale key-value/document access patterns |
| Cache | Valkey-compatible managed cache service | Low-latency caching and ephemeral data |
| Event streaming | Amazon MSK (Kafka) | Durable event streaming and asynchronous service integration |
| Search | Amazon OpenSearch Service | Search and indexing workloads |
| Object storage | Amazon S3 | Durable object, backup and data-export storage |
| Edge and protection | Route 53, CloudFront, AWS WAF and Shield | DNS, content delivery and edge protection |
| Ingress | VPC origin and internal Application Load Balancer as described in the blueprint | Controlled path from edge into private application infrastructure |
| Observability | Prometheus/AMP, Grafana, CloudWatch, OpenSearch and Tempo | Metrics, dashboards, logs and traces |

### 9.1 Architecture guardrails

1. Do not replace a selected service without an Architecture Decision Record (ADR).
2. Do not introduce contradictory account boundaries, Region choices, CIDRs, cluster names or naming conventions.
3. Prefer managed services when they reduce operational burden without violating workload requirements.
4. Kubernetes is retained because it is part of the supplied reference design; for a real company, the need for Kubernetes must be validated against team maturity, application characteristics and total operating cost.
5. Keep data ownership with the service/domain that owns the business capability.
6. Treat cross-region replication and active/active operation as explicit service-level decisions, not universal defaults.
7. Keep application runtime, infrastructure provisioning and deployment reconciliation responsibilities distinct.

## 10. Organization, teams and operating model

**[Blueprint]** The assumed organization includes approximately 120 engineers across 14 squads and a platform/SRE team assumption of 10.

**[CTO decision]** Adopt a platform-team operating model:

- **Platform Engineering / SRE:** owns the paved road, shared clusters, infrastructure modules, platform reliability, observability standards and platform runbooks.
- **Product squads:** own their services, service-level indicators, application deployment manifests, on-call readiness and data contracts.
- **Security:** owns security policy, threat modelling standards, security review and incident coordination.
- **Data/domain owners:** own data classification, retention, access and recovery requirements.
- **Finance/FinOps:** owns budget governance, cost allocation and unit-economics reporting.
- **Business/product leadership:** owns business criticality, customer impact, SLO approval and risk acceptance.

A RACI matrix and named service ownership catalogue will be produced before production readiness.

## 11. Cost and financial baseline

**[Blueprint]** USD 450,000/month is the reference steady-state cloud budget estimate.

**[CTO decision]** Use this only as an initial planning envelope. Do not treat it as a purchase approval, quote, forecast guarantee or target to spend.

Cost model requirements:

- Separate production, non-production, shared platform, security and data costs.
- Attribute costs by account, environment, team, service and business capability where feasible.
- Track cost per order, cost per active user and cost per 1,000 API requests.
- Model normal periods and event peaks separately.
- Include data transfer, NAT, load balancing, logging, metrics, tracing, storage, backups, support and licensing.
- Include DR standby and replication costs.
- Establish budget alerts and anomaly detection.
- Require cost estimates and capacity assumptions to be reviewed before implementation approval.

The detailed FinOps implementation belongs to Phase 13.

## 12. Architecture risks and mitigations

| ID | Risk | Impact | Initial mitigation / action |
|---|---|---|---|
| R-01 | Blueprint workload figures are estimates, not measured traffic | Over/under-provisioning | Validate with analytics, load tests and demand forecasts |
| R-02 | EKS and microservices may exceed the operating maturity of a smaller real company | Complexity and operational cost | Validate team skills; retain as reference baseline but assess fit during adaptation |
| R-03 | 18k RPS aggregate target hides uneven service demand | Hotspots and cascading failures | Build per-service workload models and dependency budgets |
| R-04 | Payment integration may create a larger compliance scope than expected | Regulatory and security exposure | Map data flows and obtain qualified scope assessment |
| R-05 | Cross-region recovery may not meet stated RPO/RTO | Prolonged outage or data loss | Test recovery by data service and service tier |
| R-06 | Observability volume may create material cost and data exposure | Budget and privacy risk | Define retention, sampling, redaction and access controls |
| R-07 | Approximately 14 accounts can create governance overhead | Operational complexity | Automate account vending and policy guardrails |
| R-08 | Service quotas or regional service constraints may block event capacity | Failed scaling or deployment | Maintain quota register and validate before launch |
| R-09 | Budget estimate may omit business growth or hidden shared costs | Budget overrun | Build a detailed service-level cost model |
| R-10 | Unclear service ownership can delay incident response | Extended customer impact | Define ownership, SLOs, escalation and runbooks |

## 13. Assumptions register

| ID | Assumption | Owner for future validation | Required evidence |
|---|---|---|---|
| A-01 | Meridian has 10M registered users and 2.5M DAU | Product / Analytics | Usage analytics and forecast |
| A-02 | Event peak reaches 18,000 API requests/second | Architecture / Performance | Workload model and load-test results |
| A-03 | 45 microservices are in the target estate | Engineering leadership | Service catalogue and domain map |
| A-04 | Primary and DR Regions are `us-east-1` and `us-west-2` | Architecture / Legal | Geography, residency and latency review |
| A-05 | Approximately 14 AWS accounts are appropriate | Cloud governance | Account responsibility and isolation model |
| A-06 | EKS is the appropriate runtime platform | CTO / Platform team | Skills, workload and TCO assessment |
| A-07 | Payment data can remain with the processor | Payments / Security / Legal | Provider flow, token model and assessor review |
| A-08 | USD 450k/month is a useful planning envelope | Finance / FinOps | Cost model and approved budget |
| A-09 | Tier targets are commercially appropriate | Product / Business owners | Business impact analysis and SLO approval |
| A-10 | 10-person platform/SRE team can operate the platform | Engineering leadership | On-call, support and staffing model |

## 14. Architecture Decision Records

### ADR-001 – Two-layer architecture governance

- **Status:** Accepted
- **Decision:** Maintain Meridian as the canonical reference architecture and a separate real-company adaptation register.
- **Reason:** Preserve source consistency while avoiding the false assumption that fictional company parameters apply to an adopter.
- **Consequence:** Any real-company deviation must record the requirement, impact, options, decision owner and approval.

### ADR-002 – Retain the blueprint's AWS service direction

- **Status:** Accepted for the Meridian reference baseline
- **Decision:** Retain the AWS services and tools in Section 9 unless a documented ADR changes them.
- **Reason:** The supplied blueprint is the primary architecture source.
- **Consequence:** Implementation details and current service capabilities must still be verified in the relevant phase.

### ADR-003 – Design for event peak, operate economically at normal demand

- **Status:** Accepted
- **Decision:** Use 18,000 requests/second as the reference event envelope while scaling normal operation economically.
- **Reason:** Event demand is materially higher than normal peak.
- **Consequence:** Autoscaling, quota planning, load testing and event-readiness procedures are mandatory.

### ADR-004 – Multi-AZ primary and regional DR

- **Status:** Accepted for reference design
- **Decision:** Retain three-AZ primary-region deployment and `us-west-2` DR region.
- **Reason:** Align with blueprint and provide a basis for regional recovery.
- **Consequence:** Recovery mode and replication must be selected per service tier and data store.

### ADR-005 – Payment data minimization

- **Status:** Accepted
- **Decision:** Keep raw cardholder data outside Meridian's platform wherever the business integration permits.
- **Reason:** Reduce sensitive-data exposure and compliance scope.
- **Consequence:** Payment flow and scope require independent validation; no compliance certification is implied.

### ADR-006 – Identity-first access

- **Status:** Accepted
- **Decision:** Use federation and short-lived credentials for humans, automation and workloads; avoid permanent access keys.
- **Reason:** Reduce credential exposure and improve auditability.
- **Consequence:** IAM, OIDC and workload identity become foundational design requirements in later phases.

## 15. Delivery approach and phase dependencies

The project follows the 18-phase documentation roadmap in this repository: Phase 0 through Phase 17, in sequence. Use the README for navigation and Phase 15 for the end-to-end delivery roadmap. Work proceeds sequentially, one phase at a time.

Phase 0 establishes the requirements and architecture baseline. Phase 1 depends on the account, environment and governance requirements established here. Subsequent phases depend on the decisions and outputs of earlier phases.

No real infrastructure deployment is authorized by this document.

## 16. Phase 0 deliverables

| Deliverable | Status | Notes |
|---|---|---|
| Business and product context | Drafted | Reference scope established |
| Workload and scale baseline | Drafted | Blueprint estimates retained as assumptions |
| Functional requirements | Drafted | Initial capability-level requirements |
| Non-functional requirements | Drafted | Detailed SLOs and tests continue below |
| Service tier and recovery baseline | Drafted | Business approval and technical validation pending |
| Regional strategy | Drafted | Blueprint pair retained |
| Security and compliance boundary | Drafted | Formal compliance review pending |
| AWS service selection baseline | Drafted | Implementation validation deferred to later phases |
| Team and ownership model | Drafted | Named RACI/service owners pending |
| Cost baseline | Drafted | USD 450k/month treated as estimate |
| Risks and assumptions registers | Drafted | To be refined as phases progress |
| Architecture decision records | Drafted | ADRs 001–006 |
| Phase 0 acceptance review | Not complete | Criteria below remain open |

## 17. Phase 0 acceptance criteria

Phase 0 may be marked **COMPLETED** only when all of the following are satisfied:

- [ ] Business scope and explicit exclusions are approved.
- [ ] Functional requirements are mapped to business capabilities and service owners.
- [ ] Workload assumptions are traced to source data or explicitly retained as estimates.
- [ ] Per-service traffic, storage, throughput and growth models are documented.
- [ ] SLOs, SLIs, error-budget policy and service tiers are approved.
- [ ] RPO/RTO are approved by business owners and supported by recovery designs.
- [ ] Data classification, data flows, residency and retention requirements are documented.
- [ ] Security threat model and compliance scope are reviewed by accountable specialists.
- [ ] AWS account, Region and service direction is documented and internally consistent.
- [ ] Cost model and budget envelope are reviewed by Finance/FinOps.
- [ ] Team ownership, escalation and operational responsibilities are assigned.
- [ ] Risks, assumptions, dependencies and ADRs have owners and review dates.
- [ ] Real-company adaptation checklist is ready for use.
- [ ] Master Progress Tracker accurately reflects the verified state.

## 18. Knowledge check

1. Why are the blueprint's 18,000 requests/second and 550/1,600 pod estimates planning assumptions rather than guarantees?
2. What is the difference between availability, latency SLO, RPO and RTO?
3. Why should payment data flows be mapped before claiming a particular PCI scope?
4. Why does a multi-region architecture not automatically guarantee the required RPO and RTO?
5. What operational risks are introduced by a 45-microservice EKS platform?
6. Why should normal and event-peak capacity be modelled separately?
7. What evidence is needed before accepting the USD 450,000/month estimate as a real budget?
8. Why is Meridian's reference geography not automatically the right geography for an adopting company?

## 19. Practical exercises

These are design exercises; no AWS account or deployment is required.

1. Draw the customer request path from DNS/edge to application services and data dependencies.
2. Create a service catalogue for the 45 assumed microservices with owner, tier, dependencies and data classification.
3. Build a workload worksheet that converts daily users and sessions into average and peak request rates.
4. Create an SLI proposal for checkout, including successful transaction rate and end-to-end latency.
5. Create a data-flow diagram for payment-provider integration and identify where sensitive data could appear.
6. Build a first-pass monthly cost model with normal and event-peak scenarios.
7. Select one Tier 0 service and write a recovery test plan that proves its RPO and RTO.

## 20. Current Phase 0 status and next work

**Status: IN PROGRESS**

Completed in this working baseline:
- Meridian business and product scope.
- Initial functional and non-functional requirements.
- Blueprint workload assumptions and event envelope.
- Service tier and recovery objectives.
- Regional, security, compliance and payment-data direction.
- Reference AWS service decisions.
- Initial operating model, cost assumptions, risks and ADRs.
- Phase 0 acceptance criteria.

Remaining before Phase 0 completion:
1. Build the per-service workload and capacity model.
2. Define detailed SLI/SLO measurement and error-budget policy.
3. Define data classification, retention and residency requirements.
4. Build a service catalogue and dependency map.
5. Complete ownership/RACI and operational responsibility mapping.
6. Expand the cost model and quantify DR/event-readiness costs.
7. Review all Phase 0 acceptance criteria and close gaps.

**Next action:** Continue Phase 0 by creating the service catalogue, dependency model and workload-sizing worksheet. Do not begin Phase 1 until Phase 0 acceptance criteria are met.

---

*End of Phase 0 working baseline.*


---

# Phase 0 completion supplement (Version 2.0)

This supplement closes the Phase 0 planning work that was outstanding in Version 1.0. It deliberately distinguishes a completed **reference-design planning phase** from the separate approvals and measurements required before adopting the design for a real company.

## 18. Workload model and capacity-planning method

### 18.1 Workload baseline and arithmetic

The blueprint's workload model is the planning contract for Meridian. The calculations below preserve the source assumptions and expose the arithmetic so that future measurements can replace individual inputs.

| Calculation | Formula | Result |
|---|---|---:|
| Daily API calls | 2.5M DAU × 1.6 sessions × 35 calls | 140M/day |
| Average API rate | 140M ÷ 86,400 seconds | ~1,620 RPS |
| Normal peak | 1,620 × 3.5 peak factor, rounded | 6,000 RPS |
| Event peak | 6,000 × 3 | 18,000 RPS |
| Normal orders in peak hour | 150,000/day × 12% ÷ 3,600 | ~5 orders/sec |
| Event orders in peak hour | 450,000/day × 12% ÷ 3,600 | ~15 orders/sec; blueprint rounds its design estimate to ~17 orders/sec |
| Event order/minute design point | Rounded blueprint target | ~1,000/minute |

**Interpretation:** the 18,000 RPS value is the event design envelope for origin API traffic. It is not an assertion that every service receives 18,000 RPS. CDN/edge requests, origin API calls, search queries, checkout calls and asynchronous events are separate workload dimensions and must not be added together as if they were identical requests.

### 18.2 Known service and platform demand points

| Workload dimension | Normal peak | Event peak | Capacity treatment |
|---|---:|---:|---|
| CDN requests (assets and API) | 60,000/sec | 180,000/sec | Edge capacity and cache-hit ratio |
| Origin API requests | 6,000/sec | 18,000/sec | API gateway/ALB and application fleet |
| Search queries | 1,500/sec | 4,500/sec | OpenSearch and search service; pre-scale |
| Checkout calls (cart-to-pay flow) | 40/sec | 120/sec | Tier 0 protected capacity |
| Application pods | ~550 | ~1,600 | Estimate to validate with representative load tests |
| Worker nodes (8 vCPU, 32 GiB reference shape) | ~70 | ~170 | Karpenter plus reserved baseline/headroom |
| Kafka events | 15,000/sec | 45,000/sec | MSK broker, partition and consumer capacity |
| Compressed clickstream to S3 | ~60 GB/day | ~150 GB/day | Ingestion, buffering and lifecycle policies |

The blueprint's application pod and worker estimates are directional sizing outputs, not deployment quotas. They must be recomputed from measured per-service CPU/memory requests, throughput, concurrency, latency objectives, pod placement constraints, node allocatable capacity and failure headroom.

### 18.3 Per-service capacity worksheet

The blueprint identifies 45 microservices but does not provide a complete authoritative list of all service names, individual RPS allocations, pod counts or resource profiles. To avoid fabricating source facts, the following is the mandatory worksheet to complete with service owners during implementation planning.

| Field | Required entry |
|---|---|
| Service name / bounded context | Canonical catalogue name and business capability |
| Tier and customer journey | Tier 0–3 and the user/business path it supports |
| Owner squad / technical owner | Named accountable team and escalation contact |
| Inbound workload | Normal average, normal peak, event peak RPS |
| Request profile | Read/write mix, payload size, concurrency, fan-out |
| Dependency profile | Synchronous downstream calls and timeout budget |
| Async profile | Events/sec, message size, consumer lag objective |
| Resource baseline | CPU/memory requests and limits, replicas, architecture |
| Scaling signal | RPS, CPU, queue depth, Kafka lag or scheduled pre-scale |
| Data profile | Read/write rate, storage growth, retention, sensitivity |
| Resilience | AZ behaviour, dependency degradation, retry/idempotency |
| SLO and telemetry | Availability/latency SLIs, dashboards, alerts |
| Load-test evidence | Test date, tested load, p95/p99, saturation and bottleneck |
| Approval | Service owner and platform/SRE reviewer |

**Sizing method [CTO decision]:**

1. Establish a representative production request mix and sanitised traffic replay. The blueprint's initial performance-test mix is browse 70%, search 15%, cart 10%, checkout 5%; use it as a starting test profile, not as a claim that all internal services share those percentages.
2. Measure each service's sustainable throughput at the agreed latency/error SLO with realistic dependencies and data.
3. Calculate required replicas as `ceil(target_peak_RPS / tested_sustainable_RPS_per_pod)`, then add the agreed failure and operational headroom. Do not infer pod count from CPU alone.
4. Validate CPU, memory, network, connection pools, database limits, cache hit ratio, queue depth and downstream saturation. The first saturated dependency sets the practical system ceiling.
5. Test normal peak, event peak and a further 1.5× event headroom where the blueprint's Black Friday readiness process calls for it.
6. Test AZ loss and node replacement while maintaining Tier 0/1 objectives. Confirm spare EC2 capacity and image-pull/startup time, not just autoscaler configuration.
7. Pre-scale known events. Autoscaling is a safety net for variation, not a substitute for advance capacity planning.
8. Record the measured ceiling, bottleneck, safe operating limit and approved event envelope in the service catalogue.

### 18.4 Capacity gates and test cadence

| Gate | Required evidence | Exit condition |
|---|---|---|
| Service baseline | Load test at normal peak | SLO met; no unbounded queue or dependency saturation |
| Event readiness | Event peak and agreed headroom test | Tier 0/1 SLOs met with documented spare capacity |
| Soak | Four-hour representative soak (blueprint recommendation) | No memory leak, queue growth or resource exhaustion |
| Breakpoint | Controlled increasing-load test | Known saturation point and safe admission/throttling behaviour |
| AZ resilience | Remove one AZ's node capacity | Service remains available within agreed degradation envelope |
| Release regression | Tier 0 baseline test on release candidate | No material regression against approved baseline |

Run a baseline Tier 0 test on release candidates, a monthly soak, a quarterly peak/breakpoint exercise and a Black Friday readiness programme beginning eight weeks before the event. Capture test scripts, workload data provenance, environment parity, build identifier, metrics, findings and sign-off.

## 19. Service catalogue and logical dependency map

### 19.1 Catalogue governance

**[Blueprint]** Meridian has 45 microservices organised across 14 product squads. The blueprint requires every production service to have an owner squad, criticality tier, on-call rotation and runbook.

**[CTO decision]** The catalogue is the system of record for service ownership and operational readiness. Each entry must contain:
- Canonical service name, purpose, business capability and repository.
- Owning squad, technical owner, product owner and escalation path.
- Tier, SLOs, SLIs, error budget and customer impact.
- Runtime, deployment target, AWS account/Region and data stores.
- API/event contracts, upstream/downstream dependencies and third parties.
- Data classification, retention, residency and processor/subprocessor details.
- Scaling signals, resource requests, capacity test evidence and quotas.
- Dashboards, alerts, runbooks, backup/restore and DR procedure.
- Security contacts, threat model, exception/ADR references and review date.

### 19.2 Proposed logical service inventory

The uploaded blueprint specifies the total of 45 microservices and describes major business flows and data stores, but it does not enumerate a definitive 45-name service catalogue. The following is therefore a **CTO-proposed logical decomposition for planning**, not a quotation or factual service list from the PDF. Product squads must merge, split, rename or reject entries through documented ADRs before implementation.

| Domain | Proposed logical services | Planning count |
|---|---|---:|
| Customer identity and account | identity, customer-profile, consent-preferences, address-book | 4 |
| Seller and marketplace | seller-onboarding, seller-profile, seller-compliance, seller-payouts | 4 |
| Catalogue and pricing | catalogue, listing-management, product-media, pricing-promotions | 4 |
| Discovery | search-api, search-indexer, browse-navigation, recommendation-adapter | 4 |
| Cart and checkout | cart, checkout-orchestrator, tax-quote, shipping-quote | 4 |
| Orders and fulfilment | order-management, order-history, fulfilment, shipment-tracking, returns-refunds | 5 |
| Payments boundary | payments-gateway, payment-intents, payment-webhooks | 3 |
| Inventory | inventory, inventory-reservation, availability-projection | 3 |
| Customer engagement | notification-orchestrator, email-delivery, sms-delivery, review-service | 4 |
| Trust and support | fraud-risk-adapter, customer-support-case, moderation | 3 |
| Platform integration and events | event-router, audit-activity, integration-webhooks, seller-feed-ingestion | 4 |
| Internal operations | admin-operations, reporting-api, export-jobs | 3 |
| **Total** |  | **45** |

This decomposition is deliberately logical. Some capabilities may be modules within a service rather than independently deployed microservices. Avoid creating a service merely to match a count; bounded context, independent scaling, ownership and failure isolation must justify deployment boundaries.

### 19.3 Critical request and event flows

**Customer checkout (synchronous money path):**

```text
Customer app/web
  -> Route 53 / CloudFront / AWS WAF / Shield
  -> VPC origin -> internal ALB -> BFF/API entry
  -> identity / cart
  -> checkout-orchestrator
       -> inventory-reservation
       -> tax-quote / shipping-quote
       -> order-management
       -> payments-gateway in the separate payments boundary
            -> external payment processor
  <- checkout response / order confirmation
```

The exact call sequence, transaction boundaries and orchestration ownership are application design decisions. The architecture requirement is that the critical money path has explicit deadlines, bounded retries, idempotency, dependency isolation, trace propagation and no raw PAN storage in Meridian.

**Asynchronous order and inventory flow:**

```text
Order / inventory / payment domain events
  -> Amazon MSK (Kafka)
       -> inventory projections
       -> notification workflows
       -> seller fulfilment workflows
       -> analytics / data lake consumers
```

Event schemas require versioning, ownership, compatibility checks, retention, replay rules, dead-letter/retry handling and consumer-lag objectives. A successful producer write does not prove downstream business completion.

**Catalogue and search flow:**

```text
Seller listing / catalogue write
  -> catalogue source of truth (Aurora bounded context)
  -> outbox/change event
  -> MSK
  -> search-indexer
  -> OpenSearch
  -> search-api / browse experience
```

Search is a derived read model; define acceptable indexing lag and a reconciliation/rebuild process. Do not make the search index the authoritative catalogue record.

### 19.4 Dependency rules

- Synchronous dependencies must have explicit connection and request timeouts, propagated deadlines, bounded retries with jitter, circuit breakers and bulkheads.
- Retry only operations that are safe to retry. Mutating operations require idempotency keys and durable deduplication.
- Avoid synchronous fan-out on customer-facing hot paths when an asynchronous workflow or cached projection is acceptable.
- Each bounded context owns its transactional data. Other services consume APIs/events or read models; no shared-table integration.
- Search, recommendations, reviews and noncritical enrichment must not become hard dependencies for checkout.
- Payment processor failure must be isolated and surfaced as a controlled payment outcome; do not silently mark an order paid.
- Every event consumer needs lag monitoring, replay safety, poison-message handling and an owner.
- Dependency changes must update the catalogue and service-level architecture diagram.

## 20. SLI, SLO and error-budget policy

### 20.1 Tier objectives

The following targets are retained from the blueprint as reference objectives. They are not contractual customer SLAs until approved by business leadership and supported by measured evidence.

| Tier | Purpose/examples | Availability SLO | Monthly error budget (30-day approximation) | p99 latency objective | RPO | RTO |
|---|---|---:|---:|---:|---:|---:|
| 0 | Money path: checkout, payment, order, inventory reserve | 99.95% | ~21.6 min (blueprint reports 21.9 min using its month convention) | 1.5 sec | 1 min | 30 min |
| 1 | Revenue support: catalogue, search, cart, identity | 99.9% | ~43.2 min (blueprint reports 43.8 min) | 800 ms | 5 min | 2 hr |
| 2 | Supporting: reviews, recommendations, notifications | 99.5% | ~3.6 hr | 1.5 sec | 1 hr | 8 hr |
| 3 | Internal: back-office, reporting, tooling | 99.0% | ~7.2 hr (blueprint reports 7.3 hr) | Best effort | 24 hr | 24 hr |

**Budget arithmetic note:** the blueprint's displayed error-budget minutes are based on its month convention/rounding. The policy must calculate budget using the actual SLO reporting window (for example, a rolling 28-day window) and document the exact window in dashboards. Do not mix 28-day and calendar-month denominators.

### 20.2 Measurement contract

For each Tier 0 and Tier 1 service:
- Availability SLI: successful eligible customer requests divided by all eligible customer requests, with exclusions explicitly documented.
- Latency SLI: proportion of eligible requests completed within the tier's latency threshold, plus p50/p95/p99 distributions.
- Measure at the customer-visible gateway/load-balancer boundary where practical; supplement with internal spans to localise failures.
- Define synthetic checks for critical customer journeys, especially checkout.
- Exclude expected business declines (for example, a valid card decline) from technical availability only when the event is correctly classified and the policy is consistently applied.
- Publish dashboard, query, aggregation window, burn-rate alert, owner and review cadence.

For Tier 2/3, define service-specific SLIs proportional to business impact. Do not use a vague uptime metric when a queue-completion, freshness or workflow-success indicator better represents the service.

### 20.3 Error-budget operating policy

**[CTO decision]** Adopt the blueprint's policy as the Meridian reference:
- At more than 50% monthly error-budget consumption, the owning squad prioritises reliability work and reviews recent changes.
- At 100% consumption, pause feature releases for the affected service; permit reliability, security and incident-remediation changes under normal controls.
- Resume normal feature delivery after the service has recovered and the owner documents corrective actions.
- Exceptions require an explicit risk acceptance from the designated engineering/business authority, an expiry date and an ADR or incident record.
- Error-budget policy applies to customer-impacting service objectives, not as a punishment metric for teams.

Leadership approval is a Phase 0 reference-policy decision; actual company leadership signature remains a real-company adoption gate.

## 21. Data classification, retention and residency baseline

### 21.1 Classification model

**[CTO decision]** Apply a four-level data classification model across databases, object storage, logs, events, backups, analytics exports and support tooling.

| Class | Examples | Minimum handling |
|---|---|---|
| Public | Published product descriptions, public seller listings | Integrity controls; public release approval |
| Internal | Operational metadata, non-sensitive platform configuration | Authenticated access; encryption in transit and at rest |
| Confidential | Customer profiles, addresses, order history, seller commercial data, support records | Least privilege, encryption, access logging, purpose limitation, retention and deletion controls |
| Restricted | Payment tokens/processor references, authentication secrets, security credentials, highly sensitive security/audit data | Dedicated access boundary, strong key separation, strict logging/redaction, monitored access and explicit retention |

Raw payment-card data (PAN) and sensitive authentication data are prohibited from Meridian application storage, logs, traces, analytics and support tickets by design. The payment processor should collect card details through its approved hosted fields/iframe integration. Meridian may retain processor tokens and transaction references only as contractually and legally permitted. PCI scope and SAQ eligibility must be confirmed by the acquiring bank/QSA; this handbook does not certify compliance.

### 21.2 Initial retention schedule

The blueprint defines some technical log and backup retention periods but does not define a complete business-record schedule for every data class. The following schedule separates source-backed operational baselines from decisions requiring legal/business approval.

| Data category | Initial reference treatment | Approval required |
|---|---|---|
| Application operational logs | OpenSearch hot retention 14 days; S3 queryable archive 1 year (blueprint) | Security/privacy review; log class-specific exceptions |
| Security audit logs | 1 year hot and 7 years cold/locked archive (blueprint) | Legal, security and regulatory retention approval |
| Tier 0/1 database backups | Daily snapshots, 35-day retention; monthly copies 1 year; cross-region and locked backup-vault copy (blueprint) | Data owner and legal review |
| Clickstream | S3 ingestion baseline 60 GB/day normal, 150 GB/day event; retention not fully specified in source | Privacy, analytics and product approval |
| Customer profile/order records | Retain only for documented business/legal purpose; no invented fixed period | Legal, finance, privacy and domain owner |
| Payment tokens and references | Processor contract and finance/chargeback needs; no PAN | Payments owner, processor and QSA |
| Search indexes/cache | Rebuildable derived data; retention/TTL based on freshness and cost | Catalogue/search owners |
| Backups after deletion request | Apply approved deletion/expiry policy; document backup expiry and restoration controls | Privacy counsel and data owner |

Do not invent a single universal retention period. Each dataset requires a record of purpose, owner, legal basis, authoritative system, data subject scope, retention trigger, deletion method, backup expiry, legal hold, residency, processor and evidence of deletion.

### 21.3 Privacy and data-subject workflow

The platform must support an auditable process to identify data across authoritative stores, caches, search indexes, event streams, exports and third-party processors; validate the request; apply legal exceptions/holds; execute deletion or correction; propagate to derived systems; and record completion. Define operational SLAs only after counsel confirms the applicable jurisdictions and statutory timelines.

### 21.4 Residency and cross-region rule

**[Blueprint]** The reference pair is us-east-1 primary and us-west-2 warm DR.

**[CTO decision]** Treat that as a Meridian North American reference topology, not proof that all future adopters may store or replicate all personal data to those regions. Before real adoption, map data subjects, seller locations, applicable laws, contractual commitments, cross-border transfer mechanisms, processor locations, backups, telemetry and support access. If residency requires another geography, revisit region topology through a formal ADR before infrastructure design.

## 22. Ownership, RACI and operational responsibilities

### 22.1 Operating model

The blueprint assumes 120 engineers in 14 product squads, a 10-person platform/SRE team and a small security team. Product squads own their services end-to-end; platform engineering owns the shared paved road and infrastructure; security defines and monitors controls; business/data owners approve data use and retention.

**[CTO decision]** No production service is considered operationally ready without a named owner, deputy/escalation path, tier, on-call coverage, dashboard, alert policy, runbook, capacity profile, dependency map, backup/restore approach and cost allocation.

### 22.2 RACI (reference)

Roles: **PL** Product leadership/business owner; **SQ** Service squad; **PE** Platform engineering/SRE; **SEC** Security; **DATA** Data/privacy owner; **FIN** Finance/FinOps; **ARCH** Architecture authority.

| Activity | PL | SQ | PE | SEC | DATA | FIN | ARCH |
|---|---|---|---|---|---|---|---|
| Business capability and priority | A | R | C | C | C | C | C |
| Service code/API and service SLO | C | A/R | C | C | C | I | C |
| Shared AWS platform and paved road | I | C | A/R | C | I | C | C |
| IAM/security guardrails | I | R | R | A | C | I | C |
| Data classification/retention | C | R | C | C | A | I | C |
| Capacity test and service sizing | I | A/R | R | I | C | C | C |
| DR design and exercise | A | R | R | C | C | I | C |
| Cost forecast and allocation | C | R | R | I | I | A | C |
| Architecture decisions/exceptions | C | C | C | C | C | C | A/R |
| Production incident command | I | R | R (platform incidents) | R (security incidents) | C | I | C |

R = Responsible; A = Accountable; C = Consulted; I = Informed. For a real organisation, map these roles to named individuals and delegated authority. There must be one accountable owner for each decision and service.

### 22.3 Incident and change expectations

- Every page-worthy alert links to an actionable runbook.
- SEV1 response has an incident commander, shared incident channel and customer/status communications.
- The blueprint checkpoint expects an initial status update within 10 minutes and a post-incident review within five working days.
- Production changes are reviewed, traceable and deployed through the approved infrastructure/application delivery paths; emergency break-glass use is logged, ticketed and reconciled back to source control.
- Define on-call rotation health, escalation, handover, toil budget and post-incident action ownership before go-live.

## 23. Cost model and financial controls

### 23.1 Reference monthly envelope

The USD 450,000/month figure is a planning estimate, not a quote, approved budget or guarantee. The blueprint's detailed service model is retained as the reference cost baseline.

| Cost area | Monthly estimate (USD) | Share |
|---|---:|---:|
| EKS compute | 118,000 | 26% |
| Aurora PostgreSQL | 62,000 | 14% |
| Standby region | 58,000 | 13% |
| Observability | 46,000 | 10% |
| Data transfer and NAT | 36,000 | 8% |
| CloudFront, WAF and Shield Advanced | 24,000 | 5% |
| Remaining platform/data/security/storage categories | Balance to ~450,000 | — |
| **Total** | **~450,000** | **100%** |

The source's cost model is sensitive to standby-region posture, traffic, observability volume, data transfer, negotiated discounts and event pre-scaling. Reconcile detailed line items against the source's full cost table during implementation planning; do not treat the rounded categories above as a procurement forecast.

### 23.2 Financial guardrails

**[CTO decision]** Adopt the following as planning controls, subject to finance approval:
- Allocate direct costs to account, environment, service/squad and cost category using mandatory tags and CUR-based reporting.
- Showback to squads before considering chargeback.
- Budgets at account and squad level with 80% and 100% forecast alerts.
- Cost anomaly alerts; investigate unusual NAT, data transfer, logging, idle cluster and retry-loop spend.
- Terraform pull requests include estimated cost impact; changes above USD 2,000/month require platform approval and above USD 10,000/month require architecture/technology leadership approval.
- Sandbox accounts use a USD 300/month planning cap with automated controls.
- Review event-week incremental spend and pre-scaling approvals before major campaigns.
- Keep security, Tier 0 capacity and DR spend visible; do not optimise by silently removing resilience controls.

### 23.3 Financial validation gates

Before real deployment, obtain region-specific AWS Pricing Calculator estimates, current service pricing, Enterprise Discount Program terms, Savings Plans/Reserved Instance strategy, tax treatment, data transfer estimates, third-party licence costs and a costed event/DR model. After the first three months of actual usage, replace estimates with Cost and Usage Report evidence and update forecasts.

## 24. Risk, assumption and decision closure

### 24.1 Phase 0 risk register

| ID | Risk | Likelihood / impact | Mitigation / owner |
|---|---|---|---|
| R-01 | Traffic assumptions differ materially from reality | Medium / High | Replace with telemetry and load tests; product analytics + platform |
| R-02 | Per-service capacity is not measured | High / High | Complete service worksheet and benchmark; service squads |
| R-03 | Payment integration expands PCI scope | Medium / High | Hosted payment capture, data-flow review, QSA/acquirer confirmation; payments + security |
| R-04 | Privacy/residency requirements conflict with US region pair | Medium / High | Data inventory and legal review before adoption; privacy/legal |
| R-05 | DR replication/restore does not meet tier RPO/RTO | Medium / High | Timed restore and quarterly failover drills; platform + data owners |
| R-06 | Standby/observability costs exceed envelope | Medium / Medium | Cost telemetry, budgets, sampling and lifecycle controls; FinOps |
| R-07 | Service boundaries create excessive operational overhead | Medium / Medium | Validate bounded contexts and ownership; architecture + product |
| R-08 | External payment/tax/shipping providers become critical bottlenecks | Medium / High | Contractual capacity checks, timeout/circuit-breaker design, dependency drills; owning squads |
| R-09 | Platform team capacity/skills are insufficient | Medium / High | Staff and train to operating model; engineering leadership |
| R-10 | Assumed AWS features/APIs or example configurations change | Medium / Medium | Version pinning and official-doc validation in implementation phases; platform |

### 24.2 Assumption register

| ID | Assumption | Current treatment | Evidence needed to replace assumption |
|---|---|---|---|
| A-01 | 10M registered / 2.5M DAU / 6M MAU | Blueprint design input | Product analytics |
| A-02 | 6k normal peak / 18k event RPS | Blueprint design envelope | Gateway/CDN telemetry and load tests |
| A-03 | 45 services / 14 squads / 120 engineers | Blueprint organisation model | Approved service and org charts |
| A-04 | 550/1,600 pods and 70/170 worker nodes | Directional estimates | Per-service load tests and resource telemetry |
| A-05 | 15k/45k Kafka events/sec | Planning estimate | Event schema, payload and producer/consumer tests |
| A-06 | us-east-1 primary / us-west-2 DR | Meridian reference decision | Business geography and residency review |
| A-07 | PCI DSS 4.0 SAQ A-EP scope | Blueprint target only | Acquirer/QSA confirmation and validated payment-page architecture |
| A-08 | SOC 2 Type II and CCPA/CPRA | Blueprint compliance assumptions | Counsel, auditor and control-scope review |
| A-09 | USD 450k/month | Budget planning envelope | Current pricing, discounts and measured bills |
| A-10 | 10-person platform/SRE team | Blueprint staffing assumption | Skills, operating hours and workload assessment |

### 24.3 Architecture decision register

| ADR | Decision | Phase 0 disposition |
|---|---|---|
| ADR-001 | Two-layer governance: preserve Meridian reference baseline; separately validate real-company adoption | Accepted |
| ADR-002 | Retain us-east-1 primary and us-west-2 warm DR for Meridian | Accepted for reference; residency validation required for adopter |
| ADR-003 | Retain EKS/Kubernetes as the blueprint compute platform | Accepted for reference; validate operational suitability for adopter |
| ADR-004 | Keep payment workloads and data boundary isolated; avoid storing PAN | Accepted; formal PCI scope requires assessor confirmation |
| ADR-005 | Use four service criticality tiers with tier-specific SLO/RPO/RTO | Accepted as planning baseline; service-level targets require owner approval |
| ADR-006 | Treat USD 450k/month as a planning estimate and use showback/FinOps controls | Accepted as planning baseline; finance approval required |

## 25. Phase 0 deliverables and acceptance review

### 25.1 Deliverables completed in this chapter

- Business context, product scope and explicit exclusions.
- Functional and non-functional requirements baseline.
- Workload assumptions, derived traffic and platform demand points.
- Capacity planning method, service sizing worksheet and test gates.
- Service catalogue governance, 45-service logical planning decomposition and dependency flows.
- Service criticality tiers, measurement contract and error-budget policy.
- Data classification, retention baseline and residency validation process.
- Security, payment boundary and compliance assumptions.
- AWS service selection and architecture guardrails.
- Operating model, ownership responsibilities and reference RACI.
- Cost envelope, cost allocation and financial controls.
- Risk register, assumption register and architecture decision register.
- Delivery dependencies, acceptance criteria, knowledge checks and exercises.

### 25.2 Acceptance checklist

| Acceptance criterion | Result | Evidence / qualification |
|---|---|---|
| Business scope and platform outcomes are documented | PASS | Sections 3 and 5 |
| Blueprint workload assumptions and arithmetic are captured | PASS | Sections 4 and 18 |
| Capacity model and measurement method are defined | PASS | Section 18; actual benchmark results are implementation evidence |
| AWS architecture direction and service choices are documented | PASS | Earlier architecture baseline sections |
| Service tiers and recovery objectives are defined | PASS | Section 20 and service-tier baseline |
| SLI/SLO measurement and error-budget policy are documented | PASS | Section 20 |
| Service catalogue and dependency map are established at planning level | PASS | Section 19; proposed decomposition requires owner validation |
| Data classification, retention and residency approach is documented | PASS | Section 21; legal periods and residency approvals remain adopter gates |
| Security and payment boundary requirements are documented | PASS | Earlier security baseline and Section 21 |
| Ownership and RACI are documented | PASS | Section 22; named personnel assigned by adopter |
| Cost envelope and financial governance are documented | PASS | Section 23; finance approval and live pricing remain external gates |
| Risks, assumptions and ADRs are recorded | PASS | Section 24 |
| Phase 0 standalone chapter and tracker are maintained | PASS | Chapter v2.0 and updated tracker |
| No infrastructure deployment was represented as completed | PASS | Phase 0 is planning/documentation only |

### 25.3 Completion boundary

**Phase 0 is COMPLETED for the Meridian reference-design planning baseline.** This means the requirements, architecture direction, planning-level workload model, service catalogue framework, SLO policy, data governance baseline, ownership model, cost controls, risks and decisions are documented sufficiently to establish the next phase's inputs.

It does **not** mean:
- The 45-service decomposition has been approved by actual product squads.
- Workload figures have been proven in production or load testing.
- The USD 450,000 estimate has been approved by Finance or priced against a live account.
- PCI DSS, SOC 2, CCPA/CPRA or any other compliance certification has been achieved.
- Data retention/residency has been approved by legal counsel.
- AWS accounts, networks, EKS clusters or workloads have been deployed.
- Production readiness or go-live approval has been granted.

These are tracked as real-company adoption and implementation gates in later phases, not reasons to leave the reference planning chapter unfinished.

### 25.4 Knowledge check

1. Why is 18,000 RPS an event design envelope rather than a per-service replica target?
2. What is the difference between CDN requests, origin API requests, search queries and Kafka events?
3. Why must pod counts be based on tested sustainable throughput and dependency limits?
4. What makes a service Tier 0 rather than Tier 1?
5. How should a service owner respond after consuming 50% and then 100% of its error budget?
6. Why is an OpenSearch index a derived read model rather than the catalogue system of record?
7. Why do retries require idempotency and a bounded retry budget?
8. Why does keeping PAN out of Meridian systems not, by itself, prove a particular PCI SAQ eligibility?
9. Which data types require legal-approved retention schedules?
10. What evidence is needed to turn the USD 450,000/month estimate into a defensible forecast?

### 25.5 Practical exercises

1. Pick one Tier 0 service and fill every field in the per-service capacity worksheet.
2. Build a dependency diagram for checkout and mark synchronous calls, async events and third-party dependencies.
3. Define availability and latency SLIs for the selected service, including numerator, denominator, exclusions and measurement window.
4. Calculate the service's error budget using a clearly stated 28-day or calendar-month window.
5. Classify customer profile, order, payment token, clickstream, application log and security audit data.
6. Create a sample service catalogue record with owner, on-call, dashboard, runbook, dependencies and data stores.
7. Build a cost allocation example for one squad, including direct and shared platform costs.
8. Design a tabletop exercise for loss of one AZ and a separate regional recovery decision.

---

## 26. Phase 0 final status

**Status: COMPLETED**

**Phase:** 0 – Project Planning and Requirements  
**Document version:** 2.0  
**Completion date:** 2026-12-18  
**Next phase:** Phase 1 – AWS Account Architecture and Governance  
**Next action:** Begin Phase 1 only when the user issues the `Next` command or otherwise explicitly directs the project to proceed.

The Master Progress Tracker has been updated separately. Phase 1 remains NOT STARTED.


## Editorial consolidation and authority note (18 December 2026)

This file contains a Version 1.0 working baseline followed by a Version 2.0 completion supplement. They are retained together for decision history, but they are not two independently current specifications.

**Authority rule:** the Version 2.0 completion supplement and its explicit completion status supersede earlier working-baseline statements, checklists and status labels wherever they conflict. In particular, the document-level status at the top is **COMPLETED – reference-design planning baseline**. This does not mean real-company adoption approvals, implementation, load testing, security validation or production readiness are complete. The earlier “IN PROGRESS” status in the working-baseline section is historical and must not be used as the current phase status.

The duplicated section numbering is a legacy of the supplement. For future edits, use a single continuous section sequence and do not create new ADRs by reusing identifiers already present in this file. Before implementation, extract each decision into the central ADR register, assign one unique ID, and record status, owner, review date, alternatives and evidence.

### Requirements traceability required for implementation

Maintain a traceability record for each material requirement:

| Requirement ID | Requirement / NFR | Tier and owner | Architecture decision | Implementation location | Verification evidence |
|---|---|---|---|---|---|
| FR-* | Customer/business behaviour | Service owner | ADR reference | Repository/module/service | Automated test or acceptance evidence |
| NFR-* | Availability, latency, scale, security, recovery or operability | Service/platform owner | ADR reference | Infrastructure/application component | Load, security, resilience or operational test |

No requirement is considered production-accepted solely because it appears in this design document. Record explicit acceptance criteria, owner and evidence link. Reconcile the Tier 0 and Tier 1 latency targets before translating them into SLO alerts or canary gates.
