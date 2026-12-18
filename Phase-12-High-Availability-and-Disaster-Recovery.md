# Phase 12 – High Availability and Disaster Recovery

**Project:** Meridian Commerce Platform  
**Phase:** 12 of 18  
**Status:** Documentation completed; implementation and recovery exercises pending  
**Primary Region:** `us-east-1`  
**Recovery Region:** `us-west-2`  
**Architecture pattern:** Multi-AZ primary with warm regional standby, plus service-specific multi-Region replication

---

## 1. Purpose and scope

High availability (HA) and disaster recovery (DR) answer different questions:

- **HA:** How does the service continue when a component, node, Availability Zone (AZ), or dependency fails?
- **DR:** How does the business recover when a larger failure affects a Region, account, data set, or control plane?

Meridian uses three layers of resilience:

1. **Component and AZ resilience:** spread production workloads across three AZs in `us-east-1`.
2. **Regional resilience:** maintain a warm standby in `us-west-2`, with data replication and infrastructure ready to scale.
3. **Data protection:** maintain independently controlled backups, immutable copies, point-in-time recovery (PITR), and tested restore procedures.

A replicated system is not automatically a recoverable system. Replication can copy accidental deletion, corruption, malicious changes, or application-level bad writes. Backups and restore tests address a different failure class.

This chapter turns the blueprint's design into an implementation and operations guide. It distinguishes blueprint commitments from recommended controls and unresolved decisions. All capacities, costs, RTOs and RPOs are targets or planning assumptions until measured in a deployed environment.

### In scope

- Multi-AZ EKS and managed data services.
- `us-east-1` primary and `us-west-2` warm standby.
- Aurora Global Database, DynamoDB global tables, Valkey Global Datastore, MSK Replicator, OpenSearch recovery, S3 CRR, ECR replication, secrets and KMS.
- AWS Backup, backup-vault account, Vault Lock, PITR, S3 Versioning and Object Lock.
- RTO/RPO definitions, failover authority, Route 53 Application Recovery Controller (ARC), failback and restore exercises.
- Runbooks, observability, security, testing and acceptance criteria.

### Out of scope

Phase 12 does not replace Phase 11's telemetry platform, Phase 13's cost optimisation, or Phase 14's production operations model. It defines the resilience requirements those phases must support.

---

## 2. Meridian architecture baseline

### 2.1 Regional roles

| Attribute | `us-east-1` | `us-west-2` |
|---|---|---|
| Role | Primary production Region | Warm standby / recovery Region |
| EKS | Active production clusters | Pre-provisioned recovery clusters; scale on activation |
| Availability Zones | Three AZs | Three AZs where service capacity and subnet design permit |
| Aurora | Global Database writer | Global Database secondary reader; promote during DR |
| DynamoDB | Global table replica | Global table replica |
| Valkey | Primary Global Datastore cluster | Secondary Global Datastore cluster |
| MSK | Primary Kafka cluster | Replicated topics via MSK Replicator |
| OpenSearch | Primary domain | Cross-cluster replication or restore/rebuild path |
| S3 | Primary buckets | Cross-Region replicated buckets |
| ECR | Primary repositories | Replicated image repositories |
| Secrets/KMS | Primary secrets and keys | Replica secrets and multi-Region keys where appropriate |
| Traffic | Normal customer traffic | Activated after approved failover |

The recovery Region is **warm**, not a fully active second production Region. Some services and capacity remain running, but EKS worker capacity and selected application replicas are scaled up during a declared regional incident. This balances recovery time and standby cost.

### 2.2 High-level topology

```text
                         Customers
                             |
                         CloudFront
                             |
                 Route 53 / ARC routing control
                             |
                +------------+------------+
                |                         |
        Normal operation             DR activation
                |                         |
         us-east-1 (primary)        us-west-2 (warm)
         3-AZ production            3-AZ recovery
         EKS active                 EKS pre-provisioned
         Aurora writer              Aurora secondary
         DynamoDB replica           DynamoDB replica
         MSK primary                MSK replicated
         Valkey primary             Valkey secondary
         S3 primary                 S3 replica
                |                         ^
                +---- asynchronous -------+
                       replication
```

The diagram is conceptual. Each AWS service has its own replication semantics, lag, failover procedure and consistency model. Do not treat the arrows as one globally atomic replication transaction.

### 2.3 Failure domains

| Failure | Primary control | Expected behaviour |
|---|---|---|
| Container exits | Kubernetes restart policy and Deployment replicas | Replacement Pod starts |
| Node fails | Multi-AZ scheduling, PDB, Karpenter / managed node group | Workload reschedules |
| AZ fails | Three-AZ distribution and N+1 capacity | Remaining AZs carry traffic |
| Regional service impairment | Service-specific recovery path | Degrade or switch to recovery Region |
| Full Region outage | Warm standby and approved regional failover | Activate `us-west-2` |
| Data corruption | PITR, snapshots, immutable backups | Restore clean recovery point |
| Account compromise | Separate backup account, Vault Lock, SCP and access separation | Recover protected copies |
| Bad release | Argo Rollouts abort/rollback and Git revert | Restore last known-good application state |

---

## 3. Define RTO and RPO before choosing technology

### 3.1 Definitions

- **Recovery Time Objective (RTO):** maximum acceptable time from service disruption to restoration of the agreed service level.
- **Recovery Point Objective (RPO):** maximum acceptable amount of data loss measured in time.
- **Maximum tolerable downtime (MTD):** business-defined maximum disruption before consequences become unacceptable.
- **Recovery consistency point:** the point in time to which application and data components can be restored consistently.

RTO is not the same as the time a managed database takes to promote. The full recovery includes incident declaration, decision-making, traffic routing, application scale-up, dependency checks, data validation and customer-path verification.

### 3.2 Meridian service objectives

The blueprint defines the following indicative targets. These are not AWS service guarantees.

| Service / data store | Recovery model | Target RPO | Target RTO |
|---|---|---:|---:|
| Checkout / Tier 0 | Warm regional standby | Seconds for database replication; validate end-to-end | 30 minutes |
| Aurora PostgreSQL | Aurora Global Database | Typically under 1 second replication lag target | 1–5 min managed promotion; 15–30 min including decision and validation |
| DynamoDB | Global tables | Seconds-level target; verify replication behaviour | Client switches to healthy Region; service-specific |
| Valkey sessions/cart | Global Datastore | Seconds-level target | About 10 minutes |
| OpenSearch | Cross-cluster replication or snapshot/rebuild | About 1 hour | 60–90 minutes; Tier 1 allowance up to 2 hours |
| MSK order/inventory topics | MSK Replicator | Seconds to minutes | About 10 minutes |
| S3 critical buckets | Cross-Region Replication with RTC where enabled | 15-minute target for covered objects | Read from replica bucket after validation |
| ECR images | Cross-Region replication | Minutes | Pull from replicated registry after validation |
| Tier 2/3 applications | Restore/redeploy from backup and GitOps | Service-specific | Hours |

**Important:** an S3 Replication Time Control service-level commitment applies only to eligible objects and configured replication rules; it is not a blanket guarantee for every S3 object or application workflow. DynamoDB global tables and other replication mechanisms also have service-specific consistency and failure behaviour. Confirm current service documentation and contractual terms before publishing production objectives.

### 3.3 Validate objectives with business owners

For each Tier 0/1 service, obtain sign-off for:

1. Customer impact of downtime.
2. Financial and regulatory impact of data loss.
3. Permitted data loss by transaction type.
4. Whether recovery may temporarily be read-only.
5. Whether a degraded service is acceptable.
6. Who can declare a disaster.
7. How long the business can operate manually.

Do not assign a single RTO/RPO to the whole platform. A catalogue search index can be rebuilt; an order ledger cannot be treated the same way.

### 3.4 Recovery-time budget

For a 30-minute Tier 0 RTO, allocate time explicitly. Example planning budget:

| Activity | Planning allocation |
|---|---:|
| Detect, assess and declare | 5 minutes |
| Scale recovery EKS and dependencies | 5 minutes |
| Promote Aurora and validate data state | 5 minutes |
| Change traffic routing | 3 minutes |
| Synthetic checkout and business validation | 7 minutes |
| Contingency | 5 minutes |
| **Total** | **30 minutes** |

This is a rehearsal target, not a measured result. If the incident declaration itself takes 15 minutes, the rest of the plan must be shortened or the RTO changed.

---

## 4. Multi-AZ high availability in the primary Region

### 4.1 EKS workload placement

The production EKS clusters run across three AZs. Every critical service should use:

- At least three replicas where the workload supports it.
- `topologySpreadConstraints` across `topology.kubernetes.io/zone`.
- Pod anti-affinity where appropriate.
- PodDisruptionBudgets for voluntary disruptions.
- Readiness and startup probes.
- Horizontal Pod Autoscaler (HPA) with tested metrics.
- Karpenter NodePools or managed node groups distributed across AZs.
- Adequate spare node capacity for an AZ loss.

Example Deployment fragment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout
  namespace: checkout
spec:
  replicas: 3
  selector:
    matchLabels:
      app: checkout
  template:
    metadata:
      labels:
        app: checkout
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: checkout
      containers:
        - name: checkout
          image: ACCOUNT.dkr.ecr.us-east-1.amazonaws.com/checkout@sha256:REPLACE_WITH_DIGEST
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /ready
              port: http
            periodSeconds: 5
          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              cpu: "2"
              memory: "1Gi"
```

This is an illustrative fragment. Validate node labels, scheduler behaviour, resource requests, application startup and the actual EKS/Kubernetes version. A three-replica Deployment does not guarantee one Pod per AZ unless capacity and topology rules permit it.

### 4.2 Capacity math and N+1

The blueprint's principle is that the remaining two AZs must be able to carry the service after one AZ is lost. For equal AZ distribution:

\[
\text{Survivor capacity required} \geq \text{peak demand}
\]

If normal peak traffic is 1,900 requests/second and a Pod has a validated design throughput of 120 requests/second, the rough number of surviving Pods required is:

\[
\lceil 1900 / 120 \rceil = 16
\]

That means 16 healthy Pods must remain after an AZ failure, not merely 16 before it. The blueprint includes a 24-Pod normal-peak example (eight per AZ) so 16 remain after losing one AZ. It also gives a planned event-peak example of 105 Pods (35 per AZ), leaving 70 after an AZ loss.

These numbers are only planning examples. Validate them with representative load tests, realistic dependency latency, CPU throttling, memory, HPA reaction time, pod startup, image pull time and database connection capacity. Do not use a per-Pod throughput estimate without measuring the real service.

### 4.3 Kubernetes disruption controls

A PodDisruptionBudget can protect availability during voluntary disruptions:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: checkout
  namespace: checkout
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: checkout
```

A PDB does not prevent involuntary node or AZ failures. It can also block node drains if configured too strictly. Pair it with rollout strategy, spare capacity, topology spreading and tested maintenance procedures.

### 4.4 Data-plane HA

- Aurora PostgreSQL uses Multi-AZ storage and appropriate reader capacity; database HA inside one Region is separate from Global Database DR.
- DynamoDB is a regional managed service; global tables provide multi-Region replication.
- MSK uses replication factor 3 across AZs for critical topics, with appropriate `min.insync.replicas` and producer acknowledgement settings.
- OpenSearch uses multi-AZ deployment options and sufficient data-node capacity.
- S3 stores data redundantly within a Region, but deletion protection and regional recovery require versioning, Object Lock and cross-Region copies.

Do not confuse a Multi-AZ deployment with a backup. Multi-AZ primarily addresses availability, not logical corruption or accidental deletion.

---

## 5. Cross-Region data replication design

Each data service must have a documented source of truth, replication direction, replication lag monitor, promotion procedure, write ownership and failback procedure.

### 5.1 Aurora Global Database

**Primary:** `us-east-1` writer.  
**Secondary:** `us-west-2` reader cluster.

Operational model:

1. Monitor replication lag and secondary health.
2. Keep application configuration capable of connecting to the recovery Region.
3. During a declared regional disaster, stop or fence writes to the old primary where possible.
4. Confirm the intended failover mode and data-loss implications.
5. Promote the secondary using the supported Aurora Global Database managed failover procedure.
6. Update database endpoints/secrets/configuration as required.
7. Verify critical tables, transaction state, connection pools and application health.
8. Re-establish replication in the correct direction after the incident.

Use managed planned switchover when the primary is healthy and data loss must be avoided. Unplanned failover is a different operation and may lose transactions that had not replicated. Do not assume the same command or semantics apply to every Aurora engine/version.

Example inspection:

```bash
aws rds describe-global-clusters \
  --region us-east-1 \
  --global-cluster-identifier meridian-prod-global

aws rds describe-db-clusters \
  --region us-west-2 \
  --query 'DBClusters[*].[DBClusterIdentifier,Status,Engine,EngineVersion]'
```

Never run a promotion command as an experiment in production. Validate the exact current AWS CLI operation, prerequisites and engine support in a non-production rehearsal.

### 5.2 DynamoDB global tables

DynamoDB global tables replicate table data across selected Regions. The application must be designed for the chosen consistency mode and conflict-resolution behaviour.

Controls:

- Decide whether tables are single-writer by application policy or permit multi-Region writes.
- Avoid assuming strongly consistent reads are globally available in every topology.
- Use idempotency keys for order/payment operations.
- Define conflict handling for concurrent writes.
- Monitor replication latency and throttling.
- Ensure IAM, KMS, streams and table indexes are consistent in both Regions.
- Test client endpoint selection and retry behaviour.

For financial or payment workflows, global table availability does not replace the payment processor's own transaction reconciliation. Exactly-once business outcomes require application-level idempotency and reconciliation.

### 5.3 ElastiCache / Valkey Global Datastore

The blueprint uses Global Datastore for the `sessions-cart` workload. The recovery cluster may be cold or partially warm depending on the selected service configuration and operational plan.

- Distinguish durable business state from ephemeral cache/session state.
- Rebuild cache entries from authoritative stores where possible.
- Decide how sessions behave if replication lag causes recent state to be missing.
- Define TTLs and cache-warming strategy.
- Test client reconnect and DNS/endpoint update behaviour.
- Do not make Redis/Valkey cache the only copy of orders or payment state.

### 5.4 Amazon MSK and MSK Replicator

The blueprint replicates order and inventory topics to the recovery Region.

Important design questions:

- Topic allow-list and naming convention.
- Replication of topic configuration and ACLs.
- Consumer-group offset strategy and recovery position.
- Ordering guarantees within partitions.
- Duplicate delivery and idempotent consumers.
- Schema Registry compatibility and replication.
- Lag alarms and throughput headroom.
- How producers and consumers switch bootstrap endpoints.

MSK Replicator is asynchronous. Consumers may see duplicates or replayed events after recovery. Design consumers to be idempotent and make event processing state durable. Do not promise zero loss based solely on a replication design diagram.

### 5.5 OpenSearch

The blueprint permits cross-cluster replication or snapshot restoration/rebuild. Treat search indexes as rebuildable only if the authoritative catalogue/event source is retained and the rebuild time fits the Tier 1 objective.

Recovery options:

1. Cross-cluster replication (CCR), if the selected engine/version and topology support the required use case.
2. Restore a snapshot from S3.
3. Rebuild indexes from the source database, data lake or event stream.

Test mappings, analyzers, templates, aliases, security roles, ingest pipelines and index version compatibility. A successful snapshot restore that lacks aliases or permissions is not a complete service recovery.

### 5.6 Amazon S3 Cross-Region Replication

For critical buckets:

- Enable Versioning on source and destination.
- Configure CRR with least-privilege IAM role.
- Use Replication Time Control where the business objective requires it and the workload is eligible.
- Configure replication metrics and failure notifications.
- Decide how delete markers and permanent deletes are handled.
- Use Object Lock for protected records where governance requires it.
- Confirm encryption key permissions in the destination Region.
- Test object metadata, tags, ownership and access policies after replication.

S3 replication is not retroactive for all existing objects unless a supported batch replication workflow is configured. Replication also does not automatically make a destination bucket a fully usable application endpoint; bucket policies, KMS permissions, DNS, CloudFront origin settings and application configuration must be tested.

### 5.7 ECR, secrets and KMS

- Replicate approved ECR repositories to `us-west-2`.
- Deploy by immutable image digest; confirm that the digest exists in the destination registry before activation.
- Replicate Secrets Manager secrets with the correct resource policies and rotation design.
- Use multi-Region KMS keys only where appropriate; key material replication does not mean IAM policies, grants, aliases and service integrations are automatically correct.
- Test decrypt permissions in the recovery account/Region.
- Keep signing verification and trusted identity configuration available during recovery.

A recovery runbook must never depend on pulling an image or secret from the failed Region.

---

## 6. Backup architecture and cyber recovery

### 6.1 Backup account isolation

The blueprint uses a separate backup-vault account governed by the management account. Production administrators should not have permission to delete or weaken the protected recovery copies.

Recommended separation:

- Backup policies controlled centrally.
- Backup vaults in the backup account.
- Cross-Region copies to `us-west-2`.
- AWS Backup Vault Lock in compliance or governance mode as approved.
- Separate roles for backup administration and restore operations.
- CloudTrail and security monitoring for backup policy, vault and recovery-point changes.
- Periodic review of access paths and break-glass procedures.

Vault Lock has important irreversibility and minimum-retention implications depending on mode. Test the design and obtain security/legal approval before enabling compliance mode. Do not treat Vault Lock as a substitute for account isolation or key recovery.

### 6.2 Meridian backup policy targets

The blueprint specifies:

- Daily snapshots for Tier 0 and Tier 1 with 35-day retention.
- Monthly recovery points retained for one year.
- Cross-Region copies to `us-west-2`.
- Copies into the locked backup-vault account.
- Aurora and DynamoDB PITR enabled for 35 days.
- S3 Versioning and Object Lock for critical buckets.
- Weekly isolated Aurora restore validation.
- Monthly restore of the latest Aurora snapshot into staging.

These are target policy settings, not proof that every resource type supports the same backup schedule or retention semantics. Confirm AWS Backup support, resource assignments, copy behaviour, PITR configuration, KMS key access and service quotas for each resource.

### 6.3 Backup versus replication

| Mechanism | Primary purpose | Does it protect against logical deletion/corruption? |
|---|---|---|
| Multi-AZ | Availability within a Region | Usually no |
| Global replication | Regional continuity | Not by itself; bad writes can replicate |
| PITR | Restore to a prior point in time | Yes, within configured window |
| Snapshot | Point-in-time recovery copy | Yes, if copy is clean and retained |
| Object Lock | Protect object versions from deletion/overwrite | Yes, within retention/legal-hold design |
| Separate backup account | Limit blast radius | Helps, if access and keys are isolated |
| Restore testing | Prove recoverability | Validates the complete chain |

### 6.4 S3 protection

For critical data buckets:

- Enable Versioning.
- Apply Object Lock at bucket creation when required; choose retention and legal-hold semantics carefully.
- Use lifecycle rules for noncurrent versions only after retention and legal requirements are clear.
- Replicate to a separate Region/account where required.
- Ensure destination Object Lock and KMS requirements are correctly configured.
- Periodically test restoring an object version and reading it using the recovery role.

### 6.5 Backup security checklist

- [ ] Backup account has separate administrative boundary.
- [ ] Production workload roles cannot delete protected vaults or recovery points.
- [ ] Vault Lock mode and retention have been approved.
- [ ] KMS keys and grants are recoverable and monitored.
- [ ] Backup jobs and copy jobs alert on failure.
- [ ] Backup coverage report identifies unprotected resources.
- [ ] Recovery points are immutable where required.
- [ ] Restore role is tested and access is audited.
- [ ] Runbooks are available outside the primary Region.
- [ ] Backup deletion and policy-change events are alerted.

---

## 7. Restore testing: prove the backup works

### 7.1 Restore test levels

1. **File/object restore:** recover a selected S3 object version and verify checksum and metadata.
2. **Database restore:** restore Aurora or DynamoDB to an isolated environment and run integrity checks.
3. **Service restore:** restore database, secrets, network access and application together.
4. **Regional recovery exercise:** activate the recovery Region and validate a real customer journey.
5. **Cyber recovery exercise:** restore from a protected recovery point after simulating a compromised production account.

### 7.2 Weekly Aurora restore workflow

The blueprint proposes a scheduled weekly restore of the latest Aurora backup into an isolated account, followed by row-count and integrity checks.

Example high-level workflow:

```text
Scheduled workflow
      |
      v
Select approved recovery point
      |
      v
Assume restore role in isolated recovery account
      |
      v
Restore Aurora cluster
      |
      v
Wait for cluster and instance availability
      |
      v
Run schema, row-count and integrity checks
      |
      v
Record actual restore duration and recovery point
      |
      v
Publish report / alert on failure
      |
      v
Destroy temporary test resources safely
```

A production-grade workflow must include safeguards against restoring sensitive data into an environment with weaker access controls. Use isolated accounts, encryption, restricted network paths, masked data where appropriate, and an approved destruction process.

### 7.3 Database integrity validation

A row-count check alone is insufficient. Include:

- Schema and migration version checks.
- Referential integrity checks.
- Critical table counts and aggregate totals.
- Checksums or sampled record comparisons.
- Transaction sequence / event offset checks.
- Application-level invariants (e.g. order total equals item totals).
- Payment/order reconciliation with the external processor.
- Query latency and connection tests.
- Restore timestamp and actual RPO calculation.

### 7.4 Record evidence

Every test should produce:

| Evidence | Purpose |
|---|---|
| Test ID and date | Auditability |
| Scope and recovery point | Defines what was tested |
| Start/end timestamps | Measured restore time |
| Data-loss window | Measured RPO |
| Validation results | Proves data integrity |
| Access and KMS logs | Proves controlled recovery |
| Issues and remediation owner | Drives improvement |
| Approval | Confirms business acceptance |

### 7.5 Never declare success from a green backup job

A successful backup job proves that a backup operation completed. It does not prove that the recovery point is usable, that keys are available, that the restored application can connect, or that business data is consistent. Only a restore-and-validation exercise establishes those facts.

---

## 8. Regional failover strategy

### 8.1 Human-authorised failover

The blueprint explicitly requires a human decision to declare a Tier 0 regional disaster. Automatic regional failover can cause split-brain, data divergence, unnecessary cost and customer disruption if the primary is merely impaired.

The incident commander (IC) coordinates the decision with service owners, database owner, security and business representatives.

Before declaring failover, establish:

- Primary Region is genuinely unavailable or unsafe.
- The recovery Region is healthy and has sufficient capacity.
- Replication lag and data-loss exposure are understood.
- The old writer can be fenced or is confirmed unavailable.
- Required secrets, keys, images and configuration are present.
- A single Region is designated authoritative for writes.

### 8.2 Tier 0 failover runbook

Blueprint target: 30-minute RTO, rehearsed quarterly.

**Preconditions**

- Incident declared and IC assigned.
- Recovery Region account access verified.
- `us-west-2` EKS clusters and core networking healthy.
- Replication status and last-known lag captured.
- Recovery image digests and secrets confirmed.
- Payment processor contact/escalation available.
- Current routing state recorded.

**Procedure**

1. **Declare the regional incident.** IC authorises failover. Record the reason, timestamp, scope and decision.
2. **Fence the old primary.** Prevent old application writers from continuing to accept writes. If the Region is partially reachable, use the approved fencing mechanism; avoid split-brain.
3. **Scale the recovery Region.** Apply the pre-written GitOps change to raise node and replica counts. Confirm Pods are scheduled and ready.
4. **Promote Aurora.** Promote the Global Database secondary using the supported managed failover procedure. Capture replication lag and expected data-loss window.
5. **Validate payment state.** Reconcile in-flight authorisations and transactions with the processor before resuming payment writes.
6. **Validate dependent stores.** Confirm DynamoDB, Valkey, MSK, OpenSearch and S3 recovery readiness according to service runbooks.
7. **Switch traffic.** Operate the Route 53 ARC routing control (or approved routing mechanism) so CloudFront points to the recovery ALB. Use the pre-tested DNS/routing configuration.
8. **Run synthetic checkout.** Validate browse, cart, checkout, payment authorisation, order creation and confirmation.
9. **Observe business and technical signals.** Check error rate, latency, order rate, payment success, queue lag, database connections and error-budget burn.
10. **Communicate recovery.** IC declares service restored only after business validation and records actual RTO/RPO.

The sequence may need service-specific adjustments. Do not promote the database or switch writes until the old primary is fenced and the data owner has approved the recovery point.

### 8.3 Traffic routing and ARC

The blueprint references Route 53 Application Recovery Controller routing controls or weighted records. ARC routing controls are designed for controlled recovery routing and should be preconfigured and tested before an incident.

Operational safeguards:

- Use safety rules to reduce accidental conflicting routing states.
- Limit who can change routing controls.
- Keep routing controls accessible when the primary Region is down.
- Test health checks and DNS TTL assumptions.
- Ensure CloudFront origin configuration supports the recovery ALB.
- Understand DNS caching outside the TTL value.
- Use a documented manual override process if the control plane is impaired.

Lowering DNS TTL to 60 seconds in advance may help reduce DNS cache duration, but it does not guarantee every client switches within 60 seconds.

### 8.4 Tier 2 and Tier 3 recovery

The blueprint allows Tier 2/3 services to have longer RTOs, measured in hours, and to restore from backups or redeploy through GitOps. For each service define:

- Whether it is warm, pilot-light, backup-and-restore or rebuildable.
- Required data dependencies.
- Restore order and owner.
- Minimum capacity.
- Acceptable degraded functionality.
- Validation steps.
- Communications and escalation.

---

## 9. Failback to the primary Region

Failback is a planned migration, not simply reversing the failover switch.

### 9.1 Preconditions

- `us-east-1` infrastructure and service health are restored.
- Security confirms the original failure cause is contained.
- Database replication direction is understood.
- The active recovery Region has a stable backup.
- Data consistency and conflict resolution are complete.
- The business approves the maintenance window.
- A tested failback plan and abort criteria exist.

### 9.2 Failback procedure

1. Rebuild or repair primary Region resources using Terraform and GitOps.
2. Restore the intended database topology and establish replication from the current writer to the returning Region.
3. Wait for replication to catch up and validate consistency.
4. Confirm EKS capacity, secrets, keys, images, queues and dependent services.
5. Run synthetic and business validation against the returning Region.
6. Schedule controlled traffic migration.
7. Monitor error rate, latency, transaction integrity and replication.
8. Confirm the new primary and recovery roles.
9. Update runbooks and incident documentation.
10. Preserve recovery copies and evidence until the incident is formally closed.

Never perform a hurried failback simply to restore the original architecture diagram. Remaining in the recovery Region temporarily may be safer than switching before the primary is trustworthy.

---

## 10. Application and platform recovery

### 10.1 Stateless services

Stateless application workloads should be redeployable from:

- Git source and approved GitOps repository.
- Immutable ECR image digest replicated to the recovery Region.
- Helm chart and environment values.
- Externalised configuration.
- Secrets Manager and KMS.
- Terraform-managed network and cluster resources.

The GitOps repository is a recovery dependency. Maintain access and a tested recovery path if GitHub or the primary AWS account is unavailable.

### 10.2 EKS control plane and cluster recovery

EKS is a managed control plane, but cluster configuration, add-ons, node pools, IAM access, secrets and workloads still require recovery planning.

- Provision recovery clusters through Terraform/Terragrunt.
- Reapply EKS access entries and Pod Identity associations.
- Restore add-ons and compatible versions.
- Recreate Karpenter NodePools and EC2NodeClasses.
- Confirm CNI, CoreDNS, CSI and ingress components.
- Confirm ALB controller, certificates and DNS.
- Reconcile Argo CD and applications from Git.
- Confirm network policies and security boundaries.
- Validate node architecture and image compatibility (ARM64/Graviton where selected).

Do not assume an EKS cluster backup contains all external AWS resources or persistent data. Kubernetes object backup tools do not replace database backups, EBS snapshot policies, secrets recovery, IAM and Terraform state recovery.

### 10.3 Terraform state and GitOps availability

- Keep Terraform state in a highly durable, versioned S3 backend with encryption and tightly scoped access.
- Replicate or otherwise protect state according to the Phase 4 design.
- Test state recovery and locking procedures.
- Keep GitOps repositories, release artifacts, Helm charts and runbooks accessible outside the failed Region.
- Protect repository branches and signing keys.
- Keep a break-glass path that does not depend on the production EKS cluster.

---

## 11. Security and compliance during recovery

DR must preserve security boundaries. A fast recovery that bypasses payment isolation, encryption, identity controls or audit logging is not a successful recovery.

### 11.1 Recovery identity

- Use dedicated recovery roles with least privilege.
- Require strong authentication and approval for high-impact actions.
- Keep break-glass credentials controlled and monitored.
- Avoid using ordinary application roles to promote databases or change routing.
- Record all cross-account role assumptions and recovery actions.
- Test role access from a clean workstation or independent administrative path.

### 11.2 Encryption and key recovery

For each data store, confirm:

- KMS key exists in the destination Region.
- Key policy permits only required recovery principals and services.
- Grants and service-linked roles are valid.
- Secrets can be decrypted and rotated.
- Key deletion is protected by policy and monitoring.
- Multi-Region key assumptions are accurate for the target AWS service.

A replicated encrypted backup that cannot be decrypted is not a usable backup.

### 11.3 Payment boundary

- Maintain the dedicated payments account and cluster boundary during regional recovery.
- Do not move payment workloads into a general-purpose cluster as an emergency shortcut without formal risk approval.
- Do not log cardholder data, secrets or authentication tokens during recovery.
- Reconcile in-flight authorisations with the processor.
- Confirm processor endpoints, allow-lists, certificates and credentials in `us-west-2`.
- Ensure payment-specific routing and IAM remain isolated.

---

## 12. Monitoring and alerting for resilience

Phase 11's observability platform must monitor the health of the recovery design itself.

| Signal | Why it matters |
|---|---|
| Aurora Global Database lag | Estimate potential transaction loss |
| DynamoDB replication latency | Detect stale regional replica |
| MSK Replicator lag | Detect event backlog |
| S3 replication pending bytes/operations | Identify objects not yet recoverable |
| OpenSearch replication health | Detect index divergence |
| Backup job and copy status | Confirm recovery points are being created |
| Backup coverage | Detect resources without protection |
| Restore-test duration | Measure actual RTO component |
| EKS recovery capacity | Confirm region can accept production load |
| ECR image availability | Ensure required digests can be pulled |
| KMS decrypt test | Confirm recovery keys work |
| ARC routing state | Detect unsafe or unexpected routing |
| Synthetic checkout | Confirm end-to-end service restoration |

Every alert should identify the affected service, owner, runbook, severity and business consequence. Replication lag alerts should be based on the service's RPO, not an arbitrary universal threshold.

---

## 13. Cost and capacity considerations

The blueprint estimates warm-standby cost at roughly 30% of primary compute plus replicated data stores, approximately USD 55,000–70,000 per month. Treat this as a planning estimate, not a quote or validated bill.

Main cost drivers:

- Recovery EKS control planes and baseline nodes.
- Aurora secondary capacity and storage.
- DynamoDB global table replicated writes/storage.
- MSK Replicator and recovery cluster.
- OpenSearch standby or snapshot storage.
- Valkey Global Datastore.
- S3 CRR, replication requests and retained versions.
- ECR replicated image storage.
- Backup copies, Vault Lock retention and restore-test environments.
- Cross-Region data transfer.

Do not reduce standby capacity below the tested recovery requirement merely to meet a cost target. Define minimum recovery capacity for Tier 0 first, then optimise Tier 2/3 services with longer RTOs.

Phase 13 will develop the broader FinOps model.

---

## 14. DR exercises and test calendar

### 14.1 Minimum exercise schedule

| Exercise | Suggested frequency | Evidence |
|---|---|---|
| Backup job and coverage review | Daily/weekly automated | Coverage and job report |
| Isolated Aurora restore | Weekly, per blueprint | Restore duration and integrity report |
| Database snapshot restore | Monthly | Recovery point and validation |
| S3 object recovery | Quarterly | Object checksum and access result |
| EKS recovery cluster scale-up | Quarterly | Time to ready capacity |
| Tier 0 regional failover | Quarterly, per blueprint | Measured RTO/RPO and synthetic checkout |
| Failback rehearsal | At least annually and after major topology changes | Approved failback evidence |
| Cyber recovery exercise | At least annually | Isolated recovery and access audit |
| Contact tree / decision exercise | Quarterly | Acknowledgement and declaration timings |

Exercise frequency must be aligned with regulatory obligations, business risk and change rate. Do not run destructive production tests without approved scope, safeguards and rollback plans.

### 14.2 Game-day safety

- Define scope and success criteria.
- Obtain change and business approval.
- Use staging or controlled fault injection first.
- Ensure backups and recovery paths are healthy before testing.
- Set abort conditions and an incident commander.
- Notify on-call, customer support and dependent teams.
- Avoid testing multiple failure domains simultaneously unless explicitly planned.
- Capture actual timings, logs, screenshots and issues.
- Conduct a blameless review and track remediation.

### 14.3 Acceptance criteria

Phase 12 implementation is accepted only when:

- [ ] Tier 0/1 RTO and RPO are approved by business owners.
- [ ] Three-AZ workload distribution is demonstrated.
- [ ] Loss of one AZ does not exceed agreed customer-impact limits.
- [ ] Recovery Region networking, IAM, KMS, EKS and ingress are operational.
- [ ] Database and messaging replication are monitored.
- [ ] Recovery image digests and secrets are available in `us-west-2`.
- [ ] Backup copies exist in a separate protected account.
- [ ] Vault Lock and Object Lock settings are reviewed and approved.
- [ ] Restore tests verify data integrity, not only job status.
- [ ] Tier 0 regional failover meets measured RTO/RPO.
- [ ] Payment processor reconciliation is included.
- [ ] Failback has been rehearsed.
- [ ] Runbooks are accessible independently of the primary Region.
- [ ] Security and audit evidence is retained.
- [ ] Open risks and exceptions have named owners and due dates.

---

## 15. Operational runbook templates

### 15.1 Regional incident declaration

```text
Incident ID:
Date/time detected (UTC):
Incident commander:
Affected Region:
Affected services and tiers:
Customer impact:
Evidence primary Region is impaired:
Recovery Region health:
Replication lag / estimated data-loss window:
Old primary fenced?:
Business owner approval:
Decision: fail over / remain degraded / wait:
Decision timestamp:
```

### 15.2 Recovery completion record

```text
Incident ID:
Recovery Region:
Database promotion timestamp:
Traffic switch timestamp:
First successful synthetic checkout:
Business validation owner:
Actual service restoration timestamp:
Measured RTO:
Measured RPO:
Payment reconciliation status:
Outstanding data reconciliation:
Customer communications:
Follow-up actions:
```

### 15.3 Restore test record

```text
Test ID:
Resource:
Source recovery point:
Target account and Region:
Restore start:
Restore complete:
Measured restore duration:
Integrity checks:
KMS and access checks:
Application validation:
Data-loss window:
Result:
Issues / owner / due date:
```

---

## 16. Troubleshooting guide

### Aurora secondary lag is increasing

1. Check Global Database replication lag and cluster health.
2. Check source write volume and destination capacity.
3. Review network/service events and engine compatibility.
4. Confirm no recent configuration change affected replication.
5. Compare lag with the approved RPO.
6. Escalate before the recovery point falls outside the objective.

### DynamoDB recovery Region is throttling

1. Inspect consumed capacity, throttles and hot keys.
2. Confirm table and index capacity mode.
3. Check replication metrics and conflict behaviour.
4. Validate application retry/backoff and idempotency.
5. Scale or adjust capacity within the approved operational plan.

### MSK Replicator lag is high

1. Inspect replication throughput and source/target broker health.
2. Check topic allow-list, permissions and network paths.
3. Verify partition count and target capacity.
4. Check consumer offsets and duplicate processing behaviour.
5. Prioritise critical topics and validate the event backlog before traffic cutover.

### S3 objects are missing in the replica bucket

1. Check replication status on the source object version.
2. Inspect replication rule filters and IAM role.
3. Validate destination bucket policy and KMS permissions.
4. Check delete-marker and versioning behaviour.
5. Use Batch Replication or an approved backfill process where applicable.
6. Do not declare the bucket recovered until object inventory and application reads pass.

### EKS recovery Pods remain Pending

1. Inspect Pod events and scheduler constraints.
2. Check node group/Karpenter capacity and subnet IP availability.
3. Validate instance quotas and AZ capacity.
4. Confirm image digest is replicated to the recovery ECR Region.
5. Check taints, tolerations, topology constraints and architecture compatibility.
6. Confirm CSI volumes and secrets are available.

### Database promoted but checkout fails

1. Verify application endpoint and DNS configuration.
2. Check security groups, routes and TLS.
3. Confirm secrets and KMS decrypt permissions.
4. Check connection pool and schema version.
5. Verify dependent DynamoDB, Valkey and MSK services.
6. Check payment processor endpoint and in-flight transaction reconciliation.
7. Run a controlled synthetic checkout and inspect correlated traces/logs.

### Backup restore fails

1. Confirm recovery point is complete and supported.
2. Validate target account permissions and service quotas.
3. Check KMS key availability, policy and grants.
4. Check subnet, security group and service-linked role prerequisites.
5. Inspect backup job/restore job details.
6. Escalate without deleting the only known-good recovery point.

---

## 17. Architecture decisions and unresolved items

| ID | Decision / issue | Current direction | Required validation |
|---|---|---|---|
| DR-01 | Regional pattern | `us-east-1` primary, `us-west-2` warm standby | Business confirms warm standby and service tiers |
| DR-02 | Tier 0 RTO | 30 minutes | Timed end-to-end rehearsal |
| DR-03 | Aurora | Global Database secondary | Engine/version, failover mode and lag |
| DR-04 | DynamoDB | Global tables | Consistency mode, write ownership and conflict handling |
| DR-05 | Valkey | Global Datastore for sessions/cart | Exact engine support, endpoint and recovery behaviour |
| DR-06 | MSK | MSK Replicator for order/inventory | Offset, schema, ACL and duplicate handling |
| DR-07 | OpenSearch | CCR or snapshot/rebuild | Selected engine/version, recovery time and index correctness |
| DR-08 | S3 | CRR, RTC where eligible, Object Lock for critical data | Existing-object backfill, KMS, delete semantics |
| DR-09 | Backups | Separate backup account, Vault Lock | Lock mode, retention, legal and key design |
| DR-10 | Traffic routing | Route 53 ARC routing controls | Safety rules, DNS and CloudFront integration |
| DR-11 | Failover authority | Human-authorised by IC | Named roles, decision tree and escalation |
| DR-12 | Failback | Planned maintenance window | Rehearsal and data consistency procedure |

### Blueprint caveats

1. The blueprint's service-level RPO/RTO figures are design targets, not guaranteed outcomes.
2. “Instant” DynamoDB client switching does not mean zero application recovery time or zero conflict risk.
3. S3's 15-minute replication target depends on eligible configuration and service conditions.
4. OpenSearch CCR, snapshot and rebuild are alternative paths with different operational and compatibility constraints.
5. The 4 TB Aurora restore estimate of 45–60 minutes is a planning assumption requiring measured restore tests.
6. Warm standby cost of USD 55,000–70,000/month requires a real workload and pricing model.
7. KMS key, IAM, DNS, GitOps and CI availability must be included in the DR design; database replication alone is insufficient.

---

## 18. Practical implementation sequence

1. Confirm business service tiers, RTO, RPO and MTD.
2. Confirm account, Region, VPC, subnet, DNS and Transit Gateway design from earlier phases.
3. Provision recovery-region infrastructure through Terraform/Terragrunt.
4. Establish EKS clusters, node pools, ingress and security controls.
5. Configure and validate data replication per service.
6. Configure ECR replication, secrets replication and KMS access.
7. Implement AWS Backup policies, cross-account copies and Vault Lock.
8. Enable PITR, S3 Versioning and Object Lock where required.
9. Build automated restore workflows and integrity checks.
10. Implement ARC routing controls and approval process.
11. Write and review failover/failback runbooks.
12. Add replication, backup and restore signals to Phase 11 dashboards and alerts.
13. Conduct isolated restores and AZ game days.
14. Conduct Tier 0 regional failover rehearsal.
15. Measure actual RTO/RPO, remediate gaps and obtain business sign-off.

---

## 19. Knowledge check

1. Why is Multi-AZ not a substitute for a backup?
2. Why can asynchronous replication cause data loss during regional failover?
3. What is the difference between RTO and RPO?
4. Why must the old primary be fenced before promoting a secondary?
5. Why is a replicated DynamoDB table not enough to guarantee exactly-once payment processing?
6. What does Vault Lock protect, and what does it not protect?
7. Why should a restore test validate business invariants rather than only row counts?
8. Why is failback a separate planned operation?
9. Which dependencies besides databases must be available in the recovery Region?
10. Why does a successful backup job not prove recoverability?

### Suggested answers

1. Multi-AZ protects service availability against infrastructure failure; backups protect historical state from deletion, corruption and compromise.
2. Writes may not have reached the secondary before the primary failed.
3. RTO is acceptable recovery duration; RPO is acceptable data-loss window.
4. To prevent split-brain and conflicting writes.
5. Application retries, duplicate events and concurrent writes require idempotency and reconciliation.
6. It protects recovery points against deletion/shortening retention under configured lock semantics; it does not guarantee keys, permissions or restored applications work.
7. Data can be structurally present but semantically inconsistent.
8. The recovered primary must be rebuilt, synchronised and validated before traffic returns.
9. IAM, KMS, secrets, ECR, DNS, ingress, network, GitOps, messaging, observability and external processors.
10. Only an actual restore plus validation proves that the recovery chain works.

---

## 20. Phase 12 completion summary

This chapter documents Meridian's Multi-AZ and warm multi-Region architecture, data replication, backup isolation, restore validation, regional failover/failback and measurable RTO/RPO controls.

**Documentation completion does not mean infrastructure has been deployed or tested.** The following remain implementation gates:

- Terraform provisioning in both Regions.
- Service-specific replication configuration.
- Backup account, Vault Lock and KMS validation.
- Restore automation and data-integrity tests.
- AZ failure and regional failover exercises.
- Timed failback rehearsal.
- Business approval of measured RTO/RPO.

**Next phase:** Phase 13 – Cost Optimisation (FinOps).


## Implementation scope and cluster inventory alignment

For the practical lab, do not build the full regional recovery topology. Prove one local or sandbox service recovery first: restore its database backup, redeploy its known-good image and verify its health endpoint. Record the actual restore duration and data-loss window; do not claim the Meridian production RTO/RPO from a lab test.

The production target retains the four workload clusters in Phase 5 (apps and payments in both Regions). Its Argo CD management plane follows the two-hub production model in Phase 10. A regional DR claim requires a timed exercise covering compute, data, DNS/routing, secrets/KMS, artifacts, GitOps access, dependencies and an authorised failover/failback—not merely a running secondary EKS cluster.
