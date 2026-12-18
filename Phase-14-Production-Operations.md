# Phase 14 – Production Operations

**Project:** Meridian Commerce Platform  
**Phase:** 14 of 18  
**Status:** Documentation completed; operational implementation and rehearsal remain outstanding  
**Primary Region:** `us-east-1`  
**DR Region:** `us-west-2`  
**Architecture baseline:** Meridian Production AWS Platform Blueprint, especially Sections 14, 19, 26–31 and 34; Phases 0–13 of this project.

> **Scope note:** This chapter defines the production operating model. It does not assert that PagerDuty, ticketing, Slack incident automation, AWS resources, patch pipelines, or on-call rotations have been configured or tested. Response times, team sizes and schedules taken from the blueprint are design assumptions and must be reconciled with the actual contract, employment arrangements, support hours and service-level agreements before use.

---

## 1. Objectives and expected outcomes

Production Operations turns the architecture documented in Phases 0–13 into a service that can be safely operated every day. It defines who owns each service, who responds when it fails, how incidents are coordinated, how routine work is performed, how changes are authorised, how systems are patched, and how operational knowledge is retained.

At the end of this phase, Meridian should have a documented operating model in which:

- Every production service has a named accountable squad, technical owner, service tier, SLO, dashboard, runbook, repository and on-call route.
- Application squads own their services in production (“you build it, you run it”); platform engineering owns the shared platform and paved roads, not application feature operations.
- Primary and secondary responders, escalation paths and incident leadership roles are explicit.
- SEV1–SEV3 incidents follow a common response lifecycle, with mitigation prioritised over speculative diagnosis.
- SEV1 and SEV2 incidents receive blameless post-mortems within five working days, with tracked owners and due dates.
- Routine changes flow through reviewed Git pull requests and progressive delivery; higher-risk changes require an explicit change record, approval, maintenance window and rollback plan.
- Emergency changes are permitted to restore service or address urgent risk, but are recorded and retrospectively reviewed.
- EKS, Bottlerocket, base images, add-ons, databases, Terraform providers and dependencies follow a tested patch and lifecycle calendar.
- Shift handovers preserve incident state, watch items, planned changes, risks and uncertainty.
- Operational performance is reviewed using SLOs, error budgets, page load, patch compliance, change failure rate, restore evidence and recurring problem trends.

## 2. Prerequisites and dependencies

This phase assumes the earlier chapters have defined the architecture and its controls:

| Earlier phase | Operational dependency |
|---|---|
| 0 – Planning | Business impact, service tiers, criticality, RTO/RPO and stakeholder expectations |
| 1 – Account governance | Account ownership, OUs, SCPs, Control Tower and account boundaries |
| 2 – IAM and security | Identity Center, least privilege, break-glass access, workload identity and audit trail |
| 3 – Networking | VPC, DNS, connectivity, inspection and network ownership |
| 4 – Terraform | Infrastructure source of truth, state, CI plan/apply and drift management |
| 5 – EKS | Cluster fleet, Karpenter, add-ons, node lifecycle and workload scheduling |
| 6 – Data | Aurora, DynamoDB, Valkey, MSK, OpenSearch, S3, backups and restore procedures |
| 7–10 – Delivery | Images, CI, Helm, GitOps, Argo CD and progressive delivery / rollback |
| 11 – Observability | Dashboards, logs, traces, SLOs, burn-rate alerts and alert routing |
| 12 – HA/DR | Regional recovery, replication, restore validation, failover/failback and RTO/RPO |
| 13 – FinOps | Cost ownership, budgets, anomaly response and squad-level showback |

Before enabling production support, verify that the service catalogue is complete and that responders can reach the approved dashboards, logs, traces, runbooks and ticket queue. Access must be granted through the approved identity process; this chapter does not authorise standing administrator access.

## 3. Meridian operating model and ownership

### 3.1 Operating principles

1. **Service ownership stays with the product squad.** The squad owns application code, service configuration, service-level dashboards and alerts, operational readiness, cost and customer-facing outcomes.
2. **Platform engineering owns the paved road.** It owns Terraform modules, EKS, network/platform foundations, CI/CD platform, Argo CD hubs, observability foundations and golden-path tooling.
3. **Security defines and verifies controls.** Security engineering owns policy, detection, compliance evidence and security review; service/platform owners remediate findings in their systems.
4. **SRE improves reliability across teams.** SRE supports SLOs, alert quality, capacity, load tests, game days and post-mortem quality; it does not replace product-team on-call.
5. **A responder follows documented authority.** L1 triages and follows approved runbooks; L2 resolves known issues and approved changes; L3/platform specialists design or perform deeper platform changes. No one should improvise a privileged production change outside their authority.
6. **The incident commander coordinates, not debugs.** Technical responders fix the service while the commander manages priorities, decisions and escalation.

### 3.2 Team topology from the blueprint

The blueprint describes approximately 120 engineers across 14 product squads, a 10-person platform team and a small security team. These figures are planning assumptions, not a staffing commitment.

| Team | Primary ownership | Explicit boundary |
|---|---|---|
| Product squads (14) | Services end-to-end: code, pipeline configuration, service dashboards/alerts, service on-call and service cost | Do not own shared cluster, network or CI platform |
| Platform engineering (10; Compute & Delivery, Data & Network pods) | Terraform modules, EKS, Argo CD, CI platform, observability stack and golden paths | Does not own application code or application alerts |
| Security engineering (blueprint baseline 4) | Policies, detection, reviews, compliance evidence and penetration-test coordination | Does not take over day-to-day service remediation |
| SRE (embedded within platform in blueprint) | Reliability reviews, load tests, game days and incident process | Does not run every service's on-call rotation |
| Data platform | Data lake, pipelines and analytics infrastructure; database/platform ownership as allocated in the service catalogue | Application squads remain accountable for their data usage and service behaviour |

The blueprint’s “you build it, you run it” model is supported by a paved road. Platform engineering should not become a manual ticket queue for every namespace, chart or infrastructure request. Prefer self-service modules, approved templates, policy checks and a service catalogue. Equally, do not build internal tools without a product squad willing to adopt and maintain the workflow.

### 3.3 RACI-style operational accountability

R = performs the work; A = accountable; C = consulted; I = informed. Adapt the table to the real organisation and contract.

| Activity | Product squad | Platform | SRE | Security | Incident commander |
|---|---|---|---|---|---|
| Application incident | A/R | C/R when platform-related | C | C if security/data risk | A for incident coordination |
| EKS/network/Argo CD platform incident | C | A/R | R/C | C | A for coordination |
| SLO definition and review | A/R | C | R/C | C | I |
| Routine service release | A/R | C | C | C as policy requires | I |
| EKS/Terraform shared platform change | C | A/R | C | C | I |
| Security incident | R for affected service | R for affected platform | C | A/R for security response | A for incident coordination |
| Post-mortem action | A for service actions | A for platform actions | Facilitates quality | A for security actions | Ensures actions assigned |
| Patch execution | R for owned service/runtime | A/R for shared platform | C | Defines policy/urgency | I |

There must be exactly one accountable owner for each service and each shared platform component. A team may delegate execution, but not leave accountability ambiguous.

### 3.4 Service catalogue and operational readiness

Start with a version-controlled `catalog-info.yaml` in every service repository. A Backstage instance or lighter developer portal can later index it. The blueprint recommends starting small because a portal itself has operational cost.

Minimum catalogue record:

```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: checkout
  description: Meridian checkout API
  annotations:
    github.com/project-slug: meridian/checkout
    pagerduty.com/service-id: "<PAGERDUTY_SERVICE_ID>"
spec:
  type: service
  lifecycle: production
  owner: group:default/squad-checkout
  system: commerce
  providesApis:
    - checkout-api
```

This is an illustrative Backstage entity; confirm annotation keys and catalogue schema against the chosen portal and plugins. Maintain additional operational metadata (in a standard extension or linked service record): tier, account/cluster/namespace, primary and secondary rotation, SLO, dashboard, runbook, deployment pipeline, GitOps path, data classification, dependencies, vendor dependencies, escalation channel and recovery procedure.

**Production readiness gate:** a service is not accepted into production support until the owner, tier, dashboard, alerts, runbook, rollback, access model, dependency map, data handling, backup/recovery expectations and on-call route are reviewed.

## 4. On-call operations

### 4.1 Rotation design

The Meridian blueprint proposes:

- Each squad operates its own primary/secondary rotation, normally one-week shifts.
- A rotation should have at least six people to be humane; smaller squads pair with a related squad for shared coverage.
- Platform on-call is a separate primary/secondary rotation covering clusters, network, CI and Argo CD, and escalates for Tier 0 incidents.
- Security on-call is a separate rotation (blueprint baseline: four people).
- A new responder shadows one full rotation before carrying the pager independently.
- On-call compensation or time off in lieu is part of the operating agreement.

Do not copy these staffing numbers blindly. Validate coverage hours, local employment rules, time zones, holiday coverage, secondary availability and vendor escalation before go-live. Avoid a rota that depends on one expert or silently turns every engineer into 24/7 support.

### 4.2 Paging and escalation

The blueprint’s example PagerDuty escalation chain is:

| Elapsed unacknowledged time | Escalation |
|---|---|
| 5 minutes | Secondary responder |
| 15 minutes | Squad lead |
| 30 minutes for Tier 0 | Director |

This is an illustrative policy, not a contractual SLA. The production schedule must specify the actual acknowledgement target, escalation delay, notification channels, fallback contacts and what happens when the paging provider is unavailable. A page must include service, environment, severity, symptom, dashboard, runbook and alert fingerprint. Avoid pages that merely report a condition with no actionable response.

### 4.3 On-call health

Blueprint health targets are fewer than two pages per shift and fewer than 25% of pages outside working hours. Treat them as review thresholds, not as reasons to suppress legitimate customer-impacting alerts. Review every out-of-hours page at the weekly operations meeting. Track pages per shift, false-positive rate, repeat pages, acknowledgement time, time to mitigation, after-hours share and rota load by team.

If page load is unhealthy:

1. Remove duplicate alerts and route symptoms to one owning service.
2. Convert non-urgent signals to tickets or dashboard annotations.
3. Fix noisy thresholds using SLO/error-budget context.
4. Add missing runbook steps and automation only after the action is safe and reversible.
5. Rebalance the rota and add staffing or paired coverage when the work cannot be made humane.

### 4.4 Start- and end-of-shift routine

At shift start, read the written handover, open incidents, planned changes, watch items, recent deploys, SLO/error-budget state, cluster health, Argo CD drift, database health, expiring certificates and vendor status. Confirm that the pager and escalation path work.

At shift end, update each ticket and the handover record. Do not rely on a verbal message or assume the next engineer has read a chat thread. The outgoing responder remains responsible for ensuring ownership has been accepted.

## 5. Incident management

### 5.1 Incident, request, change and problem are different records

| Record | Meaning | Meridian example | Completion condition |
|---|---|---|---|
| Incident | Unplanned service interruption or degradation happening now | Checkout error rate exceeds its alert threshold | Service restored and impact recorded |
| Service request | Standard, pre-approved user request | Add a developer to an approved namespace group | Request fulfilled and access audited |
| Change | Planned modification to production | Change Karpenter NodePool limits or upgrade a Helm chart | Change verified, evidence attached |
| Problem | Underlying cause of one or more incidents | A pod restarts every Friday night | Root cause addressed or risk accepted with owner |

Closing an incident does not close the problem. Create or link a problem record when recurrence, systemic risk or an unresolved root cause warrants it.

### 5.2 Severity model

The blueprint defines the following service-oriented severity model:

| Severity | Definition | Response pattern | Update cadence |
|---|---|---|---|
| SEV1 | Checkout, payments or login down for a significant share of users; data or security breach | Page incident commander, platform on-call and affected squads; open war room; notify executives | Every 15 minutes |
| SEV2 | Major feature degraded or Tier 0 SLO burning rapidly | Squad and platform on-call coordinate response | Every 30 minutes |
| SEV3 | Minor impact with workaround | Owning squad handles during business hours | Daily or on material change |

Severity is based on customer/business impact, data integrity and security risk—not the number of alarms or the seniority of the person reporting it. Declare early and downgrade when evidence supports it. A suspected security breach or data exposure should engage the security response process immediately; do not wait for certainty.

### 5.3 Incident roles

For SEV1 and SEV2, assign explicit roles. One person may temporarily hold more than one role in a small incident, but separate them as soon as staffing allows.

- **Incident Commander (IC):** owns coordination, severity, priorities, escalation, decision log and update cadence. Does not become the primary debugger.
- **Operations Lead:** directs technical investigation and mitigation; coordinates service/platform responders.
- **Communications Lead:** prepares internal/customer support updates and status-page messages with approved facts.
- **Scribe:** records timestamps, decisions, actions, evidence and owners.
- **Service/Platform responders:** execute scoped diagnostic and remediation tasks, reporting results to the operations lead.
- **Security lead:** directs security containment and evidence preservation when a security incident is involved.

### 5.4 Standard incident lifecycle

```text
Alert / report
   -> acknowledge and validate impact
   -> declare severity and appoint IC
   -> open incident channel / bridge and ticket
   -> assign operations, communications and scribe roles
   -> mitigate: rollback, fail over, disable flag or shed load
   -> verify customer recovery and data correctness
   -> communicate on schedule
   -> monitor stability and hand over follow-up work
   -> close incident record
   -> create problem record / blameless post-mortem
   -> track corrective actions to completion
```

**Mitigate first, diagnose later.** For example, if a rollout correlates with a checkout failure, stop or abort the rollout and restore the last known-good digest before attempting a lengthy root-cause analysis. If a Region is impaired, follow the approved Phase 12 failover runbook and its authority checks. Never improvise payment database promotion or routing changes outside the recovery procedure.

### 5.5 Incident checklist

1. Acknowledge the page and state that you own triage.
2. Confirm affected service, environment, Region, customer segment and start time.
3. Check recent changes: Argo Rollouts, GitOps commits, Terraform applies, feature flags, dependency/vendor status.
4. Open the incident channel/bridge and create the incident record.
5. Set severity and appoint roles; page the required responders.
6. Capture current dashboards, alert links, traces, logs and relevant deployment identifiers.
7. Choose the lowest-risk mitigation with a clear rollback path.
8. Verify success with customer-facing synthetics and business signals (e.g. checkout completion and payment reconciliation), not only pod health.
9. Send updates at the required cadence, even when there is no material change.
10. Preserve evidence for security/data incidents; follow the security lead’s direction.
11. Record timeline, impact, mitigations, unresolved risk and follow-up owners.
12. Close only when service is stable and ownership of remaining actions is explicit.

### 5.6 Post-mortems and learning

Every SEV1 and SEV2 receives a blameless post-mortem within five working days, per the blueprint. Include:

- concise summary and customer impact duration;
- affected services, Regions, accounts and dependencies;
- customer impact in minutes and orders lost where measurable;
- detection source and time to acknowledge/mitigate/recover;
- timeline of facts and decisions;
- contributing technical and organisational factors (not “human error” as a root cause);
- what went well and what made response harder;
- links to relevant deploys, dashboards, logs and tickets;
- corrective/preventive actions, each with one owner, due date, priority and verification method.

Track actions in Jira or the chosen system. Share learning across squads. A post-mortem is not complete because the document exists; its actions need review and closure. PCI and SOC 2 evidence expectations make documented, tested incident response and retained exercise evidence important; actual control applicability and assessor interpretation must be confirmed with compliance owners.

### 5.7 Incident communications

Use a predictable update structure: current impact, affected services/regions, what is being done, workaround (if any), next update time and customer guidance. State what is known and what is not known. Do not speculate about root cause, expose sensitive security details, or promise a recovery time that has not been validated. Keep one source of truth (incident ticket/status page) and link the channel discussion to it.

## 6. Runbook engineering

### 6.1 What a good runbook contains

A runbook is an executable operational guide for a known condition. It is not a general design document and must not require the reader to guess which account, cluster or command is safe.

Each runbook should include:

1. Title, ID, version, owner, reviewer and last-tested date.
2. Service, tier, environment, account, Region, cluster and namespace scope.
3. Trigger/alert, symptoms, customer impact and severity guidance.
4. Required role/permission and approved access path.
5. Preconditions, safety checks and actions explicitly prohibited.
6. Read-only diagnosis steps with expected observations.
7. Mitigation steps in exact order, including blast radius and confirmation.
8. Rollback/stop conditions and escalation triggers.
9. Recovery validation using service SLI and customer-level checks.
10. Evidence to capture and ticket/post-mortem fields.
11. Related dashboards, logs, traces, deployment and dependency links.
12. Revision history and rehearsal record.

### 6.2 Runbook repository structure

```text
platform-operations/
├── catalog/
│   ├── services.yaml
│   └── ownership.yaml
├── runbooks/
│   ├── incidents/
│   │   ├── sev1-checkout-unavailable.md
│   │   ├── payment-degradation.md
│   │   ├── regional-failover.md
│   │   └── suspected-data-breach.md
│   ├── eks/
│   │   ├── node-not-ready.md
│   │   ├── karpenter-capacity.md
│   │   └── argo-cd-out-of-sync.md
│   ├── data/
│   │   ├── aurora-failover.md
│   │   ├── dynamodb-throttling.md
│   │   └── kafka-consumer-lag.md
│   └── routine/
│       ├── production-access.md
│       ├── release-rollback.md
│       └── patch-window.md
├── change-templates/
│   ├── standard-change.md
│   ├── normal-change.md
│   └── emergency-change.md
├── handover/
│   └── shift-handover-template.md
└── postmortems/
    └── README.md
```

### 6.3 Example runbook: checkout degradation after a release

**Trigger:** checkout error-rate or latency burn-rate alert after a new Argo Rollouts revision.  
**Owner:** Checkout squad; platform on-call joins if ingress, cluster, Argo CD or shared infrastructure is implicated.  
**Safety:** do not change payment data, disable security controls, or manually edit live Kubernetes objects as a routine fix.

**Triage (read-only first):**

```bash
# Confirm the active context before running any command.
kubectl config current-context
kubectl get rollouts -n checkout
kubectl describe rollout checkout -n checkout
kubectl get pods -n checkout -o wide
kubectl get events -n checkout --sort-by=.lastTimestamp | tail -40
```

Confirm the cluster/namespace is the intended production target and that the responder is authorised. Inspect the Argo Rollouts status, recent GitOps revision, pod readiness, events, service dashboards, traces and dependency health. Commands are illustrative and depend on installed CRDs and RBAC.

**Mitigation:**

1. Incident commander confirms the rollback decision with operations lead and service owner.
2. Use the documented Argo Rollouts abort/rollback path and revert the GitOps source to the last known-good immutable image digest. Do not rely on a mutable image tag.
3. Allow GitOps to reconcile the desired state; avoid an untracked manual edit that the controller will overwrite.
4. Verify healthy replicas, readiness, ingress target health, checkout success rate, p95/p99 latency and payment reconciliation.
5. If rollback does not restore service, escalate to the relevant platform/data/vendor owner and follow the next approved runbook.

```bash
# Example status checks after the approved rollback/revert has been applied.
kubectl get rollout checkout -n checkout
kubectl get pods -n checkout
kubectl get endpointslice -n checkout
```

Do not copy a generic `kubectl rollout undo` into a GitOps-managed Argo Rollouts service without checking the controller and source-of-truth behaviour. The desired rollback is a reviewed Git revert or the documented Argo Rollouts rollback procedure.

**Exit criteria:** customer-facing synthetic checkout succeeds, payment/order reconciliation is clean, SLO burn has stopped, and the incident commander agrees that monitoring can return to normal.

### 6.4 Runbook quality controls

- Store runbooks beside the operational code or in a version-controlled operations repository.
- Require owner review for changes to production commands or authority boundaries.
- Test read-only commands and recovery steps in non-production or a controlled game day.
- Mark commands that are destructive, irreversible, or require an incident commander approval.
- Add a `last-tested` date; stale critical runbooks should create a tracked task.
- Link alerts directly to the relevant runbook and service catalogue record.
- After an incident, update the runbook where responders had to discover undocumented steps.

## 7. Change management

### 7.1 Three change classes

The Meridian blueprint uses three classes. Routine GitOps delivery can avoid a heavyweight CAB if approvals, automated checks and progressive delivery provide an auditable record.

| Class | Examples | Required controls |
|---|---|---|
| Standard | Routine service release, configuration change, scaling within approved bounds | Approved PR, CODEOWNERS/review, automated checks, signed immutable artifact, canary/analysis, recorded PR and deployment evidence |
| Normal | New Terraform module, EKS upgrade, database major version, network change, shared IAM or routing change | Change record/design note or ADR, impact and risk review, platform/security approval as applicable, scheduled window, communication, test and rollback plan |
| Emergency | SEV1/SEV2 hotfix, urgent security remediation, approved break-glass action | Incident commander/on-call manager approval, minimum necessary scope, evidence captured, immediate validation and retrospective review within 24 hours |

### 7.2 Required normal change record

Every normal change should record seven things:

1. What is changing and why (business/service outcome).
2. Services, accounts, clusters, Regions and data classes affected.
3. Risk, dependencies, blast radius and customer impact.
4. Exact implementation steps and responsible operator.
5. Post-change validation and success criteria.
6. Rollback/abort plan, including data compatibility and recovery constraints.
7. Scheduled window, approvers, communications and monitoring period.

If the rollback cannot be explained clearly, the change is not ready. Link the ticket to the pull request and include the ticket ID in the PR title or description so the technical and business records cross-reference each other.

### 7.3 GitOps as the technical record

For application delivery, Git is the source of desired state. A pull request provides review, policy checks and a durable change history; Argo CD reconciles the approved Git state; Argo Rollouts controls progressive traffic exposure. Record the resulting image digest, Git commit, rollout analysis and approver. Never treat a direct `kubectl edit` as a normal change in a reconciled environment.

For infrastructure, Terraform plans are reviewed before apply. Separate plan and apply authority, protect state, use the established OIDC roles, and record the plan artifact and apply result. A routine change does not bypass IAM, security or policy checks simply because it is labelled standard.

### 7.4 Change freezes and deployment windows

Blueprint freeze periods:

- The two weeks around Black Friday and Cyber Monday (from the Monday 10 days before through the following Tuesday, as specified by the blueprint).
- The last week of December.
- Any day when a Tier 0 SLO has less than 50% of its error budget remaining.

During a freeze, only fixes and approved security changes ship. The exact calendar dates, time zone, exception authority and meaning of the error-budget threshold must be published before the event. The blueprint prefers production deployments Tuesday through Thursday; use this as a scheduling preference, not an absolute rule.

### 7.5 Post-change verification

A change is not complete at merge. Verify:

- intended resources/configuration are present;
- Argo CD is healthy and synced, or Terraform apply completed as expected;
- rollout analysis and synthetic tests pass;
- SLOs and customer-level business metrics remain healthy;
- no new security, cost or capacity anomaly was introduced;
- rollback remains possible until the observation window expires;
- ticket/PR contains evidence and final status.

Track change failure rate, emergency change rate, rollback rate, failed deployment impact and time to restore. Use the metrics to improve the system, not to punish engineers for reporting risk.

## 8. Patching, upgrades and lifecycle management

### 8.1 Patch ownership and policy

Patching is a continuous operational control, not an occasional maintenance event. Maintain an inventory of components, versions, support dates, owner, severity exposure, patch method, maintenance window and evidence. Security engineering defines vulnerability severity and policy; the owning engineering team executes and verifies remediation.

Prioritise actively exploited vulnerabilities, internet-exposed services, payment/security boundaries and critical runtime issues. Define remediation SLAs by severity with security and compliance owners; the blueprint does not provide a universal vulnerability SLA, so do not invent one here.

### 8.2 Meridian lifecycle cadence

The blueprint’s lifecycle schedule is:

| Component | Cadence | Method / operational notes |
|---|---|---|
| Bottlerocket EKS nodes | Weekly rollout; security fixes within agreed SLA | Karpenter node expiry (`expireAfter: 336h` in blueprint) replaces nodes with current approved AMI; validate disruption budgets, PDBs and capacity |
| Base container images | Weekly rebuild | Scheduled pipeline; application teams consume updated images on next deploy; pin digests and verify scan/signature gates |
| Kubernetes / EKS version | Every 4 months | Roll through dev, staging and production; test add-on and API compatibility first |
| EKS add-ons and Helm charts (Karpenter, Kyverno, ESO, Argo) | Monthly review; quarterly upgrade | Renovate PRs in platform GitOps; stage and verify CRDs, controllers and rollback |
| Aurora minor engine versions | Quarterly | Maintenance window; apply to staging first; validate failover/availability impact |
| Aurora major versions | About every 2 years | Blue/green approach, rehearsed in staging; actual vendor support lifecycle may force earlier action |
| Terraform and providers | Monthly | Renovate PRs; format/validate/plan across environments before controlled apply |
| Application libraries | Continuous | Dependency bot; auto-merge patch updates only where tests, policy and ownership permit |

End-of-life dates are deadlines. Maintain a lifecycle calendar for Kubernetes, EKS add-ons, database engines, runtimes, base images, Terraform providers and third-party components. Plan major upgrades at least a quarter ahead where possible. Extended support may cost more and should not be treated as a substitute for an upgrade plan.

### 8.3 EKS and Bottlerocket patch flow

1. Identify the approved Bottlerocket/EKS-optimised AMI release and review security/advisory notes.
2. Validate Karpenter compatibility, bootstrap configuration, CNI, CSI, kube-proxy, CoreDNS, observability and security agents.
3. Test in a representative non-production cluster, including pod drain, PDB behaviour, node replacement and application startup.
4. Confirm sufficient N+1 capacity across all three AZs and safe Spot interruption handling.
5. Roll a small production cohort, monitor node readiness, pod scheduling, error rate and latency.
6. Continue in controlled batches; stop if SLOs, capacity or workload availability regress.
7. Verify old nodes are removed, new nodes run the approved image and the node inventory is compliant.
8. Record AMI/version, rollout time, exceptions and evidence.

The blueprint's 336-hour node expiry is a target lifecycle setting, not proof that all nodes will be replaced exactly on schedule. Validate the exact Karpenter API version and disruption behaviour before applying it.

### 8.4 Container and dependency patch flow

The Phase 7/8 pipeline should rebuild base images weekly and on critical security advisories. Generate SBOMs, scan dependencies and images, sign the resulting immutable artifact and retain provenance. Application services should deploy the new digest through the normal GitOps release process. Avoid silently mutating an image tag already deployed to production.

### 8.5 Database patching

For Aurora minor updates, verify engine compatibility, parameter groups, extension compatibility, replica health, backup/PITR status, application connection handling and maintenance-window impact. Apply to staging first and rehearse failover behaviour. Major upgrades require a dedicated compatibility and migration plan, rehearsal, rollback/restore decision and business owner approval. Database changes must respect Phase 6 data integrity and Phase 12 recovery requirements.

### 8.6 Terraform and provider patching

Use automated dependency PRs, pin versions, review provider changelogs and run `terraform fmt`, `terraform validate`, policy/security checks and plans in non-production before production. Review destructive/replacement actions explicitly. Do not run `terraform apply` simply because a provider update is available. Preserve remote state and follow Phase 4 state recovery controls.

### 8.7 Patch exception management

An exception must have: affected asset/version, vulnerability or lifecycle reason, compensating controls, business/security risk acceptance by the authorised owner, expiry date, remediation plan and review date. Exceptions are not permanent waivers. Expired exceptions should alert and escalate.

## 9. Operational calendar and recurring reviews

The blueprint's operating rhythm:

| Cadence | Activities |
|---|---|
| Every shift | Read handover; check dashboards, open incidents, planned changes and watch items; verify ownership and escalation |
| Weekly | Ops review of pages, SLO status and cost anomalies; review out-of-hours pages; production releases preferably Tuesday–Thursday |
| Monthly | Restore-test report; cost review; production-role access review; base-image patching; add-on/Helm review; patch and lifecycle exceptions |
| Quarterly | AZ failure drill; Aurora failover test; peak-load test; DR tuning; incident tabletop; platform roadmap review; commitment/access and reliability review |
| Every 4 months | EKS upgrade rolling through dev, staging and production over approximately two weeks |
| Twice yearly | Regional failover game day; Argo CD rebuild/recovery test |
| Annually | Penetration test, PCI assessment and SOC 2 audit window; review third-party/vendor dependencies and operating model |

The schedule must be converted into calendar events with owners, evidence locations and completion criteria. A meeting without decisions/actions is not an operational control.

## 10. AWS Console, CLI and operational evidence

### 10.1 Console navigation

Exact menu labels can change; use the current AWS console and the account/Region specified in the runbook.

- **Systems Manager → Fleet Manager / Patch Manager:** inventory and patch applicable managed nodes. Bottlerocket EKS worker nodes are replaced through the cluster/Karpenter lifecycle rather than treated like ordinary mutable EC2 hosts.
- **EKS → Clusters → cluster → Compute / Add-ons / Updates:** inspect cluster version, node groups and add-on state. Use the approved upgrade plan, not an ad hoc console change.
- **CloudWatch → Alarms / Logs / Dashboards:** inspect alert state and operational evidence.
- **CloudTrail → Event history:** correlate AWS API activity with approved change windows and incident timelines; use the organisation's central audit logging design for longer retention.
- **AWS Health Dashboard:** check service events affecting the account/Region.
- **AWS Backup → Protected resources / Jobs / Backup vaults:** inspect backup job status and evidence; use Phase 12 restore runbooks to validate recovery.

Console access is for authorised operational work and inspection. Terraform/GitOps remains the source of truth for managed resources.

### 10.2 CLI examples

Always verify identity and Region before production commands:

```bash
aws sts get-caller-identity
aws configure get region
aws eks list-clusters --region us-east-1
aws eks describe-cluster \
  --name <CLUSTER_NAME> \
  --region us-east-1 \
  --query 'cluster.{status:status,version:version,endpoint:endpoint}'
```

Inspect node and workload state:

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A --field-selector=status.phase!=Running
kubectl get events -A --sort-by=.lastTimestamp | tail -60
```

Inspect EKS add-on versions (substitute the actual cluster name):

```bash
aws eks list-addons --cluster-name <CLUSTER_NAME> --region us-east-1
aws eks describe-addon \
  --cluster-name <CLUSTER_NAME> \
  --addon-name <ADDON_NAME> \
  --region us-east-1
```

Inspect Systems Manager patch compliance for supported managed instances:

```bash
aws ssm describe-instance-patch-states \
  --instance-ids <INSTANCE_ID> \
  --region us-east-1
```

This SSM example is not the patch mechanism for Bottlerocket EKS nodes in the Meridian design. Use it only for eligible managed instances such as retained build-agent VMs. Do not infer patch compliance for EKS worker nodes from an empty SSM result.

### 10.3 Terraform change verification

```bash
terraform fmt -check -recursive
terraform validate
terraform plan -out=tfplan
terraform show -no-color tfplan
```

Run these in the correct repository directory and workspace/backend context. Review the plan for replacements, deletions, IAM changes, network exposure and data-resource impact. The example does not authorise a local apply; production apply must use the approved CI/OIDC workflow and change record.

## 11. Security, access and audit controls

- Use IAM Identity Center and approved permission sets for human access; do not share credentials.
- Require time-bound elevation for production operations where supported; record requester, approver, purpose, scope and expiry.
- Keep break-glass access separate, protected, monitored and tested; use it only under the approved emergency process.
- Separate requester, reviewer and production applier for high-risk infrastructure changes.
- Restrict production `kubectl` and AWS permissions to the minimum namespaces/resources needed.
- Keep payment operations within the dedicated `prod-payments` account and cluster boundary; do not route general platform responders into payment data access by default.
- Preserve CloudTrail, Git, CI, Argo CD, ticket, approval and incident records according to approved retention policy.
- Redact credentials, payment data, personal data and tokens from logs, screenshots, chat and post-mortems.
- During a suspected security incident, preserve evidence and follow the security incident response plan; avoid destructive cleanup before the security lead approves it.
- Review production access monthly and after role changes, departures or incidents.

## 12. Vendor and dependency operations

The payment processor, tax, shipping, email and identity vendors are part of Meridian's end-to-end availability. Maintain a vendor register with service tier, contract/SLA, status page, escalation contact, support entitlement, data exchanged, failure mode and Meridian fallback/degradation behaviour. Include vendor status in incident triage. Define whether checkout can continue, queue, retry or fail closed when each dependency is unavailable; payment and identity behaviours require explicit security and business approval.

## 13. Monitoring and operational KPIs

Use Phase 11 dashboards and SLOs as the operational source of truth. Suggested monthly review:

| KPI | Why it matters |
|---|---|
| SLO attainment and error-budget burn | Customer reliability and release risk |
| Page count per shift / out-of-hours share | Responder sustainability and alert quality |
| Acknowledgement, mitigation and recovery times | Incident response effectiveness |
| SEV1/SEV2 post-mortem completion within 5 working days | Learning and audit evidence |
| Corrective actions overdue | Whether learning produces durable fixes |
| Change failure and rollback rate | Delivery safety |
| Emergency change count and retrospective completion | Whether emergency path is controlled |
| Patch compliance and overdue exceptions | Exposure and lifecycle risk |
| EKS/AMI/add-on version drift | Platform supportability |
| Runbook coverage and last-tested age | Operational readiness |
| Backup/restore and DR exercise evidence | Recoverability |
| Vendor incidents and dependency availability | Third-party risk |

Pair reliability metrics with cost metrics from Phase 13. Do not incentivise squads to reduce spend or page count by cutting Tier 0 headroom, suppressing alerts or delaying security patches.

## 14. Troubleshooting production operations

| Symptom | Likely cause | First safe checks | Escalation / next step |
|---|---|---|---|
| Page not acknowledged | Broken rota, notification integration, responder unavailable | Check schedule, notification delivery and secondary route | Page secondary/lead; open tooling incident if integration failed |
| Repeated noisy pages | Duplicate alerts, bad thresholds, missing deduplication | Correlate alert fingerprints and SLO burn | Owner updates alert rule; do not silence customer-impacting signal without replacement |
| Incident channel lacks owner | Automation or role assignment failed | Incident ticket, roster and service catalogue | IC appoints roles manually and creates follow-up for automation |
| PR merged but production did not change | Argo CD sync failure, policy denial, wrong GitOps path | Check commit, Argo app health/sync, events and controller logs | Platform on-call; revert or correct source through PR |
| Patch rollout stalls | PDB blocks drain, insufficient capacity, incompatible AMI/add-on | Check node conditions, pending pods, PDBs, Karpenter events | Stop rollout, restore capacity and engage platform owner |
| Emergency change has no audit trail | Process bypass under pressure | Incident timeline, chat, CI and CloudTrail evidence | Record after restoration; retrospective review within 24h per blueprint |
| Handover misses a critical change | No standard template or acceptance | Compare ticket/change calendar with handover | Outgoing shift corrects note; receiving shift explicitly accepts ownership |
| Runbook step fails | Stale command, changed API/RBAC, undocumented prerequisite | Stop before destructive step; capture error and current versions | Escalate to owner, update runbook and rehearse before reuse |
| Repeat incident returns | Problem record/action not owned or ineffective | Search linked incidents and post-mortem actions | Assign accountable owner and due date; validate corrective action |

## 15. Common operational anti-patterns

- **Platform team as a ticket queue:** creates bottlenecks; provide safe self-service and golden paths.
- **No clear service owner:** alerts and incidents bounce between teams; require catalogue ownership before go-live.
- **Everyone is on-call for everything:** creates fatigue and unclear escalation; use service and platform rotations.
- **Incident commander also debugging:** coordination and communication suffer; separate roles.
- **Root-cause analysis before mitigation:** increases customer impact; restore service first when safe.
- **Unreviewed console changes:** create drift and unaudited configuration; use Terraform/GitOps source of truth except documented emergency path.
- **CAB for every routine deploy:** slows delivery without improving control; use standard PR/pipeline evidence for low-risk changes.
- **Emergency path without retrospective:** normalises bypass; review and document within 24 hours.
- **Patch all nodes at once:** risks capacity loss; batch, observe and preserve N+1 capacity.
- **Ignoring lifecycle dates:** leaves unsupported runtimes and engines; maintain an owner-backed lifecycle calendar.
- **Runbooks never rehearsed:** documentation can be syntactically correct but operationally unsafe; rehearse and date every critical runbook.
- **Metrics without action owners:** dashboards become passive reporting; assign action owners and due dates.

## 16. Implementation sequence

1. Confirm service inventory, tier, business owner and technical owner from Phases 0–13.
2. Build/complete the catalogue and map each service to repo, account, cluster, namespace, dashboard, SLO, runbook and on-call schedule.
3. Agree L1/L2/L3 boundaries, primary/secondary rotations, escalation contacts and security escalation.
4. Configure incident ticket/channel/bridge workflow and test paging delivery end to end.
5. Publish SEV definitions, role cards, communication templates and post-mortem process.
6. Write the first critical runbooks: checkout/payment outage, EKS/node capacity, Argo CD/rollout failure, Aurora failover, regional failover, security/data incident and vendor outage.
7. Establish standard/normal/emergency change templates and connect tickets to PRs and deployment evidence.
8. Publish the change-freeze calendar and maintenance windows.
9. Implement patch inventory and lifecycle calendar; test Bottlerocket, base-image, add-on, EKS, Aurora and Terraform patch flows in lower environments.
10. Schedule weekly/monthly/quarterly/annual operations reviews and assign evidence owners.
11. Run a SEV1 tabletop and one technical game day; record gaps and update runbooks.
12. Gate production operations on successful paging, handover, rollback, patch and recovery rehearsals.

## 17. Acceptance criteria

Phase 14 documentation is complete when the operating model and procedures in this chapter are defined. Operational readiness for real production requires separate evidence that:

- Every production service has a named accountable owner, tier, SLO, dashboard, runbook and on-call route.
- Primary/secondary paging and escalation paths have been tested.
- Responders have least-privilege access and a rehearsed break-glass process.
- SEV1/SEV2 roles, incident communications and post-mortem process are understood.
- Critical runbooks have been exercised and have current owners/test dates.
- Standard, normal and emergency change controls are approved and auditable.
- Change freeze dates and maintenance windows are published.
- Patch/lifecycle inventory covers EKS, Bottlerocket, add-ons, base images, databases, Terraform providers and application dependencies.
- A controlled patch rollout has been tested in lower environments and a production canary/batch strategy approved.
- Shift handover has been used successfully across at least one real or simulated rotation.
- Weekly/monthly/quarterly operational reviews have owners and evidence repositories.
- Vendor dependency register and escalation paths exist for critical third parties.

No item above is claimed as implemented merely because its procedure is documented.

## 18. Completion checklist

- [x] Documented Meridian ownership model and team boundaries.
- [x] Documented on-call rotation, escalation and responder health principles.
- [x] Documented SEV1–SEV3 definitions and incident roles/lifecycle.
- [x] Documented blameless post-mortem requirements and action tracking.
- [x] Defined runbook structure, repository layout and example checkout runbook.
- [x] Defined standard, normal and emergency change controls.
- [x] Documented GitOps/Terraform change evidence and freeze periods.
- [x] Documented patch cadence for Bottlerocket, base images, EKS, add-ons, Aurora, Terraform and libraries.
- [x] Documented Console/CLI operational checks and safety notes.
- [x] Documented recurring operations calendar, security controls, vendor ownership and KPIs.
- [x] Documented troubleshooting, anti-patterns, implementation sequence and acceptance criteria.
- [ ] Configure real paging/ticketing/incident automation and validate escalation.
- [ ] Populate and approve the live service catalogue and owner roster.
- [ ] Rehearse critical runbooks and incident tabletop/game day.
- [ ] Validate patch automation and upgrade compatibility in AWS environments.
- [ ] Obtain security, compliance, service-owner and operations approval.

## 19. Knowledge-check questions

1. Why should the product squad own its application on-call even when platform engineering owns EKS?
2. What is the difference between an incident, service request, change and problem record?
3. Why does an incident commander avoid becoming the primary debugger?
4. What customer-level signals should be checked after a checkout rollback?
5. Why is a Git revert usually safer than a direct edit in an Argo CD-managed environment?
6. What seven pieces of information should a normal change record contain?
7. Why should a critical runbook have an owner and last-tested date?
8. Why are Bottlerocket EKS nodes replaced through the node lifecycle rather than patched like ordinary mutable EC2 hosts?
9. What evidence should be retained for a SEV1 post-mortem and emergency change?
10. How can a team reduce alert fatigue without hiding a real SLO failure?

## 20. Practical exercises

### Exercise A – Incident commander tabletop

Simulate a checkout outage after a production canary. Assign IC, operations lead, communications lead and scribe. Produce a 15-minute update, decision log, mitigation plan, customer impact estimate and post-mortem action list. Do not touch a real production system.

### Exercise B – Runbook rehearsal

In staging, simulate an unhealthy rollout. Follow the checkout degradation runbook, abort/rollback through the approved Argo Rollouts/GitOps path, and verify synthetic checkout and payment reconciliation. Record every undocumented step.

### Exercise C – Change record

Prepare a normal change for an EKS add-on upgrade. Include affected clusters/Regions, compatibility evidence, Terraform/GitOps PR, rollout batches, validation, freeze check, rollback and approvers. Review the plan without applying it to production.

### Exercise D – Patch lifecycle review

Create an inventory of EKS version, Bottlerocket AMI, add-ons, base images, Aurora engine, Terraform providers and key libraries. Identify end-of-support dates, owners, next patch window and lower-environment evidence.

### Exercise E – Handover

Write a shift handover with an open SEV2, one watch item, a planned database maintenance window, an expiring certificate and one unresolved uncertainty. Ask another engineer to take over using only the written note.

## 21. Decisions, assumptions and open items

1. **Support contract:** blueprint response times are illustrative; actual SLAs, support hours, acknowledgement targets and contractual escalation need confirmation.
2. **PagerDuty/ticketing integration:** blueprint names PagerDuty and Slack incident automation; exact product entitlements, integration ownership and ticketing system (Jira/JSM/ServiceNow) require implementation decisions.
3. **Team sizing:** 14 squads, 10 platform engineers, four security engineers and embedded SRE are blueprint assumptions; confirm actual staffing and rotation sustainability.
4. **Severity mapping:** confirm exact business impact thresholds, customer percentages, data-risk criteria and security incident integration.
5. **Patch SLAs:** vulnerability remediation deadlines must be approved by security/compliance; no generic deadline is invented in this chapter.
6. **Maintenance windows:** confirm time zone, customer communication, vendor dependencies and freeze dates annually.
7. **Operational evidence retention:** align incident, CloudTrail, deployment, approval and post-mortem retention with legal, PCI and SOC 2 requirements.
8. **Payment boundary:** `prod-payments` remains separately isolated; the exact incident bridge and emergency access path must preserve that boundary.
9. **No live implementation claim:** paging, rotations, runbooks, patch pipelines, service catalogue, tabletop exercises and production approvals have not been performed as part of writing this chapter.

## 22. Phase 14 completion statement

The standalone Production Operations chapter is complete for documentation scope. It establishes the ownership model, on-call and incident response process, runbook standards, change controls, patch lifecycle and recurring operating calendar for Meridian. The next roadmap phase is **Phase 15 – End-to-End Implementation Roadmap**. The official roadmap remains exactly 18 phases, numbered 0 through 17, with Phase 17 as the final phase.

---

## References

- Meridian Production AWS Platform Blueprint: Section 14 (Operating model), Section 19.8 (Patching and lifecycle), Section 26 (operational roles), Section 27 (run-team procedures), Section 29 (L2 daily routine), Section 31 (tickets, severity, change control and handover), and Section 34 (Ansible for retained VMs).
- Project chapters: Phases 2, 4–13, especially IAM, Terraform, EKS, CI/CD, GitOps, Observability, HA/DR and FinOps.
- `README.md`: repository navigation, scope and documentation roadmap.
- `Phase-15-End-to-End-Implementation-Roadmap.md`: the 18-phase sequence and end-to-end delivery gates.
