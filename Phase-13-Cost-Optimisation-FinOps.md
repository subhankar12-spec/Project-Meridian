# Phase 13 – Cost Optimisation (FinOps)

**Project:** Meridian Commerce Platform  
**Primary reference:** *Meridian: Production AWS Platform Blueprint*, sections 13 (pp. 80–83) and 18 (pp. 103–111)  
**Regions:** `us-east-1` primary; `us-west-2` warm standby  
**Status:** Documentation chapter; implementation and savings are not yet verified.

---

## 1. Objectives and expected outcomes

FinOps makes cloud cost a continuously managed engineering and business constraint. The goal is not simply to minimise the AWS bill. It is to understand what each workload costs, assign ownership, forecast spend, remove waste, right-size safely, purchase predictable capacity intelligently and preserve reliability, security, compliance and recovery objectives.

By the end of this phase, the Meridian platform should have a documented operating model for:

- AWS Cost Explorer and Cost and Usage Report (CUR) 2.0 / Data Exports.
- Central cost data in the data-lake account, queried with Athena and presented through Grafana.
- Mandatory resource tags and EKS split cost allocation data.
- Per-account and per-squad budgets, anomaly detection and approval guardrails.
- Showback for product squads and transparent allocation of shared platform spend.
- Compute Savings Plans, Reserved Instances, Graviton and Spot purchasing strategy.
- Karpenter consolidation, pod right-sizing and non-production scheduling.
- Cost KPIs, a 90-day optimisation programme, governance and safe validation.

**Important:** the USD values and savings percentages below are blueprint planning assumptions. They are not a quote, live Cost Explorer result, measured saving or proof that the platform has been deployed.

## 2. Meridian cost baseline

The blueprint targets approximately **USD 450,000 per month** in AWS spend at normal load. It describes this as roughly USD 0.075 per monthly active user and about 0.18% of GMV. The estimate is a planning baseline to be replaced by actual bills after the first quarter of operation.

### 2.1 Monthly service cost model

| Area | Monthly estimate (USD) | Share | Main cost drivers |
|---|---:|---:|---|
| EKS compute | 62,000 | 14% | EC2 Graviton, four production clusters, both Regions, node hours and Spot mix |
| Aurora PostgreSQL | 62,000 | 14% | Writers/readers, I/O-Optimized configuration and Global Database replicas |
| Warm standby Region | 58,000 | 13% | `us-west-2` compute, replicas and replication |
| Observability | 46,000 | 10% | Metrics, logs, traces, retention and query volume |
| Data transfer and NAT | 36,000 | 8% | Inter-AZ traffic, NAT processing and CloudFront origin fetches |
| CloudFront, WAF, Shield Advanced | 24,000 | 5% | Requests, data transfer, edge security and Shield base charge |
| Valkey, OpenSearch, MSK | 31,000 | 7% | Cache, search and streaming capacity |
| S3, DynamoDB, EBS | 14,000 | 3% | Storage, requests, volumes and snapshots |
| Data platform and analytics | 24,000 | 5% | Data lake, Athena, Glue, batch and reporting |
| Non-production | 22,000 | 5% | Dev, staging and performance environments, scaled down outside working hours |
| Security/compliance services | 12,000 | 3% | GuardDuty, Inspector, Config, Security Hub and KMS |
| CI runners, ECR, shared services, Argo CD hubs | 14,000 | 3% | Build capacity, image storage and shared platform services |
| Enterprise Support | 13,000 | 3% | Support pricing model and minimums |
| Contingency/unallocated | 32,000 | 7% | Growth, event peaks and unforeseen spend |
| **Total** | **~450,000** | **100%** | **AWS only** |

Commercial tools such as PagerDuty, GitHub Enterprise, compliance tooling, SAST and identity-provider subscriptions are outside this AWS total. The blueprint estimates those separately at roughly USD 45,000–60,000 per month.

### 2.2 Unit economics

A growing platform can have a rising total bill while becoming more efficient. Meridian therefore measures cost against business output:

| Metric | Blueprint normal-load estimate / target | Interpretation |
|---|---:|---|
| Infrastructure cost per order | About USD 0.10 (USD 450k / 4.5M monthly orders) | Should remain flat or fall as volume scales |
| Infrastructure cost per MAU | About USD 0.075 | Compare quarter over quarter |
| Infrastructure as share of GMV | About 0.18% | Payment fees are separate |
| Cost per 1,000 requests | About USD 0.03 | Compare service efficiency |

These denominators and ratios must be reconciled to actual billing periods, order counts, request definitions and the finance-approved treatment of credits, taxes and support charges before executive reporting.

## 3. FinOps architecture and data flow

```mermaid
flowchart TD
  A[AWS Organization accounts] --> B[Cost allocation tags]
  A --> C[Cost Explorer and CUR 2.0 Data Exports]
  C --> D[Central data-lake account]
  D --> E[S3 cost and usage datasets]
  E --> F[Athena views and queries]
  F --> G[Squad and platform cost dashboards]
  G --> H[Grafana / finance reporting]
  C --> I[AWS Budgets]
  C --> J[Cost Anomaly Detection]
  I --> K[Slack and owner notifications]
  J --> K
  L[Terraform PR] --> M[Infracost estimate]
  M --> N[Cost approval gates]
  N --> O[Reviewed infrastructure change]
```

The cost pipeline is separate from the application telemetry pipeline, although the final dashboards may be integrated into the platform's Grafana experience. CUR 2.0 provides detailed billing and usage data; Athena makes it queryable; dashboards turn it into actionable ownership views. Cost Explorer is useful for interactive investigation and commitment recommendations. Budgets and anomaly detection provide alerting rather than replacing detailed analysis.

### 3.1 Cost Explorer

Use Cost Explorer to:

- Inspect spend by linked account, Region, service, usage type, operation and tag.
- Compare actuals with prior periods and forecast trends.
- Identify the largest absolute and percentage cost movers.
- Inspect EC2 and other eligible compute usage in On-Demand-equivalent terms before commitment decisions.
- Review Savings Plans and Reserved Instance coverage/utilisation recommendations.
- Filter the payments account separately to preserve visibility of its dedicated cost boundary.

Recommended saved views include: monthly spend by account; service spend by account; EKS/EC2 usage by Region; NAT and data transfer by usage type; Aurora by cluster/Region; observability by signal/service; non-production by environment; and untagged spend.

**Console path:** Billing and Cost Management → Cost Explorer. Select a period, granularity and grouping dimension; add filters for linked account, Region, service or tag; save useful reports. Exact console labels may change.

Example CLI discovery (adapt account and date range):

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-11-01,End=2026-12-01 \
  --granularity MONTHLY \
  --metrics UnblendedCost UsageQuantity \
  --group-by Type=DIMENSION,Key=LINKED_ACCOUNT Type=DIMENSION,Key=SERVICE
```

`End` is exclusive. Confirm the selected metric and billing treatment with Finance; `UnblendedCost` is not interchangeable with every net/amortised view.

### 3.2 CUR 2.0 / Data Exports and Athena

The blueprint specifies CUR 2.0 data in the central data-lake account, queried through Athena and displayed in Grafana. Establish a controlled export with:

- A central S3 destination and encryption policy.
- A stable export schema and partition strategy.
- Least-privilege access for the export delivery role, Athena workgroup and dashboard/query role.
- Retention and lifecycle controls consistent with finance, audit and security requirements.
- A documented refresh-latency expectation; billing data is not necessarily real-time.
- Separate treatment for credits, refunds, taxes, support, Savings Plans and RI amortisation.

Illustrative Athena query after creating a table that matches the actual CUR 2.0 schema:

```sql
SELECT
  line_item_usage_account_id AS account_id,
  product_product_name AS service,
  date_trunc('month', line_item_usage_start_date) AS usage_month,
  SUM(line_item_unblended_cost) AS unblended_cost_usd
FROM meridian_cur.cur2
WHERE line_item_usage_start_date >= TIMESTAMP '2026-11-01 00:00:00'
  AND line_item_usage_start_date <  TIMESTAMP '2026-12-01 00:00:00'
GROUP BY 1, 2, 3
ORDER BY unblended_cost_usd DESC;
```

This is a schema-dependent example, not a guaranteed query for every export. Confirm exact column names, types, table projection and cost metric against the generated export before running it. Avoid interpreting unblended line items as the final amortised cost without a finance-approved model.

## 4. Tagging and cost allocation

### 4.1 Mandatory tags

The blueprint's mandatory tags are:

| Tag key | Purpose | Example value |
|---|---|---|
| `env` | Environment | `prod`, `staging`, `dev` |
| `service` | Workload/service identity | `orders`, `catalogue`, `payments` |
| `squad` | Engineering owner | `orders-squad` |
| `tier` | Criticality/service tier | `tier-0`, `tier-1`, `tier-2`, `tier-3` |
| `data-class` | Data sensitivity classification | `restricted`, `confidential`, `internal`, `public` |
| `cost-center` | Finance cost centre | `CC-1042` (illustrative) |

Use a controlled vocabulary, lowercase canonical keys, and explicit ownership. Tag values must not contain secrets, cardholder data or personal information. The blueprint expects SCPs and Terraform policy checks to reject untagged resources. In practice, confirm which AWS resource types support tags and how exceptions for service-created resources are handled; do not assume every AWS resource is taggable at creation.

### 4.2 Enforcement model

1. Define tag keys and allowed values in a centrally versioned policy.
2. Require tags in Terraform module inputs and resource defaults where appropriate.
3. Run policy-as-code checks in pull requests.
4. Apply organization-level guardrails only after testing exception paths and service-linked-role behaviour.
5. Activate supported user-defined cost allocation tags in Billing and Cost Management.
6. Run a daily/weekly untagged-resource report and assign every exception an owner and expiry date.
7. Reconcile tag coverage against the bill, not merely against the Terraform repository.

Example Terraform convention:

```hcl
variable "common_tags" {
  description = "Mandatory Meridian allocation and ownership tags"
  type        = map(string)

  validation {
    condition = alltrue([
      for key in ["env", "service", "squad", "tier", "data-class", "cost-center"] :
      contains(keys(var.common_tags), key)
    ])
    error_message = "All six mandatory Meridian cost tags must be supplied."
  }
}

locals {
  tags = merge(var.common_tags, {
    managed-by = "terraform"
    project    = "meridian"
  })
}
```

This is an input validation pattern; module authors must pass `local.tags` to supported resources and test provider/resource behaviour. Do not allow callers to override mandatory values through an unsafe merge order.

### 4.3 EKS split cost allocation

A shared Kubernetes node may host Pods from multiple squads. Charging the full EC2 instance to the node-owning team would hide the real workload cost. The blueprint calls for split cost allocation data so shared node cost is apportioned to Pods using CPU and memory requests.

Implementation sequence:

1. Enable the relevant EKS split cost allocation data feature in the billing/cost-management configuration for the organisation.
2. Confirm cluster and namespace metadata are available and stable.
3. Standardise Pod labels/namespace ownership with the Phase 9 golden-path Helm chart.
4. Ensure each workload has realistic CPU and memory requests; allocation depends on these declared requests.
5. Ingest the resulting cost allocation data into CUR 2.0 and verify the supported split-cost fields in the actual export schema.
6. Compare allocated node cost with EC2 billed cost; document shared/idle/unallocated portions.
7. Present the cost to the owning squad without pretending that request-based allocation is a perfect measure of actual CPU consumption.

Requests are a cost-allocation basis, not a metering substitute. Poor requests distort both Kubernetes scheduling and cost attribution.

### 4.4 Showback, chargeback and shared costs

Start with **showback**: each squad sees its monthly cost on a dashboard and reviews it during its squad review. The blueprint does not require internal billing initially. Chargeback should be considered only if company culture and Finance processes support it, because it adds reconciliation and governance overhead.

Shared costs—networking, observability, shared CI/CD, platform services and the warm standby Region—must be allocated by a transparent, documented usage share. Possible allocation drivers include request volume, measured data volume, active workloads, node requests or a fixed platform allocation. Select a driver per cost pool, explain it, and disclose any residual unallocated spend. Never allocate shared costs twice.

## 5. Budgets, anomaly detection and change guardrails

### 5.1 AWS Budgets

The blueprint specifies budgets per AWS account and per squad, alerting at **80% and 100% of forecast** to Slack and the squad lead. Create budgets for:

- Each linked account, including production, payments, shared services, data and non-production.
- Squad/service cost dimensions where the selected cost allocation data supports them.
- The whole AWS organisation against the monthly forecast.
- Separate event/Black Friday incremental spend where Finance wants an approved event envelope.

Budget notifications are early-warning signals; they do not automatically stop all spending. Configure actual and forecast thresholds deliberately, select the correct cost metric, and test SNS/Chatbot or the chosen notification path. The blueprint's sandbox guardrail is a **USD 300 monthly cap** enforced through an automated budget action that applies a deny policy. Treat that action as a carefully scoped safety control: test which actions it blocks, preserve recovery/admin access and ensure it cannot interrupt production or required security services.

### 5.2 Cost Anomaly Detection

The blueprint specifies a minimum impact threshold of **USD 500 per day**. Configure monitors and subscriptions around the relevant linked accounts/services and route notifications to the FinOps owner and affected squad. Investigate anomalies such as:

- NAT Gateway processing spikes or unexpected cross-AZ transfer.
- A forgotten non-production cluster or oversized node pool.
- A retry loop causing request, log or data-transfer growth.
- Unexpected OpenSearch, MSK, Aurora or CloudWatch usage.
- Egress or replication spikes during a regional event.

Anomaly detection is not a replacement for budgets or daily cost review. It detects unusual spend patterns; it does not establish whether the spend is justified by a legitimate traffic increase.

### 5.3 Infracost in Terraform pull requests

The blueprint requires Infracost in every Terraform PR so reviewers see the estimated monthly cost change before merge. Its approval thresholds are:

- Above **USD 2,000/month** incremental cost: platform approver required.
- Above **USD 10,000/month** incremental cost: tech lead approval required.

Include the estimate and assumptions in the PR. Treat estimates as directional, especially for traffic-dependent services, data transfer, autoscaling, commitments and shared resources. Do not use a PR estimate as a substitute for actual bill review.

Suggested pipeline stages:

```text
terraform fmt / validate
        ↓
security and policy checks
        ↓
terraform plan (no apply)
        ↓
infracost breakdown and diff
        ↓
approval threshold evaluation
        ↓
review / merge / controlled apply
```

## 6. Compute optimisation: Graviton, right-sizing, Spot and Karpenter

The blueprint's optimisation order matters: **remove waste first, right-size second, purchase commitments third, and only then consider more expensive architectural changes.** Buying commitments before removing waste locks in unnecessary spend.

### 6.1 Graviton / ARM64

Meridian's EKS platform already targets Graviton/ARM64. The blueprint estimates over 90% of nodes on Graviton where workloads support it and about 20% better price-performance. Validate application images, language runtimes, native libraries, observability agents and build runners for `arm64`. The Phase 7/8 multi-architecture build and ECR digest workflow must publish and test the correct platform manifest.

Do not force ARM64 where a dependency is unsupported or where measured performance/cost is worse. Track exceptions with owners and revisit them as dependencies change.

### 6.2 Pod right-sizing with VPA recommendations

The blueprint observes that developer requests can be two to three times actual need. It recommends Vertical Pod Autoscaler (VPA) in recommendation-only mode and a monthly report per squad.

Example (illustrative; check VPA API/version compatibility with the installed cluster):

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: orders
  namespace: orders
spec:
  targetRef:
    apiVersion: argoproj.io/v1alpha1
    kind: Rollout
    name: orders
  updatePolicy:
    updateMode: "Off" # recommendation only; does not evict/restart Pods
  resourcePolicy:
    containerPolicies:
      - containerName: app
        minAllowed:
          cpu: 250m
          memory: 512Mi
```

Review recommendation history over representative peak and off-peak periods. The blueprint's starting guidance is requests around p90 usage plus 20% headroom. Memory is not compressible: set memory limit equal to memory request for the stated pattern. For most services, avoid restrictive CPU limits that cause throttling; confirm this against service behaviour and platform policy.

Apply changes to a few services per week, not the whole fleet at once. Watch CPU throttling, OOM kills, restarts, p95/p99 latency, error rate, queue lag and SLO burn. Roll back the resource change if customer-facing indicators regress.

### 6.3 Spot capacity

The blueprint targets roughly 30% of node hours on Spot (Tier 1–3 pools), with 30–50% as the monthly KPI range. Spot is suitable for stateless, replicated, restart-tolerant services, queue consumers, CI runners, load tests and batch jobs.

Do not place Tier 0, databases or local-state workloads on Spot. For eligible workloads:

- Diversify across at least ten instance types/families where workload compatibility permits.
- Keep all three AZs eligible.
- Use interruption handling and graceful shutdown.
- Configure PDBs and enough replicas/headroom to survive node interruption.
- Ensure consumers are idempotent and can resume safely.
- Retain On-Demand capacity for the baseline and critical workloads.

### 6.4 Karpenter NodePool and consolidation

Karpenter helps select capacity based on Pod requirements and consolidate workloads onto fewer nodes. The blueprint recommends `WhenEmptyOrUnderutilized`, a short consolidation delay, disruption budgets, ARM64 instance-family diversity and a no-voluntary-disruption window during the evening peak.

Illustrative NodePool excerpt based on the blueprint's design intent (validate against the pinned Karpenter CRD version; the full `EC2NodeClass`, interruption queue, subnet/security-group selectors and IAM are intentionally omitted):

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: [spot, on-demand]
        - key: kubernetes.io/arch
          operator: In
          values: [arm64]
        - key: karpenter.k8s.aws/instance-family
          operator: In
          values: [c7g, m7g, c6g, m6g, r7g]
        - key: karpenter.k8s.aws/instance-size
          operator: NotIn
          values: [nano, micro, small]
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 5m
    budgets:
      - nodes: "10%"
      - nodes: "0"
        schedule: "0 22 * * *"
        duration: 5h
```

The example is not a complete deployable resource. Karpenter API versions and disruption-budget syntax evolve; validate the manifest against the exact installed Karpenter release before applying. The `10%` budget limits voluntary disruption at a time; the scheduled zero budget is intended to protect the evening peak. Confirm timezone interpretation for schedules and align it to the business peak in the blueprint (Eastern Time), rather than assuming cluster-local time.

Karpenter consolidation typically removes about 5–10% of nodes after right-sizing in the blueprint's estimate. It must never be tuned solely to minimise node count. Protect:

- Tier 0 and payments capacity, PDBs and AZ N+1 headroom.
- Pod topology spread and anti-affinity.
- System DaemonSet overhead and subnet IP availability.
- Startup latency, image pull and warm-up behaviour.
- Node disruption during peak, deployment and DR events.

### 6.5 Non-production scheduling

The blueprint targets dev/staging scale-down outside working hours, with about 60% compute reduction in those environments. Use KEDA cron triggers or an approved scheduler to scale Tier 2/3 workloads to minimum between approximately 01:00 and 05:00 Eastern, where safe. Never apply this schedule to Tier 0 or payment-critical workloads. Keep performance-test capacity available when a scheduled test is approved.

## 7. Savings Plans and Reserved Instances

Commitments reduce unit price in exchange for a usage/term commitment. They introduce utilisation risk: unused commitment still costs money. Meridian therefore buys against stable baseline usage, not event peaks.

### 7.1 Blueprint purchasing targets

| Lever | Applies to | Coverage target | Blueprint saving estimate |
|---|---|---:|---:|
| Compute Savings Plans | Baseline EKS and Fargate usage | About 65% of steady compute | 25–35% on covered portion |
| Reserved Instances | Aurora, ElastiCache, OpenSearch | 70% of steady database usage | 30–40% |
| Spot | Tier 1–3 stateless, CI, batch, performance tests | About 30% of node hours | 60–70% |
| Graviton | ARM64-compatible compute | Over 90% of nodes | About 20% price-performance |
| S3 Intelligent-Tiering/lifecycle | Logs, backups, data lake | All eligible buckets | 30–60% on cold data |

Savings vary by service, Region, term, payment option, instance family and actual utilisation. Recheck current AWS pricing and eligibility before purchase.

### 7.2 Sizing a Compute Savings Plan

The blueprint's method:

1. Export 90 days of hourly On-Demand-equivalent compute spend from Cost Explorer or CUR.
2. Find the minimum steady baseline over each week, rather than using a peak or simple average.
3. Subtract usage expected to move to Spot or be covered by database-specific reservations.
4. Commit to about 80% of the remaining floor as an initial conservative layer.
5. Review coverage and utilisation monthly; add further commitment only after the workload stabilises.

Blueprint example: a weekly floor of USD 75/hour, less USD 18/hour expected to become Spot, leaves USD 57/hour. About 80% of that is USD 46/hour (roughly USD 33,000/month), with the blueprint's illustrative one-year/no-upfront estimate of around 25% saving. This is an example, not a recommendation to purchase that amount for a real account.

The blueprint's section 13 target is about 65% steady compute coverage; section 18 uses a 65% compute Savings Plan step in its illustrative compute waterfall. Treat these as planning targets, reconcile them with actual hourly eligible spend, and do not confuse coverage with utilisation.

Avoid three-year terms except for highly stable components. Revisit quarterly as Graviton generations, instance families, service architecture and workload baselines change.

### 7.3 Commitment governance

- Name a commitment owner in Platform/FinOps and a Finance approver.
- Record term, payment option, hourly commitment, scope, start/end date and break-even assumptions.
- Model production and non-production separately where appropriate.
- Exclude expected Spot migration from the On-Demand commitment baseline.
- Monitor coverage and utilisation separately.
- Alert before renewal/expiry and review every quarter.
- Do not buy commitments to improve a dashboard metric if actual utilisation is weak.

## 8. Other high-value optimisation levers

### 8.1 Data transfer and NAT

The blueprint identifies NAT, cross-AZ and inter-Region transfer as quiet but material cost drivers. Its approximate rates are planning examples only; check current regional pricing before modelling.

- Add S3 and DynamoDB gateway endpoints where applicable; these avoid routing those service flows through NAT.
- Add interface endpoints (for example ECR, STS, CloudWatch Logs, SSM and Secrets Manager) only when measured traffic justifies per-AZ endpoint charges.
- Use ECR pull-through caching and smaller images to reduce image-pull bytes and startup time.
- Use topology-aware routing and zone-aware Kafka consumers where safe to reduce unnecessary cross-AZ traffic.
- Cache static assets and cacheable responses through CloudFront; measure hit ratio and origin fetches.
- Compress responses and use modern image formats.
- Keep large exports and data-lake jobs in one Region when business and resilience requirements allow.

Investigate NAT cost using VPC Flow Logs queried in Athena. Identify top destinations by bytes, then distinguish required internet egress from traffic that should use an endpoint or internal path. Do not create endpoints indiscriminately: interface endpoints have hourly and data processing costs.

### 8.2 Observability

Phase 11's observability design has a blueprint estimate of USD 46,000/month. Optimise with the telemetry owners:

- Filter logs at source and avoid duplicate ingestion.
- Apply retention tiers; move infrequently searched data to S3 where the security and investigation requirements permit.
- Control metric cardinality and remove unused series.
- Sample traces based on service value and error/latency conditions rather than retaining every trace indefinitely.
- Monitor ingestion volume, query volume, retention and per-service cost.

Do not cut security logs, audit evidence, PCI-relevant telemetry or incident-response data retention to meet a generic percentage target.

### 8.3 Storage and databases

- Prefer gp3 for eligible EBS volumes after performance validation; identify gp2 volumes for migration.
- Delete unattached volumes and stale snapshots only after owner and backup-retention checks.
- Apply S3 lifecycle policies to eligible logs, backups and data-lake objects; use Intelligent-Tiering where access patterns justify it.
- Move rarely searched OpenSearch data to S3/Athena if query and retention needs allow.
- Review Aurora instance sizing, storage mode and Reserved Instance coverage using measured CPU, memory, I/O, connections, replica lag and failover headroom.
- Review DynamoDB capacity, hot keys, request patterns and table/index utilisation.
- Review Valkey memory utilisation, eviction behaviour, hit ratio and replication requirements.
- Review MSK broker, storage and partition utilisation without compromising throughput or durability.

### 8.4 Warm standby cost

The Phase 12 chapter records the blueprint's warm-standby planning estimate at roughly USD 55,000–70,000/month; the Phase 13 cost model allocates USD 58,000/month. Review the standby Region annually and classify services by recovery tier. The blueprint discusses keeping Tier 0 warm, rebuilding Tier 2/3 from Git, or moving toward pilot light. It estimates that moving from warm standby to pilot light could save about USD 35,000/month but raise RTO to about two hours.

This is a business resilience decision, not a routine cost toggle. Any reduction requires business approval, revised RTO/RPO, recovery-capacity modelling, a tested runbook and a successful DR exercise. Never remove Tier 0 headroom, AZ N+1 capacity, protected backups, cross-Region copies or restore tests as a cost-saving shortcut.

## 9. The compute cost waterfall

The blueprint illustrates the following sequential reduction from a naive x86 On-Demand compute design. Values are illustrative and not additive across unrelated workloads:

| Step | Action | Monthly EKS compute estimate after step | Approximate saving at step |
|---:|---|---:|---:|
| 0 | x86 On-Demand baseline with guessed requests | USD 135,000 | — |
| 1 | Move eligible workloads to Graviton | USD 108,000 | ~20% |
| 2 | Right-size Pod requests using VPA data | USD 86,000 | ~20% |
| 3 | Spot for eligible Tier 1–3 stateless services | USD 76,000 | ~12% |
| 4 | Compute Savings Plan on steady eligible usage | USD 64,000 | ~16% |
| 5 | Karpenter consolidation and night scale-down | USD 62,000 | ~3% |

The table demonstrates order of operations. Real effects depend on workload compatibility, instance mix, hourly usage, capacity availability, commitments, traffic and regional prices. Validate each stage against a measured baseline and preserve rollback capability.

## 10. Governance, ownership and review cadence

| Role | Responsibility |
|---|---|
| Product squads | Own service efficiency, resource requests, workload tags, cost per order/request, and remediation actions |
| Platform engineering | Own shared cost tooling, EKS/Karpenter, Terraform guardrails, allocation methodology and platform-level optimisation |
| Finance | Own budget baselines, accounting treatment, cost-centre mapping and commitment approval |
| Security/compliance | Review any change affecting protected telemetry, payment isolation, data retention or audit evidence |
| Tech lead / engineering leadership | Approve material spend changes and quarterly priorities |

Cadence:

- Daily/weekly: review anomalies, budget notifications, untagged resources and large cost changes.
- Monthly: squad showback, cost KPIs, commitment coverage/utilisation, top cost movers and action owners.
- Quarterly: leadership review of top ten movers, savings delivered, forecast to year end, commitments and architectural risks.
- Annually: warm-standby design review and cost/resilience trade-off approval.

Every optimisation item should have a baseline, expected saving, risk, owner, due date, validation metric and rollback plan. Savings are recorded only after the actual bill or a finance-approved measurement confirms them.

## 11. 90-day FinOps programme

| Period | Focus | Work | Expected output (blueprint target) |
|---|---|---|---|
| Days 1–14 | Visibility | Enforce tags; enable EKS split cost allocation; make CUR queryable in Athena; publish squad dashboards; configure budgets and anomaly detection | Every dollar attributable as far as supported; top 20 line items identified |
| Days 15–30 | Waste | Remove orphaned resources; review idle resources and log retention; gp2-to-gp3 candidates; schedule non-prod; add justified endpoints | Blueprint estimates easy 5–8% opportunity; must be measured |
| Days 31–60 | Right-size | VPA recommendations; database sizing review; safe Spot expansion for Tier 1–3; Karpenter consolidation | Blueprint estimates another 10–15% opportunity; must be measured |
| Days 61–75 | Commit | Size Savings Plans and Reserved Instances to the stable floor | Blueprint targets 20–30% savings on committed usage, not total bill |
| Days 76–90 | Architecture review | Cache hit ratios; cross-AZ traffic; observability sources; standby Region; top five services by cost/request | Prioritised savings/risk backlog |
| Ongoing | Operate | Monthly review and quarterly commitment top-ups | Flat or falling cost per order |

The blueprint also estimates a 15–25% first-year savings opportunity from the combined levers, without harming reliability. Savings interact and are not simply additive. The 90-day programme should be treated as a backlog and measurement framework, not a guaranteed outcome.

## 12. Cost KPIs

| KPI | Blueprint target | Review / action |
|---|---:|---|
| Infrastructure cost per order | Flat or falling quarter over quarter | Compare same business definition and volume period |
| Cost per 1,000 requests | Flat or falling | Attribute by service and request class |
| Savings Plan / RI coverage of steady usage | 65–80% | Increase only when baseline stability supports it |
| Savings Plan / RI utilisation | Above 95% | Investigate unused commitment immediately |
| Spot share of Tier 1–3 node hours | 30–50% | Pair with interruption and SLO indicators |
| Pod requests versus actual usage | Within 1.5× p90 usage | Review per squad; preserve headroom |
| Tag coverage on cost | Above 98% | Report by account and resource type |
| Untagged/orphaned spend | Under 1% of bill | Assign owners and expiry dates |
| Observability as share of infrastructure | 8–12% | Validate denominator and required telemetry |
| Cost anomalies resolved | 100% within 3 days | Record cause, owner and preventive action |

Targets are blueprint benchmarks. Baseline them after billing data is available; do not report an unmeasured target as an achieved KPI.

## 13. AWS Console and CLI operations

### 13.1 Console checklist

1. **Billing and Cost Management → Cost Explorer:** inspect monthly cost by account, service, Region and activated cost allocation tag.
2. **Billing and Cost Management → Data Exports:** configure CUR 2.0 export to the central S3 data-lake destination; validate delivery and schema.
3. **Athena:** create/validate the table and workgroup, apply query limits and encryption, then run approved cost queries.
4. **Billing and Cost Management → Cost allocation tags:** activate the six user-defined tags after confirming they appear on supported resources.
5. **Billing and Cost Management → Budgets:** configure account/squad budgets and 80%/100% forecast notifications.
6. **Cost Anomaly Detection:** configure monitors, the USD 500/day blueprint threshold and notification subscriptions.
7. **Savings Plans / Reserved Instances:** inspect recommendations, coverage and utilisation; do not purchase until the baseline review is complete.
8. **EKS cost allocation:** enable split cost allocation data as supported by the account/billing configuration; verify CUR output before relying on squad attribution.

Console paths and service labels may change. Validate the current UI and account permissions at implementation time.

### 13.2 Useful CLI checks

List Cost Explorer dimensions available for a time window:

```bash
aws ce get-dimension-values \
  --time-period Start=2026-11-01,End=2026-12-01 \
  --dimension SERVICE
```

Get monthly spend grouped by service:

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-11-01,End=2026-12-01 \
  --granularity MONTHLY \
  --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE
```

List budgets for a payer/management account or linked account as authorised:

```bash
aws budgets describe-budgets --account-id <ACCOUNT_ID>
```

Inspect anomaly monitors:

```bash
aws ce get-anomaly-monitors
```

These examples require the Cost Explorer/Budgets permissions and correct payer/management-account context. Cost Explorer API access and billing permissions are separate from ordinary workload permissions. Use IAM Identity Center or approved roles; never embed long-lived access keys.

## 14. Terraform and repository integration

Keep FinOps policy alongside the existing `infra-live` and shared module conventions. A possible structure:

```text
infra-live/
  00-org-governance/
    cost-allocation-tags/
    budget-guardrails/
  10-shared-services/
    cost-data-export/
    athena-cost-views/
    notifications/
  20-accounts/
    <account>/budgets/
  30-eks/
    cost-allocation/
    karpenter/
  policies/
    mandatory-tags/
    cost-approval/
```

Use the established Terraform remote state, OIDC plan/apply roles and PR approvals from Phase 4. Avoid a second, competing Terraform state for resources already owned by another layer. Exact AWS provider resources and schemas must be selected and pinned to the project's provider version before implementation.

Terraform/CI controls should:

- Require all six mandatory tags on supported resources.
- Run policy checks before plan/apply.
- Publish Infracost breakdown/diff on every relevant PR.
- Enforce the USD 2,000 and USD 10,000 approval thresholds.
- Prevent unauthorised changes to budgets, cost exports, anomaly subscriptions and commitment guardrails.
- Detect drift and alert the FinOps owner.

For Karpenter, use the existing Phase 5 ownership boundary and GitOps/Argo CD delivery model. NodePool changes must be reviewed as production capacity changes, not applied as an ad hoc cost script.

## 15. Security, resilience and compliance constraints

FinOps changes must preserve the earlier architecture:

- Keep the dedicated `prod-payments` account and payments cluster boundary.
- Do not expose payment or personal data through tags, Athena query results, dashboards or cost reports.
- Keep CUR S3 objects encrypted and access controlled; use least-privilege Athena workgroups and query-result locations.
- Preserve CloudTrail, security detection, audit logging and required PCI/SOC 2 evidence.
- Keep backups, cross-Region copies, Vault Lock, Object Lock and restore tests.
- Preserve Tier 0 N+1 capacity and the three-AZ resilience model.
- Do not let a sandbox budget action affect production accounts or shared recovery access.
- Protect billing and commitment-purchase permissions with separate approval roles.
- Retain a clear audit trail for tag-policy exceptions, budget changes, commitment purchases and cost allocation methodology.

Cost reports should expose only the dimensions needed by squad owners. Finance and security should approve access to account-level and payment-related cost data.

## 16. Monitoring and troubleshooting

| Symptom | Investigation | Corrective action / caution |
|---|---|---|
| Squad spend appears as unallocated | Check tag activation, resource tag coverage, CUR refresh and EKS split allocation fields | Fix source labels/tags; do not fabricate allocation percentages |
| CUR export is missing or delayed | Check Data Export status, destination bucket policy, delivery role, KMS and S3 notifications | Restore delivery permissions; validate schema and arrival time |
| Athena query scans too much data | Check partitions, date predicates, file format and workgroup settings | Use partition pruning/column selection; control query output and encryption |
| Cost Explorer differs from finance report | Compare time window, metric, credits, refunds, taxes, support and amortisation basis | Agree one reporting definition with Finance |
| NAT bill spikes | Query VPC Flow Logs by NAT ENI/destination; inspect ECR pulls and external API traffic | Add justified endpoints/cache or fix routing; confirm no required egress is blocked |
| Karpenter creates too many nodes | Inspect unschedulable Pods, requests, topology, PDBs, daemon overhead, instance constraints and consolidation events | Fix requests/constraints; tune disruption safely; do not remove required headroom |
| Karpenter consolidation causes latency | Correlate node termination with rollout, Pod rescheduling, cold starts and SLO burn | Tighten disruption budgets/windows, improve replicas and graceful shutdown |
| Spot interruptions affect service | Inspect interruption queue handling, PDB, replica count and capacity diversity | Keep Tier 0 off Spot; increase diversified On-Demand floor where required |
| Savings Plan utilisation falls | Compare commitment with current eligible baseline, Spot migration and service changes | Stop adding commitments; review future purchase layers and ownership |
| Budget action denies needed work | Identify budget scope, action role, policy and account boundary | Use approved recovery path; narrow the policy; never broadly remove production guardrails |
| Observability cost rises | Break down ingest, retention, cardinality, trace sampling and query costs | Reduce waste at source while preserving audit and incident data |

## 17. Common mistakes and anti-patterns

1. Buying Savings Plans before right-sizing, thereby committing to waste.
2. Committing to peak or Black Friday usage instead of the stable baseline.
3. Optimising small line items while ignoring the largest spend drivers.
4. Rewarding squads for lower cost without pairing the metric with SLO/reliability measures.
5. Using three-year commitments while the architecture is still changing.
6. Using Spot for Tier 0, stateful or slow-starting workloads without safe redundancy.
7. Removing staging/performance environments and turning production into the test environment.
8. Turning off backups, cross-Region replication, security detection or audit logging to hit a target.
9. Enabling interface endpoints without checking traffic volume and endpoint cost.
10. Treating tag presence as proof of correct allocation; values and ownership must also be valid.
11. Treating request-based EKS split allocation as exact CPU consumption.
12. Treating a budget alert as an automatic hard cap for every account.
13. Counting estimated savings before actual billing confirms them.
14. Leaving savings actions without a named owner, due date and validation method.

## 18. Acceptance criteria and completion checklist

### Documentation acceptance

- [x] FinOps architecture and cost-data flow documented.
- [x] Meridian's USD 450k/month cost model and unit economics documented as estimates.
- [x] Cost Explorer, CUR 2.0, Athena and Grafana model documented.
- [x] Six mandatory tags and policy enforcement model documented.
- [x] EKS split cost allocation and showback model documented.
- [x] Budgets, anomaly detection and Infracost approval thresholds documented.
- [x] Savings Plans, Reserved Instances, Spot and Graviton strategy documented.
- [x] VPA recommendation workflow and Karpenter consolidation documented.
- [x] Cost KPIs, 90-day programme, security constraints and troubleshooting documented.

### Implementation acceptance (not yet verified)

- [ ] CUR 2.0 export delivers to the central data-lake account and is queryable in Athena.
- [ ] Finance-approved cost definitions and unit-economics denominators are documented.
- [ ] Mandatory tags are enforced for supported resources and exceptions are owned.
- [ ] Cost allocation tag activation and EKS split cost data are verified in actual billing data.
- [ ] Every production resource is attributed to a squad or an explicitly disclosed shared pool.
- [ ] Squad showback dashboards reconcile to the approved bill model.
- [ ] Budgets alert at 80% and 100% forecast in a test account.
- [ ] Cost Anomaly Detection routes the USD 500/day threshold to the right owners.
- [ ] Sandbox budget action is tested without affecting production or recovery roles.
- [ ] Infracost runs on Terraform PRs and approval thresholds are enforced.
- [ ] VPA recommendations have been reviewed with representative workload data.
- [ ] Karpenter consolidation and disruption windows have passed staging tests and production change approval.
- [ ] Spot interruption handling, PDBs and multi-AZ capacity have been tested.
- [ ] Savings Plan/RI purchases are supported by 90 days of usage data and Finance approval.
- [ ] Cost KPIs and savings are confirmed from actual billing data.
- [ ] No optimisation has weakened Tier 0 capacity, payment isolation, security logging, backups or DR.

## 19. Practical exercises

1. Use a sample Cost Explorer export to identify the five largest service cost changes month over month. Explain whether each is traffic growth, unit-cost regression or one-off activity.
2. Design a mandatory-tag policy for all six keys. Include an exception process for unsupported AWS resources.
3. Build an Athena query that reports monthly spend by account and service. Adapt the schema to the real CUR 2.0 export and validate totals with Finance.
4. Calculate showback for two squads, including a transparent share of shared networking and observability costs.
5. Create a test budget and demonstrate 80%/100% alert delivery without applying a production deny policy.
6. Review 90 days of hourly compute usage and calculate a conservative Savings Plan commitment after subtracting expected Spot usage.
7. Use VPA recommendations to propose new requests for one stateless service. Document p90 usage, headroom, SLO checks and rollback.
8. Review a Karpenter NodePool for Spot diversity, AZ coverage, disruption budgets and evening peak protection.
9. Investigate a simulated NAT cost spike using Flow Logs and recommend a measured endpoint or routing change.
10. Write a one-page FinOps review containing baseline, expected savings, risk, owner, due date and proof of realised saving.

## 20. Knowledge-check questions

1. Why is total monthly spend insufficient without cost per order and cost per request?
2. What is the difference between Cost Explorer and CUR 2.0/Athena?
3. Why does Meridian use showback before considering chargeback?
4. What are the six mandatory tags, and how are exceptions handled?
5. Why does EKS split cost allocation depend on realistic Pod requests?
6. What is the difference between Savings Plan coverage and utilisation?
7. Why should a Savings Plan be sized from a stable floor rather than peak spend?
8. Which workloads are appropriate for Spot, and which must remain on reliable On-Demand capacity?
9. How does Karpenter consolidation reduce node waste, and what prevents unsafe disruption?
10. Why should cost optimisation be paired with SLOs and capacity headroom?
11. What costs and risks are introduced by interface VPC endpoints?
12. Why must the warm standby Region be reviewed as a business resilience decision?
13. What evidence is required before claiming a saving has been realised?
14. Which spend categories must never be cut merely to meet a budget target?

## 21. Decisions, assumptions and unresolved items

| ID | Decision / assumption | Current direction | Required validation |
|---|---|---|---|
| FIN-01 | AWS monthly baseline | About USD 450k including USD 32k contingency | Replace with first-quarter actual bills |
| FIN-02 | Commercial tooling | USD 45k–60k/month outside AWS | Finance validates separate budget |
| FIN-03 | Cost source of truth | CUR 2.0 in central data-lake account; Athena and Grafana | Export schema, delivery, permissions and reconciliation |
| FIN-04 | Tag schema | `env`, `service`, `squad`, `tier`, `data-class`, `cost-center` | Confirm taggable resources and approved vocabularies |
| FIN-05 | EKS allocation | Split cost allocation based on CPU/memory requests | Enable feature and verify actual billing fields |
| FIN-06 | Showback | Monthly squad dashboards; no chargeback initially | Squad and Finance sign-off on shared allocation rules |
| FIN-07 | Budgets | Per account/squad at 80% and 100% forecast | Test notifications and scope |
| FIN-08 | Anomaly detection | USD 500/day minimum impact | Validate monitor granularity and alert routing |
| FIN-09 | Infracost approvals | >USD 2k/month platform approver; >USD 10k/month tech lead | Implement CI and exception process |
| FIN-10 | Sandbox cap | USD 300/month with deny action | Test safe policy scope and break-glass access |
| FIN-11 | Compute commitments | About 65% steady compute target | Recalculate from 90 days of hourly usage |
| FIN-12 | Database commitments | 70% steady database target | Confirm workload and engine eligibility |
| FIN-13 | Spot | About 30% of eligible node hours | Validate interruption safety and SLOs |
| FIN-14 | Graviton | Over 90% of nodes where compatible | Validate ARM64 coverage and performance |
| FIN-15 | Warm standby | USD 58k/month in cost model | Reconcile with Phase 12 recovery requirements and measured usage |

## 22. Phase 13 handover

Phase 13 consumes:

- Phase 1 account hierarchy, SCPs, account ownership and governance.
- Phase 3 network design and VPC Flow Logs for NAT/cross-AZ investigation.
- Phase 4 Terraform, remote state, OIDC and PR guardrails.
- Phase 5 EKS, Graviton, Karpenter and cluster fleet.
- Phase 6 Aurora, DynamoDB, Valkey, MSK, OpenSearch and S3 inventory.
- Phase 9 namespace, labels and resource-request conventions.
- Phase 11 observability cost/retention controls.
- Phase 12 warm-standby, replication and recovery objectives.

Phase 13 produces the FinOps cost model, cost-data pipeline, tagging/allocation contract, budget/anomaly guardrails, commitment strategy, Karpenter optimisation guidance, KPI set and 90-day cost programme.

**Next phase:** Phase 14 – Production Operations.

---

## 23. Source alignment and caveats

This chapter follows the uploaded Meridian blueprint's sections 13 and 18. The blueprint's monthly cost model, cost-saving percentages, illustrative NAT/data-transfer prices, compute waterfall, Spot share, Savings Plan examples, warm-standby saving and 90-day programme are retained as planning assumptions, not independently verified results. No live AWS account was queried, no billing export was generated, no commitment was purchased, and no Karpenter or Terraform change was applied as part of this documentation task.

Before implementation, validate current AWS pricing, service eligibility, Cost Explorer/Data Exports behaviour, EKS split cost allocation requirements, Terraform provider schemas and Karpenter API compatibility against the actual account configuration and pinned software versions.
