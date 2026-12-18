# Phase 15 – End-to-End Implementation Roadmap

**Project:** Meridian Commerce Platform  
**Primary Region:** `us-east-1`  
**DR Region:** `us-west-2`  
**Status:** Documentation complete; implementation not performed  
**Blueprint basis:** Section 15, pages 88–91; section 26, pages 144–149; supporting architecture and operations sections.

---

## 1. Purpose and outcome

This chapter converts the Meridian reference architecture into a delivery programme. It answers five questions:

1. In what order must the platform capabilities be implemented?
2. What work can safely run in parallel, and what is blocked by dependencies?
3. How should the 45 services move from their existing environments to the paved road?
4. Which client, platform, security, data, SRE and run teams own each decision and activity?
5. What evidence must exist before a service, workload tier or the whole platform is allowed into production?

The output is an implementation plan, not a claim that the AWS estate has been deployed. All dates, staffing levels, costs, service volumes, performance thresholds and target outcomes are planning assumptions until validated against Meridian's real estate, contracts, teams and traffic.

### 1.1 Target outcomes

At the end of the programme, Meridian should have:

- Governed AWS accounts, identity, network boundaries and policy guardrails.
- Repeatable Terraform/Terragrunt provisioning through GitHub Actions OIDC, with reviewed plans and controlled applies.
- EKS workload platforms in three AZs, with a dedicated `prod-payments` account and cluster boundary.
- A supported data platform covering Aurora PostgreSQL, DynamoDB, Valkey, MSK, OpenSearch and S3.
- A golden-path service build and delivery flow: test, scan, build, SBOM, sign, publish to ECR, promote by immutable digest, and deploy through GitOps.
- Argo CD hub-and-spoke management and Argo Rollouts progressive delivery.
- Service-level metrics, logs, traces, SLOs, burn-rate alerts, dashboards and tested runbooks.
- Multi-AZ primary operations and a warm-standby `us-west-2` recovery capability with rehearsed service-specific failover and failback.
- Cost allocation, budgets, anomaly detection and service ownership.
- Operational ownership, on-call, incident command, change control, patching, service onboarding and knowledge transfer.
- A migration record and production acceptance evidence for each of the 45 services.

### 1.2 What “go-live” means

Go-live is not a single event. It is a series of approvals at different scopes:

- **Platform foundation ready:** account, network, identity and infrastructure delivery controls are safe to host workloads.
- **Service ready:** one named service satisfies its security, reliability, deployment, observability, data and operational gates.
- **Tier 0 ready:** critical customer journeys, especially checkout and payment orchestration, have passed capacity, security, restore and operational exercises.
- **Regional recovery ready:** the recovery Region is sufficiently provisioned and replicated, and failover/failback has been demonstrated.
- **Programme complete:** all in-scope services have migrated or have an explicitly approved exception and retirement plan for the old path.

A service must not inherit production approval merely because another service passed its gates.

---

## 2. Planning baseline and constraints

### 2.1 Meridian planning assumptions

| Dimension | Blueprint baseline | Delivery implication |
|---|---|---|
| Registered users | 10 million | Design for the stated scale, then validate with measured traffic |
| Daily active users | 2.5 million | Include realistic daily traffic profiles in performance tests |
| Orders | 150,000/day; 450,000/day Black Friday | Checkout, order and payment paths need explicit peak and failure testing |
| API traffic | About 6,000 requests/s normal peak; 18,000 requests/s event peak | Capacity tests must exercise the event profile, not only average traffic |
| Services | 45 microservices | Use repeatable onboarding waves, not bespoke migrations |
| Engineering organisation | 120 engineers in 14 squads | Squads own service changes and business logic; platform enables the paved road |
| Platform/SRE | 10 at peak | Grow the platform team with the programme rather than staffing all roles on day one |
| AWS accounts | About 14 under Control Tower | Account vending, SCPs, identity and network controls are foundational dependencies |
| Primary/DR | `us-east-1` / `us-west-2` | Build and validate regional dependencies before claiming DR readiness |
| Production topology | Three AZs; four production workload clusters plus management cluster | Separate cluster/account boundaries and capacity pools must be tested independently |
| Payments | Dedicated `prod-payments` account and cluster | PCI boundary and payment design must be reviewed early, not at final launch |
| Cost | About USD 450,000/month AWS planning estimate | Treat as a baseline hypothesis; validate with actual CUR and service consumption |

The blueprint explicitly describes these values as design assumptions rather than measurements. Confirm them before committing contractual SLOs, capacity reservations, budgets or compliance scope.

### 2.2 Two different phase-numbering systems

There are two roadmaps in this project, and they must not be confused:

- **The project documentation roadmap** is the permanent 18-phase sequence in this repository: Phase 0 through Phase 17. The README provides navigation; this document describes the end-to-end delivery stages.
- **The blueprint delivery roadmap** uses six delivery stages numbered 0 through 5: Foundations, Platform, Data and first services, Hardening and compliance, Resilience and scale, and Operate and improve.

This chapter preserves the official 18-phase names. The six blueprint stages are delivery workstreams that consume the capabilities documented in Phases 0–14; they do not create, rename or replace any project phase.

### 2.3 Schedule expectation

The blueprint's best-case plan is approximately 12 months from first commit to a drill-tested platform. Section 26 recommends planning for 15–18 months in a typical engagement, with 18–24 months possible where the legacy estate, approvals or migration dependencies are difficult. Add 20–30% schedule contingency and manage progress against exit gates, not calendar dates alone.

The schedule below uses the blueprint's overlapping week ranges as a planning frame. It is not a contractual commitment.

---

## 3. Dependency-first implementation strategy

### 3.1 Dependency chain

```mermaid
flowchart TD
  A[Requirements, ADRs and workload validation] --> B[Accounts, identity and guardrails]
  B --> C[Network, DNS, inspection and connectivity]
  C --> D[Terraform bootstrap, state and OIDC pipelines]
  D --> E[EKS dev and staging platform]
  E --> F[Container standards, ECR and CI supply chain]
  F --> G[Helm golden path, GitOps and progressive delivery]
  G --> H[Data platform and service integration]
  H --> I[Observability, SLOs and runbooks]
  I --> J[First Tier 0 / Tier 1 service migrations]
  J --> K[Payments isolation, security hardening and compliance evidence]
  K --> L[Load, restore, resilience and DR exercises]
  L --> M[Remaining service migration waves]
  M --> N[Operational handover and continuous improvement]
```

This diagram is a logical dependency chain. Several activities can overlap after their prerequisites are met. For example, service teams can containerise applications while the platform team is completing EKS, and the data team can build modules while the first EKS environments are being validated. Production use remains blocked until all relevant gates are passed.

### 3.2 Dependency rules

1. **Governance precedes provisioning.** No production account or workload is created before its OU placement, SCPs, identity boundary, logging, tagging and account baseline are agreed.
2. **Network and identity precede cluster onboarding.** EKS cannot be accepted until private connectivity, DNS, endpoints, routing, security groups, access entries and workload identity are validated.
3. **Infrastructure pipeline precedes routine infrastructure changes.** Bootstrap the state backend and OIDC pipeline early. Thereafter, changes to shared infrastructure are planned, reviewed and applied through the approved pipeline—not ad-hoc laptop credentials.
4. **Artifact integrity precedes production deployment.** The deployable unit is an immutable image digest with provenance, SBOM and signature verification, not a mutable tag.
5. **Deployment automation precedes migration scale.** A service must be deployable, observable and reversible through the golden path before many squads are asked to migrate.
6. **Data migration precedes traffic migration.** Validate schemas, replication, consistency, backfill, replay and rollback before directing customer traffic to a new data path.
7. **Observability precedes production exposure.** The team must be able to detect customer impact, identify the failing dependency and execute a runbook before a service receives meaningful production traffic.
8. **Security controls move from observe to enforce deliberately.** The blueprint calls for policy controls to be observed in audit mode before enforce mode. Exceptions need an owner, expiry and risk approval.
9. **Recovery is demonstrated, not inferred.** A warm standby, backup job or replication metric alone does not prove the RTO/RPO. Restore and regional recovery exercises are required.
10. **Service ownership is a release prerequisite.** Each service needs a named squad, technical owner, SLO, runbook, escalation route and on-call coverage.

### 3.3 Workstream dependency matrix

| Workstream | Must be available first | Can run in parallel with | Cannot be declared complete until |
|---|---|---|---|
| Account/governance | Requirements and account model | ADRs, procurement, identity design | Account vending and guardrail tests pass |
| Network | CIDR/IPAM and account model | Terraform module skeleton | Routing, DNS, inspection and private access are validated |
| Terraform foundation | Bootstrap identity and state design | Network module authoring | OIDC plan/apply, policy checks, state recovery and drift process are proven |
| EKS platform | Network, IAM, Terraform pipeline | Containerisation and service inventory | Dev/staging golden path, node lifecycle, upgrades and AZ tests pass |
| Container/CI | Runtime standards and ECR design | EKS platform build | Images are reproducible, scanned, signed and promoted by digest |
| Helm/GitOps | EKS, ECR, CI artifacts | Service refactoring | New service can deploy and rollback without manual cluster mutation |
| Data | Account/network/KMS and Terraform | EKS and app adaptation | Backups, restore, performance, security and data ownership are tested |
| Observability | Cluster, identity and telemetry design | First service onboarding | SLO dashboards, alert routing, trace/log correlation and runbooks work |
| Security/compliance | Account, identity, payments design | Most build work | Findings, evidence, scope and control ownership are accepted by client security/assessor |
| DR | Data replication and regional foundation | Remaining service migration | Failover and failback exercises meet approved objectives |
| Operations | Runbooks, alerts, ownership and access | Migration waves | L1/L2/L3 handover and incident/change drills are signed off |

---

## 4. Programme stages and milestones

The following stages preserve the blueprint's week ranges and exit gates.

### Stage 0 – Foundations (weeks 1–6)

**Purpose:** establish the organisational, identity, network and infrastructure-as-code foundations so later teams can provision safely.

**Build scope**
- Confirm the account catalogue (approximately 14 accounts), OUs, Control Tower home Region, account vending workflow and SCP boundaries.
- Establish IAM Identity Center permission sets, privileged access workflow, break-glass process and audit logging.
- Finalise CIDR/IPAM plan, VPC patterns, three-AZ subnet tiers, Transit Gateway attachments, DNS, egress and inspection patterns.
- Create `infra-bootstrap`, remote Terraform state buckets, KMS controls, state locking strategy and recovery procedures.
- Establish `infra-modules` and `infra-live` repository conventions, Terraform/Terragrunt versions and environment layering.
- Create GitHub Actions OIDC trust and separate plan/apply roles; add policy and security checks such as Conftest and Checkov as specified in the blueprint.
- Define mandatory tags, ownership metadata, naming, account vending evidence and change approval.

**Milestones**
- M0.1: architecture decisions and inventory baselined.
- M0.2: management account, Control Tower and initial guardrails available.
- M0.3: Terraform state and bootstrap pipeline operational.
- M0.4: network hub/IPAM and first development VPC provisioned through code.
- M0.5: end-to-end infrastructure pull-request demonstration to product squads.

**Exit gate – all must be true**
- A new account can be created through a pull request/account-vending process.
- A VPC change produces a plan, review, approval and pipeline apply without console-based infrastructure mutation.
- OIDC roles are scoped; no long-lived AWS access keys are used by CI.
- State encryption, versioning, access control, locking and recovery are documented and tested.
- Guardrails, logs, tags, DNS and network connectivity pass validation.

**Do not proceed if:** account vending bypasses controls, state can be overwritten without recovery, or the team still relies on permanent credentials for routine automation.

### Stage 1 – Platform (weeks 6–16)

**Purpose:** deliver the paved road in development and staging before broad application migration.

**Build scope**
- Provision EKS development and staging clusters using the approved Terraform layers.
- Configure managed system node groups, Karpenter, Bottlerocket/Graviton worker capacity and approved add-ons.
- Establish namespaces, resource quotas, network policy, Pod Identity, admission policy in audit mode and cluster access boundaries.
- Build the golden-path Helm chart, service templates and standard health probes, requests/limits, autoscaling and disruption settings.
- Create platform CI workflows, ECR repositories, immutable artifact handling, scanning, SBOM and image signing.
- Deploy the Argo CD management hub(s), ApplicationSets and first Argo Rollouts strategy.
- Establish base metrics, logs, traces, cluster dashboards and initial SLO patterns.
- Create service onboarding documentation and a reference service.

**Milestones**
- M1.1: EKS dev/staging clusters provisioned.
- M1.2: sample service built and published to ECR.
- M1.3: GitOps reconciliation and rollout/rollback demonstrated.
- M1.4: base observability and alert route operational.
- M1.5: paved-road onboarding demo accepted by two pilot squads.

**Exit gate**
- A sample service goes from merge to dev and staging with a signed image and canary in under 15 minutes, consistent with the blueprint's target.
- A failed canary is automatically halted/rolled back based on approved analysis.
- Cluster access, pod identity, network policy and workload resource controls pass tests.
- Operators can locate the service's metrics, logs and traces and follow its runbook.

### Stage 2 – Data and first services (weeks 12–26)

**Purpose:** make the data services usable and migrate the first 5–8 applications with real service ownership.

**Build scope**
- Implement reusable modules and production configurations for Aurora PostgreSQL, DynamoDB, Valkey, MSK, OpenSearch and S3.
- Agree data ownership, schema lifecycle, retention, encryption, backup, restore and replication decisions.
- Validate database connection patterns, secret retrieval, IAM policies, network paths, connection pooling and service limits.
- Establish data migration tooling and per-service migration plans.
- Migrate the first 5–8 services selected for low coupling, business value and representative complexity.
- Define service SLOs, dashboards, burn-rate alerts, operational runbooks and escalation paths.
- Start on-call rotations and production change processes with the pilot squads.

**Milestones**
- M2.1: data modules provisioned and security-reviewed.
- M2.2: backup and restore tests passed for each stateful data service in pilot scope.
- M2.3: first pilot services deployed to production using the paved road.
- M2.4: service-level SLOs, dashboards, alerts and runbooks approved.
- M2.5: first migration wave reviewed and lessons incorporated into the golden path.

**Exit gate**
- A Tier 0 service serves real traffic with an SLO dashboard and a tested runbook, as specified by the blueprint.
- The first 5–8 services have named owners, migration records, data validation and rollback plans.
- Production access, paging, incident roles and change approvals are exercised.
- Data restore and consistency tests have evidence, not just configuration screenshots.

### Stage 3 – Hardening and compliance (weeks 22–38)

**Purpose:** close security and operational gaps before scaling the service fleet and expanding the payment boundary.

**Build scope**
- Bring up the dedicated `prod-payments` account and EKS cluster boundary.
- Validate payment processor integration, data flows, tokenisation and PCI scope assumptions with client security and the assessor.
- Progress Kyverno and other admission controls from audit to enforce only after audit findings have been reviewed and approved.
- Route GuardDuty and Security Hub findings to the defined security response workflow.
- Close high-severity penetration test findings and verify vulnerability remediation SLAs.
- Perform load tests at 1.5x the stated peak design load, with clear test data and no production customer impact.
- Run backup restore tests, access reviews, secrets/key rotation exercises and evidence collection.
- Formalise PCI DSS 4.0 and SOC 2 Type II control owners, evidence retention and audit requests.

**Milestones**
- M3.1: payments account/cluster and network boundaries verified.
- M3.2: security policy enforcement approved and exceptions recorded.
- M3.3: penetration test and vulnerability remediation gate passed.
- M3.4: 1.5x peak load test passed with capacity headroom and error budgets respected.
- M3.5: backup/restore and audit evidence review signed by responsible owners.

**Exit gate**
- High-severity penetration-test findings are closed or have formally approved risk treatment.
- Peak load test passes against agreed service-level criteria.
- Restore test passes for the critical data estate.
- PCI scope and control evidence are accepted by the client security/compliance authority and assessor as applicable.
- Payments remain isolated according to the approved account and cluster boundary.

**Important:** a completed technical control checklist is not the same as a PCI DSS assessment or SOC 2 Type II attestation. The client and independent assessor own formal compliance conclusions.

### Stage 4 – Resilience and scale (weeks 34–48)

**Purpose:** validate regional recovery, finish service migration and establish predictable cost and capacity operations.

**Build scope**
- Build warm-standby services in `us-west-2` using the approved DR architecture.
- Configure and validate service-specific replication for Aurora, DynamoDB, Valkey, MSK, OpenSearch, S3, ECR, secrets and required KMS dependencies.
- Verify Route 53 ARC and routing/failover controls, health checks, regional dependencies and operational approvals.
- Write and rehearse failover and failback runbooks; capture actual RTO/RPO results.
- Run chaos/game-day exercises for node, AZ, dependency and regional failure scenarios.
- Complete remaining service migration waves, targeting all 45 services on the paved road.
- Enable cost allocation, squad showback, budgets, anomaly detection, savings plan governance and cost-per-order reporting.

**Milestones**
- M4.1: DR Region baseline and critical service dependencies deployed.
- M4.2: data replication and restore validation completed.
- M4.3: regional failover game day completed within the blueprint's 30-minute target, subject to approved scope and measured RTO.
- M4.4: remaining services migrated or approved exception records created.
- M4.5: cost allocation and operational scorecard reviewed with squads.

**Exit gate**
- Regional failover game day completes in 30 minutes, per the blueprint's target, and measured service-specific RTO/RPO meet approved objectives.
- All 45 services are on the paved road or have an explicit exception, accountable owner and retirement/migration date.
- Critical replication, restore, DNS/routing, secrets and deployment dependencies have been tested.
- Cost attribution is sufficiently complete to assign platform spend to squads and shared services.

### Stage 5 – Operate and improve (week 48 onward)

**Purpose:** transition from programme delivery to continuous platform ownership.

**Build and operate scope**
- Run Black Friday readiness reviews, load rehearsals, freeze windows and rollback exercises.
- Conduct quarterly DR/game-day exercises and regular restore validation.
- Review SLOs, error budgets, incident trends, change failure rate, alert quality, toil and capacity.
- Prioritise platform roadmap work based on squad needs, security risk, reliability and cost.
- Review cell architecture and blast-radius boundaries as the estate grows.
- Keep cluster, add-on, base image, dependency and database patch cycles current.
- Maintain operational handover, documentation, training and succession plans.

**Blueprint success measures**
- 45 services have an SLO, runbook and named owner.
- Merge-to-production is under one day, with change failure rate under 10%.
- Tier 0 SLO is at or above 99.95% for the measured observation period.
- Regional failover is rehearsed twice.
- Infrastructure cost per order is flat or falling, and spend is attributed to squads.
- A new engineer can ship to production in the first week after onboarding.

These are target outcomes, not achieved results. The SLO target must be evaluated over a defined measurement window and with agreed exclusions.

---

## 5. Integrated milestone register

| ID | Target window | Milestone | Accountable owner | Evidence / exit artifact |
|---|---:|---|---|---|
| M0 | Weeks 1–2 | Scope, ADRs, inventory, account model, CIDR and service criticality baselined | Client platform owner / architecture | Approved ADRs, inventory, risk register |
| M1 | Weeks 2–4 | Control Tower, initial accounts, identity and guardrails available | Cloud foundation lead | Account vending test, SCP and identity evidence |
| M2 | Weeks 3–6 | Terraform bootstrap, state, OIDC and policy pipeline ready | IaC lead | Pipeline run, plan/apply audit trail, state recovery drill |
| M3 | Weeks 6–10 | EKS dev/staging and cluster baseline ready | Kubernetes platform lead | Cluster conformance, node replacement and AZ tests |
| M4 | Weeks 8–16 | ECR, CI, Helm golden path, Argo CD/Rollouts and base telemetry ready | CI/CD lead | Signed artifact, deployment/rollback demo, dashboard |
| M5 | Weeks 12–20 | Data platform modules and first restore evidence ready | Data platform lead | Data module tests, restore evidence, access review |
| M6 | Weeks 16–26 | First 5–8 services migrated; first Tier 0 service in production | Product squad leads | Per-service go-live packs, SLOs, runbooks |
| M7 | Weeks 22–32 | Payments boundary, security hardening and pen-test gate passed | Security lead / client security | Scope review, findings closure, policy report |
| M8 | Weeks 26–38 | 1.5x peak test and critical restore tests passed | QA/performance lead | Signed test report, defects and retest evidence |
| M9 | Weeks 34–44 | DR Region, replication and failover rehearsal ready | SRE/DR lead | Replication checks, failover/failback report, measured RTO/RPO |
| M10 | Weeks 40–48 | All 45 services migrated or exceptions approved | Client platform owner / squads | Migration register, exception approvals, old-path retirement plan |
| M11 | Week 48 onward | Operational service transition and quarterly improvement cadence | Service operations owner | Handover sign-off, on-call roster, service review scorecard |

Milestone dates may move. An exit gate is not waived because a milestone is late; the programme owner escalates the dependency or revises scope with documented approval.

---

## 6. Migration strategy for the 45 services

### 6.1 Start with discovery, not a migration date

Build a service inventory with one row per deployable service. At minimum capture:

- Service name, squad, technical owner and business owner.
- Business criticality/tier and customer journeys affected.
- Current runtime, deployment process, hosting location and dependencies.
- Traffic profile, peak RPS, batch windows and scaling behaviour.
- Data stores, schemas, queues/topics, object stores and data classification.
- Secrets, certificates, IAM permissions, network destinations and inbound paths.
- Availability/SLO expectations, RTO/RPO and maintenance constraints.
- Observability coverage, alert routes, runbooks and incident history.
- Compliance scope, personal data/payment interaction and retention obligations.
- Migration complexity, target wave, rollback method and decommission criteria.

Do not rank services solely by code size. A small service with a critical database or a high fan-out dependency may be harder to migrate than a larger stateless API.

### 6.2 Classify services into migration patterns

| Pattern | Characteristics | Preferred approach | Main risks |
|---|---|---|---|
| Stateless HTTP/API | No local durable state; horizontally scalable | Rebuild image, deploy to new EKS, shift traffic gradually | Config drift, latency, hidden downstream dependency |
| Background worker | Queue/event driven; at-least-once processing possible | Deploy new worker pool, control consumer concurrency, checkpoint offsets | Duplicate processing, message reordering, poison messages |
| Stateful service | Owns database or local durable state | Separate application and data migration plans; replicate/backfill/compare | Data loss, schema incompatibility, write conflicts |
| Tier 0 checkout/order | Critical synchronous path and business transaction | Pilot only after dependency graph, load test, rollback and operational readiness | Revenue impact, cascading failure, inconsistent order/payment state |
| Payment-facing component | Dedicated security/account boundary | Migrate under payments-specific design and security approval | PCI scope expansion, credential leakage, payment duplication |
| Batch/cron workload | Scheduled jobs, long-running tasks | Recreate schedule, concurrency and idempotency controls; shadow run | Double execution, missed schedules, time-zone issues |
| High fan-out/event producer | Publishes events to many consumers | Validate schema compatibility, replay and consumer readiness before cutover | Event loss, incompatible payloads, replay storms |

### 6.3 Migration waves

A practical sequence is:

- **Wave 0 – Reference service:** a deliberately simple, low-risk service used to validate build, deploy, telemetry, rollback and runbook patterns.
- **Wave 1 – 2–3 pilot services:** choose low-to-medium criticality services with representative integrations. Prove the onboarding process with real squads.
- **Wave 2 – First 5–8 services:** meet the blueprint's Stage 2 objective, including a Tier 0 service only after its prerequisites and gates pass.
- **Wave 3 – Critical journey expansion:** migrate services in dependency order across catalogue, cart, inventory, order and checkout flows. Coordinate releases across coupled services.
- **Wave 4 – Payments and regulated workloads:** execute only after payment isolation, scope, secrets, identity, audit and assessor reviews are complete.
- **Wave 5 – Remaining fleet:** migrate the rest of the 45 services in squad-owned batches; retire old infrastructure only after a stable observation window and rollback expiry.

The order within each wave is determined by dependency mapping and business criticality, not by a blanket “easiest first” rule. Keep critical checkout and payment flows out of early experimentation unless they are specifically selected as a controlled pilot with complete safeguards.

### 6.4 Per-service migration lifecycle

```mermaid
flowchart LR
  A[Discover and classify] --> B[Agree target architecture and owner]
  B --> C[Containerise and add health/telemetry]
  C --> D[Build signed artifact]
  D --> E[Deploy to dev and staging]
  E --> F[Data sync / shadow / compare]
  F --> G[Production readiness review]
  G --> H[Canary traffic shift]
  H --> I{SLO and business checks pass?}
  I -- No --> J[Stop rollout and revert traffic / Git]
  I -- Yes --> K[Progressively increase traffic]
  K --> L[Observation window]
  L --> M[Decommission old path after approval]
```

**Step 1 – Discover:** complete the inventory and dependency graph. Identify undocumented consumers, cron jobs, secrets and firewall rules.

**Step 2 – Design:** agree the target namespace, cluster, account, service identity, data endpoints, SLO, scaling, network policy, deployment strategy and cost tags.

**Step 3 – Prepare the application:** containerise, externalise configuration, remove embedded credentials, add health/readiness endpoints, graceful shutdown, structured logs, metrics and distributed tracing.

**Step 4 – Build once:** CI tests, scans, generates an SBOM, signs the image and publishes it to ECR. Promote the same immutable digest between environments; do not rebuild a different artifact for production.

**Step 5 – Validate non-production:** deploy through Helm and Argo CD. Test startup, liveness/readiness, service-to-service connectivity, secrets, autoscaling, disruption, load and rollback.

**Step 6 – Migrate data safely:** use a rehearsed strategy appropriate to the data store. For a live order-data move, the blueprint recommends dual-write and comparison, small slices and a practised rollback—not one large cutover. Dual-write is not universally safe; it requires idempotency, conflict handling, reconciliation and an agreed source of truth.

**Step 7 – Shadow or mirror:** where technically safe, compare new-path responses or events without exposing users to duplicate side effects. Ensure payment and order operations cannot execute twice.

**Step 8 – Canary:** begin with a small traffic fraction and progress only when technical and business signals remain healthy. The blueprint's example is 5%, 25%, 50%, then 100%; use a service-specific policy rather than treating these percentages as mandatory.

**Step 9 – Observe:** retain the old path and rollback capability through the approved bake/observation window. Review SLOs, error budget, latency, saturation, business transaction outcomes and data reconciliation.

**Step 10 – Retire:** decommission old compute, routes, secrets and data resources only after the service owner, platform owner and change authority approve retirement and audit retention requirements are met.

### 6.5 Data migration patterns and safeguards

**Schema-first / expand-contract**
- Add backward-compatible schema changes first.
- Deploy code that can read old and new formats.
- Backfill in throttled, observable batches.
- Validate counts, checksums, business invariants and referential integrity.
- Switch reads/writes only after comparison is within an agreed tolerance.
- Remove old fields or tables in a later release after the rollback window.

**Replication and cutover**
- Establish source-to-target replication and measure lag.
- Verify DDL compatibility, ordering, deletes, tombstones and conflict behaviour.
- Freeze or gate writes only when necessary and approved.
- Capture a final replication position/checkpoint.
- Validate target state and application connection routing.
- Retain the source in a recoverable state until the cutover is accepted.

**Event-stream migration**
- Define topic/stream ownership, schema compatibility and retention.
- Ensure consumer offsets, replay strategy and idempotency are documented.
- Prevent both old and new consumers from producing duplicate side effects.
- Monitor consumer lag, partition skew, throughput and dead-letter handling.

**Never** treat a successful database connection test as proof of migration correctness. Validate application-level invariants such as order totals, payment state transitions, inventory reservations and event counts.

### 6.6 Rollback design

Every migration plan must specify:

- The exact trigger for rollback (SLO breach, business KPI failure, data mismatch, security issue or operator decision).
- Who may call rollback and who must be notified.
- How traffic returns to the old version/path.
- Whether the old database schema and application remain compatible.
- How writes made during the new-path window are reconciled.
- How duplicate orders, payments, inventory reservations or messages are prevented.
- Maximum time after which rollback is no longer safe without a forward-fix/data-repair plan.
- Evidence and customer communications required after rollback.

A Git revert can restore desired deployment state, but it cannot reverse an irreversible data mutation. Data rollback must be designed separately.

---

## 7. Team structure and delivery capacity

### 7.1 Client-side governance

| Team / role | Blueprint planning size | Primary responsibility |
|---|---:|---|
| Product squads | 14 squads; about 120 engineers | Own service code, business logic, SLOs, migration execution and application on-call |
| Client platform owner | 1–2 | Platform priorities, roadmap, vendor management and final authority for production changes |
| Client security/compliance | 3–4 | PCI/SOC 2 accountability, risk acceptance, audit evidence and formal sign-off |
| Architecture board | 2–3 part-time | Architecture decisions, standards and exception approval |

### 7.2 Vendor delivery organisation

| Team | Blueprint planning size | Primary responsibility |
|---|---:|---|
| Delivery management | 2 | Schedule, budget, risks, steering committee, SLA reporting and escalation |
| Architecture | 3 | Solution/cloud/security architecture and ADRs |
| Core DevOps/platform | 4 growing to 10 | Shared platform build and evolution |
| QA/performance | 2 | 1.5x peak load tests, failover/restore tests and release verification |
| L1 operations | 5–6 | 24x7 monitoring, first response, ticketing and paging |
| L2 DevOps/SRE | 6–8 | Day-to-day operations, approved changes, onboarding and incident response |
| L3 | 3–4 | Escalation, root cause and platform changes; often senior build-team engineers |

At peak overlap the blueprint estimates approximately 35–45 vendor people and 8–10 client people. These are programme planning assumptions, not mandatory headcount. Confirm coverage hours, time zones, service-level contracts, leave/holiday cover and skill availability before finalising the rota.

### 7.3 Platform team growth by stage

The blueprint's Phase 15.4 allocation grows the core platform group with the work:

| Delivery stage | Platform engineers | Staffing emphasis |
|---|---:|---|
| Foundations | 4 | Two on accounts/network; two on Terraform/CI |
| Platform | 6 | Add EKS and delivery specialists |
| Data and first services | 8 | Add data platform and observability/SRE capacity |
| Hardening and compliance | 9 | Security engineering joins full-time |
| Resilience and scale / operate | 10 | SRE leads game days; squads own service migrations |

The blueprint estimates 120–150 person-weeks for stages 0–3, plus approximately 4–6 weeks of effort per product squad to migrate its services. These figures should be refined after discovery; they do not include every client approval or all run-team staffing.

### 7.4 Core platform sub-teams at peak

| Sub-team | Typical peak size | Scope |
|---|---:|---|
| Cloud foundation and IaC | 3 | Control Tower, accounts, SCPs, IAM Identity Center, network, IPAM, Transit Gateway, Terraform layers and pipeline |
| Kubernetes platform | 2–3 | EKS, Karpenter, add-ons, Kyverno and cluster upgrades |
| CI/CD and GitOps | 2 | GitHub Actions, ECR, signing, Argo CD, ApplicationSets, Rollouts and golden-path chart |
| Observability and SRE | 2 | OpenTelemetry, AMP, Tempo, logs, Grafana, SLOs, alerts, capacity and game days |
| Data platform | 1–2 | Aurora, DynamoDB, Valkey, MSK, OpenSearch, modules, backup and restore |
| Security engineering | 1–2 | Policy as code, scanning, secrets, vulnerability follow-up and PCI evidence |
| FinOps | Shared role initially | Tagging, Savings Plans, Infracost rules and monthly cost review |

Some people cover multiple areas early on; the sub-team numbers overlap and should not be summed as a fixed staffing commitment.

### 7.5 Role boundaries

- **L1:** monitors dashboards and alerts, follows approved runbooks, triages, creates tickets and pages L2. It does not independently change infrastructure outside an approved runbook.
- **L2:** handles L1 escalations, routine approved changes, pipeline failures, service onboarding, access requests, patching and runbook maintenance. It does not independently redesign shared platform layers or approve its own production changes.
- **L3/platform engineering:** owns shared modules, cluster/network/platform changes, complex incidents, root-cause analysis and technical review of high-risk changes.
- **SRE:** owns SLO quality, alert quality, capacity, load tests, chaos/game days and post-incident learning.
- **DevSecOps:** owns policy-as-code implementation, scanning, secrets controls, vulnerability follow-up and evidence preparation; the client retains risk acceptance.
- **Architect:** owns standards, ADRs and technical trade-offs; does not replace day-to-day operations.
- **Delivery manager:** owns delivery coordination, reporting, staffing and escalation; does not make technical or risk-acceptance decisions.
- **Product squad:** owns business behaviour, service code, service SLO and routine service release approval.

### 7.6 RACI for critical programme activities

R = Responsible; A = Accountable; C = Consulted; I = Informed. The table adapts the blueprint's section 26.6 model; actual contracts and client delegations must confirm final authority.

| Activity | Client platform owner | Client security | Vendor architect/lead | L3 | L2 | L1 | Product squad |
|---|---|---|---|---|---|---|---|
| Architecture decision | A | C | R | C | I | I | C |
| Terraform layers 00–50 change | C | C | A | R | C | I | I |
| Routine layer 60 / GitOps change | I | I | C | C | A/R | I | C |
| Routine production service canary | A | C | I | I | C | I | R |
| Sev-1 incident response | A (incident command) | C | C | R | R | R (detect/page) | R (service response) |
| PCI evidence and sign-off | C | A | C | C | R (collect) | I | C |
| JIT production access request | A | C | I | I | R (process) | I | C |
| Service migration plan | A (portfolio) | C | C | C | C | I | R |
| DR exercise | A | C | C | R | R | I | R (service validation) |
| Old-path decommission | A | C | C | R | R | I | R |

The client retains final accountability for production risk and compliance acceptance. Delegating execution to a vendor does not transfer regulatory accountability unless the contract and governance explicitly say so.

---

## 8. Programme governance and controls

### 8.1 Decision forums

| Forum | Cadence | Required inputs | Decisions / outputs |
|---|---|---|---|
| Workstream stand-up | Daily | Blockers, dependencies, next 24-hour work | Owner and due date for blockers |
| Squad/platform migration sync | Weekly during waves | Service inventory, readiness, migration dates, exceptions | Wave sequencing and dependency resolution |
| Operations review | Weekly | Incidents, alerts, toil, patch status, capacity, open risks | Operational actions and runbook improvements |
| Architecture review board | Weekly or as needed | ADRs, design exceptions, blast-radius and cost impact | Approve/reject ADRs and time-bound exceptions |
| Change advisory / production change review | Per change calendar | Change plan, risk, test evidence, rollback and comms | Production change approval or rejection |
| Client service review | Monthly | SLO/SLA, incidents, cost, migration, change success | Priorities, risks and budget decisions |
| Steering committee | Monthly or quarterly | Schedule, budget, risk, staffing, scope and dependencies | Escalations and programme-level decisions |
| Game day / DR exercise | Quarterly and before critical launches | Scenario, safety controls, recovery plan | Measured outcomes, defects and remediation owners |

### 8.2 Required programme registers

Maintain these as version-controlled or controlled programme artifacts:

- Service inventory and dependency graph.
- Architecture Decision Records (ADRs) and exception register.
- Account, VPC, CIDR, cluster and data-store inventory.
- Milestone and dependency register.
- RAID log (risks, assumptions, issues, dependencies).
- Migration register and per-service cutover/rollback plans.
- Security findings and compliance evidence index.
- Test strategy, test reports and defect register.
- SLO catalogue, runbooks and service ownership directory.
- Cost baseline, budget owners, anomaly actions and showback report.
- Change calendar, freeze periods and release approvals.
- Handover checklist and operational acceptance record.

### 8.3 Change and release controls

- Infrastructure changes are pull-request driven through `infra-live`; plans are reviewed and applied with separated roles.
- Shared layers (accounts, network, EKS foundations and security controls) have stronger review and change windows than service-level values.
- Application desired state is changed through the GitOps repository; direct production cluster edits are break-glass only and must be reconciled back to Git.
- Images are immutable and promoted by digest. A production deploy must be traceable to source commit, CI run, SBOM, signature and approval.
- High-risk data changes require a separate migration plan and explicit data-owner approval.
- Emergency changes require an incident/change record, a bounded action, a reviewer as soon as practical and a post-change review.
- Freeze windows are defined around Black Friday and other business-critical events; emergency security and availability fixes use the documented exception path.

---

## 9. Go-live gates and evidence pack

### 9.1 Gate A – Foundation acceptance

- [ ] Account hierarchy, OUs, SCPs and account vending validated.
- [ ] IAM Identity Center, least privilege, JIT and break-glass tested.
- [ ] CloudTrail, Config, GuardDuty/Security Hub routing and central log retention validated.
- [ ] CIDR/IPAM, three-AZ subnets, routes, DNS, endpoints, inspection and egress verified.
- [ ] Terraform state encryption, versioning, locking, backup/recovery and access policies tested.
- [ ] GitHub OIDC plan/apply roles, policy checks and approvals verified.
- [ ] Tagging and ownership metadata enforced or exception-managed.

### 9.2 Gate B – Platform acceptance

- [ ] EKS cluster versions, add-ons and node images approved and pinned.
- [ ] EKS private API access, cluster access entries, Pod Identity and audit logging verified.
- [ ] Karpenter limits, disruption budgets, node expiry and capacity fallback tested.
- [ ] Graviton/ARM64 image compatibility verified for every workload class.
- [ ] Network policy, admission policy and namespace tenancy validated.
- [ ] Ingress, load balancer, DNS and certificate lifecycle tested.
- [ ] Node replacement, AZ disruption, autoscaling and upgrade procedures rehearsed.
- [ ] Cluster and platform dashboards, alerts and escalation route operational.

### 9.3 Gate C – Supply-chain and delivery acceptance

- [ ] CI tests, lint, dependency scan, secret scan and container scan pass.
- [ ] SBOM is generated and retained with build provenance.
- [ ] Image signature is verified before production deployment.
- [ ] ECR lifecycle, immutability, replication and access policies are validated.
- [ ] Deployment references immutable digests, not mutable tags.
- [ ] Helm chart defaults include health probes, resource requests/limits and security context.
- [ ] Argo CD sync, drift detection and app ownership are tested.
- [ ] Argo Rollouts canary analysis, abort and rollback are demonstrated.
- [ ] Emergency deploy and GitOps hub recovery paths are documented.

### 9.4 Gate D – Data and service acceptance

- [ ] Service owner, data owner and business criticality are recorded.
- [ ] Data classification, retention, encryption, key access and secret rotation are approved.
- [ ] Connection pooling, quotas, retry/backoff and timeout behaviour are tested.
- [ ] Schema migration and backward compatibility are demonstrated.
- [ ] Backup and point-in-time restore are tested with evidence.
- [ ] Data consistency, reconciliation and replay procedures are documented.
- [ ] Service SLOs, dashboard, alerts and runbook are accepted.
- [ ] Dependency failure, timeout and graceful degradation behaviour are tested.

### 9.5 Gate E – Security and compliance acceptance

- [ ] Payments account and cluster boundary are verified.
- [ ] Payment data flows and PCI scope have been reviewed by the client security/compliance owner and assessor.
- [ ] High-severity penetration test findings are closed or formally risk-accepted by authorised parties.
- [ ] GuardDuty/Security Hub findings have owners and response SLAs.
- [ ] Kyverno/admission policies are in enforce mode only after audit findings and exceptions are approved.
- [ ] Vulnerability, patch, access review and key rotation evidence is retained.
- [ ] SOC 2 control evidence has owners, timestamps and retention.
- [ ] Formal compliance sign-off is obtained from the responsible authority; engineering does not self-certify.

### 9.6 Gate F – Performance and resilience acceptance

- [ ] Load test covers normal peak and agreed event peak; blueprint target includes 1.5x peak for hardening.
- [ ] CPU, memory, pod, node, database, cache, Kafka and search saturation are measured.
- [ ] Autoscaling and capacity headroom behave as expected.
- [ ] Multi-AZ failure scenarios and dependency degradation are exercised.
- [ ] Backup restore and data integrity checks pass.
- [ ] Regional failover and failback are rehearsed with measured RTO/RPO.
- [ ] DNS, certificates, secrets, KMS and artifact availability in DR are verified.
- [ ] Runbooks and operator permissions support recovery without undocumented manual steps.

### 9.7 Gate G – Operational readiness and cutover approval

- [ ] Named service owner, primary/secondary on-call and escalation contacts exist.
- [ ] L1/L2/L3 runbooks and severity definitions are approved.
- [ ] Incident commander, communications lead and technical responders are assigned.
- [ ] Paging, ticketing, status communication and postmortem process are exercised.
- [ ] Change plan, release window, customer communication and rollback criteria are approved.
- [ ] Support coverage, vendor escalation and AWS Support plan are confirmed.
- [ ] Cost tags, budgets and anomaly alerts are active.
- [ ] Open risks and exceptions have accountable owners and expiry dates.
- [ ] Business owner, service owner, platform owner and change authority sign the cutover decision.

### 9.8 Go/no-go meeting template

The go/no-go decision should record:

- Service and release identifier (commit, image digest, Helm chart version).
- Planned traffic change and deployment window.
- Current SLO/error-budget state and known incidents.
- Data migration checkpoint and reconciliation status.
- Security findings and approved exceptions.
- Capacity/performance evidence.
- On-call coverage and incident roles.
- Rollback trigger, procedure, maximum safe rollback window and decision authority.
- Customer/business communication owner.
- Decision: GO / NO-GO / GO WITH TIME-BOUND CONDITIONS.
- Names, roles, timestamps and evidence links.

No-go conditions include unresolved critical security findings, untested data rollback, missing on-call coverage, failed restore, unknown traffic routing, absent service owner or missing business approval.

---

## 10. Cutover and rollback runbook outline

### 10.1 Before cutover

1. Freeze unrelated high-risk changes for the service and its dependencies.
2. Confirm change ticket, release artifact, image digest, GitOps commit and approval chain.
3. Verify old and new environments are healthy and old capacity is retained.
4. Confirm data replication/backfill lag and reconciliation results.
5. Confirm dashboards, synthetic checks, business KPIs and alert routing.
6. Verify on-call and incident command bridge details.
7. Confirm DNS/traffic shift method and rollback permissions.
8. Announce the change to affected teams and stakeholders.

### 10.2 During cutover

1. Deploy the approved digest to the target environment.
2. Run smoke tests and verify readiness before traffic shift.
3. Start the agreed canary percentage.
4. Observe error rate, latency, saturation, business transaction success, data integrity and downstream health.
5. Advance traffic only after the bake interval and approval criteria pass.
6. Stop immediately on a rollback trigger; do not continue a rollout to meet a calendar target.
7. Record every traffic change, operator action and decision.

### 10.3 Rollback

1. Declare rollback and notify the incident/change channel.
2. Halt the rollout and shift traffic to the last known-good version/path.
3. Revert GitOps desired state through a reviewed revert or approved emergency change.
4. Confirm application health and customer transaction success.
5. Check whether writes or events occurred in the new path; reconcile duplicates or missing data.
6. Preserve logs, traces, deployment events and data checkpoints for analysis.
7. Keep the failed version and evidence available for root-cause investigation.
8. Close the incident only after service restoration; open a problem record and postmortem actions separately.

### 10.4 After successful cutover

- Maintain a defined observation period based on service risk and data characteristics.
- Review SLO and business KPIs at agreed intervals.
- Confirm reconciliation and downstream consumer health.
- Obtain service owner acceptance before reducing old capacity.
- Decommission only after retention, audit and rollback constraints expire.

---

## 11. Risk register and mitigations

The blueprint's risk register is retained and expanded into programme actions.

| Risk | Likelihood / impact (blueprint) | Mitigation and control | Owner |
|---|---|---|---|
| Platform scope creep; every squad requests bespoke setup | High / High | Golden path first; exceptions require ADR, named owner, support model and expiry | Platform owner / architecture board |
| Squads do not migrate because it is extra work | High / High | Platform team performs first migration with each squad; executive sponsor sets dates; retire old path only after safe migration | Client platform owner / squad leads |
| EKS/Kubernetes skills gap | Medium / High | Training budget, pairing, standard configuration, escalation to AWS Support | Kubernetes lead / delivery manager |
| PCI scope discovered late | Medium / High | Review payments design and data flows in Stage 2, not at final launch | Client security / assessor |
| Cost overruns from standby Region and observability | Medium / Medium | Monthly cost review from Stage 1, budgets and anomaly alerts from day one | FinOps / platform owner |
| Live order-data migration risk | Medium / High | Dual-write and compare where safe, small slices, reconciliation and rehearsed rollback | Data owner / squad |
| Argo CD hub or CI runner becomes a platform SPOF | Medium / Medium | Emergency deploy path; rebuild hub test twice a year; protect runner and artifact dependencies | CI/CD lead / SRE |
| Platform team burnout and attrition | Medium / High | Bound on-call, toil budget below 30%, rotate knowledge and avoid hero culture | Delivery manager / platform owner |
| Staffing or client approvals delay delivery | Programme risk | Hire early, track external dependencies, 20–30% contingency, escalate blocked approvals | Delivery manager |
| Audit evidence arrives too late | Programme risk | Assign control owners and evidence collection during build; do not wait for audit window | Client compliance |
| Inconsistent service readiness | Programme risk | Standard per-service readiness pack and independent gate review | SRE / service owner |
| Regional DR appears healthy but cannot recover writes | Programme risk | Restore and failover exercises with application-level integrity validation | Data/SRE leads |

### 11.1 Risk management rules

- Every high risk has one accountable owner, a mitigation, a due date and a review cadence.
- Risk acceptance belongs to the client authority designated by governance, not the engineer implementing the control.
- A time-bound exception must state scope, compensating controls, expiry and renewal approver.
- A risk that blocks an exit gate is escalated; it is not hidden by changing the milestone colour.
- Repeated incidents become problem records with corrective actions, not only closed incident tickets.

---

## 12. Cost, capacity and commercial controls

### 12.1 Cost control throughout delivery

- Establish the actual AWS cost baseline from Cost Explorer and CUR/Data Exports; the blueprint's USD 450k/month is a planning estimate only.
- Apply mandatory owner, environment, service, cost-centre and data-classification tags to provisioned resources.
- Use budgets and anomaly alerts from the beginning, not after the first production invoice.
- Review EKS idle capacity, Karpenter node selection, Graviton compatibility, Spot eligibility and workload requests/limits.
- Track NAT, cross-AZ/Region data transfer, observability ingestion/retention, MSK, OpenSearch and DR standby as explicit cost drivers.
- Attribute shared platform costs with an agreed allocation model; publish showback to squads.
- Require cost impact in architecture decisions and infrastructure pull requests for material changes.
- Treat Savings Plans and Reserved Instances as commitments only after stable usage is measured and business approval is obtained.

### 12.2 Capacity planning

- Validate the 6,000 req/s normal peak and 18,000 req/s event peak assumptions using production-like load tests.
- Model the stated 1,600-pod event peak and worker capacity assumptions as initial test inputs, not guaranteed limits.
- Test cluster and data service saturation independently; adding EKS nodes does not fix a database, partition, connection-pool or downstream API bottleneck.
- Define capacity headroom and scale-up time for Karpenter, database read/write capacity, Kafka partitions/throughput and OpenSearch shards.
- Include failure capacity: one AZ unavailable, node group disruption, one data replica unavailable and partial regional impairment.
- Confirm quotas and service limits before load events and DR drills.

### 12.3 Commercial planning

- Separate AWS infrastructure spend from third-party tooling and vendor labour.
- Confirm AWS Support tier, security testing, penetration testing, observability licensing, PagerDuty, GitHub Enterprise and other vendor costs.
- Include training, migration squad effort, dual-running costs and temporary parallel infrastructure in the programme budget.
- Budget for 20–30% schedule contingency as recommended in blueprint section 26.
- Do not optimise away required redundancy, audit retention or recovery capability solely to meet a monthly budget target.

---

## 13. Implementation repositories and evidence layout

The exact repository names and structures should remain aligned with the earlier Terraform, CI, GitOps and operations chapters. A programme-level example is:

```text
meridian-programme/
├── governance/
│   ├── adr/
│   ├── account-inventory/
│   ├── network-inventory/
│   └── exception-register/
├── delivery/
│   ├── milestones/
│   ├── dependencies/
│   ├── raid/
│   └── steering-reports/
├── services/
│   ├── service-catalogue.csv
│   ├── dependency-map/
│   └── migration-register/
├── readiness/
│   ├── platform-gates/
│   ├── service-go-live-packs/
│   ├── security-evidence-index/
│   └── dr-exercises/
├── operations/
│   ├── on-call/
│   ├── change-calendar/
│   ├── handover/
│   └── service-reviews/
└── cost/
    ├── baseline/
    ├── budgets/
    └── showback/
```

This is a governance/evidence structure, not a replacement for `infra-live`, `infra-modules`, application repositories or `platform-gitops`. Keep executable infrastructure and desired application state in their designated source-of-truth repositories.

### 13.1 Evidence naming

Use a predictable identifier, for example:

`<service-or-platform>-<gate>-<environment>-<YYYYMMDD>-<version>`

Evidence should record who ran the test, what version was tested, the environment, timestamp, expected result, actual result, defects and approval. Store sensitive evidence in the approved restricted repository or evidence system; do not commit secrets, customer data or payment data into Git.

---

## 14. AWS Console and CLI validation checkpoints

This phase is a programme plan, not a resource-creation tutorial. These commands are illustrative validation checkpoints and must be adapted to the actual account IDs, roles, Regions, names and approved CLI versions.

### 14.1 Confirm caller identity and Region

```bash
aws sts get-caller-identity
aws configure list
```

Use these before any operational command to confirm the assumed role and local profile. A correct command against the wrong account is still an incident.

### 14.2 Verify EKS cluster inventory

```bash
aws eks list-clusters --region us-east-1
aws eks describe-cluster \
  --name <cluster-name> \
  --region us-east-1 \
  --query 'cluster.{status:status,version:version,endpoint:endpoint,logging:logging.clusterLogging}'
```

The output helps confirm that the expected cluster exists, is active and has the intended version and control-plane logging. It does not prove workload readiness, network policy, pod identity or resilience.

### 14.3 Verify ECR image metadata

```bash
aws ecr describe-images \
  --repository-name <repository-name> \
  --region us-east-1 \
  --query 'imageDetails[].{digest:imageDigest,pushedAt:imagePushedAt,tags:imageTags}'
```

Use the digest as the promotion identity. Signature and provenance verification require the configured signing/verification workflow; this command alone does not verify trust.

### 14.4 Verify backup plan and recovery points

```bash
aws backup list-backup-plans --region us-east-1
aws backup list-recovery-points-by-backup-vault \
  --backup-vault-name <vault-name> \
  --region us-east-1
```

A listed recovery point is not proof of a successful restore. The gate requires an actual restore test and application-level validation.

### 14.5 Console validation areas

| Console area | What to inspect | Evidence expected |
|---|---|---|
| AWS Control Tower / Organizations | OU placement, account status, enabled controls | Account baseline and guardrail report |
| IAM Identity Center / IAM | Permission sets, role trust, OIDC, access review | Access approval and audit trail |
| VPC / Transit Gateway / Route 53 | Subnets, routes, endpoints, resolver, DNS, inspection | Connectivity and segmentation test results |
| EKS | Cluster status, endpoint access, logging, add-ons | Cluster acceptance record |
| ECR | Repository policies, image digest, replication, lifecycle | Artifact inventory and signing evidence |
| AWS Backup / service consoles | Backup policies, vault lock, recovery points | Restore test and recovery report |
| CloudWatch / AMP / Grafana | Metrics, logs, dashboards and alert routes | SLO and alert test evidence |
| Cost Explorer / Budgets | Spend trend, tags, budgets and anomaly alerts | Monthly showback and cost actions |

Console inspection is useful for validation and investigation. It is not a substitute for the approved IaC/GitOps change path.

---

## 15. Programme reporting and success metrics

### 15.1 Delivery metrics

- Milestone exit-gate pass rate.
- Number of services inventoried, migration-ready, migrated and retired.
- Average squad onboarding lead time.
- Blocked dependencies and age of blockers.
- Number and age of architecture/security exceptions.
- Percentage of infrastructure changes made through the approved pipeline.

### 15.2 Engineering and release metrics

- Lead time from merge to production.
- Deployment frequency by service tier.
- Change failure rate and rollback frequency.
- Mean time to restore service (MTTR), reported with severity and service context.
- Percentage of releases using signed immutable image digests.
- Percentage of services with automated tests, SLOs, dashboards and runbooks.

### 15.3 Reliability and operations metrics

- Tier 0 SLO attainment and error-budget consumption.
- Alert precision and actionable-page ratio.
- Incident recurrence and postmortem action completion.
- Restore-test pass rate and age of last successful restore.
- DR exercise completion and measured RTO/RPO.
- Patch compliance and critical vulnerability age.
- Operational toil as a share of platform capacity; blueprint target is below 30%.

### 15.4 Financial metrics

- AWS spend versus approved budget.
- Cost per order and cost per API request.
- Percentage of spend allocated to a squad or shared service.
- Idle/underutilised compute and storage.
- Data transfer, NAT, observability and standby cost trends.
- Savings delivered versus committed savings plan coverage.

Metrics must have definitions, owners, sources and review cadences. Do not use a single aggregate metric to hide poor performance in a critical service tier.

---

## 16. Common programme failure modes

1. **Treating dates as gates.** Teams advance because the schedule says so even when the dependency is unproven. Fix: require objective exit evidence.
2. **Migrating too many services at once.** The platform team cannot support parallel discovery and incidents. Fix: bounded waves, squad capacity commitments and first-migration pairing.
3. **Moving applications before data.** A service appears healthy but writes to inconsistent stores. Fix: data-owner-approved migration plan and reconciliation.
4. **Treating a successful deployment as production readiness.** A pod is Running, but alerts, rollback, on-call and business checks are absent. Fix: service go-live pack.
5. **Deferring payments scope.** PCI boundaries are discovered after application and network design. Fix: early assessor review and dedicated account/cluster controls.
6. **Enforcing policies too early.** Admission controls block workloads before teams understand audit findings. Fix: observe, remediate, exception-review, then enforce.
7. **Assuming DR from replication status.** A standby exists but secrets, DNS, KMS, quotas or write ownership fail during recovery. Fix: full application-level failover and failback exercises.
8. **Allowing bespoke platform forks.** Every squad creates its own chart and deployment path. Fix: golden path plus documented, time-bound exceptions.
9. **Understaffing platform and operations.** A small team becomes a bottleneck and burns out. Fix: staged hiring, clear on-call limits and protected toil-reduction capacity.
10. **Ignoring dual-running cost.** Old and new systems operate simultaneously longer than planned. Fix: migration expiry and retirement criteria.
11. **Confusing compliance evidence with certification.** Internal screenshots are mistaken for an assessor's conclusion. Fix: explicit control ownership and formal sign-off.
12. **Optimising cost before measuring.** Capacity is reduced based on estimates and reliability suffers. Fix: instrument first, then optimise with error-budget and capacity guardrails.

---

## 17. Implementation backlog template

Create one work item per deliverable, with the following fields:

| Field | Description |
|---|---|
| ID | Unique programme/workstream identifier |
| Workstream | Foundation, network, IaC, EKS, data, CI/CD, security, SRE, migration, operations, FinOps |
| Deliverable | Testable outcome, not a vague activity |
| Prerequisites | Work items and approvals that must complete first |
| Owner | One accountable individual/team |
| Contributors | Supporting teams |
| Environment | Sandbox, dev, staging, production, DR |
| Risk | Low/medium/high with rationale |
| Acceptance criteria | Observable pass/fail conditions |
| Evidence | Link to PR, pipeline, test report, ADR or approval |
| Rollback/recovery | Recovery plan for changes with risk |
| Target window | Forecast date/range, not a substitute for gate |
| Status | Not started / in progress / blocked / done / accepted |

### Example backlog items

| ID | Deliverable | Dependency | Acceptance criteria |
|---|---|---|---|
| FND-001 | Account vending pipeline | Account model, Control Tower | Test account created by reviewed PR with baseline guardrails |
| NET-001 | Development VPC and endpoints | IPAM, network module | Routes, DNS and private AWS service access validated |
| IAC-001 | OIDC Terraform pipeline | State backend, GitHub trust | Plan and apply roles separated; audit trail available |
| EKS-001 | Dev EKS cluster | Network, IAM, IaC | Cluster access, node lifecycle and logging pass tests |
| CICD-001 | Signed ECR artifact workflow | Container standard, ECR | SBOM, signature and immutable digest produced |
| GIT-001 | GitOps app onboarding | EKS, CI artifact | App reconciles from Git and rollback works |
| DATA-001 | First data module restore test | KMS, network, backup design | Restored data passes application integrity checks |
| OBS-001 | Tier 0 SLO dashboard | Instrumented service | SLO and burn-rate alert tested end to end |
| MIG-001 | First service cutover | All service gates | Canary, business validation and rollback evidence accepted |
| DR-001 | Regional recovery game day | DR services and runbooks | Measured RTO/RPO meet approved target |

---

## 18. Phase 15 completion checklist

- [x] Blueprint delivery stages and exit gates captured.
- [x] Dependency ordering and parallel workstreams defined.
- [x] Milestones and schedule assumptions documented.
- [x] Migration strategy and service classification defined.
- [x] Data migration and rollback safeguards described.
- [x] Client/vendor team structures and role boundaries documented.
- [x] RACI and governance forums included.
- [x] Platform, service, security, resilience and operational go-live gates included.
- [x] Cutover and rollback runbook outline included.
- [x] Programme risks and mitigations included.
- [x] Cost, capacity and reporting controls included.
- [x] Console and CLI validation checkpoints included.
- [x] Knowledge checks and practical exercises included.
- [ ] Actual account inventory, service inventory and dependencies validated with Meridian.
- [ ] Real delivery dates, contracts, staffing and budgets approved.
- [ ] AWS platform deployed and acceptance evidence collected.
- [ ] Service migrations, security assessment, performance testing and DR exercises executed.

The first twelve items complete the documentation scope. The final four are real-world implementation activities and remain open.

---

## 19. Knowledge-check questions

1. Why must account vending, identity and network guardrails precede EKS production onboarding?
2. What is the difference between the official 18-phase documentation roadmap and the blueprint's six delivery stages?
3. Why is an immutable image digest a stronger promotion unit than a mutable image tag?
4. What evidence is required before the first Tier 0 service receives production traffic?
5. Why should the payment account/cluster boundary and PCI scope be reviewed early?
6. What are the risks of dual-write during live order-data migration, and what controls are required?
7. Why does a successful backup job not prove the recovery objective?
8. What is the difference between L1, L2, L3, SRE and product-squad responsibilities?
9. Who is accountable for PCI risk acceptance and formal sign-off?
10. Which signals should stop a canary even if pod health checks are passing?
11. Why should old infrastructure not be decommissioned immediately after traffic reaches 100% on the new path?
12. How should programme leadership respond when a milestone date arrives but its exit gate has failed?

---

## 20. Practical exercises

### Exercise 1 – Build a dependency graph

Choose one service (for example, cart or orders). Draw its dependencies across account, network, EKS, CI, GitOps, data, secrets, observability and operations. Mark each dependency as a hard blocker, soft dependency or parallel task. Identify the first point at which production traffic can safely be enabled.

### Exercise 2 – Plan a migration wave

Select five services from a hypothetical 45-service catalogue. Classify each by criticality, data ownership, coupling, compliance scope and migration complexity. Propose a wave order and justify why a critical service is not necessarily migrated first.

### Exercise 3 – Write a cutover and rollback plan

For an order API, define the canary stages, business KPIs, SLO thresholds, data reconciliation, rollback authority, write reconciliation and maximum safe rollback window. Include a scenario where application rollback is possible but database rollback is not.

### Exercise 4 – Run a go/no-go review

Use Gates A–G to review a sample service. Create a list of missing evidence and make a GO, NO-GO or conditional decision. Every condition must have an owner and expiry date.

### Exercise 5 – Staffing and capacity plan

Map the 10-person platform team to the blueprint sub-teams. Identify coverage gaps for leave, on-call, security review, data migration and parallel squad onboarding. Propose where to add capacity without creating a permanent dependency on one engineer.

### Exercise 6 – DR readiness review

Assume `us-east-1` is unavailable. List every dependency that must exist in `us-west-2`: compute, data, DNS, secrets, KMS, ECR artifacts, GitOps, observability, identity, quotas, support access and runbooks. Design a game day that records actual RTO/RPO.

---

## 21. Recommended next steps

### 21.1 Keep the first implementation small

The full Meridian target is intentionally much larger than a sensible first build. Do not try to implement 45 services, 14+ AWS accounts, four production clusters, five data stores and regional DR as one exercise.

Build one thin vertical slice in this order, documenting commands and results in the existing phase files:

1. **Local application:** one small service with a health endpoint and one automated test. Build and run it with Docker.
2. **Container quality:** add a multi-stage Dockerfile, non-root runtime, image scan and immutable image digest. Verify locally.
3. **CI:** add one GitHub Actions workflow that runs tests, builds the image and publishes it only after a protected-branch merge. Use OIDC for AWS access when publishing to ECR; do not store AWS access keys in GitHub.
4. **Infrastructure:** start with one sandbox VPC and the minimum networking required. Use Terraform plan first, inspect the plan, then apply only after checking the expected cost.
5. **Runtime:** deploy the service to local Kind first. Add one small EKS cluster only when the Kubernetes workflow is proven and the budget permits.
6. **GitOps:** install one Argo CD instance and deploy the same service from Git. Demonstrate drift detection and a Git-based rollback.
7. **Data:** connect one disposable database, run a forward-compatible schema migration and prove the service still works after an application rollback.
8. **Operations:** add a dashboard, one actionable alert, a backup and a restore exercise. Save command output and test evidence.

**Definition of done for this first slice:** a clean checkout can reproduce the local build and tests; CI produces a traceable immutable image; GitOps deploys the intended digest; the service passes a smoke test; rollback works; and the evidence is recorded. This is the first meaningful implementation milestone—not production readiness.

Keep the production-only controls (multi-account Control Tower/AFT, payments isolation, two Argo CD hubs, multi-Region data replication, PCI evidence and 30-minute regional RTO) as later milestones. Do not simulate completion with unchecked boxes or screenshots of configuration alone.


1. Use Phase 16 to create the operational troubleshooting procedures that support the failure scenarios and gates defined here.
2. Keep Phase 17 as the final integrated walkthrough, showing one application from developer commit through production, monitoring, incident response and rollback.
3. Before any real deployment, replace planning assumptions with approved inventories, ADRs, measured load, contractual service levels, cost baselines and formal security/compliance decisions.

**Phase 15 documentation conclusion:** the Meridian programme has a dependency-ordered delivery plan, migration approach, team model, governance structure and explicit go-live evidence gates. This chapter does not certify that the platform is deployed or production-ready.


## Account and platform topology reconciliation gate

The “approximately 14 accounts” phrase in the initial foundation build scope refers to the approximate **core landing-zone footprint**, not the mature organisation with all squad sandboxes. Use Phase 1's clarified inventory: approximately 13 core accounts (12 foundational/operational plus separate AFT management) and up to 14 additional squad sandbox accounts, for up to approximately 27 active accounts before retired accounts. The account catalogue and Control Tower/AFT configuration must be reconciled before provisioning.

The implementation path uses one `platform-hub` for the practical lab and retains `mgmt-nonprod` plus `mgmt-prod` as separate production management clusters described in PDF Section 10.1. Together with dev, staging, perf and the four production workload clusters, the production target contains nine EKS clusters. The source PDF's EKS inventory (page 37) and GitOps topology (pages 62–63) are not fully aligned; preserve that source discrepancy in the ADR. The Region and capacity of both management clusters, along with network placement, IAM, recovery and cost, must be approved before provisioning.

Roadmap exit criteria must distinguish: (1) documentation reviewed, (2) infrastructure/application implementation complete, (3) automated and failure-injection tests passed, and (4) operational/go-live approval. A completed documentation chapter is not evidence of a deployed or production-ready platform.
