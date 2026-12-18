# Phase 6 – Database and Data Infrastructure

**Project:** Meridian Commerce Platform  
**Phase:** 6 of 18  
**Status:** Documentation chapter complete; implementation and production validation remain outstanding  
**Primary Region:** `us-east-1`  
**DR Region:** `us-west-2`  
**Document date:** 18 December 2026  
**Architecture baseline:** *Production AWS Platform Blueprint: Infra and DevOps for a 10M-User Commerce Company*, especially Section 7 (PDF pages 44–48), Section 5 (pages 30–32), Section 12 (pages 73–78), and Sections 1–2 (pages 11–17).

> **Scope and evidence labels**
>
> - **[Blueprint]** means explicitly specified by the uploaded architecture reference.
> - **[Project instruction]** means explicitly required by the current Phase 6 handover.
> - **[Recommendation / ADR]** means an engineering decision proposed here to close a gap or resolve a conflict; it is not represented as an existing approved deployment decision.
> - **[Illustrative]** means sample Terraform, SQL, CLI, sizing, or configuration that must be checked against pinned provider/service versions and the target account before use.
>
> This is an architecture and operations handbook. No AWS resources are created, no code is deployed, and no load, security, backup-restore, or DR test is claimed to have run as a result of writing this chapter.

---

## 1. Phase objectives, scope and outcomes

### 1.1 Objectives

Phase 6 defines the persistent data plane for Meridian's 45-microservice commerce platform. It explains how each bounded context owns its records, how services select a storage engine based on access pattern, and how the platform protects correctness while scaling across three Availability Zones and a second Region.

The design uses multiple purpose-built stores rather than treating one database as the answer to every problem:

- **Amazon Aurora PostgreSQL** for transactional relational records and invariants.
- **Amazon DynamoDB** for high-scale key-value records such as carts and idempotency keys.
- **Amazon ElastiCache for Valkey** for sessions and hot/read-through cache data.
- **Amazon MSK (Apache Kafka)** for durable event-stream integration between bounded contexts.
- **Amazon OpenSearch Service** for denormalised product and seller search.
- **Amazon S3** for media, data lake, logs, backups, and Terraform state buckets as defined by the platform's separate ownership model.

### 1.2 In scope

1. Data ownership and bounded contexts.
2. Database and data-store topology, sizing assumptions and service configuration.
3. Data consistency, idempotency, event-driven integration and inventory correctness.
4. Private network connectivity, IAM, encryption, KMS and secrets.
5. Terraform stack placement in the established `infra-live` / `infra-modules` architecture.
6. AWS Console and CLI operating procedures.
7. Backup, restore, replication, regional recovery, observability, FinOps and troubleshooting.
8. Documentation acceptance criteria and learning exercises.

### 1.3 Out of scope

- Creating or upgrading the EKS clusters (Phase 5 is complete).
- Building Docker images and ECR workflows (Phase 7).
- Implementing CI pipelines (Phase 8), application deployment packaging (Phase 9), or GitOps/CD workflows (Phase 10).
- Full observability platform implementation (Phase 11); this chapter defines the data-plane signals and integrations that Phase 11 must collect.
- Executing a production migration, live failover, penetration test, PCI assessment or performance certification.

### 1.4 Expected outcomes

At the end of this phase, an engineer should be able to explain the data path for checkout, determine which store is authoritative for a record, provision the platform's data resources through the `40-data` Terraform layer, inspect health through AWS APIs and CloudWatch, execute a controlled restore procedure, and identify when a data incident requires escalation.

### 1.5 Prerequisites and dependencies

| Dependency | Required baseline | Phase 6 use |
|---|---|---|
| Phase 0 – Planning | Workload model, service tiers, compliance and regions | Data sizing and RPO/RTO planning |
| Phase 1 – Accounts | Organizations / Control Tower, account boundaries, backup account | Workload isolation and vault separation |
| Phase 2 – Security | IAM roles, KMS, Secrets Manager, workload identity | Database and service access |
| Phase 3 – Network | Three-AZ VPC, private subnets, routes, endpoints, TGW/DNS | Private data connectivity |
| Phase 4 – Terraform | `infra-live`, `infra-modules`, Terragrunt, S3 state, OIDC plan/apply | Reproducible provisioning |
| Phase 5 – EKS | EKS clusters, Pod Identity, namespaces, security posture | Application connectivity and migration jobs |

Do not copy CIDRs, account IDs, role ARNs, subnet IDs, key ARNs, or cluster names from memory. Consume the values already managed by the Phase 1–5 Terraform states and account configuration.

---

## 2. Business scale and design constraints

### 2.1 Blueprint workload model

The blueprint is a planning model, not measured production telemetry:

| Input | Blueprint assumption |
|---|---:|
| Registered users | 10 million |
| Daily active users | 2.5 million |
| Active listings | 8 million |
| Microservices | 45 |
| Orders/day, normal | 150,000 |
| Orders/day, Black Friday | 450,000 |
| Origin API | 6,000 requests/s normal peak; 18,000 requests/s event peak |
| Search | 1,500 queries/s normal peak; 4,500 queries/s event peak |
| Kafka events | 15,000/s normal peak; 45,000/s event peak |
| Clickstream to S3 | Approximately 60 GB/day normal; 150 GB/day event peak, compressed |
| Transactional data | Approximately 0.4 TB Year 1 and 2 TB Year 3 for orders/payments estimate |

These values must be recalculated using production traces, query profiles, retention, compression ratios, indexes, and load tests. Do not interpret the estimates as guarantees or service quotas.

### 2.2 Design principles

1. **One bounded context, one data owner.** Other services consume APIs or events, not another service's tables.
2. **Use the correct store for the access pattern.** Relational transactions, key-value lookups, cache reads, event streams, search, and object storage have different requirements.
3. **Durability before acceleration.** A cache or search index must not become the only copy of business-critical state.
4. **Multi-AZ in the primary Region.** Production data services are deployed with three-AZ resilience where the service and selected configuration support it.
5. **Warm standby in `us-west-2`.** Replication is not equivalent to backup, and a replica is not proof of recoverability.
6. **No long-lived credentials.** Workloads use IAM roles/Pod Identity and secret retrieval; operators use short-lived identity.
7. **Everything as code.** Terraform owns AWS infrastructure; Git owns application and schema migration artifacts.
8. **Tiered protection.** Tier 0/1 records receive stronger backup, replication and restore validation than rebuildable Tier 2/3 derived data.
9. **Measure before scaling.** Use CPU, latency, IOPS, lock contention, replica lag, cache evictions, Kafka lag, shard health and business outcomes.

---

## 3. Overall database and data architecture

### 3.1 Logical architecture

```mermaid
flowchart TB
  U[Web and mobile clients] --> EDGE[CloudFront / WAF / Shield]
  EDGE --> ALB[Internal ALB]
  ALB --> EKS[EKS services across 3 AZs]

  EKS --> ORD[Orders service]
  EKS --> INV[Inventory service]
  EKS --> PAY[Payments gateway in prod-payments]
  EKS --> CAT[Catalogue service]
  EKS --> ID[Identity service]
  EKS --> CART[Cart service]

  ORD --> AURORA[(Aurora PostgreSQL orders)]
  INV --> AURORA2[(Aurora PostgreSQL inventory)]
  PAY --> AURORAP[(Aurora PostgreSQL payments intents)]
  CAT --> AURORAC[(Aurora PostgreSQL catalogue)]
  ID --> AURORAI[(Aurora PostgreSQL identity)]
  CART --> DDB[(DynamoDB carts / idempotency)]

  ORD --> MSK[(Amazon MSK / Kafka)]
  INV --> MSK
  CAT --> MSK
  MSK --> OS[(OpenSearch indexers)]
  MSK --> LAKE[(S3 data lake / raw zone)]
  CAT --> VALKEY[(Valkey hot cache)]
  ID --> VALKEY2[(Valkey sessions)]
  EKS --> S3[(S3 media / artifacts / logs)]

  AURORA -. Global Database .-> DR[(us-west-2 warm standby)]
  DDB -. Global Tables .-> DR
  MSK -. MSK Replicator .-> DR
  OS -. Cross-cluster replication / snapshots .-> DR
  S3 -. CRR .-> DR
```

**Interpretation:** EKS hosts application logic, not database state. Each service accesses its own store through private endpoints and narrowly scoped IAM/network rules. MSK carries domain events to asynchronous consumers. OpenSearch is a query-optimised projection. S3 receives media and analytical/operational objects. The DR Region has replicated or recoverable data services according to the blueprint's service-specific model.

### 3.2 Data-plane placement and account boundaries

- The blueprint describes approximately 14 AWS accounts under Control Tower.
- Payments run in the dedicated `prod-payments` account and separate EKS cluster to reduce PCI scope.
- The non-payment commerce data plane belongs in the appropriate production workload account(s) already defined in Phase 1. Do not create a new account or move resources across accounts as part of this chapter without an approved ADR.
- A separate backup-vault account receives protected copies. Its vault controls must be independent of production administrator permissions.
- `us-east-1` is primary; `us-west-2` is warm standby.
- Primary production infrastructure spans three AZs. Databases must not be placed in public subnets.

### 3.3 Bounded contexts and ownership

| Bounded context | Authoritative records | Primary store | Published events / derived stores |
|---|---|---|---|
| Orders | Order, order items, lifecycle and order history | Aurora PostgreSQL orders | `OrderPlaced`, `OrderCancelled`, `OrderFulfilled`; analytics in S3 |
| Inventory | Stock ledger, reservation, release, adjustment | Aurora PostgreSQL inventory (proposed authoritative ledger) | `InventoryReserved`, `ReservationExpired`, `StockAdjusted`; cache in Valkey |
| Payments | Payment intent, processor token/reference, refund state | Aurora PostgreSQL payments in `prod-payments` | Payment lifecycle events; processor remains card-data authority |
| Catalogue | Listings, seller, price, promotion metadata | Aurora PostgreSQL catalogue | Catalogue change events; OpenSearch projection; Valkey hot cache |
| Identity | User profile, credential metadata, consent | Aurora PostgreSQL identity | User/consent events; Valkey session acceleration |
| Cart | Active cart state | DynamoDB | Cart events as needed; no dependency on relational order transaction |
| Idempotency | Request key, operation identity, result/status and expiry | DynamoDB (or relational transaction table where atomic coupling is required) | Operational lookup and duplicate suppression |
| Search | Search document projection | OpenSearch | Rebuilt from catalogue source + replayable events |
| Analytics | Clickstream, CDC/event-derived data | S3 lake (raw/curated) | Athena/Glue/BI; no direct production DB reads |

A service may own more than one table or store, but ownership must remain explicit. A bounded context should never update another context's database directly. Cross-context changes are API commands or events.

### 3.4 Data classification and retention

Classify each field before choosing storage and retention:

- **Restricted/payment:** processor references, payment intent state, refund state. Never store PAN or sensitive authentication data in Meridian. The blueprint explicitly says card data stays with the payment processor.
- **Confidential identity:** credentials, profile attributes, addresses and consent. Restrict reads and exports; apply retention and deletion workflows.
- **Business-critical:** order and inventory ledger data. Strong transactional correctness, auditability and restore controls.
- **Operational:** sessions, cache keys, idempotency TTL records, telemetry. Retention follows replay/recovery requirements.
- **Public/catalogue:** published product and seller content; still protect write paths and integrity.
- **Analytical:** pseudonymised or minimised events in S3; use Lake Formation controls and avoid direct production database access.

Retention must be approved by legal, privacy, security and business owners. A seven-year log retention example in the blueprint is an audit policy assumption, not a universal retention rule for all user data.

---

## 4. Aurora PostgreSQL architecture

### 4.1 Workload inventory and proposed sizing

The detailed inventory on PDF pages 44–45 identifies five Aurora workload clusters:

| Cluster / owner | Writer | Readers | Storage / notes |
|---|---|---:|---|
| Orders | `db.r7g.4xlarge` (16 vCPU, 128 GiB) | 2 same class | I/O-Optimized; order, order items, state history |
| Inventory | `db.r7g.2xlarge` | 2 | Stock levels and reservations; hot-row contention is primary risk |
| Catalogue | `db.r7g.2xlarge` | 3 | Listings, sellers, prices; read-heavy, cache/search assisted |
| Identity | `db.r7g.2xlarge` | 2 | User profiles, credentials, consent |
| Payments (`prod-payments`) | `db.r7g.2xlarge` | 2 | Payment intents, refunds, processor tokens/references; I/O-Optimized |

The blueprint's architecture summary elsewhere says **four** Aurora clusters, while the detailed inventory lists **five**, including the payment cluster. This is an unresolved source discrepancy. **ADR-006-01** in Section 16 proposes retaining five logical workload clusters, with payments in the dedicated account, pending architecture-owner approval. Do not silently provision four or five until the account/state inventory and ownership are reconciled.

Instance classes and counts are event-peak-safe planning assumptions, not proven capacity. The blueprint suggests scaling vertically, using read replicas, RDS Proxy and caching before considering sharding. Revisit the instance family, engine version, I/O mode and regional availability before implementation.

### 4.2 Cluster topology

Each cluster has a writer and multiple readers distributed across AZs, with cluster endpoints for writer access and reader endpoints for read scaling. Aurora storage is replicated across AZs by the managed service; readers are compute instances and are not backups. A reader can be promoted during failover.

```mermaid
flowchart TB
  APP[Pods with small Hikari pools] --> PROXY[RDS Proxy - Multi-AZ]
  PROXY --> WR[(Aurora writer)]
  PROXY -. read-only endpoint .-> R1[(Reader AZ-a)]
  PROXY -. read-only endpoint .-> R2[(Reader AZ-b)]
  WR --- R1
  WR --- R2
  WR -. storage replication .-> ST[(Aurora distributed cluster storage)]
  ST -. Global Database replication .-> SEC[(us-west-2 secondary cluster)]
  SEC --> DRR[(Secondary reader instance)]
```

**Important:** RDS Proxy is configured per cluster. The blueprint calls for one proxy per orders, catalogue and identity cluster; inventory and payment proxy decisions must be checked against the full application connection pattern and payment account boundary. A proxy does not remove the need for application retries, bounded pools or database capacity planning.

### 4.3 Connection management

The blueprint highlights a classic connection storm: a Hikari pool of 10 across 550 pods yields 5,500 potential client connections; at 1,600 pods it can reach 16,000. Large Aurora classes may support around 5,000 connections, but actual `max_connections` depends on engine/class/configuration and must be queried, not assumed.

Baseline application example from the blueprint (illustrative):

```yaml
spring:
  datasource:
    url: jdbc:postgresql://orders-proxy.example.proxy.us-east-1.rds.amazonaws.com:5432/orders
    hikari:
      maximum-pool-size: 8
      minimum-idle: 2
      connection-timeout: 2000
      max-lifetime: 1500000
      leak-detection-threshold: 20000
  jpa:
    properties:
      hibernate.jdbc.time_zone: UTC
```

Operational rules:

1. Keep per-pod pools small (blueprint target: 5–10) and derive them from throughput, concurrency and DB capacity.
2. Use RDS Proxy where connection churn or burst scaling justifies it.
3. Monitor client connections, database connections, borrow latency, borrow timeout and session pinning.
4. Avoid unnecessary session state and session-level `SET` statements that pin PostgreSQL proxy sessions. Validate driver/prepared-statement behaviour with the chosen proxy/engine version.
5. Set query deadlines and transaction timeouts; never allow abandoned transactions to hold locks indefinitely.
6. Use the writer for read-after-write or consistency-sensitive reads; use readers only when replica lag is acceptable.
7. Test reconnection and retry behaviour during writer failover.

### 4.4 Parameter and engine configuration

The blueprint's example cluster parameter group uses Aurora PostgreSQL 16 and includes:

```hcl
resource "aws_rds_cluster_parameter_group" "orders" {
  name   = "meridian-orders-aurora-pg16"
  family = "aurora-postgresql16"

  parameter {
    name         = "rds.force_ssl"
    value        = "1"
    apply_method = "immediate"
  }
  parameter {
    name         = "log_min_duration_statement"
    value        = "500"
    apply_method = "immediate"
  }
  parameter {
    name         = "idle_in_transaction_session_timeout"
    value        = "60000"
    apply_method = "immediate"
  }
  parameter {
    name         = "statement_timeout"
    value        = "15000"
    apply_method = "immediate"
  }
  parameter {
    name         = "shared_preload_libraries"
    value        = "pg_stat_statements"
    apply_method = "pending-reboot"
  }
}
```

This is an illustrative parameter-group fragment. Check the exact family against the selected Aurora PostgreSQL engine version. Review parameter mutability, reboot requirements, logging volume and application query behaviour in staging. Do not blindly apply a 500 ms slow-query threshold to every workload without assessing log volume and query shape.

Additional blueprint choices:

- I/O-Optimized for orders and payments; Standard for read-heavy catalogue. Revisit when I/O cost is roughly 25% of database spend.
- Customer-managed KMS key per cluster.
- TLS required; IAM database authentication may be used for administrative/workload access where supported and operationally suitable.
- Performance Insights enabled with 31-day retention; Enhanced Monitoring at 10-second granularity.
- Secrets Manager credentials rotated every 30 days in the blueprint. Validate engine/proxy rotation support and test rotation without disrupting applications.
- Flyway migrations run as a Kubernetes Job through a controlled release hook; expand-and-contract schema changes.

### 4.5 Security and networking

- Place DB subnets in private isolated/data subnets across the three AZs; no public accessibility.
- Attach a DB security group that accepts PostgreSQL TCP/5432 only from the relevant application/proxy security groups.
- Use KMS encryption at rest and TLS in transit (`rds.force_ssl=1`).
- Enable deletion protection for production clusters and apply approved backup retention.
- Use separate database roles per service and migration role; application roles should not own schemas or have superuser privileges.
- Store credentials in Secrets Manager; deliver to pods using the Phase 2 workload identity and External Secrets integration. Do not bake secrets into images, ConfigMaps or Git.
- Enable CloudTrail management events and database audit/connection logs appropriate to compliance scope. Protect log delivery and retention.

### 4.6 Schema migration strategy

Use Flyway or the approved migration framework, with a dedicated migration identity. Migration is a deployment dependency and must be backward-compatible across the rolling deployment window.

**Expand → migrate → contract:**

1. Release N: add nullable/new structures; keep old columns and behaviour.
2. Backfill in controlled batches with throttling and progress checkpoints.
3. Release N+1: application writes compatible old/new representation and reads new representation after verification.
4. Release N+2: remove old code path and only then drop obsolete schema.

Never combine a destructive schema change with the first application release that needs it. Do not use automatic destructive migration on application startup. Capture a pre-migration backup/restore point for high-risk changes and define a forward-fix plan; restoring a database can discard valid writes made after the restore point.

### 4.7 Terraform example – Aurora cluster

The following is an intentionally compact illustration, not a complete reusable module. The project module should add subnet groups, cluster instances, monitoring role, log exports, proxy, alarms, backup policy, tags, deletion protection, secret rotation, parameter groups, and Global Database configuration.

```hcl
resource "aws_rds_cluster" "orders" {
  cluster_identifier              = "meridian-orders-prod"
  engine                          = "aurora-postgresql"
  engine_version                  = var.aurora_postgresql_version
  database_name                   = "orders"
  master_username                 = "orders_admin"
  manage_master_user_password     = true
  storage_encrypted               = true
  kms_key_id                      = var.orders_kms_key_arn
  db_subnet_group_name            = aws_db_subnet_group.data.name
  vpc_security_group_ids          = [aws_security_group.orders_db.id]
  db_cluster_parameter_group_name = aws_rds_cluster_parameter_group.orders.name
  backup_retention_period         = 35
  preferred_backup_window         = "06:00-07:00"
  preferred_maintenance_window    = "sun:07:00-sun:08:00"
  deletion_protection              = true
  copy_tags_to_snapshot           = true
  enabled_cloudwatch_logs_exports = ["postgresql"]
  apply_immediately               = false

  lifecycle {
    prevent_destroy = true
  }
}

resource "aws_rds_cluster_instance" "orders" {
  count                      = 3 # writer + 2 readers; verify promotion tiers and AZ spread
  identifier                 = "meridian-orders-prod-${count.index + 1}"
  cluster_identifier         = aws_rds_cluster.orders.id
  instance_class             = var.orders_instance_class
  engine                     = aws_rds_cluster.orders.engine
  engine_version             = aws_rds_cluster.orders.engine_version
  db_subnet_group_name       = aws_db_subnet_group.data.name
  monitoring_interval        = 10
  performance_insights_enabled = true
  publicly_accessible        = false
  apply_immediately          = false
}
```

**Implementation notes:** confirm current AWS provider schema and Aurora engine version; set instance AZs/promotion tiers explicitly in the actual module; choose Standard vs I/O-Optimized per cluster; configure Global Database separately; do not hardcode admin passwords; test `manage_master_user_password` compatibility with the selected provider and rotation approach. `prevent_destroy` is a guardrail, not a backup.

---

## 5. DynamoDB architecture

### 5.1 Workloads and capacity mode

[Blueprint] DynamoDB serves carts, idempotency keys and rate-limit counters. The baseline is on-demand capacity, a Global Table replicated to `us-west-2`, and TTL enabled. This is intended for bursty key-value access without pre-provisioning a fixed request rate.

Do not put strongly relational order, payment or inventory-ledger transactions into DynamoDB merely because it scales. Select DynamoDB when the access pattern is known and key-based, and design the item model before the table.

### 5.2 Table and key design

Potential logical tables (the blueprint summary refers to two tables; this chapter's examples are logical access patterns and do not authorize creating extra physical tables without ADR):

- `cart`: partition key `PK = USER#<userId>`, sort key `SK = CART#<cartId>` or line-item discriminator. Store cart version, currency, item quantities, update time and expiry metadata.
- `idempotency`: partition key `PK = IDEMP#<tenant>#<operation>#<key>`, with status, request hash, response reference, created/expiry time. Use conditional writes to claim a key exactly once.
- Rate-limit counters may be a separate table or a carefully modelled item family. Avoid a single hot partition for global counters; use time buckets and key sharding where exact global serialization is not required.

Key design rules:

1. Begin with access patterns (get cart by user, list cart lines, claim idempotency key, fetch operation result).
2. Avoid scans in synchronous request paths.
3. Distribute partition-key traffic; a single celebrity key or global counter can become hot.
4. Keep item size bounded and avoid unbounded nested maps/lists.
5. Use sparse GSIs only when a real alternate query is required; account for index write amplification and projection size.
6. Use conditional expressions (`attribute_not_exists`, version comparison) for concurrency control.
7. Add TTL as asynchronous garbage collection, not an exact-time workflow scheduler.

### 5.3 Illustrative item and conditional write

```json
{
  "PK": "IDEMP#tenant-42#checkout#k-abc123",
  "SK": "REQUEST",
  "requestHash": "sha256:...",
  "status": "IN_PROGRESS",
  "createdAt": "2026-12-18T09:00:00Z",
  "expiresAt": 1797584400
}
```

Claim an idempotency key with a conditional `PutItem` (`attribute_not_exists(PK)`). If the condition fails, read the existing record and compare request hash/status. A reused key with a different request body is a conflict, not a successful replay. Store enough outcome metadata to return the same logical response after a retry. TTL deletion is eventual; application code must treat expired records correctly even before the physical item disappears.

### 5.4 Indexes and partitioning

Use a GSI only when the query cannot be served by the base key. Example: `GSI1PK = USER#<userId>` and `GSI1SK = UPDATED#<timestamp>` for a cart listing by update time. Do not add indexes “just in case.” Each GSI has its own throughput/partition distribution implications and may lag behind base-table writes.

Use on-demand first as specified, but monitor `ConsumedReadCapacityUnits`, `ConsumedWriteCapacityUnits`, `ThrottledRequests`, `SystemErrors`, `SuccessfulRequestLatency`, and hot-key indicators. On-demand mode does not remove partition-key design limits or all sudden-spike ramp considerations. Pre-warm/coordinate for predictable exceptional traffic where AWS guidance and account quotas require it.

### 5.5 Global Tables and consistency

The blueprint's Global Table is a multi-Region recovery mechanism. Global Tables support consistency modes with materially different guarantees. Confirm and explicitly configure the mode before creation; do not assume “global” means synchronous or conflict-free. Under eventual replication, concurrent writes to the same item in multiple Regions can conflict. Define a single-writer Region per entity or an application conflict strategy for each replicated table. Keep cart and idempotency operations' regional write ownership explicit.

### 5.6 Backup and recovery

- Enable point-in-time recovery with 35-day window per blueprint.
- Use on-demand backups for change points where needed.
- Protect backup copies in the backup-vault account and test restore into an isolated table/account.
- Global Tables are replication, not a point-in-time backup: a bad write or deletion can propagate. PITR/backups protect against logical corruption; replication protects availability.
- Restore procedures create a new table; cut over clients through configuration/alias/controlled deployment after validating keys, indexes, streams, TTL and IAM.

### 5.7 Terraform example

```hcl
resource "aws_dynamodb_table" "idempotency" {
  name         = "meridian-idempotency-prod"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "PK"
  range_key    = "SK"

  attribute { name = "PK" type = "S" }
  attribute { name = "SK" type = "S" }

  ttl {
    attribute_name = "expiresAt"
    enabled        = true
  }

  point_in_time_recovery {
    enabled = true
  }

  server_side_encryption {
    enabled     = true
    kms_key_arn = var.dynamodb_kms_key_arn
  }

  stream_enabled   = true
  stream_view_type = "NEW_AND_OLD_IMAGES"
  deletion_protection_enabled = true

  tags = local.common_tags
}
```

This fragment does not define replicas or Global Table configuration. Use the current provider's `aws_dynamodb_table_replica` / Global Table resource model appropriate to the pinned provider version; do not combine incompatible legacy and current resource patterns.

---

## 6. ElastiCache for Valkey

### 6.1 Two blueprint clusters

| Cluster | Purpose | Event-peak-safe proposed size |
|---|---|---|
| `sessions-cart` | Session data and cart read-through | 3 shards; `cache.r7g.xlarge` (about 78 GiB) per node; 1 primary + 2 replicas per shard |
| `hot-cache` | Product pages, prices, promotions and search results | 4 shards; `cache.r7g.2xlarge` (about 211 GiB) per node; 1 primary + 2 replicas per shard |

These are planning sizes, not a measured memory/throughput guarantee. The blueprint estimates about 50 GB live data for sessions/cart and about 100 GB working set for hot cache. Include fragmentation, replication, key overhead, eviction policy, failover headroom and growth when sizing.

### 6.2 Cache-aside and read-through patterns

- **Cache-aside:** service reads Valkey; on miss it reads the authoritative store and populates cache with a bounded TTL.
- **Read-through:** a cache abstraction fetches from source on miss; use only where the application library and invalidation semantics are well understood.
- **Write-through:** update source of truth, then invalidate/update cache after commit. Never acknowledge a critical business write solely because a cache write succeeded.
- **Stale-while-revalidate:** serve a bounded-stale catalogue representation while asynchronously refreshing it; do not use for inventory availability or payment status unless the business explicitly accepts it.

Cache keys should be namespaced by service, schema version, tenant and entity identifier. TTLs must reflect freshness and privacy requirements. Use jitter to avoid synchronized expiry; guard against cache stampedes with request coalescing, locks with bounded lease, or stale fallback. Do not cache secrets, payment card data, or data whose authorization context is not part of the key.

### 6.3 Replication and failover

Within a cluster, each shard has a primary and replicas. Replicas improve read scale and availability, but replication is asynchronous. A primary failure triggers promotion; clients must reconnect and tolerate a short period of unavailable or stale data. Multi-AZ placement and automatic failover must be enabled and verified.

For regional sessions replication, the blueprint proposes a Valkey Global Datastore for `sessions-cart`; the hot cache starts cold in DR and warms after failover. Global Datastore replication is asynchronous, so session updates can be lost within the measured replication lag. Do not use this as the authoritative copy of orders, payment intents, stock or reservations.

### 6.4 Cache failure modes

- **Cache unavailable:** bypass only for safe reads; apply concurrency limits and DB protection to prevent a thundering herd.
- **Evictions:** inspect memory, `evicted_keys`, TTL distribution and hot keys; add shards or fix key/TTL design.
- **Hot shard:** distribute keyspace, break up large hot keys and avoid global counters.
- **Stale value:** invalidate after commit using event/outbox pattern; include entity version to reject older asynchronous updates.
- **Stampede:** jitter TTL, use single-flight and rate limit refresh.

### 6.5 Illustrative Terraform

```hcl
resource "aws_elasticache_replication_group" "hot_cache" {
  replication_group_id       = "meridian-hot-cache-prod"
  description                = "Catalogue and search result cache"
  engine                     = "valkey"
  engine_version             = var.valkey_engine_version
  node_type                  = "cache.r7g.2xlarge"
  num_node_groups            = 4
  replicas_per_node_group    = 2
  automatic_failover_enabled = true
  multi_az_enabled           = true
  at_rest_encryption_enabled = true
  transit_encryption_enabled = true
  kms_key_id                 = var.valkey_kms_key_arn
  subnet_group_name          = aws_elasticache_subnet_group.data.name
  security_group_ids         = [aws_security_group.valkey.id]
  snapshot_retention_limit   = 1
  snapshot_window            = "05:00-06:00"
  apply_immediately          = false
}
```

Check current provider support for Valkey engine, parameter groups, cluster mode, shard count, Global Datastore resources, log delivery and snapshot settings. The actual module should include alarms, parameter groups, maintenance windows, auth token/user groups where applicable, and lifecycle protections.

---

## 7. Amazon MSK / Kafka

### 7.1 Role and topology

MSK carries order, inventory, catalogue and clickstream events. The blueprint baseline is six `kafka.m7g.xlarge` brokers, two per AZ, replication factor 3, and tiered storage. Expected event throughput is 15 MB/s average and 45 MB/s at event peak. The broader event count estimate is 15,000/s normal and 45,000/s peak.

Kafka is an asynchronous integration backbone, not a replacement for a synchronous transaction where the caller needs an immediate commit result. Producers publish domain facts after the source transaction commits. Consumers maintain independent progress through consumer-group offsets.

### 7.2 Topic design

Illustrative topic catalogue:

| Topic | Key | Example events | Retention / policy |
|---|---|---|---|
| `orders.v1` | `orderId` | OrderPlaced, OrderCancelled, OrderPaid | Durable business event retention; replay window agreed with owners |
| `inventory.v1` | `skuId` or reservation aggregate key | InventoryReserved, ReservationReleased, StockAdjusted | Preserve per-SKU ordering where required |
| `catalogue.v1` | `listingId` | ListingCreated, PriceChanged, ListingRemoved | Rebuildable projection source subject to retention |
| `payments.v1` | `paymentIntentId` | PaymentAuthorized, PaymentFailed, RefundCompleted | Restricted payload; no PAN or sensitive card data |
| `clickstream.v1` | `visitor/session` key | PageViewed, SearchPerformed | High volume; PII minimisation and bounded retention |

Version schemas using a schema registry or an agreed schema governance mechanism. Prefer additive, backward-compatible evolution. Do not rename fields, change semantic meaning or reuse an event type without a new version/compatibility review.

### 7.3 Partitions and replication

Partition count controls parallelism and ordering scope. Choose the partition key based on the aggregate whose order matters. A key such as `orderId` keeps events for one order in a partition; `skuId` keeps stock events for a SKU ordered, but can create a hot partition for viral SKUs. Partition counts should be based on producer throughput, consumer parallelism, retention/replay and broker capacity, then validated in load tests. The blueprint does not specify exact partition counts; do not invent a committed value.

Replication factor 3 is the blueprint baseline. Configure producer acknowledgements and in-sync replica requirements for the required durability; monitor under-replicated partitions and offline partitions. Acknowledgement semantics, `min.insync.replicas`, idempotent producer support and transaction use must be aligned. Replication factor alone does not prevent acknowledged data loss if producer durability settings are weak.

### 7.4 Producer and consumer design

Producers:

- Use idempotent producer mode where supported by the client and broker configuration.
- Set delivery timeout, request timeout, retries and batch/linger settings based on latency SLOs.
- Do not publish before the source DB commit.
- Prefer transactional outbox: write business row and outbox row in the same DB transaction; a relay publishes outbox events and marks delivery. Duplicate publication is expected and consumers deduplicate.

Consumers:

- Commit offsets only after durable processing succeeds.
- Make handlers idempotent using event ID / aggregate version / processed-event table.
- Use bounded retries with exponential backoff and jitter.
- Route poison messages to a dead-letter topic with alerting and replay controls.
- Scale consumers based on per-partition lag, not only CPU.
- Handle rebalances, duplicate delivery and out-of-order events explicitly.

Kafka delivery is generally at-least-once in common application patterns. Exactly-once semantics are bounded to specific Kafka transactional processing patterns; they do not automatically make a side effect in Aurora, DynamoDB, payment processor or email exactly once.

### 7.5 Disaster recovery

The blueprint specifies MSK Replicator for order and inventory topics to `us-west-2`, with asynchronous replication and expected RPO seconds to minutes, and a target recovery time around 10 minutes. These are planning targets only. Replication lag, topic configuration, consumer offsets, ACLs, schema metadata, cluster capacity and application endpoint cutover must be tested. Replication factor 3 across AZs protects within one Region; MSK Replicator addresses cross-Region continuity; neither is a substitute for immutable business records in the source database.

### 7.6 CLI verification

```bash
aws kafka list-clusters-v2 --region us-east-1
aws kafka describe-cluster-v2 --cluster-arn "$MSK_CLUSTER_ARN" --region us-east-1
aws kafka get-bootstrap-brokers --cluster-arn "$MSK_CLUSTER_ARN" --region us-east-1
```

Use a Kafka client from an approved private EKS diagnostic pod to inspect topic metadata, consumer groups and lag. Do not expose brokers publicly or paste SASL credentials into shell history. Use Secrets Manager / IAM-based authentication according to the selected MSK mode.

---

## 8. Amazon OpenSearch Service

### 8.1 Purpose and sizing

OpenSearch provides product and seller search. The blueprint baseline is:

- Three dedicated master nodes: `m7g.large.search`.
- Six data nodes: `r7g.2xlarge.search`, two per AZ.
- 12 primary shards and 2 replicas (therefore 36 shard copies for that index set).
- Approximately 270 GB primary data and one full copy per AZ as the sizing rationale.

Treat shard count as an initial blueprint estimate, not a universal recommendation. Measure document size, query fan-out, shard size, segment count, merge pressure, heap, disk watermark and ingest rate. Too many small shards waste heap and file descriptors; too few oversized shards reduce parallelism and make recovery slow.

### 8.2 Indexing architecture

Catalogue is the system of record in Aurora. A consumer reads catalogue events and writes a denormalised search document to OpenSearch. Search results are a projection and may be eventually consistent. A user placing an order must revalidate price, availability and seller state with authoritative services; never trust a stale search document for a transaction.

Use versioned indices and aliases:

- `products-v1-2026-12` (physical index)
- `products-read` (read alias)
- `products-write` (write alias)

Mappings should be explicit for keyword identifiers, text fields with analyzers, numeric price, currency, timestamps, facets and nested structures only where justified. Avoid uncontrolled dynamic mapping that turns arbitrary input into field explosion. Define analyzers, normalizers and synonyms through reviewed index templates.

### 8.3 Reindexing and zero-downtime cutover

1. Create new index with versioned mapping/template.
2. Bulk reindex from the authoritative catalogue snapshot.
3. Replay change events from a known checkpoint while maintaining idempotent document versions.
4. Compare counts, sampled documents, query relevance and latency.
5. Atomically switch aliases.
6. Keep old index for a rollback window, then delete under retention policy.

### 8.4 Availability and recovery

Distribute data nodes across AZs and use replicas. The blueprint proposes hourly snapshots to S3, cross-Region copy, and DR recovery by restoring a snapshot or rebuilding from catalogue. Expected RPO is about one hour and target RTO 60–90 minutes (Tier 1 allows two hours), all subject to drill evidence. Cross-cluster replication can reduce data lag but remains asynchronous. Snapshots are the recovery safety net; a rebuildable index can be recreated from source data if mappings and ingestion code are preserved.

### 8.5 CLI verification

```bash
aws opensearch list-domain-names --region us-east-1
aws opensearch describe-domain --domain-name "$DOMAIN" --region us-east-1
aws opensearch describe-domain-config --domain-name "$DOMAIN" --region us-east-1
```

Call the cluster APIs only from an authorised network path and with the approved SigV4/IAM or fine-grained access method. Inspect `_cluster/health`, `_cat/nodes`, `_cat/shards`, `_cluster/allocation/explain`, index stats and slow logs. Red cluster means unassigned primary shards; yellow commonly means replica allocation issues. Disk watermarks can block writes even when nodes appear healthy.

---

## 9. Amazon S3 data architecture

### 9.1 Bucket layout from the blueprint

| Bucket family | Content | Controls / lifecycle |
|---|---|---|
| `meridian-media-prod` | Product images served through CloudFront origin access control | Block public access; CRR to `us-west-2`; Intelligent-Tiering after 30 days |
| `meridian-lake-raw` | Clickstream and CDC output from Firehose and MSK | Iceberg/raw data; 13 months hot then Glacier Instant Retrieval per blueprint assumption |
| `meridian-lake-curated` | Modeled BI and ML tables | Lake Formation permissions; no direct production DB access |
| `meridian-logs-<account>` | CloudTrail, ALB, VPC Flow Logs, WAF logs | Log archive account; Object Lock compliance mode for 1 year; expire after 7 years per blueprint audit assumption |
| `meridian-tfstate-<account>` | Terraform state | Versioning, KMS, CRR; access only by approved Terraform roles |

Terraform state bucket management belongs to the Phase 4 bootstrap and governance boundary. Phase 6 documents its role in the data platform but must not create a competing state backend or modify the existing state design.

### 9.2 Storage classes and lifecycle

- **S3 Standard:** frequently accessed objects.
- **Intelligent-Tiering:** unknown/changing access patterns where monitoring overhead is justified; use only supported object-size and feature combinations.
- **Standard-IA / One Zone-IA:** infrequent access with retrieval and minimum-duration trade-offs; One Zone-IA is not appropriate for irreplaceable single-copy data.
- **Glacier Instant Retrieval / Flexible Retrieval / Deep Archive:** progressively cheaper archive classes with retrieval latency and restore costs. The blueprint specifically names Glacier Instant Retrieval for older lake data; confirm analytics query needs before transition.

Lifecycle policy should be based on object age, tags/prefix, retention and legal hold. Do not expire source events before replay, audit, privacy or legal requirements allow it. Incomplete multipart uploads should be cleaned up. Abort rules and noncurrent-version expiration must not undermine recovery.

### 9.3 Encryption and access

- Block Public Access at account and bucket levels.
- Use bucket-owner-enforced object ownership and disable ACLs unless a documented integration requires them.
- Use SSE-KMS for restricted datasets; select key policy and grants to match service principals and cross-account replication.
- Enforce TLS in bucket policies (`aws:SecureTransport` false deny).
- Restrict write/read by IAM role, prefix, access point and VPC endpoint where appropriate.
- Enable server access logging or CloudTrail data events for high-value buckets according to audit/cost policy.
- Use Object Lock only after retention mode/period is legally approved; compliance mode is intentionally difficult or impossible to shorten.
- Use versioning for recovery. Replication requires versioning on source and destination; replication permissions and KMS key permissions must be correct.

### 9.4 Replication and data lake

The blueprint proposes S3 Cross-Region Replication (CRR), with Replication Time Control for selected critical buckets and an expected 15-minute RPO target. Replication is asynchronous; RTC's SLA is not a guarantee that every object is instantly available in the other Region. Monitor replication metrics and failed operations. Replication does not protect against all logical deletes/corruption unless delete-marker/versioning/Object Lock controls are designed accordingly.

Use a medallion-style lake flow:

```mermaid
flowchart LR
  SRC[MSK / Firehose / CDC] --> RAW[S3 raw zone]
  RAW --> GLUE[AWS Glue catalog / ETL]
  GLUE --> CUR[S3 curated Iceberg tables]
  CUR --> LF[Lake Formation permissions]
  LF --> ATH[Athena / BI / ML]
```

Raw data should be append-oriented and immutable where practical. Curated tables are reproducible transformations. Define schema evolution, partition strategy (avoid excessive small partitions), compaction, data quality, lineage and deletion propagation. Apply tokenisation/pseudonymisation and field minimisation before broad analytics access.

---

## 10. Commerce data flows and consistency

### 10.1 Order placement flow

```mermaid
sequenceDiagram
  participant C as Client
  participant O as Orders service
  participant I as Inventory service
  participant P as Payments gateway (prod-payments)
  participant DB as Aurora / DynamoDB
  participant K as MSK
  participant X as Consumers
  C->>O: POST /orders + idempotency key
  O->>DB: Claim idempotency key (conditional write)
  O->>I: Reserve SKU quantities
  I->>DB: Durable reservation transaction
  I-->>O: Reservation ID + expiry
  O->>P: Create/authorise payment intent
  P->>DB: Persist payment intent / processor reference
  P-->>O: Authorisation result
  O->>DB: Commit order + outbox in one transaction
  O-->>C: Order response
  DB->>K: Outbox relay publishes OrderPlaced
  K->>X: Fulfilment, email, analytics, projections
```

This is a conceptual flow. Payment processor interactions, compensation and order state transitions require a separate saga design and explicit timeout/unknown-outcome handling. Do not assume a network timeout means a payment failed; query the processor using the stable idempotency/reference key before retrying a charge.

### 10.2 Inventory reservation and no-overselling invariant

**Invariant:** available-to-promise quantity must never become negative, and the platform must not confirm more valid reservations than the stock ledger permits.

The blueprint page 46 describes a Valkey `DECR` first, asynchronous persistence to Aurora, and periodic reconciliation. That can be a useful low-latency admission optimisation, but it is not sufficient by itself as the durable correctness boundary: cache loss, failover, duplicate requests, consumer lag, message loss or concurrent retries can create a gap between cache and durable state.

**Recommended ADR-006-02:** make a durable reservation ledger authoritative. Use an Aurora transaction with conditional stock update/row lock and reservation record (or a carefully modelled DynamoDB conditional transaction if the inventory aggregate is deliberately moved there). The operation must be atomic and idempotent. Valkey may reject obvious oversubscription early or accelerate reads, but it must not independently authorise a final reservation. Publish `InventoryReserved` through a transactional outbox after the ledger commit. Update cache from committed events and reconcile it against the ledger.

Illustrative relational transaction:

```sql
BEGIN;

UPDATE inventory_stock
   SET available_quantity = available_quantity - :qty,
       version = version + 1,
       updated_at = now()
 WHERE sku_id = :sku_id
   AND available_quantity >= :qty;

-- Application checks affected row count = 1; otherwise rollback / return unavailable.
INSERT INTO inventory_reservation
  (reservation_id, order_id, sku_id, quantity, status, expires_at, idempotency_key)
VALUES
  (:reservation_id, :order_id, :sku_id, :qty, 'HELD', :expires_at, :idempotency_key);

INSERT INTO outbox_event (event_id, aggregate_id, event_type, payload, created_at)
VALUES (:event_id, :sku_id, 'InventoryReserved', :payload, now());

COMMIT;
```

Use a unique constraint on idempotency key / reservation identity. If the stock update affects zero rows, no reservation is committed. The application must retry deadlocks/serialization failures with a bounded retry budget, not blindly retry every SQL error. For very hot SKUs, benchmark lock contention and consider partitioning/cell strategy only after proving the bottleneck.

Reservation expiry: a scheduled worker identifies expired holds, atomically transitions `HELD` to `EXPIRED`, restores available quantity exactly once and writes an outbox event. Duplicate expiry messages must be harmless. A reconciliation process compares ledger totals, stock projection and Valkey counters, reports drift, and repairs derived values from the durable ledger. It must never “correct” the ledger from a cache counter.

### 10.3 Payment flow and PCI boundary

- Payment intent and refund state live in the payment bounded context in the dedicated `prod-payments` account.
- Payment service communicates with an external processor using tokenised references and processor APIs.
- Meridian must not store PAN or sensitive authentication data. Do not put card data into Aurora, DynamoDB, Kafka payloads, logs, traces, S3, support tickets or DLQs.
- Minimise cross-account access: only the approved payment service interface and event contracts cross the boundary.
- Network egress to the processor follows the Phase 3 Network Firewall allowlist; use TLS and certificate validation.
- Separate KMS keys, secrets, IAM roles, logs and operational permissions for the payment account.
- Do not copy payment database snapshots into a general-purpose data account. Backup copy targets must retain payment account isolation and approved PCI scope.

### 10.4 Catalogue and search flow

Catalogue writes commit in Aurora and emit versioned events. Consumers update OpenSearch and Valkey asynchronously. A stale index/cache can affect browsing but cannot be used to authorise a purchase price or stock quantity. Use entity version numbers and idempotent projection handlers so older events cannot overwrite newer documents.

### 10.5 Consistency patterns

| Pattern | Use | Key control |
|---|---|---|
| ACID transaction | Order/inventory/payment state inside one DB boundary | Constraints, isolation, short transactions |
| Transactional outbox | DB change plus event publication | Outbox row committed with business row |
| Idempotency key | Client/API retries and duplicate delivery | Conditional create + stable request hash |
| Saga / compensation | Cross-service checkout | Explicit state machine, timeout and reconciliation |
| Cache invalidation | Derived hot data | Commit then publish versioned invalidation |
| CQRS projection | OpenSearch / analytics | Replayable source, lag monitoring, rebuild path |
| Optimistic concurrency | DynamoDB or API entity updates | Version condition / ETag |

Do not claim distributed ACID across Aurora, DynamoDB, MSK and the payment processor. Use a saga and make intermediate states visible. Retry only operations designed to be idempotent. Apply exponential backoff with jitter, deadlines and a retry budget to avoid retry storms.

---

## 11. Security, IAM, KMS and network controls

### 11.1 Identity model

- Human access: IAM Identity Center permission sets and just-in-time elevation from Phase 1/2.
- Terraform: GitHub Actions OIDC with separate plan/apply roles; no static AWS access keys.
- EKS workloads: EKS Pod Identity or the established workload identity model; each service role receives only the required actions/resources.
- Database: distinct database principals per service; no shared superuser account for applications.
- Replication/backup: service-linked roles and narrowly scoped cross-account roles with explicit trust and KMS grants.

### 11.2 KMS key strategy

Use customer-managed keys according to data classification and account boundary. Blueprint calls for a key per Aurora cluster. Separate key policies from IAM identity policies; validate both. Enable rotation where supported and approved. For cross-Region replicas, use Region-appropriate keys and ensure replication principals can use source decrypt and destination encrypt permissions. Multi-Region KMS keys can simplify selected use cases but are not interchangeable with a single regional key ARN in every service configuration.

### 11.3 Secrets Manager

Store DB credentials, MSK credentials where applicable, and external processor secrets in Secrets Manager. Use resource policies only where cross-account access is required. Rotate credentials with tested dual-user or alternating-user strategy if the engine/proxy requires it. Alert on rotation failure and secret age. Applications fetch secrets at runtime through approved secret integration; do not inject credentials into container build args or Git.

### 11.4 Network architecture

- Data stores use private subnet groups in three AZs.
- Database/cache/broker/search security groups accept only from approved application or proxy security groups.
- No public IPs or public endpoints for data plane unless a formally approved service exception exists.
- Use VPC endpoints for S3, DynamoDB, Secrets Manager, KMS, CloudWatch and other supported AWS APIs where Phase 3 architecture provides them.
- Use Transit Gateway / controlled cross-account routing for approved service access; avoid broad transitive trust.
- Private DNS resolution and TLS certificate validation must be tested from EKS namespaces.
- Flow Logs and CloudTrail provide network/API evidence; they do not replace database audit logs.

### 11.5 Payment data boundary

Keep payment infrastructure and data in `prod-payments`. Avoid replicating sensitive operational access into general platform accounts. Token/reference data remains sensitive and must be protected even though it is not PAN. Compliance scope and SAQ A-EP assumptions in the blueprint require assessor validation; this chapter is not a PCI compliance attestation.

---

## 12. Terraform implementation and repository integration

### 12.1 Existing repository architecture

The blueprint Section 5, pages 30–32, defines:

| Repo | Responsibility |
|---|---|
| `infra-modules` | Versioned reusable Terraform modules, e.g. VPC/data modules |
| `infra-live` | Account/Region/stack-specific module calls and inputs |
| `infra-bootstrap` | Control Tower, AFT, state buckets, OIDC roles; rare changes |
| `infra-policy` | OPA/Conftest, Checkov and tagging rules |

The Terraform layer sequence is exactly:

| Layer | Folder | Phase 6 relevance |
|---|---|---|
| `00` | `00-baseline` | KMS, IAM, Config, GuardDuty, tags |
| `10` | `10-network` | VPC, subnets, endpoints, TGW, DNS |
| `20` | `20-eks` | EKS identity and node foundation (already completed) |
| `30` | `30-eks-addons` | External Secrets / platform integration (already completed baseline) |
| `40` | `40-data` | Aurora, Valkey, OpenSearch, MSK, S3, backup plans |
| `50` | `50-edge` | CloudFront/WAF/ACM/Shield; not Phase 6 ownership |
| `60` | `60-services/<name>` | Per-service IAM, queues, S3 prefix and service-level resources |

Each stack is an independent Terraform state. Do not collapse the data plane into one giant state. Use Terragrunt dependencies to consume outputs from the network, baseline and account layers. The blueprint describes around 90 independent stacks overall.

Illustrative live layout:

```text
infra-live/
  prod-apps/
    us-east-1/
      40-data/
        aurora-orders/terragrunt.hcl
        aurora-inventory/terragrunt.hcl
        aurora-catalogue/terragrunt.hcl
        aurora-identity/terragrunt.hcl
        valkey-sessions-cart/terragrunt.hcl
        valkey-hot-cache/terragrunt.hcl
        opensearch-catalogue/terragrunt.hcl
        msk-commerce/terragrunt.hcl
        s3-data-lake/terragrunt.hcl
        backup-policies/terragrunt.hcl
  prod-payments/
    us-east-1/
      40-data/
        aurora-payments/terragrunt.hcl
```

This is a proposed illustrative folder expansion, not confirmation that these exact folders already exist. Follow actual Phase 1 account naming and repository conventions. The five-cluster count remains subject to ADR-006-01.

### 12.2 State, locking and deployment

Use the Phase 4 S3 remote-state backend, encryption, versioning and native S3 lockfile support as documented in the blueprint. Apply through GitHub Actions OIDC with distinct plan and apply roles. Require code review and policy checks. A data stack plan should show expected changes to a bounded set of resources only.

Run:

```bash
terraform fmt -check -recursive
terraform init -upgrade=false
terraform validate
terraform plan -out=tfplan
terraform show -no-color tfplan
```

Apply only through the approved protected workflow after reviewing the exact plan artifact. Do not run `terraform apply -auto-approve` from a developer laptop against production. Do not use `-target` as routine deployment strategy. Protect destructive data resources with lifecycle controls, deletion protection and backups; a Terraform state backup is not a database backup.

### 12.3 Policy gates

At minimum, enforce:

- Encryption at rest and TLS in transit.
- No public data endpoints / public DB accessibility.
- Approved subnet groups and security groups.
- Backup retention and PITR enabled for protected data.
- Deletion protection and tags on production resources.
- KMS keys and key policies reviewed.
- S3 Block Public Access, versioning and lifecycle controls.
- No secrets in Terraform variables, plans, logs or state output. Mark sensitive outputs and restrict state access.
- Cross-account / cross-Region replication policy checks.
- Cost estimate and quota checks for large instance changes.

---

## 13. AWS Console implementation guidance

Console procedures are for inspection, initial controlled setup in a sandbox, or approved break-glass operations. Production changes must follow Terraform and change control; manual edits will drift and may be reverted by automation.

### 13.1 Aurora

1. Open **Amazon RDS → Databases → Create database** (or inspect the existing cluster).
2. Select Amazon Aurora → PostgreSQL-compatible edition and the approved engine version.
3. Choose provisioned cluster and the approved instance class/count from the inventory; do not improvise sizing.
4. Select the Phase 3 DB subnet group across three AZs and the workload-specific security group.
5. Set encryption with the cluster-specific customer-managed KMS key; disable public access.
6. Configure backup retention, backup/maintenance windows, deletion protection, log exports and Performance Insights.
7. Create/verify cluster parameter and instance parameter groups; check pending-reboot flags.
8. Add readers with promotion tiers and verify AZ distribution.
9. Configure RDS Proxy where required, with Secrets Manager integration and least-privilege IAM role.
10. Verify endpoints, TLS, security group reachability, backup/PITR and CloudWatch alarms.

### 13.2 DynamoDB

1. Open **DynamoDB → Tables → Create table**.
2. Enter the approved partition/sort keys; use on-demand capacity as the blueprint baseline.
3. Add only justified GSIs/LSIs with explicit projection.
4. Enable PITR, encryption with the approved key, TTL and deletion protection.
5. Enable streams only when a documented consumer requires them.
6. Configure Global Table replica Region and consistency mode only after ADR approval.
7. Confirm table access through the service IAM role and VPC endpoint policy.

### 13.3 ElastiCache for Valkey

1. Open **ElastiCache → Valkey caches / Redis OSS caches** (console labels may change).
2. Select the approved replication-group / cluster-mode configuration, node class, shard count and replica count.
3. Select private subnet group, approved security group, Multi-AZ and automatic failover.
4. Enable encryption at rest and in transit; configure auth/user groups where required.
5. Set snapshots, maintenance window, parameter group, logs and alarms.
6. Configure Global Datastore only for the approved sessions workload; validate DR promotion procedure.

### 13.4 MSK

1. Open **Amazon MSK → Clusters → Create cluster**.
2. Select provisioned MSK, approved Kafka version and six broker baseline (subject to current instance availability and quotas).
3. Place two brokers in each of three AZs; choose private subnets and security groups.
4. Configure broker storage, encryption, client authentication, logging, monitoring and tiered storage.
5. Set topic-level partition/replication/retention policies through the approved Kafka administration process.
6. Configure MSK Replicator and validate target topic/offset behaviour in DR.

### 13.5 OpenSearch

1. Open **Amazon OpenSearch Service → Domains → Create domain**.
2. Select approved engine version, VPC-only deployment, three AZs, dedicated masters and six data nodes as baseline.
3. Configure storage, encryption, node-to-node encryption, HTTPS enforcement and fine-grained access control.
4. Set automated snapshot destination/permissions and log publishing.
5. Create index templates, aliases and mappings through version-controlled deployment automation.
6. Verify shard allocation, replica health and snapshot restore in non-production.

### 13.6 S3

1. Open **S3 → Buckets → Create bucket** in the correct account and Region.
2. Enable Block Public Access, versioning and SSE-KMS where required.
3. Configure bucket-owner-enforced object ownership, lifecycle, replication and Object Lock only when approved.
4. Apply least-privilege bucket policy and VPC endpoint restrictions.
5. Verify replication status, encryption, access logging/data events and retention controls.

---

## 14. AWS CLI implementation and verification

Use AWS CLI v2 with the existing SSO profile and least-privilege role. Commands below are read-oriented or controlled examples; substitute real identifiers from the account/Region outputs. Avoid passing secrets as command-line arguments.

### 14.1 Identity and region check

```bash
aws sts get-caller-identity --profile prod-readonly
aws configure get region --profile prod-readonly
```

Confirm the account and role before every command. The profile name is illustrative.

### 14.2 Aurora inspection

```bash
aws rds describe-db-clusters --region us-east-1 \
  --query 'DBClusters[].{Id:DBClusterIdentifier,Engine:Engine,Status:Status,Endpoint:Endpoint,Reader:ReaderEndpoint,Encrypted:StorageEncrypted,Backup:BackupRetentionPeriod}'

aws rds describe-db-instances --region us-east-1 \
  --query 'DBInstances[].{Id:DBInstanceIdentifier,Class:DBInstanceClass,AZ:AvailabilityZone,Status:DBInstanceStatus,Public:PubliclyAccessible}'

aws rds describe-db-cluster-parameters \
  --db-cluster-parameter-group-name "$PARAMETER_GROUP" --region us-east-1
```

Check cluster status, encryption, backup retention, public access, AZ spread and parameter apply status. Use `describe-events` and CloudWatch metrics during incidents.

### 14.3 DynamoDB inspection

```bash
aws dynamodb list-tables --region us-east-1
aws dynamodb describe-table --table-name "$TABLE" --region us-east-1
aws dynamodb describe-continuous-backups --table-name "$TABLE" --region us-east-1
aws dynamodb describe-time-to-live --table-name "$TABLE" --region us-east-1
```

Verify billing mode, key schema, indexes, encryption, stream state, replicas and PITR. Never use a production table scan as a casual diagnostic.

### 14.4 Valkey inspection

```bash
aws elasticache describe-replication-groups --region us-east-1
aws elasticache describe-cache-clusters --show-cache-node-info --region us-east-1
aws elasticache describe-snapshots --region us-east-1
```

Verify shard/node count, Multi-AZ, automatic failover, encryption, endpoints, snapshot retention and maintenance status.

### 14.5 MSK inspection

```bash
aws kafka list-clusters-v2 --region us-east-1
aws kafka describe-cluster-v2 --cluster-arn "$MSK_CLUSTER_ARN" --region us-east-1
aws kafka get-bootstrap-brokers --cluster-arn "$MSK_CLUSTER_ARN" --region us-east-1
```

Verify broker count, version, state, subnet/AZ distribution, storage, encryption, authentication and broker logs. Kafka topic/consumer checks require approved Kafka client tools from a private network location.

### 14.6 OpenSearch inspection

```bash
aws opensearch list-domain-names --region us-east-1
aws opensearch describe-domain --domain-name "$DOMAIN" --region us-east-1
aws opensearch describe-domain-config --domain-name "$DOMAIN" --region us-east-1
```

Verify VPC options, node counts, zone awareness, encryption, HTTPS, access policy, EBS and automated snapshot settings.

### 14.7 S3 inspection

```bash
aws s3api get-public-access-block --bucket "$BUCKET"
aws s3api get-bucket-versioning --bucket "$BUCKET"
aws s3api get-bucket-encryption --bucket "$BUCKET"
aws s3api get-bucket-lifecycle-configuration --bucket "$BUCKET"
aws s3api get-bucket-replication --bucket "$BUCKET"
aws s3api get-object-lock-configuration --bucket "$BUCKET"
```

Some APIs return `NoSuchConfiguration` when a feature is not configured. Treat this as a control gap only if that feature is required for the bucket's classification.

---

## 15. High availability, backups and disaster recovery

### 15.1 Distinguish the mechanisms

| Mechanism | What it protects against | What it does not prove |
|---|---|---|
| Multi-AZ / replica failover | Instance or AZ failure | Logical corruption recovery or Region recovery |
| Aurora storage replication | Storage durability and AZ fault tolerance | Historical point-in-time restore |
| Aurora Global Database | Regional continuity with low-lag secondary | Immutable backup or zero data loss in every unplanned failure |
| DynamoDB Global Tables | Multi-Region table availability | Protection from replicated bad writes/deletes |
| Valkey replication / Global Datastore | Cache availability and session continuity | Durable business record recovery |
| MSK replication factor | Broker/AZ failure | Cross-Region DR or application-side exactly-once processing |
| MSK Replicator | Cross-Region stream continuity | Database transaction consistency |
| OpenSearch replicas / CCR | Search availability and index replication | Source-of-truth recovery |
| S3 versioning / Object Lock | Object rollback/retention | Full application-level consistency |
| PITR / snapshots | Logical recovery to a prior point | Automatic failover or zero data loss |

### 15.2 Blueprint recovery targets by store

| Store | Local protection | Cross-Region mechanism | Blueprint expected RPO | Blueprint expected RTO |
|---|---|---|---|---|
| Aurora | PITR 35 days; daily snapshot | Aurora Global Database; secondary reader | Seconds (typically under 1 s lag in source estimate) | 1–5 min managed switchover; 15–30 min unplanned decision/process |
| DynamoDB | PITR 35 days | Global Table | Seconds | Client shift to other Region; described as near-instant, not guaranteed |
| Valkey | Daily snapshot | Global Datastore for sessions; hot cache cold start | Seconds for sessions | About 10 min |
| OpenSearch | Hourly snapshot to S3 | Restore snapshot or rebuild; CCR | About 1 hour | 60–90 min; Tier 1 allows 2 h |
| MSK | RF3 across AZs | MSK Replicator for order/inventory topics | Seconds to minutes | About 10 min |
| S3 | Versioning; Object Lock on critical buckets | CRR / RTC for selected buckets | About 15 min | Read from replica bucket, subject to replication state |

These are **design targets and estimates from the blueprint**, not AWS service-level guarantees. RPO is the amount of data loss the business is willing to accept; RTO is the time to restore the service. The actual result depends on replication lag, service quotas, application cutover, operator decision time, DNS/cache behaviour, data volume and successful drills.

### 15.3 Backup policy baseline

The blueprint specifies:

- AWS Backup daily snapshots for Tier 0/1 with 35-day retention.
- Monthly copies retained for one year.
- Cross-Region copies to `us-west-2` and to a locked backup-vault account.
- Vault Lock so production administrators cannot delete the protected copy.
- Aurora and DynamoDB PITR enabled, to the second, within a 35-day window.
- S3 versioning and Object Lock for critical buckets.
- Weekly isolated restore of the latest Aurora backup with row-count/integrity checks.
- A full restore estimate for an approximately 4 TB orders database of 45–60 minutes, to be confirmed by drill.

The detailed Phase 7/12 implementation must confirm service eligibility, backup plan resource assignments, vault policy, copy-region support, encryption key access and retention lock mode. Do not use a single account's administrator as the only custodian of backups.

### 15.4 Regional failover sequence

Blueprint Tier 0 target: 30 minutes, human-authorised and rehearsed quarterly.

1. Incident commander declares regional incident and authorises failover; avoid automatic failover on ambiguous signals.
2. Scale `us-west-2` EKS capacity and replicas using the prepared GitOps change (blueprint estimate: about five minutes).
3. Promote Aurora Global Database secondary using the approved managed failover process. For payments, reconcile in-flight processor authorisations before accepting new checkout traffic.
4. Change Route 53 Application Recovery Controller routing control / approved origin routing so CloudFront uses the DR internal ALB. Prepare DNS TTL (blueprint says 60 seconds in advance).
5. Verify synthetic browse, cart, checkout, payment, order read and inventory flows; inspect business and technical dashboards.
6. Confirm MSK consumer offsets, DynamoDB table routing, Valkey session state, OpenSearch freshness and S3 replication state.
7. Record data loss/lag, customer impact, decisions and evidence.
8. Rebuild the primary Region and plan failback as a separate controlled change. Failback is not a casual DNS flip.

### 15.5 Restore drills

- Weekly automated Aurora restore into an isolated account/environment; validate row counts, constraints, application smoke tests and elapsed time.
- Monthly DynamoDB PITR restore and key/index/TTL validation.
- Monthly S3 version restore and replication-failure simulation for a noncritical prefix.
- Quarterly MSK failover/consumer-offset test and OpenSearch restore/reindex exercise.
- Quarterly Aurora failover and connection recovery test.
- Full regional game day twice yearly according to the broader blueprint Section 12.8.

Maintain evidence: change/ticket ID, backup ARN/time, source and destination Region/account, operator, start/end time, integrity query output, RPO measured, RTO measured, failures and follow-up actions.

---

## 16. Open architecture decisions and assumptions

### ADR-006-01 – Aurora workload cluster count

**Status:** Proposed; requires architecture-owner confirmation.  
**Context:** Blueprint summary table states four Aurora clusters, but detailed workload inventory on pages 44–45 enumerates orders, inventory, catalogue, identity and payments (five). Payments is explicitly in `prod-payments`.  
**Options:** (A) four clusters with one workload combined; (B) five workload clusters with payment cluster isolated; (C) five logical clusters but one or more provisioned later.  
**Recommendation:** Preserve five logical bounded-context clusters, including payments in `prod-payments`, because this matches the detailed inventory and account-isolation principle. Do not provision until the authoritative Phase 1 account mapping and existing Phase 5/infra-live state inventory are checked.  
**Revisit trigger:** Confirmed repository/account inventory or explicit platform-owner decision.

### ADR-006-02 – Durable inventory reservation authority

**Status:** Proposed; requires business and architecture approval.  
**Context:** Blueprint Section 7.3 proposes Valkey `DECR` followed by asynchronous Aurora persistence. The handover explicitly requires no-overselling and forbids treating Valkey as durable truth. A cache-first async write alone cannot guarantee the invariant through cache loss, duplicate messages or consumer lag.  
**Recommendation:** Aurora inventory ledger is authoritative; atomically decrement available quantity conditionally, write reservation and outbox in one transaction. Valkey is a fast admission/read cache only. A committed reservation is emitted to Kafka after DB commit. Reconciliation derives cache values from the ledger. If an alternative durable ledger is chosen (e.g. DynamoDB conditional transaction), document ownership, transaction boundaries and consistency semantics before implementation.  
**Revisit trigger:** Hot-SKU load test proves Aurora row contention cannot meet the SLO; then evaluate a partitioned/cell design or a purpose-built durable reservation model, never a cache-only invariant.

### ADR-006-03 – DynamoDB Global Table consistency and write ownership

**Status:** Open.  
**Context:** Blueprint specifies Global Table to `us-west-2` but does not state the consistency mode or regional write policy.  
**Recommendation:** Declare table-by-table write ownership and consistency mode before creation. Prefer one active writer Region per item/entity unless concurrent multi-Region writes are explicitly required and conflict semantics are tested. PITR remains mandatory because replication can propagate logical mistakes.  
**Revisit trigger:** Business requires concurrent local writes from both Regions or RPO requirements change.

### ADR-006-04 – MSK partition counts and retention

**Status:** Open.  
**Context:** Blueprint defines six brokers, RF3 and throughput but not topic partition counts, exact retention or schema registry choice.  
**Recommendation:** Derive per-topic partitions from measured producer rate, key skew, consumer parallelism, retention and replay needs. Record schema compatibility policy.  
**Revisit trigger:** Load/soak tests and event contract review.

### ADR-006-05 – Data retention and privacy schedule

**Status:** Open.  
**Context:** Blueprint includes 13 months hot lake data and a seven-year log retention example; actual privacy, tax, consumer and payment requirements may differ by data class.  
**Recommendation:** Approve a data-class retention matrix with legal, privacy, security and finance before applying lifecycle expiration or Object Lock.  
**Revisit trigger:** Legal/compliance sign-off or regulation change.

### ADR-006-06 – Aurora Global Database / RDS Proxy DR endpoint strategy

**Status:** Open.  
**Context:** Each Region's proxy endpoint targets a cluster role; after Global Database promotion, application configuration must point to the new primary Region's write endpoint.  
**Recommendation:** Document endpoint/config switching and proxy target registration per Region; test connection behaviour and DNS/config cache expiry in failover drills.  
**Revisit trigger:** Actual Terraform module and application configuration review.

---

## 17. Monitoring, logging and alerting

Phase 11 will implement the common observability platform. Phase 6 defines minimum data signals and operational ownership.

| Service | Signals to monitor | Example alert intent |
|---|---|---|
| Aurora | CPU, freeable memory, connections, deadlocks, commit latency, read/write latency, replica lag, storage, failover events, Performance Insights top SQL | Writer saturation, lag over 1 s sustained, connection exhaustion, backup failure |
| RDS Proxy | Client/database connections, borrow latency/timeouts, session-pinned connections, target health | Pool exhaustion or pinning trend |
| DynamoDB | ThrottledRequests, consumed capacity, latency, system errors, hot key/partition indicators, replication lag | Throttles on checkout/idempotency path |
| Valkey | CPU, memory, evictions, replication lag, cache hit ratio, connections, latency, failover events | Evictions above 1% on hot-cache, memory pressure, failover |
| MSK | Under-replicated/offline partitions, broker CPU/disk/network, request latency, consumer lag, replication lag | Consumer lag grows continuously or ISR shrinks |
| OpenSearch | Cluster health, unassigned shards, JVM pressure, CPU, disk watermarks, indexing/search latency, rejected requests | Red cluster, disk watermark, query/index rejection |
| S3 | Replication pending/failed bytes, 4xx/5xx, request metrics, storage by class, object lock/retention controls | Replication delay breaches objective; unexpected public access/config drift |

Alert thresholds should be service-tier and SLO aware. Avoid paging on every transient spike. Page for customer-impacting risk or loss of recovery protection; create tickets for capacity trends and cost drift. Include runbook link, owning squad, dashboard, query/command and escalation path in each page.

### 17.1 Logs and audit

- Aurora PostgreSQL logs and Performance Insights; avoid logging bind values containing sensitive data.
- MSK broker logs and consumer structured logs with event ID, topic, partition and offset.
- OpenSearch slow logs and audit logs where enabled.
- S3 data events for critical buckets; CloudTrail management events for control-plane changes.
- Correlate requests through trace IDs and event IDs; never place secrets or payment card data in logs.

### 17.2 Operational runbook skeleton

Every page-triggering alert should document:

1. Meaning and customer impact.
2. Service tier and SLO/error-budget effect.
3. First three checks (dashboard, CLI/API, application trace).
4. Common causes and safe mitigations.
5. Actions that are prohibited (e.g. flush cache, delete topic, force promote without approval).
6. Escalation owner and incident commander criteria.
7. Recovery verification and evidence to capture.
8. Follow-up / post-incident review template.

---

## 18. Cost optimisation and capacity planning

### 18.1 Blueprint cost baseline

The blueprint estimates approximately USD 450,000/month AWS spend. It attributes roughly USD 62,000/month to Aurora PostgreSQL, USD 31,000/month to ElastiCache/OpenSearch/MSK combined, and USD 14,000/month to S3/DynamoDB/EBS. These are list-price/commitment planning estimates, not current quotes or actual bills.

### 18.2 Cost controls

- Right-size Aurora based on CPU, memory, IOPS, query plans and failover capacity; do not reduce readers below tested failover needs.
- Re-evaluate Aurora I/O-Optimized versus Standard against the actual I/O share and workload profile.
- Use reader endpoints for safe read workloads; avoid sending consistency-sensitive reads to lagging replicas.
- Keep Valkey TTLs and memory efficiency under review; avoid oversized cached objects and unbounded key growth.
- Use MSK tiered storage and right-size broker count/volume from measured throughput and retention; do not reduce RF3 on production money-path topics without ADR.
- Right-size OpenSearch shards/nodes; avoid oversharding and retain only necessary replicas for the tier.
- Use S3 lifecycle, Intelligent-Tiering, compression, Iceberg compaction and partition pruning; monitor retrieval charges.
- Use DynamoDB on-demand for spiky workloads; assess provisioned/auto scaling only when steady-state patterns justify it.
- Set budgets, anomaly detection, cost allocation tags and per-squad ownership. Tag account, environment, service, owner, data classification and cost centre according to Phase 1 conventions.

### 18.3 Capacity triggers from blueprint

| Signal sustained at peak | First response | Next step if insufficient |
|---|---|---|
| Aurora writer CPU >60% | Move up one class, tune indexes, move eligible reads to readers | Split by function; evaluate cells later |
| Aurora reader lag >1 s | Reduce long queries; route consistency-sensitive reads to writer | Add readers / isolate reporting |
| Orders storage >8 TB or write rate >10,000 tx/s | Monthly partitioning and archive old history to S3 | Cells or evaluate Aurora Limitless Database |
| Hot-cache evictions >1% | Add shard | Review TTL/key sizes |
| Kafka disk or network >60% | Add brokers / tiered storage | Split clusters by data class |

These are blueprint decision triggers, not automatic scaling alarms or service quotas. Confirm metrics, duration and workload-specific SLO before action.

### 18.4 Event readiness

The blueprint recommends pre-scaling for known events. Cache, search and broker scaling can take longer than application pod scaling. Capacity reviews should begin weeks before Black Friday, include external payment processor capacity, quotas, connection budgets, replication lag and restore readiness. Load test at 1.5x planned peak as the blueprint suggests, with realistic browse/search/cart/checkout mix and production-like data distribution.

---

## 19. Validation and testing plan

### 19.1 Infrastructure validation

- Terraform plan is reviewed and contains only approved account/Region resources.
- All production stores are private, encrypted and tagged.
- DB/cache/broker/search subnets span three AZs in primary Region.
- Security groups allow only expected service paths.
- IAM roles and KMS key policies are least privilege.
- Secrets are not present in source, container images, plans or logs.
- PITR, snapshots, versioning, replication and vault copies match data classification.

### 19.2 Functional validation

- Order writes and reads use the correct cluster endpoint.
- Inventory reservation rejects oversell attempts under concurrent contention.
- Repeated idempotency key returns the original result and does not duplicate charge/order/reservation.
- Cart reads/writes use the designed DynamoDB key pattern; no synchronous scans.
- Cache loss does not corrupt business state; cold-cache recovery does not overload Aurora.
- Kafka consumer duplicate delivery does not duplicate side effects.
- OpenSearch index can be rebuilt from authoritative catalogue records and replayed events.
- S3 replication and lifecycle work for test objects; Object Lock prevents prohibited deletion where configured.

### 19.3 Resilience validation

- Aurora reader promotion and writer failover; app reconnect through proxy.
- One Valkey shard primary failure; checkout remains within agreed SLO.
- One MSK broker loss; partitions remain available within configured ISR policy.
- OpenSearch data node loss; replica allocation and query availability recover.
- Simulated consumer lag / poison message; DLQ and replay workflow work.
- Cross-Region failover validates the runbook and measured RPO/RTO.
- Restore test proves point-in-time and snapshot recovery independently of replication.

### 19.4 Performance validation

Use the Phase 5 performance environment and agreed test tooling. Test:

- Peak and 1.5x peak traffic, plus sustained soak.
- Hot SKU inventory contention and concurrent reservation attempts.
- Connection storm with expected pod counts and RDS Proxy pinning behaviour.
- Kafka throughput and consumer lag at 45 MB/s target event peak.
- OpenSearch search/index workload at 4,500 queries/s planning peak.
- Valkey hit ratio, memory fragmentation and failover under load.
- S3 ingest, partition layout, query cost and replication throughput.

Record baseline, workload generator version, data shape, test duration, percentile latency, error rate, resource saturation, recovery time and deviations. Do not declare production-ready based on a single successful smoke test.

---

## 20. Troubleshooting guide

| Symptom | Likely causes | First checks | Safe response |
|---|---|---|---|
| Aurora connection errors | Pool storm, proxy target issue, SG/DNS, DB failover, max connections | Proxy metrics, DB connections, app pool metrics, RDS events | Reduce pool/concurrency, verify proxy targets, retry idempotently |
| Aurora latency spikes | Slow SQL, locks, vacuum pressure, I/O, CPU saturation | Performance Insights, pg_stat_activity, waits, slow query logs | Cancel only approved runaway queries; tune/index; scale after evidence |
| Reader stale data | Replica lag or read-after-write routed to reader | Replica lag, endpoint routing, query trace | Route consistency-sensitive read to writer |
| Inventory oversell risk | Cache/ledger drift, duplicate reservation, delayed consumer | Ledger rows, unique keys, outbox lag, Valkey counter | Stop/limit reservations if invariant uncertain; ledger is authority; reconcile |
| DynamoDB throttling | Hot partition, burst, index bottleneck, quota | CloudWatch throttles, key distribution, GSI metrics | Redesign key, reduce hot key, request quota; do not add blind retries |
| Valkey evictions/high latency | Memory pressure, hot key, oversized values, CPU | `evicted_keys`, memory, per-shard CPU, SLOWLOG | Add capacity, reduce object size, fix TTL/hot key |
| Kafka consumer lag | Slow/crashed consumer, poison event, rebalance storm | Lag per partition, consumer logs, DLQ, broker health | Fix handler, scale within partition count, replay safely |
| Kafka under-replicated partitions | Broker failure, disk/network saturation, ISR settings | Broker health, ISR, disk/network | Restore broker capacity; do not lower durability controls to silence alert |
| OpenSearch red cluster | Unassigned primary, disk watermark, node failure | `_cluster/health`, allocation explain, disk, JVM | Restore disk/node capacity; rebuild only if source and snapshot verified |
| OpenSearch indexing mismatch | Duplicate/out-of-order events, mapping change | Event IDs/version, DLQ, index template | Replay from source with version guards; reindex to new alias |
| S3 replication stalled | KMS permission, role trust, versioning, RTC backlog | Replication metrics, object status, CloudTrail | Repair IAM/KMS; retry failed replication; verify destination |
| S3 AccessDenied | Bucket policy, KMS policy, endpoint policy, role | CloudTrail event, caller identity, policy simulator | Correct narrow permission; do not make bucket public |
| Restore appears successful but app fails | Missing secrets, schema mismatch, extensions, index rebuild | Restore logs, app smoke tests, parameter/extension state | Follow full restore checklist; do not cut over until business validation |

### 20.1 Incident safety rules

- Do not flush a production cache during an incident without understanding the DB load impact.
- Do not delete Kafka topics, consumer groups, OpenSearch indices or S3 versions as a first response.
- Do not promote a secondary database before confirming the intended primary is unavailable and split-brain risk is controlled.
- Do not retry non-idempotent payment requests blindly.
- Do not run full table scans or expensive search queries during saturation.
- Preserve logs, metrics, event IDs, CloudTrail evidence and change history.

---

## 21. Common mistakes and production best practices

1. Treating read replicas as backups.
2. Treating cross-Region replication as point-in-time recovery.
3. Allowing every pod to open a large independent connection pool.
4. Using a cache counter as the only inventory authority.
5. Publishing Kafka events before the source DB transaction commits.
6. Assuming at-least-once event delivery will not create duplicates.
7. Using unbounded retries or retrying every error.
8. Creating DynamoDB GSIs without a concrete query/access pattern.
9. Choosing Kafka partitions without considering key skew and ordering.
10. Using OpenSearch as the catalogue system of record.
11. Treating S3 replication as protection from malicious deletion without versioning/Object Lock policy.
12. Storing PAN or card authentication data in any Meridian platform store or log.
13. Applying Terraform from a laptop to production or keeping one enormous state file.
14. Making destructive schema changes in the same release as the application change that requires them.
15. Claiming RPO/RTO targets without measuring them in drills.
16. Allowing a production database to be publicly reachable for convenience.
17. Failing to test KMS permissions in the DR Region and backup account.
18. Assuming Global Tables, Global Datastore or MSK Replicator are synchronous.
19. Forgetting that a restored database may be missing writes made after the chosen recovery point.
20. Declaring backups valid without a repeatable restore and integrity check.

---

## 22. Acceptance criteria and completion checklist

### 22.1 Documentation acceptance criteria

- [x] All six data platform technologies are documented.
- [x] Detailed Aurora five-workload inventory and sizing discrepancy are recorded.
- [x] Dedicated payment account boundary and no-card-data rule are documented.
- [x] Inventory no-overselling invariant, durable ledger, idempotency and reconciliation are addressed.
- [x] DynamoDB keys, indexes, partitioning, TTL, Global Tables and PITR are covered.
- [x] Valkey cache patterns, shard topology, replication and failure handling are covered.
- [x] MSK brokers, topics, partitions, producers, consumers, RF3 and DR are covered.
- [x] OpenSearch nodes, shards, replicas, mappings, snapshots and reindexing are covered.
- [x] S3 layout, classes, lifecycle, encryption, replication and lake patterns are covered.
- [x] Data flows, Terraform layering, Console/CLI, security, DR, monitoring, cost, validation and troubleshooting are covered.
- [x] Mermaid diagrams, illustrative code, acceptance criteria, knowledge checks and exercises are included.

### 22.2 Implementation acceptance criteria (not yet satisfied by documentation alone)

- [ ] ADR-006-01 cluster count approved and reconciled with live repository/account layout.
- [ ] ADR-006-02 inventory ledger design approved and load-tested.
- [ ] ADR-006-03 DynamoDB Global Table consistency mode/write ownership approved.
- [ ] Data Terraform modules pinned, reviewed and validated against current provider schemas.
- [ ] All data resources deployed through approved CI/OIDC pipeline.
- [ ] IAM, KMS, network and payment isolation reviewed by Security.
- [ ] Load/soak/peak tests pass agreed SLOs.
- [ ] PITR, snapshot, cross-Region replication and backup-vault restores verified.
- [ ] Regional failover and failback game day achieves agreed measured RPO/RTO.
- [ ] Runbooks, alarms, dashboards, cost allocation and service ownership are operational.

**Phase status interpretation:** the standalone documentation deliverable is complete and checked. This does not mean the implementation checklist above is complete, and it does not mean live AWS resources have been deployed or production-validated.

---

## 23. Knowledge-check questions

1. Why does Meridian use multiple purpose-built stores instead of one large Aurora cluster?
2. Which records are authoritative in Aurora, DynamoDB, Valkey, MSK, OpenSearch and S3?
3. Why is an Aurora reader not a backup?
4. How can Hikari pools across hundreds of pods exhaust database connections even when query volume is low?
5. What is RDS Proxy pinning, and why does it reduce multiplexing?
6. Why must a checkout idempotency key be checked before creating a second order/payment intent?
7. Why is `attribute_not_exists` useful for DynamoDB idempotency claims?
8. What does TTL guarantee, and what does it not guarantee?
9. Why can Global Tables propagate a bad write or delete?
10. Why does a Valkey `DECR` not alone establish a durable inventory invariant?
11. What does a transactional outbox solve?
12. What does Kafka replication factor 3 protect against, and what does it not protect against?
13. Why should the partition key align with an aggregate whose events require ordering?
14. Why is OpenSearch a projection rather than catalogue authority?
15. What is the purpose of an alias-based reindex cutover?
16. How do S3 versioning, Object Lock and CRR differ?
17. Why is backup-vault isolation important if a production administrator is compromised?
18. Explain RPO versus RTO using the Aurora and S3 examples.
19. What must happen before a payment service is failed over to the DR Region?
20. What evidence is required before claiming a restore test passed?

---

## 24. Practical exercises

### Exercise 1 – Aurora connection budget

Assume 550 pods and a Hikari maximum pool of 8. Calculate the maximum potential client connections. Repeat for 1,600 pods. Explain how RDS Proxy, pool sizing and workload concurrency alter the database-side connection count. Propose metrics and a load test to validate the budget.

### Exercise 2 – DynamoDB idempotency table

Design the partition/sort key, request hash, status transitions and TTL for a checkout idempotency record. Demonstrate a conditional create, duplicate retry, conflicting payload and expired-key behaviour. Explain why TTL is not a precise lock expiry.

### Exercise 3 – No-overselling inventory

Create a test with 5,000 concurrent reservation attempts for 50 available units of one SKU. Prove that exactly 50 or fewer reservations can reach `HELD`, available quantity never becomes negative, duplicate request IDs do not create extra holds, and cache loss does not change the ledger. Measure lock waits and p99 latency.

### Exercise 4 – Kafka consumer idempotency

Build a consumer that writes an event ID to a processed-events table in the same transaction as its side effect. Replay the same event repeatedly and prove only one business effect occurs. Simulate poison message and DLQ replay.

### Exercise 5 – OpenSearch reindex

Create a versioned index, bulk-load a catalogue snapshot, replay changes, compare counts and sample query results, then switch read alias. Demonstrate rollback to the previous index.

### Exercise 6 – S3 protection

Create a non-production bucket with versioning, SSE-KMS, lifecycle and CRR. Upload and overwrite a test object; recover the prior version; verify replication and KMS permissions. If testing Object Lock, use a disposable bucket and understand retention irreversibility first.

### Exercise 7 – Restore and DR tabletop

Write a runbook for a simulated `us-east-1` outage. Identify who authorises failover, how Aurora is promoted, how application endpoints change, how payments are reconciled, how Kafka/DynamoDB/Valkey/OpenSearch/S3 are validated, and what measured evidence is needed to claim RPO/RTO success.

---

## 25. Official technical references

The following AWS documentation should be checked against the actual engine/provider versions selected during implementation. AWS APIs and Terraform provider schemas evolve; the blueprint's example code is illustrative.

- [Amazon Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)
- [Aurora Global Database switchover and failover](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html)
- [RDS Proxy concepts and failover](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.howitworks.html)
- [Avoiding RDS Proxy pinning](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy-pinning.html)
- [DynamoDB Global Tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html)
- [DynamoDB point-in-time recovery](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery.html)
- [ElastiCache Global Datastore](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Redis-Global-Datastore.html)
- [ElastiCache replication and components](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.Components.html)
- [Amazon MSK Developer Guide](https://docs.aws.amazon.com/msk/latest/developerguide/what-is-msk.html)
- [Amazon OpenSearch Service Developer Guide](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)
- [Amazon S3 replication](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)
- [S3 Replication Time Control](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-time-control.html)
- [AWS Backup Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html)
- [Terraform AWS provider documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

---

## 26. Phase 6 handover and next phase

**Documentation deliverable:** `Phase-6-Database-and-Data-Infrastructure.md`  
**Phase 6 status:** COMPLETED for documentation scope after file verification.  
**Outstanding decisions:** ADR-006-01 through ADR-006-06, especially Aurora cluster count and inventory reservation authority.  
**Implementation status:** Not deployed or production-validated by this documentation work.  
**Dependencies for next phase:** Phase 5 EKS baseline and Phase 6 data endpoint, identity, security and event contracts.  
**Next roadmap action:** **Phase 7 – Containerisation**.

The roadmap remains exactly 18 phases, Phase 0 through Phase 17. No Phase 18 is introduced.


## Service/database catalogue reconciliation

The PDF has a count inconsistency that must remain visible rather than being silently guessed away:

- The architecture summary table says **four Aurora clusters** (PDF page 17).
- The detailed store-by-store table names **five Aurora workload contexts**: orders, inventory, catalogue, identity and payments (PDF pages 44–45).

For planning, retain the five explicitly named contexts because they are the only workload-level inventory in the source. Treat the count as **five proposed contexts, not an approved production provisioning count**. Payments remains in its separate account and cluster. Before production, an ADR must state whether any non-payment contexts are intentionally combined and why; do not combine them merely to make the headline count match.

Wishlist is introduced in Phase 17 but is absent from the PDF's Aurora workload table. Do not create a sixth production cluster by implication. For the practical lab, use one disposable database/schema for the single sample service. For the production target, record wishlist's owner, authoritative store, isolation boundary, connection budget, encryption, backup, restore and RPO/RTO in the service/data catalogue before choosing a persistence topology.

Maintain one catalogue with: service, bounded context, authoritative datastore, account/Region, schema/table ownership, event contracts, data classification, backup policy, RPO/RTO and migration owner. A service must not use another service's database as an integration API.
