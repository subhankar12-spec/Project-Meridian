# Meridian — Production-Scale AWS Platform Implementation

> No-deploy implementation reference for the complete Production AWS Platform Blueprint. This is not a Kind demo or a single-service lab. It preserves the 10M-user scale, multi-account organization, two Regions, isolated payments boundary, EKS fleet, data platform, delivery hubs, observability and warm-standby DR. Configuration examples use placeholders. No AWS resources are created.

## Guide navigation

This guide has two complementary layers:

- **Sections 1–17 — understand the target:** architecture, ownership, design decisions, concepts and the first technical review. Read these to understand *what* Meridian is and *why* it is designed this way.
- **Sections 18–25 — build the platform in a controlled sequence:** concrete implementation increments, configuration patterns, tests, operational controls and technical corrections. These sections are the working reference; they do not authorize AWS deployment.
- **Section 26 — follow one service end to end:** a worked `orders` service example connecting source code, container build, ECR, GitOps, EKS, traffic, data, telemetry and rollback.

### Start here

| If you want to… | Start with |
|---|---|
| Understand the whole platform | Sections 1–4, then 7–13 |
| Learn Terraform without losing the big picture | Sections 6.1–6.4, then 18–19 |
| Understand how the EKS clusters fit together | Sections 7, 20 and 21 |
| Follow a real service delivery path | Section 26, then Sections 20–23 |
| Understand operations and failure handling | Sections 12, 14–16 and 23–25 |

### Key implementation sections

- [Sequential implementation path](#how-to-follow-this-guide--sequential-implementation-path)
- [Terraform state and repository](#6-terraform-state-and-repository)
- [Implementation increments](#18-implementation-increment-1--organizations-control-tower-aft-and-account-baseline)
- [Network foundation](#19-network-foundation--ipam-vpcs-transit-gateway-and-inspection)
- [EKS foundation](#20-eks-foundation--cluster-fleet-identity-compute-and-operations)
- [Application delivery](#21-application-delivery--ci-artifact-trust-gitops-and-progressive-release)
- [Operations and observability](#23-observability-reliability-operations-finops-and-the-run-model)
- [End-to-end orders service walkthrough](#26-end-to-end-orders-service--from-source-commit-to-observed-production)

> **How to read code:** every example is labelled as a complete illustrative file, a partial pattern, or a decision template. A complete illustrative file is internally coherent for teaching, but still requires version/schema validation and environment-specific values before use. Never infer that a code block has been executed just because it appears complete.

---

## 1. Scale contract

| Dimension | Blueprint target |
|---|---|
| Business | 10M registered users, 2.5M DAU, ~150k orders/day (450k Black Friday), 45 microservices, 120 engineers across 14 squads; 10-person platform team |
| Accounts | 12 explicitly named core accounts; PDF headline says about 14; plus 14 squad sandboxes. Two core accounts remain unnamed and require an ADR |
| Regions | us-east-1 primary; us-west-2 warm standby |
| Network | IPAM, /16 VPC per account/Region, 3 AZs, TGW segmentation, central inspection |
| EKS | Production: mgmt-nonprod, mgmt-prod, dev, staging, perf, prod-apps-use1/usw2, prod-pay-use1/usw2 (nine clusters); practical lab: one platform-hub |
| Nodes | apps primary ~70 steady/up to 170; apps DR ~20; payments primary ~12; payments DR ~6 |
| Pods | ~550 normal peak, up to 1,600 event peak; 45 services |
| Data | Five Aurora contexts, DynamoDB global tables, Valkey, OpenSearch, MSK, S3 lake |
| Delivery | GitHub Actions, ECR, OIDC, signed/scanned artifacts, two Argo CD hubs, Rollouts |
| Observability | AMP, Managed Grafana, OpenTelemetry, Tempo, OpenSearch; ~12M active series planning figure |
| DR | Warm standby in us-west-2, isolated backup-vault account, cross-Region replication |

**No-deploy boundary:** do not run terraform apply, terragrunt apply, AFT account vending, Control Tower enrollment, EKS/database creation, IAM mutation or DNS changes. Static validation and mocked tests are in scope. IDs, emails, domains and secrets are placeholders.

## How to follow this guide — sequential implementation path

This is the build order. Follow it from top to bottom; do not jump straight to EKS or application deployment. The detailed design and configuration remain in the technical sections referenced by each step. A step is not complete because its prose has been read: its listed outputs must exist and its validation evidence must be reviewed.

**Important scope:** this repository is a no-deploy implementation exercise. Work through architecture, configuration design, static checks and mocked tests only. Do not execute account vending, Terraform apply, AWS mutations, DNS changes or billable resource creation. A real production rollout would add controlled non-production integration, security, performance and operational acceptance gates before production.

### Build sequence at a glance

| Step | Build this | Read the detailed implementation | Do not start the next step until |
|---:|---|---|---|
| 0 | Confirm requirements and architecture decisions | [Scale contract and PDF reconciliation](#1-scale-contract), [planning phase](Phase-0-Project-Planning-and-Requirements.md) | Inventories, assumptions, owners and unresolved ADRs are recorded |
| 1 | AWS Organization, Control Tower, account vending and account baseline | [Sections 2–4](#2-organization-and-account-inventory), [implementation increment 1](#18-implementation-increment-1--organizations-control-tower-aft-and-account-baseline) | Account/OU model and preventive-control tests are approved |
| 2 | Human identity, workload identity and security services | [Identity and security](#4-identity-and-security), [baseline ownership](#186-baseline-ownership--what-runs-where) | Access matrix, logging, KMS and least-privilege contracts are defined |
| 3 | Terraform/Terragrunt state and repository foundations | [Terraform state and repository](#6-terraform-state-and-repository), [static validation](#14-static-validation-only) | State isolation, locking, role boundaries and CI validation design are reviewed |
| 4 | IPAM, VPCs, subnets, Transit Gateway, inspection and DNS | [Network foundation](#19-network-foundation--ipam-vpcs-transit-gateway-and-inspection) | CIDR, AZ, route, isolation and DNS tests pass statically |
| 5 | EKS fleet, access, add-ons, Pod Identity, Karpenter and workload boundaries | [EKS foundation](#20-eks-foundation--cluster-fleet-identity-compute-and-operations) | Nine-cluster production inventory, capacity, identity, security and upgrade contracts are reviewed |
| 6 | Data services, ownership, backup and restore design | [Data platform](#22-data-platform--transactional-stores-event-streaming-cache-search-lake-and-recovery) | Data ownership, encryption, recovery objectives and restore tests are specified |
| 7 | CI supply chain: test, build, scan, sign and publish artifacts | [Application delivery](#21-application-delivery--ci-artifact-trust-gitops-and-progressive-release) | OIDC, immutable artifacts, SBOM, signature and provenance checks are defined |
| 8 | GitOps onboarding, progressive delivery and rollback | [Application delivery](#21-application-delivery--ci-artifact-trust-gitops-and-progressive-release) | Argo boundaries, promotion rules, canary analysis and rollback tests are defined |
| 9 | Ingress and public edge: private origin, CloudFront, WAF, Shield and DNS/ARC contracts | [Edge implementation](#25-technical-validation-increment--edge-schema-corrections-and-execution-gates) | Origin isolation, TLS, cache policy, WAF logging and failover safety are reviewed |
| 10 | Observability, SLOs, incident response and operational ownership | [Operations and observability](#23-observability-reliability-operations-finops-and-the-run-model) | Critical journeys, telemetry, alerts, runbooks and ownership have test evidence |
| 11 | Regional recovery, failover/failback and production-readiness review | [Backup and DR](#12-backup-and-dr), [data recovery](#2215-regional-failover--data-plane-sequence), [ARC contract](#256-route-53-arc-failover-contract) | Restore/failover exercises have measured evidence; design claims are not mistaken for proven RTO/RPO |
| 12 | FinOps, capacity and final acceptance | [FinOps and operations](#13-finops-and-operations), [operating model](#23-observability-reliability-operations-finops-and-the-run-model) | Budgets, allocation, peak capacity and accountable owners are approved |

### Step-by-step working method

For every step, use this exact sequence:

1. **Read the objective and ownership.** Identify the account, Region, team and service boundary that owns the change.
2. **Check prerequisites.** Confirm that every dependency in earlier steps has a defined output. If not, stop and resolve it rather than inventing a placeholder value.
3. **Draw or inspect the target flow.** Identify inputs, outputs, trust boundaries, network paths and failure domains before writing configuration.
4. **Create the configuration.** Use the production target and pinned interfaces described in the relevant section. Keep account IDs, ARNs, domains, email addresses and secrets as explicit placeholders in this no-deploy guide.
5. **Validate locally/static-only.** Run only the relevant format, schema, policy, unit or mocked checks from Section 14. Never run apply or a command that mutates AWS.
6. **Review negative cases.** Prove what must not be possible: unauthorized access, cross-environment routing, public origins, untrusted artifacts, unsafe promotion or dual-region writers.
7. **Record evidence and decisions.** Save the test result, assumptions, unresolved issues and owner in the PR/ADR. Mark anything not tested as not tested.
8. **Pass the completion gate.** Move forward only when the step's outputs and evidence are reviewed. A documentation-only check is not proof of AWS integration or production readiness.

### Required output from each implementation step

Each step should leave behind: (a) an architecture/configuration artifact, (b) explicit inputs and outputs, (c) validation commands and expected results, (d) at least one negative/failure test, (e) an ownership/rollback note, and (f) a completion decision. If an example in a later section lacks one of these, treat it as a design pattern still needing implementation—not as a completed production configuration.

### Dependency rule

The numbered build sequence is the authoritative implementation order. The later technical sections are detailed reference material, not an instruction to follow the document's section numbers blindly. In particular, Terraform state/bootstrap precedes workload stacks; network precedes EKS; EKS precedes cluster-hosted delivery components; data recovery is designed before service go-live; the application origin must exist before the public edge is attached; and observability/runbooks must be ready before any production acceptance decision.

### PDF reconciliation and decisions still required
- **Accounts:** the detailed OU table names 12 core accounts (management; three security; two infrastructure; three non-production; two production; one data-lake) plus 14 squad sandboxes. The headline says about 14 AWS accounts. Do not invent two missing accounts; record the discrepancy for an ADR.
- **Argo CD:** the PDF's EKS inventory names one `platform-hub`, while its GitOps section describes two management clusters (`mgmt-nonprod` and `mgmt-prod`). This guide uses one `platform-hub` only for the practical lab and retains the two separate management clusters in the production target. Their Region and capacity remain pre-provisioning decisions.
- **Aurora:** four non-payment clusters (orders, inventory, catalogue, identity) belong to `prod-apps`; payments has its own database in `prod-payments`. That is five contexts across two accounts, not five clusters in one account.
- **Application nodes:** ~70 steady / up to 170 event capacity and the ~150 normal-peak reference need a workload-model reconciliation. Preserve the larger event envelope until load tests justify a change.
- **Cluster count:** nine in the production target: two management clusters, dev, staging, perf, two apps-region clusters and two payments-region clusters. The practical lab uses one `platform-hub` instead of the two production management clusters.

## 2. Organization and account inventory

| OU | Account | Purpose |
|---|---|---|
| Root | meridian-management | Organizations, Control Tower, billing, SCPs; no workloads |
| Security | security-audit | GuardDuty, Security Hub, Inspector delegated admin |
| Security | log-archive | Organization CloudTrail, Config, Flow Logs, access logs, Object Lock |
| Security | backup-vault | Isolated cross-account/cross-Region backups |
| Infrastructure | network-hub | IPAM, TGW, Network Firewall, Route 53 Resolver |
| Infrastructure | shared-services | ECR, CI runners, Argo hubs, Grafana, platform tools |
| Workloads-NonProd | dev, staging, perf | Development, rehearsal, performance testing |
| Workloads-Prod | prod-apps | Non-payment production, two Regions |
| Workloads-Prod | prod-payments | Payment/wallet/refund; isolated PCI boundary |
| Data | data-lake | S3 lake, Glue, Athena, Redshift Serverless |
| Sandbox | sandbox-<squad> x14 | USD 300/month cap per squad |
| Suspended | empty | Retired accounts; deny-all SCP |

**File: architecture/accounts.yaml**

~~~yaml
organization:
  management_account: meridian-management
  home_region: us-east-1
  enabled_regions: [us-east-1, us-west-2]
organizational_units:
  Security: [security-audit, log-archive, backup-vault]
  Infrastructure: [network-hub, shared-services]
  Workloads-NonProd: [dev, staging, perf]
  Workloads-Prod: [prod-apps, prod-payments]
  Data: [data-lake]
  Sandbox: {pattern: sandbox-<squad>, count: 14, monthly_budget_usd: 300}
  Suspended: []
~~~

Validate unique emails, valid OU, owner, cost-center, data-class, purpose and approved Regions. Generate sandbox requests from an approved squad inventory.

## 3. Control Tower and AFT

Operating sequence:
1. Organizations with all features in management account.
2. Control Tower landing zone, governed Regions, OUs and controls.
3. Enroll security, log-archive and backup-vault.
4. Install AFT using its supported release and prerequisites.
5. Request each account through reviewed PR in AFT account-request repository.
6. AFT creates/enrolls account and runs account customizations.
7. Baseline configures logging, Config, security services, KMS, encryption defaults, budgets, aliases, tags and Terraform execution role.
8. Account readiness gates network/workload stacks.

**AFT request example**

~~~hcl
module "prod_apps" {
  source = "./modules/aft-account-request"
  control_tower_parameters = {
    AccountEmail = "aws-prod-apps@meridian.example"
    AccountName = "meridian-prod-apps"
    ManagedOrganizationalUnit = "Workloads-Prod"
    SSOUserEmail = "aws-platform-admin@meridian.example"
    SSOUserFirstName = "Platform"
    SSOUserLastName = "Team"
  }
  account_tags = {
    environment = "prod"
    owner = "platform"
    cost-center = "cc-1001"
    data-class = "confidential"
    managed-by = "aft"
  }
  account_customizations_name = "prod"
}
~~~

AFT has separate request/customization repositories and pipelines; it is not just a Terraform module. Pin AFT/Control Tower compatibility to current AWS docs.

**SCP: deny unapproved Regions (policy-staging OU first)**

~~~json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyOutsideApprovedRegions",
    "Effect": "Deny",
    "NotAction": ["iam:*","organizations:*","route53:*","cloudfront:*","waf:*","wafv2:*","shield:*","support:*","sts:*","budgets:*","ce:*","globalaccelerator:*"],
    "Resource": "*",
    "Condition": {"StringNotEquals": {"aws:RequestedRegion": ["us-east-1","us-west-2"]}}
  }]
}
~~~

Additional SCPs: protect CloudTrail/Config/GuardDuty/Security Hub; deny human IAM user/access-key creation; deny leaving organization; deny public S3 ACL/policies; deny unencrypted EBS/RDS where enforceable; require IMDSv2; protect log/backup accounts; deny all in Suspended OU. Test service-linked roles, Control Tower roles, global services and break-glass before rollout.

## 4. Identity and security

| Permission set | Scope | Session/control |
|---|---|---|
| ReadOnly | All except prod-payments | 8h |
| Developer | dev and own sandbox | 8h |
| PowerUser-NonProd | dev/staging/perf | 4h |
| SRE-Prod | prod-apps | 1h, JIT approval |
| Payments-Prod | prod-payments | 1h, two-person approval |
| SecurityAudit | All accounts, read-only | 8h |
| PlatformAdmin | Infra and non-prod | 4h |

Corporate IdP → IAM Identity Center; groups via SCIM. No human IAM users or long-lived keys. GitHub uses OIDC; EKS workloads use Pod Identity or IRSA. Break-glass requires hardware MFA, sealed access, alarms and twice-yearly tests.

Security baseline: organization CloudTrail to log-archive (all Regions, validation, KMS, Object Lock); Config aggregation/conformance packs; GuardDuty, Security Hub and Inspector delegated to security-audit; Macie for data accounts; Access Analyzer organization-wide; VPC Flow Logs to log-archive; AWS Backup copies to backup-vault. Route findings through Security Hub → EventBridge → SNS → PagerDuty/Slack/Jira. High-severity acknowledgement target 15 minutes.

KMS key boundaries: security-logs, tfstate, ecr, application-data, payments-data, backup-vault and data-lake. Security owns key administration; workloads receive crypto-use permissions only. Test cross-account restore and service grants. Log retention target one year hot/searchable and seven years archive, subject to legal approval.

## 5. Network

### IPAM plan

| Network | CIDR |
|---|---|
| Corporate/VPN | 172.16.0.0/12 |
| network-hub use1 | 10.0.0.0/16 |
| shared-services use1 | 10.1.0.0/16 |
| dev/staging/perf | 10.10.0.0/16, 10.11.0.0/16, 10.12.0.0/16 |
| prod-apps use1/usw2 | 10.20.0.0/16, 10.21.0.0/16 |
| prod-payments use1/usw2 | 10.30.0.0/16, 10.31.0.0/16 |
| data-lake use1 | 10.40.0.0/16 |
| Growth | 10.48.0.0/12 |

Allocate through AWS VPC IPAM in network-hub. Each /16 uses three AZs: public /24 (NAT only), edge-private /24 (internal ALB/endpoints), database /22 and app /19 per AZ. The VPC CIDR must come from the approved IPAM pool, not a second manually maintained input.

**VPC module pattern — IPAM-backed VPC**

~~~hcl
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"
  version = "5.21.0"
  name = var.name
  use_ipam_pool = true
  ipv4_ipam_pool_id = var.ipv4_ipam_pool_id
  ipv4_netmask_length = 16
  azs = var.availability_zones
  public_subnets = var.public_subnets
  intra_subnets = var.intra_subnets
  private_subnets = var.private_subnets
  database_subnets = var.database_subnets
  enable_dns_support = true
  enable_dns_hostnames = true
  enable_nat_gateway = true
  one_nat_gateway_per_az = true
  enable_flow_log = true
  flow_log_destination_type = "s3"
  flow_log_destination_arn = var.flow_log_bucket_arn
  flow_log_deliver_cross_account_role = var.flow_log_delivery_role_arn
  private_subnet_tags = {
    "kubernetes.io/role/internal-elb" = "1"
    "karpenter.sh/discovery" = var.eks_cluster_name
  }
  tags = var.tags
}
~~~

prod-apps primary subnet example (illustrative child allocations from 10.20.0.0/16): public 10.20.0.0/24, .1.0/24, .2.0/24; intra .3.0/24, .4.0/24, .5.0/24; database 10.20.8.0/22, .12.0/22, .16.0/22; app 10.20.32.0/19, .64.0/19, .96.0/19. Derive these from the IPAM-assigned VPC CIDR using `cidrsubnet` or a reviewed subnet allocator, then test non-overlap and AZ mapping. Do not copy these literals into every account.

TGW route domains are split into rt-prod-apps, rt-prod-payments, rt-data, rt-nonprod, rt-inspection and rt-network-services. TGW peering connects Regions for replication/DR, but peering does not imply transitive routing. prod-apps→prod-payments is denied by default and opened only through explicit routes, Network Firewall, security groups and application authorization.

**Route policy input**

~~~yaml
route_domains:
  rt-prod-apps:
    attachments: [prod-apps, platform-prod]
    default_route: network-hub-inspection
    allowed_flows:
      - {to: platform-prod, purpose: platform-control}
      - {to: data-lake, purpose: approved-analytics-export}
      - {to: prod-payments, purpose: payment-api-only, enforcement: [explicit-route, firewall, security-group, app-auth]}
  rt-prod-payments:
    attachments: [prod-payments]
    default_route: network-hub-inspection
    allowed_flows:
      - {to: approved-processor-endpoints, purpose: payment-egress}
  rt-data:
    attachments: [data-lake]
    default_route: network-hub-inspection
    allowed_flows:
      - {from: prod-apps, purpose: approved-analytics-export}
  rt-nonprod:
    attachments: [dev, staging, perf, platform-nonprod]
    default_route: network-hub-inspection
  rt-inspection:
    attachments: [inspection-vpc]
    purpose: stateful-central-egress-inspection
  rt-network-services:
    attachments: [network-hub]
    purpose: resolver-and-network-operations-only
~~~

A TGW route table is not a firewall. Implement explicit associations, propagations and static routes. Add reachability tests proving prod/non-prod isolation and no broad payment access. Payments egress uses central Network Firewall domain allowlist for processor/fraud provider and default-deny internet. Other workloads use per-AZ NAT plus S3/ECR/STS/Secrets Manager/CloudWatch endpoints. Resolver endpoints/rules live in network-hub. CloudFront/WAF fronts private ALBs; no public pod/node IPs.

## 6. Terraform state and repository

Separate the **organization/AFT control plane** from workload-account Terraform layers. Organizations, Control Tower, AFT and account vending use protected repositories/pipelines and bootstrap state. Within each account/Region, follow the PDF's dependency order:
- 00-baseline: account IAM roles, KMS keys, Config, GuardDuty enrollment, tags and baseline logging.
- 10-network: VPC/IPAM allocation, subnets, endpoints, TGW attachments/routes and Route 53 Resolver.
- 20-eks: EKS control plane, node IAM, Karpenter controller IAM/queue and cluster access.
- 30-eks-addons: Argo CD bootstrap, AWS Load Balancer Controller, External Secrets and Karpenter Helm release.
- 40-data: Aurora, Valkey, OpenSearch, MSK, S3 and backup plans.
- 50-edge: CloudFront, WAF, ACM and Shield.
- 60-services/<name>: squad-owned service IAM, SQS, S3 prefixes and DynamoDB tables.

Each layer has separate state and role. Layer 60 cannot mutate shared network, cluster, KMS administration or organization guardrails.

A service team cannot mutate TGW, EKS control plane, organization guardrails or shared KMS from its service state.

~~~text
meridian-infrastructure/
  organization/                         # protected Organizations, Control Tower and AFT pipeline
  aft-account-request/                   # reviewed account requests
  aft-account-customizations/            # account baselines by OU/environment
  infra-live/
    terragrunt.hcl                       # root backend/provider/default tags
    _envcommon/                           # shared module wiring
    network-hub/us-east-1/ 00-baseline/ 10-network/
    shared-services/us-east-1/ 00-baseline/ 10-network/ 20-eks/ 30-eks-addons/ 40-data/ 50-edge/
    dev/us-east-1/       00-baseline/ 10-network/ 20-eks/ 30-eks-addons/ 60-services/
    staging/us-east-1/   00-baseline/ 10-network/ 20-eks/ 30-eks-addons/ 60-services/
    perf/us-east-1/      00-baseline/ 10-network/ 20-eks/ 30-eks-addons/ 60-services/
    prod-apps/account.hcl
      us-east-1/ 00-baseline/ 10-network/ 20-eks/ 30-eks-addons/ 40-data/ 50-edge/ 60-services/
      us-west-2/ 00-baseline/ 10-network/ 20-eks/ 30-eks-addons/ 40-data/ 50-edge/ 60-services/
    prod-payments/account.hcl
      us-east-1/ 00-baseline/ 10-network/ 20-eks/ 30-eks-addons/ 40-data/ 50-edge/ 60-services/
      us-west-2/ 00-baseline/ 10-network/ 20-eks/ 30-eks-addons/ 40-data/ 50-edge/ 60-services/
    data-lake/us-east-1/ 00-baseline/ 10-network/ 40-data/ 60-services/
  infra-modules/{account-baseline,vpc,transit-gateway,network-firewall,eks,eks-addons,aurora,dynamodb,valkey,msk,opensearch,backup,observability}/
  policies/{scp,iam,opa}/
  tests/{terraform,policy,architecture}/
~~~

This is a logical tree, not literal shell brace expansion. Keep AFT repositories separate from account/Region live stacks so an ordinary workload plan cannot vend accounts.

**Terragrunt backend pattern:** S3 bucket per account, separate state key per stack, us-east-1 backend region, SSE-KMS, versioning, public access block, TLS-only bucket policy, audit data events and native S3 lockfile. Pin Terraform to `>= 1.11.0` for the current AWS-recommended S3 lockfile baseline; validate Terragrunt/Terraform compatibility in CI. Bootstrap state bucket/KMS separately. State and plan files may contain secrets; never commit or publish.

~~~hcl
remote_state {
  backend = "s3"
  config = {
    bucket = "meridian-tfstate-prod-apps"
    key = "prod-apps/us-east-1/20-eks/terraform.tfstate"
    region = "us-east-1"
    encrypt = true
    kms_key_id = "alias/tfstate"
    use_lockfile = true
  }
}
~~~

### 6.1 Understand Terraform state before building the backend

Terraform configuration describes the infrastructure you want. Terraform **state** records the relationship between that configuration and the real AWS objects Terraform manages.

For example, a VPC resource in HCL is a desired declaration. After a successful apply, Terraform records the VPC ID in state so that a later plan can compare the declaration with the object it manages. State is therefore operationally sensitive: it can contain resource identifiers and, depending on providers and resources, secret values.

The remote backend solves four problems:

1. **Shared access:** engineers and CI use the same authoritative state rather than separate laptop copies.
2. **Concurrency control:** a lock prevents two applies from changing the same state at the same time.
3. **Recovery:** S3 object versioning allows recovery from an accidental state overwrite or deletion.
4. **Protection:** KMS encryption, restrictive bucket policy and separate IAM roles reduce exposure.

State is not a backup of the whole AWS environment. It is Terraform's record of managed resources. Back up the state bucket, protect the configuration repository, and document how to recover both.

### 6.2 Bootstrap the state platform first

A backend cannot create itself on its first use. Terraform needs the S3 bucket and KMS key to exist before it can store state remotely. This is called a **bootstrap dependency**.

For Meridian, place the state platform in a dedicated state-management account (the final account name/ownership is an architecture decision because the source blueprint does not explicitly name a separate Terraform state account). Do not quietly assume that `shared-services` or `meridian-management` is approved for this purpose. Record the selected account, administrators, recovery owners and billing owner in an ADR before provisioning.

The bootstrap is a small, separately protected stack:

1. A designated bootstrap operator authenticates through IAM Identity Center and assumes a short-lived bootstrap role.
2. The operator creates the KMS key and S3 bucket using a reviewed bootstrap configuration or an approved one-time process.
3. The bucket has versioning, encryption, public-access blocks, TLS-only access and restricted bucket/key policies.
4. The bootstrap state is stored separately and protected; do not put the state-platform state in the bucket it is creating.
5. A state-administrator role can administer the backend. Workload execution roles can access only their assigned state prefixes and the required KMS key operations.
6. A test role proves that it can read/write/lock only its own state and cannot read another account's state.

**Important:** this is a design and code example, not an instruction to create an AWS bucket in this no-deploy repository. The account choice, key policy, role ARNs, organization conditions and retention must be reviewed before use.

#### Bootstrap dependency diagram

```mermaid
flowchart TD
  A[Approved state-account decision] --> B[Bootstrap identity and role]
  B --> C[KMS key and key policy]
  B --> D[S3 bucket and bucket policy]
  C --> E[Backend access test]
  D --> E
  E --> F[Workload Terraform backend]
  F --> G[00-baseline state]
  G --> H[10-network state]
  H --> I[20-EKS and later states]
```

#### Example bootstrap resources

**File: `bootstrap/state-platform/main.tf` — partial bootstrap pattern.** This is deliberately not a complete apply-ready module: the `state_key` policy document and exact role-specific S3/KMS allow statements are omitted and must be implemented from the approved account/identity design. Terraform validation will fail until those referenced policy documents are added.

```hcl
terraform {
  required_version = ">= 1.11.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      # Pin the exact tested provider in the committed lock file.
      version = ">= 6.59, < 7.0"
    }
  }
}

provider "aws" {
  region = var.state_region
}

resource "aws_kms_key" "terraform_state" {
  description             = "Encrypt Meridian Terraform state"
  enable_key_rotation     = true
  deletion_window_in_days = 30

  # The key policy must name the approved state administrators and
  # workload execution roles. Never use an unrestricted principal.
  policy = data.aws_iam_policy_document.state_key.json

  tags = var.tags
}

resource "aws_kms_alias" "terraform_state" {
  name          = "alias/meridian-terraform-state"
  target_key_id = aws_kms_key.terraform_state.key_id
}

resource "aws_s3_bucket" "terraform_state" {
  bucket = var.state_bucket_name

  # Retain the bucket during ordinary Terraform destroy operations.
  lifecycle {
    prevent_destroy = true
  }

  tags = var.tags
}

resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.terraform_state.arn
    }
    bucket_key_enabled = true
  }
}

resource "aws_s3_bucket_public_access_block" "terraform_state" {
  bucket                  = aws_s3_bucket.terraform_state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_ownership_controls" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  rule {
    object_ownership = "BucketOwnerEnforced"
  }
}

data "aws_iam_policy_document" "state_bucket" {
  statement {
    sid     = "DenyInsecureTransport"
    effect  = "Deny"
    actions = ["s3:*"]
    resources = [
      aws_s3_bucket.terraform_state.arn,
      "${aws_s3_bucket.terraform_state.arn}/*"
    ]

    principals {
      type        = "*"
      identifiers = ["*"]
    }

    condition {
      test     = "Bool"
      variable = "aws:SecureTransport"
      values   = ["false"]
    }
  }

  # Add separate Allow statements for exact state execution roles,
  # constrained to the approved state prefixes. Do not grant "*".
}

resource "aws_s3_bucket_policy" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  policy = data.aws_iam_policy_document.state_bucket.json
}
```

The example intentionally leaves the key policy document and state-role allow statements as inputs to the approved identity design rather than inventing account IDs or granting broad access. A bucket with only the deny-insecure-transport statement is not yet usable by Terraform; the allow statements are a required implementation task.

#### Bootstrap variables

**File: `bootstrap/state-platform/variables.tf`**

```hcl
variable "state_region" {
  description = "Region that owns the state bucket."
  type        = string
  default     = "us-east-1"
}

variable "state_bucket_name" {
  description = "Globally unique, approved state bucket name."
  type        = string
}

variable "tags" {
  description = "Mandatory ownership and cost-allocation tags."
  type        = map(string)
}
```

Do not put AWS account IDs, credentials or secret values in this file. Use approved non-secret configuration and short-lived role assumption.

### 6.3 Configure a workload stack to use remote state

Once the backend exists and access tests pass, a workload stack can use it. Each account, Region and layer receives a unique key. That separation limits the blast radius: an EKS state operation must not lock or overwrite the network state.

**File: `infra-live/prod-apps/us-east-1/20-eks/terragrunt.hcl` — complete illustrative backend block.**

```hcl
remote_state {
  backend = "s3"

  config = {
    bucket       = "APPROVED_STATE_BUCKET"
    key          = "prod-apps/us-east-1/20-eks/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    kms_key_id   = "APPROVED_STATE_KMS_KEY_ARN"
    use_lockfile = true
  }
}
```

The root Terragrunt configuration should generate the Terraform backend consistently. Do not define one bucket/key in a root file and a different one in a child stack. Before using this pattern, validate the pinned Terragrunt version's supported remote-state attributes and generated backend behavior.

#### What happens during a plan

1. Terraform reads the backend configuration.
2. It obtains temporary AWS credentials through the approved role chain.
3. It reads the state object from the exact S3 key.
4. It acquires the S3 lock file when an operation requires a lock.
5. It refreshes managed-resource information and calculates a proposed change.
6. A plan is reviewed and saved as a protected artifact; it is not automatically applied.
7. An approved apply job reacquires the lock, verifies the intended state/workspace and executes the change.
8. Terraform writes the updated state and releases the lock.

A plan can contain sensitive values. Store it as a restricted CI artifact with a short retention period; never publish it in a public PR comment or commit it to Git.

#### Backend access and locking tests

| Test | How to test in a controlled environment | Expected result |
|---|---|---|
| Authorized read | Assume the exact stack execution role and read its state key | Access succeeds |
| Unauthorized prefix | Attempt to read another account or layer's key | Access denied |
| KMS boundary | Attempt decrypt with an unapproved role | Access denied |
| Lock contention | Start two test operations against the same disposable state | One obtains the lock; the other waits or fails safely |
| Version recovery | In a disposable stack, write a known test state version and restore a prior version | State is recoverable and Terraform can read it |
| Bucket deletion guard | Review plan for bucket deletion | Plan is blocked by lifecycle/policy and requires an explicit recovery procedure |

Do not test state recovery by editing a production state object. Use a disposable test key and record the exact state version ID, operator, time and recovery result.

#### Safe local/static commands

These commands are for a checked-out implementation with the approved Terraform/Terragrunt versions. The first group does not contact AWS:

```bash
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
terragrunt hclfmt --check
```

Expected results: formatting reports no changes; Terraform initializes providers/modules without configuring the remote backend; validation reports `Success! The configuration is valid.`; Terragrunt reports no formatting changes. Exact output varies by version. Do not run `terraform plan` with a live backend or `apply` in this project exercise.

### 6.4 Separate regional infrastructure from global edge resources

The existing regional tree is useful for VPC, EKS, regional ALBs, regional ACM certificates and regional data stores. It is not a good ownership model for global CloudFront resources. CloudFront distributions are global, while CloudFront-scope WAF and viewer certificates have specific `us-east-1` provider requirements.

Use two layers with explicit interfaces:

- **Regional origin layer:** internal ALB, listener, target groups, ingress/controller configuration, origin security group, regional ACM certificate, access logs and health checks. It is deployed and owned in the workload account/Region.
- **Global edge layer:** CloudFront distribution, CloudFront-scope WAF, viewer certificate in `us-east-1`, global cache/origin policies, DNS aliases and global edge logging configuration. Give it a dedicated state and owner.
- **Payments:** keep the payments origin and its security boundary in the payments account. A shared/global edge design must not silently move payment traffic through an apps-account ALB. Cross-account origin access requires a reviewed architecture/security decision.

Recommended repository adjustment:

```text
infra-live/
  prod-apps/
    us-east-1/
      10-network/
      20-eks/
      30-eks-addons/
      50-regional-origin/
    us-west-2/
      10-network/
      20-eks/
      30-eks-addons/
      50-regional-origin/
  global-edge/
    us-east-1/
      00-cloudfront-waf/
      10-distributions/
      20-dns-routing/
  prod-payments/
    us-east-1/
      50-regional-origin/
    us-west-2/
      50-regional-origin/
  payments-edge/
    us-east-1/
      00-cloudfront-waf/
      10-distributions/
      20-dns-routing/
```

This is a recommended logical layout, not a decision that all global resources must be in one account. The account owner, DNS hosted-zone owner, WAF owner, CloudFront distribution owner, payments routing and cross-account permissions must be decided together. Each state should consume reviewed outputs (for example, ALB DNS name/ARN and certificate ARN) rather than reading another stack's state with broad permissions.

### 6.5 Management-cluster network integration

The two production Argo CD management clusters (`mgmt-nonprod` and `mgmt-prod`) need a real, explicit network path to the private Kubernetes API endpoints of the clusters they manage. Saying "Argo CD manages the spokes" is not enough: Argo must resolve each private endpoint, route to it and be authorized by the target EKS cluster.

**Target ownership model**

| Source | Destination | Permitted purpose | Must not be permitted |
|---|---|---|---|
| mgmt-nonprod VPC | dev, staging and perf private EKS APIs | Argo CD reconciliation and approved health checks | Any prod or payments API |
| mgmt-prod VPC | prod-apps-use1 and prod-apps-usw2 private EKS APIs | Production apps GitOps | Nonprod or payments API |
| mgmt-prod VPC | prod-pay-use1 and prod-pay-usw2 private EKS APIs | Payments GitOps only if explicitly approved by payments security owner | General shared-services access to payment data plane |
| Human admin path | Approved cluster APIs | JIT administrative access through VPN/Direct Connect and approved identity | Public API endpoint as a convenience |

The management VPCs should receive non-overlapping CIDRs from the same IPAM governance process as workload VPCs. Each VPC uses the approved three-AZ subnet plan. Attachments connect to the network-hub TGW; the management source route table and destination TGW route table must both contain the intended path. TGW route propagation alone does not prove that the VPC subnet route table has a route.

**Connectivity checklist**

1. Allocate the management VPC CIDR through IPAM and reserve subnet ranges for the EKS control-plane ENIs and worker nodes.
2. Create private subnets and the VPC/TGW attachment in the approved account and Region.
3. Associate the attachment with the correct TGW route table; do not use a shared route table that can reach unrelated environments.
4. Add only the destination CIDRs needed for the intended cluster APIs. Keep payments in a separate route domain and add explicit inspection policy where required by the network ADR.
5. Add return routes. Confirm that both forward and return traffic use the intended inspection path; avoid asymmetric routing through stateful firewalls.
6. Configure VPC DNS support/hostnames and the required Route 53 Resolver forwarding/association so the private EKS endpoint hostname resolves from the management cluster VPC.
7. Restrict management-cluster egress and destination security-group ingress to the approved source CIDRs/security groups and required Kubernetes API port. Do not open the API to all RFC1918 ranges.
8. Register the management role in the target cluster using EKS access entries and least-privilege Kubernetes RBAC. Network reachability is not authorization.
9. Test positive access to each intended spoke and negative access to every forbidden environment.
10. Record route-table IDs, security-group rules, resolver associations, EKS access-entry principals and test evidence in the cluster inventory.

**Mental model:** four independent gates must all pass: DNS resolution, IP routing, security-group/firewall permission, and EKS/IAM authorization. A failure at any gate prevents Argo CD from managing that cluster.

**Example route intent (illustrative only)**

```text
mgmt-nonprod VPC route table
  dev VPC CIDR       -> TGW
  staging VPC CIDR   -> TGW
  perf VPC CIDR      -> TGW
  default route      -> approved egress path (not workload VPCs)

network-hub TGW route table for nonprod management
  dev attachment     -> dev VPC
  staging attachment -> staging VPC
  perf attachment    -> perf VPC
  no prod/payments propagation

mgmt-prod VPC route table
  prod-apps-use1 CIDR -> TGW
  prod-apps-usw2 CIDR -> TGW
  payment API routes  -> separate approved payment route table only

network-hub TGW route table for prod management
  prod-apps attachments -> prod-apps VPCs
  payment attachments   -> only if payments ADR approves
  no dev/staging/perf propagation
```

This is route intent, not literal Terraform route resources. Use the machine-readable TGW policy and route-table model in the network section as the source of truth. Do not create broad summary routes such as `10.0.0.0/8 -> TGW`.

**Validation contract**

| Test | Expected result |
|---|---|
| CIDR overlap check | No management/workload/inspection VPC overlap |
| DNS from mgmt-nonprod | Private endpoint names resolve for dev/staging/perf only |
| DNS from mgmt-prod | Private endpoint names resolve for approved prod spokes only |
| TCP/API reachability | Required endpoint port reachable for intended spokes |
| Forbidden route | Nonprod cannot route to prod; payments isolation remains intact |
| Security group | Only approved management source can reach API endpoint |
| EKS access entry | Argo role can perform only required Kubernetes actions |
| Negative identity test | Unregistered role is denied even from a reachable network |
| Failure test | Removing a required route or resolver association causes a clear unhealthy cluster connection, not an unnoticed partial sync |

Use Reachability Analyzer, route-table inspection, Resolver query logging and controlled connection tests in a non-production account when deployment is eventually approved. Static route-manifest tests do not prove packet flow.

### 6.6 File-to-code implementation map

The guide contains many code examples. Before copying one, identify its intended destination and how complete it is. Use this convention:

| Label | Meaning | What you must do before use |
|---|---|---|
| **Complete illustrative file** | A whole teaching file with the key structure present | Add environment values, pin dependencies and run format/schema/tests |
| **Partial pattern** | Only the important resource, function or policy is shown | Add omitted providers, variables, permissions, dependencies and tests |
| **Decision template** | Shows choices or route/ownership intent, not deployable resources | Obtain an ADR and translate the decision into reviewed code |
| **Command example** | Shows a command and its expected purpose | Confirm tool version, account context and whether it is read-only |
| **Unvalidated** | Not executed against the declared toolchain/schema | Keep it out of production until the named validation succeeds |

Use the following repository map as the default destination convention. If a later section names a different path, follow the later section and update this map in the same PR.

| Artifact/code area | Suggested file path | Dependencies | Validation |
|---|---|---|---|
| Account manifest | `architecture/accounts.yaml` | Approved account/OU ADR | YAML parse, uniqueness and required-field tests |
| AFT requests | `aft-account-request/` | Control Tower/AFT baseline | AFT-specific validation and disposable account-request test |
| State bootstrap | `bootstrap/state-platform/*.tf` | State-account ADR, KMS/IAM design | fmt, validate, IAM policy tests; isolated backend test later |
| Terragrunt live stacks | `infra-live/<account>/<region>/<layer>/terragrunt.hcl` | Backend and role access | hclfmt, dependency mock tests, plan review in approved environment |
| Reusable Terraform | `infra-modules/<component>/` | Provider/module lock | fmt, validate, TFLint, Checkov/Trivy, unit/policy tests |
| Network route policy | `architecture/network/tgw-policy.json` | IPAM and route ADR | JSON parse, CIDR overlap and positive/negative route tests |
| EKS cluster inventory | `architecture/eks/clusters.yaml` | Account, Region and capacity approvals | Schema and nine-cluster invariant tests |
| EKS add-ons and node pools | `infra-modules/eks-addons/` | EKS version and IAM contracts | Terraform validation and CRD/schema checks |
| Container source | `services/orders/` | Service API/data contract | Unit tests, lint, dependency scan |
| Container image | `services/orders/Dockerfile` | Pinned base image | Docker build, image scan and SBOM |
| Helm chart | `charts/orders/` | Kubernetes/Helm version pins | helm lint and helm template |
| GitOps desired state | `platform-gitops/apps/orders/` | ECR digest, cluster registration | YAML parse, Argo diff/sync test |
| CI workflow | `services/orders/.github/workflows/ci.yaml` | OIDC/ECR roles and pinned actions | actionlint, workflow policy and CI test |
| Observability | `platform-gitops/observability/orders/` | AMP/OTel/Prometheus labels | PromQL tests, dashboard JSON validation and alert tests |
| Tests and policy | `tests/{terraform,policy,architecture,application}/` | All preceding contracts | CI; retain output and commit SHA |

The table is a suggested implementation layout, not a claim that these directories currently exist in the documentation repository. The current repository is a documentation wiki; do not tell a beginner to run a command in a directory that has not actually been created.

---

## 7. EKS fleet

The production target contains two management clusters plus seven workload clusters (nine total). The practical lab uses one `platform-hub` instead of the two production management clusters. Management-cluster Regions and capacity remain approval gates because the source PDF does not specify them consistently.

| Cluster | Account/Region | Purpose | Nodes |
|---|---|---|---:|
| mgmt-nonprod | shared-services / Region TBD | Non-production Argo CD hub | Capacity TBD |
| mgmt-prod | shared-services / Region TBD | Production Argo CD hub | Capacity TBD |
| dev | dev/use1 | Shared dev, off at night | ~10 |
| staging | staging/use1 | Rehearsal | ~25 |
| perf | perf/use1 | Load/chaos, on demand | 0–170 |
| prod-apps-use1 | prod-apps/use1 | Non-payment prod | ~70, up to 170 |
| prod-apps-usw2 | prod-apps/usw2 | Warm DR | ~20 |
| prod-pay-use1 | prod-payments/use1 | Payments | ~12 |
| prod-pay-usw2 | prod-payments/usw2 | Payments DR | ~6 |

**EKS module pattern**

~~~hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "21.29.0"

  name               = var.cluster_name
  kubernetes_version = var.kubernetes_version
  vpc_id             = var.vpc_id
  subnet_ids         = var.private_subnet_ids

  endpoint_public_access  = false
  endpoint_private_access = true
  authentication_mode     = "API"
  enable_cluster_creator_admin_permissions = false

  encryption_config = {
    provider_key_arn = var.eks_kms_key_arn
    resources        = ["secrets"]
  }

  enabled_log_types = ["api", "audit", "authenticator"]
  addons = {
    coredns = {
      addon_version = var.addon_versions.coredns
      most_recent   = false
    }
    kube-proxy = {
      addon_version = var.addon_versions.kube_proxy
      most_recent   = false
    }
    vpc-cni = {
      addon_version = var.addon_versions.vpc_cni
      most_recent   = false
    }
    eks-pod-identity-agent = {
      addon_version = var.addon_versions.pod_identity_agent
      most_recent   = false
    }
    aws-ebs-csi-driver = {
      addon_version = var.addon_versions.ebs_csi
      most_recent   = false
    }
  }

  eks_managed_node_groups = {
    system = {
      name           = "meridian-system"
      instance_types = var.system_instance_types
      capacity_type  = "ON_DEMAND"
      min_size       = 3
      max_size       = 6
      desired_size   = 3
      ami_type       = "BOTTLEROCKET_x86_64"
    }
  }

  tags = var.tags
}
~~~

Pin provider/module versions together. Use Bottlerocket/Graviton where supported. Private API, logs, encryption, Pod Identity/IRSA and separate node roles are baseline.

**Karpenter NodePool pattern**

~~~yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
spec:
  template:
    metadata:
      labels: {workload-tier: application}
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: bottlerocket
      requirements:
        - {key: kubernetes.io/arch, operator: In, values: [arm64, amd64]}
        - {key: karpenter.sh/capacity-type, operator: In, values: [spot, on-demand]}
  limits:
    cpu: "2500"
    memory: 5000Gi
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 5m
    budgets:
      - nodes: "10%"
---
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: bottlerocket
spec:
  amiFamily: Bottlerocket
  amiSelectorTerms:
    - alias: bottlerocket@<approved-version>
  role: MeridianKarpenterNodeRole
  subnetSelectorTerms:
    - tags: {karpenter.sh/discovery: prod-apps-use1}
  securityGroupSelectorTerms:
    - tags: {karpenter.sh/discovery: prod-apps-use1}
~~~

Generate selectors per cluster; add controller IAM, interruption queue, SQS, AMI drift and limits. Squad namespaces receive ResourceQuota, LimitRange, default-deny NetworkPolicy, Pod Security Admission restricted and RBAC. Kyverno rejects privileged/root pods, hostPath, missing requests/limits, unapproved registries, mutable prod tags and unsigned images. Add explicit DNS/telemetry/ingress/egress rules.

Capacity model: 550 normal/1,600 event pods, three-AZ spread, HPA, Karpenter, PDBs, graceful shutdown, readiness gates, ENI/IP capacity and AZ-failure tests. Quarterly upgrades: scan removed APIs, verify add-ons, upgrade dev/staging/perf, then DR, then primary; roll nodes gradually and record versions.

## 8. Data platform

| Store | Use | Blueprint sizing |
|---|---|---|
| Aurora orders | Orders/items/history | `prod-apps`; writer db.r7g.4xlarge, 2 readers same class |
| Aurora inventory | Stock/reservations | `prod-apps`; writer db.r7g.2xlarge, 2 readers |
| Aurora catalogue | Listings/sellers/prices | `prod-apps`; writer db.r7g.2xlarge, 3 readers |
| Aurora identity | Profiles/credentials/consent | `prod-apps`; writer db.r7g.2xlarge, 2 readers |
| Aurora payments | Intents/refunds/tokens | `prod-payments` only; writer db.r7g.2xlarge, 2 readers |
| DynamoDB | Carts/idempotency/rate counters | On-demand, global table, TTL |
| Valkey | Sessions/hot reads | Two clusters, Global Datastore for sessions |
| OpenSearch | Search | Six data nodes |
| MSK | Order/inventory/catalogue/clickstream | Six kafka.m7g.xlarge, 2/AZ, RF=3 |
| S3 | Images/lake/logs/backups/state | Versioning/lifecycle/replication |

**Aurora module pattern**

~~~hcl
module "aurora" {
  source = "terraform-aws-modules/rds-aurora/aws"
  version = "9.13.0"
  name = var.cluster_name
  engine = "aurora-postgresql"
  engine_version = var.engine_version
  database_name = var.database_name
  master_username = var.master_username
  manage_master_user_password = true
  instances = var.instances
  vpc_id = var.vpc_id
  db_subnet_group_name = var.db_subnet_group_name
  vpc_security_group_ids = var.security_group_ids
  storage_encrypted = true
  kms_key_id = var.kms_key_arn
  backup_retention_period = 35
  iam_database_authentication_enabled = true
  enabled_cloudwatch_logs_exports = ["postgresql"]
  deletion_protection = true
  apply_immediately = false
  tags = var.tags
}
~~~

Wire subnet/SG/parameter groups, RDS Proxy, Secrets Manager rotation, alarms, Global Database secondary and per-context instance maps. The four non-payment clusters belong to `prod-apps`; payments belongs only to `prod-payments`, with separate KMS/IAM/network/backup. The `instances` input must match the selected Aurora module version; define explicit per-context maps rather than assuming one generic map fits all clusters. 550 pods × default pool 10 = 5,500 connections, above roughly 5,000; use RDS Proxy and start Hikari pool 5–10, then tune from telemetry.

DynamoDB global tables need conflict/TTL/failover semantics; they do not solve double-spend/inventory consistency. MSK: six brokers/three AZs, RF=3, tiered storage, topic retention/partitioning, IAM auth/ACLs, schema ownership and MSK Replicator. OpenSearch: six data nodes, VPC-only, encryption, fine-grained access, S3 snapshots and restore/reindex. Valkey: separate sessions/cart and hot-read clusters; sessions use Global Datastore; cache is rebuildable. S3 media private behind CloudFront OAC with CRR; lake raw clickstream/CDC via Firehose/MSK, Iceberg, 13 months hot then Glacier tier. Analytics reads curated exports, never production databases directly.

## 9. ECR and CI supply chain

Artifact path: source → tests → SAST/dependency scan → build → SBOM → image scan → sign/attest → immutable ECR digest → promotion PR → Argo CD. Central ECR in shared-services; policies allow only named workload accounts. Payments images use approved payment registry path/account. Production uses digest, not mutable tag.

**ECR pattern**

~~~hcl
resource "aws_ecr_repository" "service" {
  name = var.repository_name
  image_tag_mutability = "IMMUTABLE"
  image_scanning_configuration {scan_on_push = true}
  encryption_configuration {
    encryption_type = "KMS"
    kms_key = var.kms_key_arn
  }
  tags = var.tags
}
~~~

GitHub roles: PR validation (no AWS), non-prod publisher, production promotion, infra plan, infra apply. OIDC trust binds exact repo and protected environment. Apply requires approval and account/state-scoped role. No long-lived keys.

**OIDC trust policy**

~~~json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com"},
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {"StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
      "token.actions.githubusercontent.com:sub": "repo:meridian-org/checkout:environment:production"
    }}
  }]
}
~~~

**Reusable verify workflow**

~~~yaml
name: reusable-verify
on:
  workflow_call:
jobs:
  verify:
    permissions:
      contents: read
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements-dev.txt
      - run: pytest -q
      - run: pip-audit -r requirements.txt
~~~

Add Syft SBOM, Trivy scan, image signing, provenance attestation and verification before promotion. Retain test/scan/provenance evidence. Readable action tags above are examples; production pins reviewed full commit SHAs. Never execute untrusted fork code with write tokens/secrets. Serialize Terraform applies per state key. Never publish state/plan files.

## 10. GitOps and progressive delivery

Two hubs in shared-services:
- argocd-nonprod manages dev, staging, perf.
- argocd-prod manages prod-apps-use1/usw2 and prod-pay-use1/usw2.

Separate installations have distinct RBAC, credentials, repositories and AppProjects. Hub outage pauses deployments but workloads continue. Back up config and document emergency deployment path.

**Production AppProject pattern — restrictive starting point, not a drop-in chart allowlist**

Use one project per trust boundary and keep destinations to actual application namespaces, not `*`. Add only the resource kinds the approved chart renders. Keep cluster-scoped CRDs/controllers in the platform-addons project, not a service team's project.

~~~yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: prod-apps
  namespace: argocd-prod
spec:
  sourceRepos: [https://github.com/meridian-org/platform-gitops.git]
  destinations:
    - {namespace: "meridian-*", server: https://prod-apps-use1.example.invalid}
    - {namespace: "meridian-*", server: https://prod-apps-usw2.example.invalid}
  clusterResourceWhitelist: []
  namespaceResourceWhitelist:
    - {group: "", kind: ConfigMap}
    - {group: "", kind: Secret}
    - {group: "", kind: Service}
    - {group: "", kind: ServiceAccount}
    - {group: apps, kind: Deployment}
    - {group: apps, kind: StatefulSet}
    - {group: batch, kind: Job}
    - {group: batch, kind: CronJob}
    - {group: autoscaling, kind: HorizontalPodAutoscaler}
    - {group: networking.k8s.io, kind: Ingress}
    - {group: networking.k8s.io, kind: NetworkPolicy}
    - {group: argoproj.io, kind: Rollout}
~~~

Payments has separate project/repos/destinations. Use ApplicationSets with region-specific values. Production prune disabled until deletion safety is tested. Canary analysis queries SLO telemetry and fails closed if telemetry is unavailable; fixed pauses alone are not acceptance criteria.

## 11. Observability

OpenTelemetry SDK/collectors → AMP metrics, Tempo traces, OpenSearch logs, CloudWatch AWS telemetry; Managed Grafana dashboards; PagerDuty/Slack/Jira routing. ~12M active series is a cardinality/cost risk: no user/order/session IDs as labels; enforce allowlists and team budgets.

**Collector pattern**

~~~yaml
receivers:
  otlp:
    protocols:
      grpc: {endpoint: 0.0.0.0:4317}
      http: {endpoint: 0.0.0.0:4318}
processors:
  memory_limiter: {check_interval: 1s, limit_mib: 512}
  batch: {timeout: 5s, send_batch_size: 8192}
  attributes/drop-sensitive:
    actions:
      - {key: enduser.id, action: delete}
      - {key: user.email, action: delete}
      - {key: http.request.header.authorization, action: delete}
exporters:
  otlp:
    endpoint: tempo-distributor.observability.svc.cluster.local:4317
    tls: {insecure: false}
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, attributes/drop-sensitive, batch]
      exporters: [otlp]
~~~

Add metrics/log pipelines, auth, retry queues and exporters. Never export PAN, credentials or unnecessary personal data. Define SLOs for availability, success ratio, p95/p99 latency, order/payment success, queue age, inventory freshness and saturation. Use multi-window burn-rate alerts; every alert has owner, severity and runbook.

## 12. Backup and DR

| Component | Primary | DR | Replication | Target RPO | Target RTO |
|---|---|---|---|---|---|
| EKS apps | Full | ~30% capacity | GitOps | n/a | workload-specific |
| Aurora | Writer/readers | Global DB secondary | Storage-level | <1 min | 15–30 min |
| DynamoDB | Global table | Global table | Multi-Region | seconds | regional client switch |
| Valkey | Primary | Global Datastore | Async | seconds | ~10 min |
| OpenSearch | Primary | Snapshot/rebuild | S3 snapshot | 1h | 60–90 min |
| MSK | 6 brokers | Replicated topics | MSK Replicator | seconds | ~10 min |
| S3 | Primary | Replica | CRR/versioning/Object Lock | minutes | read replica |

These are blueprint targets, not achieved measurements. The PDF's Tier 0 RTO target is 30 minutes and failover is a human-authorized regional decision using Route 53 Application Recovery Controller routing controls; DNS TTL or a successful Terraform plan does not prove recoverability.

**Backup plan pattern — source-account plan with local vault and cross-account copy**

The workload account needs a local target vault for the initial recovery point. The copy action sends a second recovery point to the isolated `backup-vault` account/Region. The destination vault, resource policy, KMS key policy, backup role and organization backup policy must exist first. Backup Selection and IAM role resources are intentionally omitted; this is not a deployable plan.

~~~json
{
  "BackupPlanName": "meridian-production-daily",
  "Rules": [{
    "RuleName": "daily-35-day-recovery",
    "TargetBackupVaultName": "meridian-production-local",
    "ScheduleExpression": "cron(0 2 * * ? *)",
    "StartWindowMinutes": 60,
    "CompletionWindowMinutes": 360,
    "Lifecycle": {"DeleteAfterDays": 35},
    "CopyActions": [{
      "DestinationBackupVaultArn": "arn:aws:backup:us-west-2:444455556666:backup-vault:meridian-dr-copy",
      "Lifecycle": {"DeleteAfterDays": 90}
    }]
  }]
}
~~~

Vault Lock in backup-vault; workload admins cannot delete/shorten retention. Review compliance retention before activation.

Failover: declare incident/commander; freeze releases; assess impairment/replication lag; fence writes; authorize; promote Aurora; verify DynamoDB; validate Valkey/MSK offsets; deploy/scale DR EKS through GitOps; validate secrets/KMS/ingress; shift traffic through approved edge/DNS; run synthetic journeys; monitor order/payment integrity; keep primary fenced until reconciliation and approved failback. DNS is not a consistency mechanism. Monthly Aurora restore into staging; quarterly timed failover/failback; record achieved RTO/RPO.

## 13. FinOps and operations

PDF illustrative AWS estimate: ~USD 450,000/month; commercial tools separately ~USD 45,000–60,000/month. Planning estimates, not quotes. Reprice using actual Region, usage, discounts, support, transfer, NAT, Shield, savings plans and event duration.

Tags: squad, cost-center, environment, data-class, managed-by, service, owner. Track cost by account/squad/service, shared platform allocation, cost per successful order, NAT/data transfer, idle EKS, storage lifecycle and telemetry cardinality. Dev shuts down at night; perf on demand; sandbox cap USD 300 with idle closure. Never shut down DR/shared services on idle CPU alone.

Each service needs owner/secondary, catalog, tier/dependencies/classification, runbook, SLO/error budget, alert route, rollback/migration plan, capacity model, restore owner and threat model. Incident roles: commander, ops lead, communications, service owner, security lead. High-severity acknowledgement target 15 minutes. Track pages/engineer, after-hours load, toil, alert precision, change failure rate and MTTR.

## 14. Static validation only

Tools: terraform fmt/validate/test, TFLint, Checkov, Trivy config, OPA/Conftest, IAM Access Analyzer policy validation, kubeconform, kube-linter, helm lint/template, actionlint, shellcheck, pytest, pip-audit, Syft, Cosign.

~~~bash
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
tflint --recursive
checkov -d .
trivy config .
actionlint .github/workflows/*.yml
shellcheck scripts/*.sh
helm lint charts/*
helm template catalogue charts/catalogue -f charts/catalogue/values-prod.yaml
kubeconform -strict -summary rendered/
pytest -q
~~~

Pin tools. terraform init -backend=false may download providers/modules but creates no resources. Do not use real AWS credentials/remote state. Never run apply.

Policy tests enforce approved Regions; account OU/owner/tags; no CIDR overlap; no broad prod/non-prod routes; no broad payments access; 3-AZ VPC/flow logs; private EKS API; digest images; OIDC/no human keys; immutable encrypted ECR; S3 public block/log retention; Argo project boundaries; Aurora PITR/KMS/deletion protection; backup-vault copies; provenance/vulnerability gates.

## 15. Implementation order and acceptance gates

Use the [sequential implementation path](#how-to-follow-this-guide--sequential-implementation-path) near the beginning of this document as the operator's checklist. This condensed matrix is the same order; it exists here as a final gate register.

| Order | Workstream | Required evidence before proceeding |
|---:|---|---|
| 0 | Requirements and ADRs | Account/cluster/Aurora inventories, scale assumptions, owners and CIDR plan reconciled |
| 1 | Organizations, Control Tower, AFT and account baseline | OU/account model, baseline ownership, SCP positive/negative tests |
| 2 | Identity and security | Human/workload access matrix, OIDC/Pod Identity contracts, logging/KMS checks |
| 3 | Terraform foundation | Isolated state per layer, locking/recovery design, pinned toolchain and static checks |
| 4 | IPAM, VPC, TGW, inspection and DNS | Non-overlap, AZ mapping, route matrix, payment isolation and negative reachability tests |
| 5 | EKS fleet | Nine-cluster production inventory, private API, add-on pins, node pools, admission, quotas and upgrade plan |
| 6 | Data platform and recovery design | Five Aurora contexts, DynamoDB, Valkey, MSK, OpenSearch, S3, encryption and restore contracts |
| 7 | CI and artifact supply chain | OIDC, pinned actions, tests, SBOM, scan, signature and provenance verification |
| 8 | GitOps and progressive delivery | Two hubs, AppProjects, ApplicationSets, promotion, canary analysis and rollback tests |
| 9 | Edge and ingress | Private-origin isolation, TLS, CloudFront/WAF policy, logging, Shield and DNS/ARC safety |
| 10 | Observability and operations | OTel pipelines, cardinality budget, SLO/alert tests, incident ownership and runbooks |
| 11 | DR exercises and production-readiness review | Restore/failover/failback procedures, measured evidence and explicit limitations |
| 12 | FinOps and capacity acceptance | Budgets, tags, allocation, peak-capacity model and cost thresholds |

**Gate rule:** a gate is complete only when its configuration/code, tests and evidence exist and are reviewed. In this no-deploy repository, static and mocked checks can validate structure and policy intent; they cannot prove AWS integration, performance, achieved RTO/RPO, PCI compliance or production readiness.

## 16. Version discipline

Use current AWS docs for Control Tower/AFT, Organizations/SCPs, Identity Center, IPAM, TGW/RAM, Network Firewall, Resolver, Terraform provider, EKS/Karpenter, Aurora Global Database, DynamoDB global tables, Valkey Global Datastore, MSK Replicator, AWS Backup and Security Hub. Use GitHub Actions OIDC/attestations, Argo CD AppProjects/ApplicationSets/Rollouts, OpenTelemetry, AMP and Managed Grafana docs.

Pin providers, modules, Helm charts, base-image digests and GitHub Actions full commit SHAs. Maintain a tested compatibility matrix. Version numbers shown are reference pins, not guarantees of current compatibility. Full module wiring, version-specific validation, AWS integration tests, security review, performance tests and operational exercises remain required.

**Status: no AWS resources deployed. Static validation/mocked tests remain to be executed. Code presence is not proof of production acceptance.**


## 17. First technical audit — findings and validation boundary

### Corrected in this revision
- VPC requests its CIDR from AWS VPC IPAM rather than accepting a manually supplied VPC CIDR.
- Account counts, Aurora ownership and Argo CD topology are reconciled to the detailed PDF; unresolved account-count differences remain decisions, not invented facts.
- Workload-account layers match the PDF's 00/10/20/30/40/50/60 dependency model. Organization/AFT is separated from workload states.
- EKS secret encryption receives the cluster KMS key ARN.
- Karpenter Bottlerocket AMI selection is explicitly versioned rather than implicitly floating.
- AppProject destinations are restricted to application namespaces; platform cluster-scoped resources are separated from service-team permissions.
- AWS Backup distinguishes the workload account's local vault from the isolated cross-account copy destination.

### Still not implementation-complete
- AFT request shape is not the complete AWS-supported deployment, customization repositories, pipelines and prerequisites.
- SCP is a policy design example. Do not attach it until service-specific Region exceptions and Control Tower behavior are tested in a disposable governed OU.
- IPAM pool creation, allocation scopes, RAM sharing, child subnet CIDR derivation, TGW route associations/propagations, appliance-mode routing and firewall policies need complete modules and tests.
- EKS access entries, add-on version pins, Karpenter controller IAM, interruption SQS queue, node role/profile, AMI rollout, security-group rules and per-cluster NodePools need complete modules.
- Aurora Global Database, RDS Proxy, parameter groups, per-context instance maps, DynamoDB global-table conflict semantics, MSK replication, OpenSearch recovery and Valkey failover need full wiring and tests.
- Backup still needs Backup Selection, IAM role, source/destination vault policies, KMS grants, Vault Lock configuration and an isolated restore test.
- GitHub Actions, OIDC roles, ECR repository policies, image signing/attestation verification, Argo ApplicationSets/Rollouts and observability exporters need end-to-end contract tests.
- The illustrative workflow assumes a Python service with requirements files; it is not language-neutral. A shared workflow must accept explicit language/build/test inputs or call language-specific workflows.
- SCP, IAM, Terragrunt and Kubernetes examples remain patterns until checked against pinned schemas/tool versions.

### No-deploy validation performed
- Reviewed the merged Markdown against the attached Meridian PDF for account inventory, Terraform layer order, VPC/IPAM, EKS module conventions, Aurora ownership and DR targets.
- Checked VPC module inputs against its Terraform Registry page and S3 lockfile behavior against HashiCorp/AWS guidance.
- No AWS credentials, remote Terraform backend, account vending, apply, cluster/database creation, IAM mutation or DNS mutation were used.
- No full Terraform, Kubernetes, Helm, IAM policy or workflow validation is claimed. Executable configuration and automated tests are still required.

### References checked
- [Terraform AWS VPC module 5.21.0](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/5.21.0)
- [Terraform AWS EKS module 20.37.1](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/20.37.1?tab=inputs)
- [Terraform AWS Aurora module 9.13.0](https://registry.terraform.io/modules/terraform-aws-modules/rds-aurora/aws/9.13.0)
- [HashiCorp S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) and [AWS backend guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/terraform-aws-provider-best-practices/backend.html)

**Status (historical snapshot):** this section records the findings and validation boundary at the time of that audit. It is not the current implementation roadmap. Sections 18–26 now contain later implementation increments and beginner walkthrough material. The guide remains a no-deploy documentation reference; no production readiness or AWS integration is implied.

## 18. Implementation increment 1 — Organizations, Control Tower, AFT and account baseline

### Beginner walkthrough — understand the account factory before configuring it

#### The problem this layer solves

An AWS account is an isolation and ownership boundary, not merely another folder in the console. Meridian has separate production, payments, security, network, data and non-production responsibilities. If every engineer and workload shared one account, a mistaken policy, compromised credential or noisy workload could affect unrelated systems. Separate accounts reduce the blast radius and let teams apply different controls, budgets, audit rules and operational ownership.

Think of the organization as the company-wide control plane. Organizational Units (OUs) group accounts by risk or purpose. Service Control Policies (SCPs) set the maximum permissions available in an OU or account; they do not grant permissions. IAM policies and roles inside an account still decide what an identity can do within that maximum.

#### The moving parts and their jobs

- **AWS Organizations** creates the organization, accounts, OUs and policy attachment points.
- **Control Tower** establishes a governed landing zone: account structure, baseline controls, central logging and audit integration.
- **Account Factory for Terraform (AFT)** automates repeatable account requests and customizations through version-controlled repositories and pipelines.
- **Account baseline** is the set of controls every account receives: logging, security enrollment, KMS, tags, budgets, approved Regions and execution roles.
- **Workload stacks** are deliberately separate. They must not start until the account baseline is complete.

AFT is not a magic Terraform resource that creates the entire organization in one apply. It is an account-provisioning framework with prerequisite infrastructure, dedicated repositories and pipelines. Treat its upstream release and interface as versioned dependencies. The example later in this section illustrates the request intent; compare it with the exact request schema of the pinned AFT release before treating it as executable.

#### Follow one account request end to end

1. A squad owner submits a reviewed account request with a unique email, account name, OU, owner, cost centre, data classification and approved Regions.
2. Review automation rejects missing ownership metadata, duplicate email/name, invalid OU and unapproved Region requests.
3. The protected AFT request pipeline processes the request. Account creation/enrolment is asynchronous; a merged PR does not mean the account is ready.
4. AFT account customizations install the account baseline. Central security services receive the account's logs and findings.
5. A readiness check confirms baseline roles, Config/CloudTrail coverage, KMS access, budgets, tags and policy inheritance.
6. Only then can the network stack attach the account to shared network services.

The key dependency is **account exists → governance enrolled → baseline ready → network attached → workloads permitted**. Do not collapse these into one opaque pipeline.

#### Understand the example before editing it

In the AFT request example, AccountEmail is the unique AWS account root email, AccountName is the human-readable account name, ManagedOrganizationalUnit selects the OU, and account_tags provide ownership and cost metadata. account_customizations_name selects a customization set. These values are inputs to the account-vending workflow; they are not IAM permissions and do not themselves prove the baseline ran.

Before implementing, create a field contract: source of each value, validation rule, owner, whether it is immutable, and where the pipeline records its result. Never place real personal email addresses, account IDs or secrets in this learning repository.

#### Failure cases a platform engineer must anticipate

- **Request accepted but account not ready:** pipeline status is not the same as baseline completion. Keep a state machine and readiness report.
- **Wrong OU:** account may inherit inappropriate SCPs or miss required controls. Test the effective policy set before moving workloads.
- **SCP blocks a service-linked role or Control Tower operation:** test service integrations and break-glass paths in a disposable governed test OU before broad attachment.
- **Central log delivery denied:** validate destination bucket policy, KMS key policy and source service delivery permissions together.
- **Duplicate or malformed request:** reject before account vending; do not rely on a later AWS API failure.

#### No-deploy exercise and evidence

Create a sample request for sandbox-checkout using fake values. Write tests for valid request, duplicate email, unknown OU, missing cost centre and forbidden Region. Validate JSON/HCL syntax and policy logic locally. The evidence is the test report plus the rendered intended OU/tag/policy assignment—not a claim that an AWS account was created. A real production rollout additionally requires a controlled test organization, AWS integration tests, security review and operational ownership sign-off.

### Execution sequence

1. Resolve account-count, OU, ownership and Region decisions in [18.1](#181-architecture-decisions-before-account-vending).
2. Define the target OU tree, account inventory and owners in [18.2](#182-target-ou-tree-and-ownership).
3. Establish the Control Tower landing-zone prerequisites and bootstrap sequence in [18.3](#183-control-tower-bootstrap-sequence).
4. Separate the AFT management plane and account-request workflow in [18.4](#184-aft-management-plane-design).
5. Create the account customization repository structure in [18.5](#185-aft-customization-repository-layout).
6. Assign baseline responsibilities to the correct account and pipeline in [18.6](#186-baseline-ownership--what-runs-where).
7. Define account-local baseline configuration and central security controls in [18.7](#187-account-local-baseline-terraform-examples) and [18.8](#188-central-security-configuration-contract).
8. Stage preventive SCPs safely, then run static and mocked tests in [18.9](#189-scp-and-control-tower-preventive-control-rollout) and [18.10](#1810-no-deploy-execution-and-test-workflow).
9. Stop at the [increment 1 completion gate](#1811-increment-1-completion-gate).


This increment turns the landing-zone design into a reviewable implementation contract. It is no-deploy: code and plans may be authored and statically checked, but no organization, account, OU, policy, role, trail or resource is to be created or changed.

### 18.1 Architecture decisions before account vending

The PDF names these 12 core accounts:

| OU | Account | Responsibility | Provisioning path |
|---|---|---|---|
| Root | meridian-management | Billing, Organizations, Control Tower management | Organization management account; not vended by AFT |
| Security | security-audit | Security delegated administration and audit | Control Tower Audit account |
| Security | log-archive | Central organization logs and immutable retention | Control Tower Log Archive account |
| Security | backup-vault | Isolated cross-account/cross-Region recovery vault | AFT after landing zone |
| Infrastructure | network-hub | IPAM, TGW, Network Firewall, Resolver | AFT |
| Infrastructure | shared-services | ECR, runners, Argo hubs, Grafana, Terraform CI roles | AFT |
| Workloads-NonProd | dev | Development | AFT |
| Workloads-NonProd | staging | Production-shaped release rehearsal | AFT |
| Workloads-NonProd | perf | 50–100% production load/chaos tests | AFT |
| Workloads-Prod | prod-apps | Non-payment commerce workloads | AFT |
| Workloads-Prod | prod-payments | PCI-scoped payment/wallet/refund workloads | AFT |
| Data | data-lake | S3, Glue, Athena, Redshift Serverless | AFT |

The PDF also specifies 14 squad sandbox accounts, each with a USD 300 monthly budget cap and idle closure automation. These are AFT-vended accounts under a Sandbox OU, not 14 shared namespaces.

**AFT management account decision:** current AWS guidance requires a dedicated AFT management account and strongly recommends a separate AFT OU. This account is not named in the PDF inventory. Record an ADR gate: provision a dedicated aft-management account under an AFT OU, or obtain explicit architecture/security approval for another supported placement. Do not silently fold AFT into shared-services or the organization management account. If accepted, the known count becomes 13 named core accounts plus 14 sandboxes; the PDF's “about 14” headline and two unnamed accounts still require reconciliation.

**Control Tower account mapping:** security-audit and log-archive are the Audit and Log Archive accounts selected when the landing zone is created. They are not ordinary AFT requests after the fact. The organization management account is also not vended by AFT. Do not let AFT customizations modify Control Tower-managed resources.

**Home Region decision:** the PDF uses us-east-1 as primary and us-west-2 as DR. Set the Control Tower home Region to us-east-1 only after confirming residency, support and operational requirements. Control Tower home Region cannot be changed after landing-zone setup. Extend governance to us-west-2 before vending production DR accounts. The home Region is a governance choice, not a claim that all AWS services or control-plane resources are regionalized there.

### 18.2 Target OU tree and ownership

~~~text
Root (meridian-management)
├── Security
│   ├── security-audit
│   ├── log-archive
│   └── backup-vault
├── Infrastructure
│   ├── network-hub
│   └── shared-services
├── Workloads-NonProd
│   ├── dev
│   ├── staging
│   └── perf
├── Workloads-Prod
│   ├── prod-apps
│   └── prod-payments
├── Data
│   └── data-lake
├── Sandbox
│   └── sandbox-<squad> x 14
├── AFT
│   └── aft-management                 # ADR pending
├── PolicyStaging
│   └── disposable policy test account
└── Suspended
    └── retired accounts only
~~~

PolicyStaging is a test boundary for preventive controls. Do not move production accounts into it. Suspended is an OU, not an account; retired accounts move there only after approved decommissioning.

### 18.3 Control Tower bootstrap sequence

The management-account bootstrap is a one-time, high-privilege operation and is not part of an ordinary workload Terraform pipeline.

1. Establish the organization management account with root email ownership, MFA, billing contacts and tightly controlled break-glass.
2. Enable AWS Organizations all-features mode and confirm trusted-access prerequisites.
3. Create or select the Audit and Log Archive accounts using the PDF names and unique controlled email aliases.
4. Enable Control Tower in us-east-1; govern us-west-2 as an additional Region.
5. Configure the Security OU, log retention and organization CloudTrail. Preserve Control Tower-managed buckets, roles, trails and Config resources; never recreate or mutate them from an account baseline module.
6. Create the remaining OUs: Infrastructure, Workloads-NonProd, Workloads-Prod, Data, Sandbox, AFT, PolicyStaging and Suspended.
7. Enable Control Tower baselines and mandatory controls for each OU before placing production accounts in it.
8. Register/enroll existing accounts only through the supported Control Tower process; remediate drift before AFT customizations.
9. Verify centralized CloudTrail delivery, Config recording, audit access and account enrollment before continuing.

Control Tower creates and owns foundational resources. Terraform manages customer-owned extensions around them, not the Control Tower-managed resources. This prevents drift and accidental breakage.

### 18.4 AFT management-plane design

AFT is a separate account-provisioning control plane, not a Terraform module to run from every workload account.

**Repository contracts**

| Repository | Contents | Change trigger |
|---|---|---|
| aft-account-request | One Terraform module call per account request | Reviewed Git push starts account request pipeline |
| aft-global-customizations | Baseline applied to all AFT-managed accounts | AFT global customization pipeline |
| aft-account-customizations | Named templates: prod, nonprod, payments, data, sandbox | Template selected in account request |
| aft-account-provisioning-customizations | Provisioning-time integrations requiring the AFT provisioning framework | AFT provisioning stage |

The AFT management account hosts orchestration, pipelines, state and supporting services. AFT supports Terraform Community Edition, HCP Terraform and Terraform Enterprise; choose one explicitly and pin the tested Terraform/AFT combination. This reference uses GitHub as VCS because the project is already managed in GitHub; configure AFT's GitHub integration using its supported interface. Do not assume GitHub Actions replaces AFT's account-vending pipelines.

**AFT deployment contract**

- Deploy the official AWS-maintained AFT module from the AWS AFT repository at a reviewed immutable release/tag.
- Keep the full module input contract in the AFT deployment root; do not copy a guessed minimal module block into a workload stack.
- Record AFT release, Terraform distribution/version, VCS provider, repository names, home Region, feature flags, VPC choice, KMS settings and CodeBuild compute choice in a compatibility record.
- Use a dedicated execution role and state backend for AFT. Only the protected landing-zone pipeline may assume the highly privileged installation role.
- Configure pipeline notifications and failure routing to platform/security owners.
- Protect account-request branches with required review, CODEOWNERS, status checks and no direct pushes.
- Treat account email, account name and OU as immutable provisioning inputs once submitted. Changes require a migration/exception process.

**Account-request example**

This is the AFT account-request repository shape documented by AWS. The local module path is supplied by the AFT repository; this is not a custom module invented by Meridian.

~~~hcl
module "prod_apps" {
  source = "./modules/aft-account-request"

  control_tower_parameters = {
    AccountEmail              = "aws-prod-apps@example.com"
    AccountName               = "meridian-prod-apps"
    ManagedOrganizationalUnit = "Workloads-Prod"
    SSOUserEmail              = "cloud-admin@example.com"
    SSOUserFirstName          = "Platform"
    SSOUserLastName           = "Team"
  }

  account_tags = {
    environment = "prod"
    owner        = "platform"
    cost-center  = "cc-1001"
    data-class   = "confidential"
  }

  change_management_parameters = {
    change_reason       = "Create the non-payment production workload account"
    change_requested_by = "platform-team"
  }

  custom_fields = {
    environment  = "prod"
    data_class   = "confidential"
    pci_scope    = "false"
    primary_region = "us-east-1"
    dr_region      = "us-west-2"
  }

  account_customizations_name = "prod"
}
~~~

For payments, use a unique root email, AccountName meridian-prod-payments, ManagedOrganizationalUnit Workloads-Prod, data-class restricted, pci_scope true and account_customizations_name payments. For non-production accounts use the corresponding OU and template. Never reuse one root email for multiple AWS accounts.

**AFT request review rules**

- Module names must be unique per request.
- Account email must be unique and owned by the organization.
- OU name must match a provisioned OU with its Control Tower baseline enabled.
- Customization name must match an existing folder in the account-customizations repository.
- Tags and custom fields must pass schema/policy tests before merge.
- Payments requests require Security and PCI owner approval.
- Sandbox requests require a named squad owner and USD 300/month budget policy.
- Account vending is queued by AFT; merge does not mean the account is immediately ready.

### 18.5 AFT customization repository layout

The account customization folder name must match account_customizations_name. Terraform configuration belongs under the named folder's terraform directory; API helper scripts belong under the documented helper directories.

~~~text
aft-global-customizations/
├── README.md
└── terraform/
    ├── providers.tf.jinja
    ├── backend.tf.jinja
    ├── account-baseline.tf
    ├── account-alias.tf
    ├── ebs-encryption.tf
    ├── s3-public-access-block.tf
    ├── access-analyzer.tf
    └── budget.tf

aft-account-customizations/
├── README.md
├── prod/
│   ├── terraform/
│   │   ├── providers.tf.jinja
│   │   ├── backend.tf.jinja
│   │   └── prod-controls.tf
│   └── api_helpers/
├── payments/
│   ├── terraform/
│   │   ├── providers.tf.jinja
│   │   ├── backend.tf.jinja
│   │   └── pci-controls.tf
│   └── api_helpers/
├── nonprod/
│   └── terraform/
├── data/
│   └── terraform/
└── sandbox/
    ├── terraform/
    └── api_helpers/

aft-account-provisioning-customizations/
└── README.md
~~~

This is the structure of repositories consumed by AFT. The project keeps the implementation reference in this Markdown guide as requested; the tree is an implementation target, not a claim that these repository files already exist.

### 18.6 Baseline ownership — what runs where

Do not implement every baseline control in every account. Separate organization-level controls from account-local controls.

| Control | Owner / deployment scope | Implementation rule |
|---|---|---|
| Organization CloudTrail | Control Tower management + Log Archive | Use the Control Tower organization trail; verify all Regions, management events, log-file validation and delivery. Do not create a competing trail in every account. |
| AWS Config recorder and delivery | Control Tower + member accounts | Preserve Control Tower-managed recorders/delivery channels. Deploy organization conformance packs/rules from the supported delegated administrator/management account path. |
| PCI DSS Config conformance pack | Security delegated admin, organization scope with explicit target OUs | Apply to payments and formally designated PCI scope; record target scope and exceptions rather than implying every sandbox is PCI. |
| GuardDuty | Security delegated admin; all governed accounts/Regions | Organization auto-enable; central findings and delegated administration. |
| Security Hub | Security delegated admin; all governed accounts/Regions | Central configuration policy and standards; report findings centrally. |
| Inspector | Security delegated admin; EC2/ECR/Lambda coverage as applicable | Central delegated admin and auto-enable for supported member accounts. |
| Macie | Security delegated admin; data-lake and approved sensitive-data accounts | Do not enable broad discovery in every account without data scope, cost and findings ownership. |
| EBS encryption by default | Every account/Region | Account-local baseline; use approved KMS key policy where customer-managed encryption is required. |
| S3 account-level Block Public Access | Every account | Enable all four account-level block settings; exceptions require security review. |
| IAM Access Analyzer | Organization/security delegated admin plus regional analyzers | Organization analyzer for external access; verify findings aggregation and archive rules. |
| Default VPC removal | Every governed account/Region | Explicit cleanup job/module after enrollment; inventory dependencies and never delete a VPC containing workloads. |
| Account alias, budgets and tags | Every account | Deterministic alias, monthly budget and required owner/environment/cost/data tags. |
| Tag policies | Organizations management account | Attach to intended OUs; tag policies standardize supported tag keys/values but do not replace IAM authorization. |

**Important correction to the PDF's shorthand:** Control Tower already manages foundational CloudTrail and Config resources. AFT global customizations should verify/extend those controls, not create duplicate recorders, trails or delivery channels. PCI conformance packs must be scoped deliberately. Macie is targeted to data accounts as the PDF states.

### 18.7 Account-local baseline Terraform examples

These resources are appropriate for a global AFT customization when their provider context is the current member account. Pin the AWS provider in the actual repository and test the exact schema before use.

**EBS encryption by default**

~~~hcl
resource "aws_ebs_encryption_by_default" "this" {
  enabled = true
}

resource "aws_ebs_default_kms_key" "this" {
  key_arn = var.ebs_default_kms_key_arn
}
~~~

The KMS key must exist in the same Region and its key policy must permit EBS use. If the architecture chooses the AWS-managed EBS key, omit the customer-key resource rather than passing an empty ARN.

**S3 account-level public access block**

~~~hcl
resource "aws_s3_account_public_access_block" "this" {
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
~~~

**IAM Access Analyzer**

~~~hcl
resource "aws_accessanalyzer_analyzer" "account" {
  analyzer_name = format("meridian-%s-%s", var.account_name, var.aws_region)
  type          = "ACCOUNT"
}
~~~

An organization-level analyzer is created in the delegated security account with organization scope. Do not confuse the account analyzer example with the organization analyzer or create multiple analyzers of the same type in one Region.

**Account alias**

~~~hcl
resource "aws_iam_account_alias" "this" {
  account_alias = format("meridian-%s", var.account_name)
}
~~~

**Budget baseline**

~~~hcl
resource "aws_budgets_budget" "monthly" {
  name         = format("meridian-monthly-%s", var.account_name)
  budget_type  = "COST"
  limit_amount = var.monthly_budget_usd
  limit_unit   = "USD"
  time_unit    = "MONTHLY"

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 80
    threshold_type             = "PERCENTAGE"
    notification_type          = "ACTUAL"
    subscriber_email_addresses = var.budget_alert_emails
  }

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 100
    threshold_type             = "PERCENTAGE"
    notification_type          = "FORECASTED"
    subscriber_email_addresses = var.budget_alert_emails
  }
}
~~~

Budget notification recipients must be controlled distribution lists, not individual engineers. Sandbox accounts use monthly_budget_usd = 300; production limits come from the approved FinOps model.

### 18.8 Central security configuration contract

The security delegated administrator owns organization-wide findings and policies. The implementation must configure and test:

1. Register security-audit as delegated administrator for GuardDuty, Security Hub, Inspector, Macie and Access Analyzer where supported.
2. Enable organization auto-enrollment for new accounts and approved Regions.
3. Aggregate findings into the security account; configure EventBridge routing to the incident/security workflow.
4. Configure AWS Config organization conformance packs and managed rules through the supported organization deployment mechanism.
5. Enable Macie only for data-lake and formally approved sensitive-data accounts; configure classification jobs, exclusions, findings retention and cost controls.
6. Define Security Hub standards and control exceptions with owner, rationale, expiry and compensating control.
7. Verify member-account removal/re-enrollment and delegated-admin recovery procedures.

AFT account-local customizations do not replace organization delegated-admin configuration. Keep those responsibilities in separate state and role boundaries.

### 18.9 SCP and Control Tower preventive-control rollout

Do not attach the PDF's Region-deny SCP or security-protection SCP directly to production. The sample NotAction list is a starting policy idea, not a validated allowlist; missing global/service-linked actions can break account provisioning, Control Tower, security services or recovery.

1. Start with Control Tower preventive controls wherever a managed control expresses the requirement.
2. Store custom SCP JSON in version control and validate JSON syntax, IAM action names, policy size and simulator test cases.
3. Create a disposable PolicyStaging OU with test accounts and the same enabled Control Tower baselines as the target OU.
4. Test allowed and denied operations for workload roles, platform break-glass, Control Tower service roles, AFT execution roles and AWS service-linked roles.
5. Verify global services and both us-east-1 and us-west-2; test account vending, Config, GuardDuty, Security Hub, Backup, KMS, Route 53, CloudFront, support and billing workflows.
6. Require Security and Cloud Platform approval plus rollback procedure before attaching an SCP to a production OU.
7. Keep emergency recovery roles explicitly considered; do not add broad principal exemptions that bypass the guardrail.

An SCP does not grant permissions; it sets the maximum permissions available to principals in member accounts. It does not restrict principals in the organization management account. Never use an SCP as a substitute for least-privilege IAM.

### 18.10 No-deploy execution and test workflow

Allowed local/CI workflow for this increment. It does not authenticate to AWS and contains no apply command.

~~~bash
# Format and syntax-check Terraform in the AFT deployment and request repositories
terraform fmt -check -recursive
terraform -chdir=organization/aft-bootstrap init -backend=false
terraform -chdir=organization/aft-bootstrap validate

# Validate account request syntax after checking out the pinned AFT repository
terraform -chdir=aft-account-request init -backend=false
terraform -chdir=aft-account-request validate

# Validate JSON policy syntax and run policy tests
find policies/scp -name '*.json' -print0 | xargs -0 -n1 jq -e .
# Run IAM Access Analyzer policy validation / Parliament / OPA tests in CI.

# Static security checks
checkov -d organization --framework terraform
tflint --recursive
~~~

AFT account requests and customizations rely on AFT-generated repository context/templates, so standalone terraform validate may require the exact AFT module checkout and generated provider/backend templates. CI must validate against the pinned AFT release; do not fake missing generated files to make validation pass.

**Mocked acceptance tests required before any future apply:**

- Account manifest has exactly the approved named accounts; no duplicate root email, account name or module name.
- Every request targets an existing OU with an enabled Control Tower baseline.
- account_customizations_name resolves to exactly one customization folder.
- Payments request sets PCI metadata and routes only to the payments customization.
- Every sandbox has an owner, USD 300 budget and idle-closure policy metadata.
- No account customization attempts to create/delete Control Tower-managed CloudTrail or Config resources.
- New member accounts enroll into security delegated administrators and findings aggregation.
- Default VPC cleanup refuses to delete a VPC with non-default resources or dependencies.
- SCP tests prove intended denials and required platform/service workflows remain allowed.
- Terraform plan-only output is reviewed and archived with account ID, commit SHA, AFT release and approval metadata. AFT supports plan-only customization runs; this project must not invoke an apply run.


### 18.10.1 Build a local account-request preflight — complete worked example

The preceding workflow described which checks should exist, but did not give a beginner a complete, runnable example. This subsection fills that gap without pretending to provision an AWS account.

#### What this exercise proves — and what it does not

AFT consumes account requests through its own versioned Terraform module and pipeline contract. Before a request reaches AFT, Meridian should independently validate the business intent: who owns the account, which OU it belongs in, which customization it requests, and whether its metadata is complete.

We will create a small local preflight tool using JSON and jq. It validates the request manifest before a human reviewer translates an approved request into the exact account-request module interface for the pinned AFT release.

This is deliberately a **preflight validator**, not an AFT replacement:

- It does not call AWS APIs, create an account, enroll an account in Control Tower, or run Terraform.
- It does not prove that an OU exists in the live Organization. It checks the approved OU allowlist recorded in the manifest.
- It does not prove that the AFT customization pipeline will succeed.
- It gives the platform team repeatable rejection of malformed requests before privileged account vending begins.

#### Understand the data flow first

~~~text
Squad request
    |
    v
accounts.json  ---->  validate-account-manifest.sh
                            |
                    +-------+-------+
                    |               |
                 valid           invalid
                    |               |
                    v               v
             human review       reject + fix
                    |
                    v
       map approved request to pinned AFT
                    |
                    v
          protected AFT request pipeline
                    |
                    v
        account provisioning + baseline
~~~

The manifest is the business-level source of truth for the request. The validator is a local guardrail. AFT remains the account-provisioning engine.

#### Prerequisites

Use a Linux shell such as Ubuntu 24.04 or WSL Ubuntu. Install jq using the operating-system package manager if it is not already present:

~~~bash
sudo apt-get update
sudo apt-get install --yes jq
jq --version
~~~

Expected output is a jq version string, for example:

~~~text
jq-1.7
~~~

The exact patch version can differ. This exercise uses jq features available in commonly supported jq 1.6+ releases. No AWS credentials, Terraform installation, or network access are required.

#### Create the exercise directory

~~~bash
mkdir -p meridian-account-preflight
cd meridian-account-preflight
~~~

The directory will contain:

~~~text
meridian-account-preflight/
├── accounts.json
├── validate-account-manifest.sh
└── test-account-manifest.sh
~~~

| File | Responsibility |
|---|---|
| accounts.json | Example desired account requests and approved OU/customization allowlists |
| validate-account-manifest.sh | Validates structure, uniqueness, allowed values and Meridian-specific rules |
| test-account-manifest.sh | Runs positive and negative tests without contacting AWS |

These are exercise files to create in your local workspace. They are not claimed to exist in the GitHub repository merely because their contents are documented here.

#### File 1 — accounts.json

Create the file with the following complete content. The email addresses use the reserved example.invalid domain and must never be replaced with real personal data in this learning exercise.

~~~json
{
  "schema_version": "1.0",
  "approved_organizational_units": [
    "Workloads-Prod",
    "Workloads-NonProd",
    "Sandbox"
  ],
  "approved_customizations": [
    "prod",
    "payments",
    "nonprod",
    "sandbox"
  ],
  "accounts": [
    {
      "module_name": "dev_squad_alpha",
      "account_email": "aws-meridian-dev-alpha@example.invalid",
      "account_name": "meridian-dev-alpha",
      "organizational_unit": "Workloads-NonProd",
      "customization": "nonprod",
      "owner": "squad-alpha",
      "cost_center": "cc-2001",
      "data_classification": "internal",
      "primary_region": "us-east-1",
      "dr_region": "us-west-2",
      "pci_scope": false,
      "monthly_budget_usd": 500
    },
    {
      "module_name": "prod_apps",
      "account_email": "aws-meridian-prod-apps@example.invalid",
      "account_name": "meridian-prod-apps",
      "organizational_unit": "Workloads-Prod",
      "customization": "prod",
      "owner": "platform",
      "cost_center": "cc-1001",
      "data_classification": "confidential",
      "primary_region": "us-east-1",
      "dr_region": "us-west-2",
      "pci_scope": false,
      "monthly_budget_usd": 25000
    },
    {
      "module_name": "prod_payments",
      "account_email": "aws-meridian-prod-payments@example.invalid",
      "account_name": "meridian-prod-payments",
      "organizational_unit": "Workloads-Prod",
      "customization": "payments",
      "owner": "payments-platform",
      "cost_center": "cc-1002",
      "data_classification": "restricted",
      "primary_region": "us-east-1",
      "dr_region": "us-west-2",
      "pci_scope": true,
      "monthly_budget_usd": 15000
    },
    {
      "module_name": "sandbox_checkout",
      "account_email": "aws-meridian-sandbox-checkout@example.invalid",
      "account_name": "meridian-sandbox-checkout",
      "organizational_unit": "Sandbox",
      "customization": "sandbox",
      "owner": "squad-checkout",
      "cost_center": "cc-3014",
      "data_classification": "internal",
      "primary_region": "us-east-1",
      "dr_region": "us-west-2",
      "pci_scope": false,
      "monthly_budget_usd": 300
    }
  ]
}
~~~

Read one object before continuing. The first account requests a development account owned by squad-alpha, placed in Workloads-NonProd, using the nonprod customization, with the two Regions and budget recorded. It does not grant the squad permissions. Permissions are established separately through IAM Identity Center permission sets, IAM roles and organization guardrails.

The allowlists are explicit. If an OU or customization is not listed, the preflight rejects it rather than guessing.

#### File 2 — validate-account-manifest.sh

Create the validator:

~~~bash
#!/usr/bin/env bash
set -Eeuo pipefail

manifest="accounts.json"
if [[ "$#" -gt 0 ]]; then
  manifest="$1"
fi

fail() {
  printf 'FAIL: %s\n' "$1" >&2
  exit 1
}

command -v jq >/dev/null 2>&1 || fail "jq is required; install jq 1.6 or newer"
[[ -f "$manifest" ]] || fail "manifest not found: $manifest"

# Distinguish invalid JSON from valid JSON with an invalid contract.
jq empty "$manifest" 2>/dev/null || fail "manifest is not valid JSON"

# Validate the top-level contract and ensure at least one account is present.
jq -e '
  (.schema_version == "1.0") and
  ((.approved_organizational_units | type) == "array") and
  ((.approved_customizations | type) == "array") and
  ((.accounts | type) == "array") and
  ((.accounts | length) > 0)
' "$manifest" >/dev/null || fail "invalid top-level manifest structure"

# Check uniqueness separately so the error identifies the duplicate field.
for field in module_name account_email account_name; do
  jq -e --arg field "$field" '
    [.accounts[] | .[$field]] as $values
    | (($values | length) == ($values | unique | length))
  ' "$manifest" >/dev/null || fail "duplicate value found for $field"
done

# Validate every account against the Meridian request contract.
jq -e '
  . as $manifest
  | def nonempty_string:
      (type == "string") and (length > 0);

  all($manifest.accounts[];
    (.module_name | nonempty_string) and
    (.account_email | test("^[^@[:space:]]+@example\\.invalid$")) and
    (.account_name | test("^meridian-[a-z0-9-]{3,40}$")) and
    (.organizational_unit as $ou
      | ($manifest.approved_organizational_units | index($ou)) != null) and
    (.customization as $custom
      | ($manifest.approved_customizations | index($custom)) != null) and
    (.owner | nonempty_string) and
    (.cost_center | test("^cc-[0-9]{4}$")) and
    (.data_classification as $class
      | ["internal", "confidential", "restricted"] | index($class) != null) and
    (.primary_region == "us-east-1") and
    (.dr_region == "us-west-2") and
    (.pci_scope | type == "boolean") and
    (.monthly_budget_usd | type == "number" and . > 0)
  )
' "$manifest" >/dev/null || fail "one or more account records violate the request contract"

# Sandbox accounts have a fixed cap in this blueprint.
jq -e '
  all(.accounts[];
    if .organizational_unit == "Sandbox"
    then (.customization == "sandbox" and .monthly_budget_usd == 300 and .pci_scope == false)
    else true
    end
  )
' "$manifest" >/dev/null || fail "sandbox account must use sandbox customization, USD 300 budget and pci_scope=false"

# The payments account must carry the payments-only security metadata.
jq -e '
  all(.accounts[];
    if .account_name == "meridian-prod-payments"
    then (
      .organizational_unit == "Workloads-Prod" and
      .customization == "payments" and
      .data_classification == "restricted" and
      .pci_scope == true
    )
    else true
    end
  )
' "$manifest" >/dev/null || fail "payments account is missing required payments security metadata"

# Do not allow a non-payments account to opt into PCI scope accidentally.
jq -e '
  all(.accounts[];
    if .account_name != "meridian-prod-payments"
    then .pci_scope == false
    else true
    end
  )
' "$manifest" >/dev/null || fail "PCI scope is reserved for the explicitly named payments account in this exercise"

count="$(jq '.accounts | length' "$manifest")"
printf 'PASS: %s account request(s) satisfy the Meridian preflight contract\n' "$count"
printf 'NOTE: this validates local request metadata only; no AWS or AFT operation was performed\n'
~~~

Make it executable and run it:

~~~bash
chmod +x validate-account-manifest.sh
./validate-account-manifest.sh accounts.json
~~~

Expected output:

~~~text
PASS: 4 account request(s) satisfy the Meridian preflight contract
NOTE: this validates local request metadata only; no AWS or AFT operation was performed
~~~

Understand the shell elements:

- set -Eeuo pipefail makes the script fail on command errors, unset variables and failures inside pipelines. This prevents a failed jq check from being silently ignored.
- command -v jq checks the dependency before the validator uses it.
- jq empty checks JSON syntax without changing the file.
- The uniqueness checks prevent two requests from reusing the same Terraform module name, root email or account name.
- The all(...) expressions require every account object to satisfy the rules.
- The sandbox and payments checks encode Meridian-specific policy rather than generic AWS requirements.
- The script deliberately does not call terraform, aws, aft or any network endpoint.

The example.invalid email check is a training guardrail. A real account-vending workflow must validate that the root email is organization-controlled, unique and usable through an approved process; a local regular expression cannot prove mailbox ownership.

#### File 3 — test-account-manifest.sh

A validator is not trustworthy merely because the happy path passes. Test that it rejects bad requests too.

Create the test runner:

~~~bash
#!/usr/bin/env bash
set -Eeuo pipefail

validator="./validate-account-manifest.sh"
source_manifest="./accounts.json"
tmpdir="$(mktemp -d)"
trap 'rm -rf "$tmpdir"' EXIT

[[ -x "$validator" ]] || {
  printf 'FAIL: validator is missing or not executable\n' >&2
  exit 1
}

expect_pass() {
  local name="$1"
  local file="$2"
  if "$validator" "$file" >"$tmpdir/output" 2>&1; then
    printf 'PASS: %s\n' "$name"
  else
    cat "$tmpdir/output" >&2
    printf 'FAIL: expected valid case: %s\n' "$name" >&2
    exit 1
  fi
}

expect_fail() {
  local name="$1"
  local file="$2"
  if "$validator" "$file" >"$tmpdir/output" 2>&1; then
    printf 'FAIL: expected rejection: %s\n' "$name" >&2
    exit 1
  else
    printf 'PASS: rejected invalid case: %s\n' "$name"
  fi
}

cp "$source_manifest" "$tmpdir/valid.json"
expect_pass "approved sample manifest" "$tmpdir/valid.json"

# Duplicate the first account's email on the second account.
jq '.accounts[1].account_email = .accounts[0].account_email' \
  "$source_manifest" >"$tmpdir/duplicate-email.json"
expect_fail "duplicate root email" "$tmpdir/duplicate-email.json"

# Point an account at an OU that is not in the approved allowlist.
jq '.accounts[0].organizational_unit = "Unapproved-OU"' \
  "$source_manifest" >"$tmpdir/unknown-ou.json"
expect_fail "unknown organizational unit" "$tmpdir/unknown-ou.json"

# Remove a required owner field.
jq '.accounts[0] |= del(.owner)' \
  "$source_manifest" >"$tmpdir/missing-owner.json"
expect_fail "missing account owner" "$tmpdir/missing-owner.json"

# Break the sandbox budget rule.
jq '(.accounts[] | select(.organizational_unit == "Sandbox") | .monthly_budget_usd) = 450' \
  "$source_manifest" >"$tmpdir/wrong-sandbox-budget.json"
expect_fail "sandbox budget above the blueprint cap" "$tmpdir/wrong-sandbox-budget.json"

# Remove the PCI flag from the payments account.
jq '(.accounts[] | select(.account_name == "meridian-prod-payments") | .pci_scope) = false' \
  "$source_manifest" >"$tmpdir/payments-not-pci.json"
expect_fail "payments account missing PCI scope" "$tmpdir/payments-not-pci.json"

printf 'All local account-manifest tests passed.\n'
~~~

Run the tests:

~~~bash
chmod +x test-account-manifest.sh
./test-account-manifest.sh
~~~

Expected output:

~~~text
PASS: approved sample manifest
PASS: rejected invalid case: duplicate root email
PASS: rejected invalid case: unknown organizational unit
PASS: rejected invalid case: missing account owner
PASS: rejected invalid case: sandbox budget above the blueprint cap
PASS: rejected invalid case: payments account missing PCI scope
All local account-manifest tests passed.
~~~

If a test fails, do not edit the test merely to make the output green. Inspect the generated invalid JSON and the validator rule that should reject it. A negative test must prove a guardrail, not merely execute a script.

#### Map a validated request to AFT — do not confuse the two schemas

After local validation and human approval, an authorized engineer maps one manifest record to the exact request module interface supported by the pinned AFT release.

For example, account_name, account_email, organizational_unit, owner and customization correspond conceptually to the AFT AccountName, AccountEmail, ManagedOrganizationalUnit, metadata tags/custom fields and account_customizations_name inputs shown earlier.

This is a **field-mapping contract**, not an executable Terraform module call. AFT's actual module source, variable names, generated provider/backend templates and supported customization hooks must come from the pinned upstream AFT release. Never invent a local module source or assume that a JSON key can be passed directly to AFT.

| Manifest field | AFT request concept | Review question |
|---|---|---|
| module_name | Terraform module block name | Is it unique within the request root? |
| account_email | AccountEmail | Is it unique and organization-controlled? |
| account_name | AccountName | Does it follow the naming convention? |
| organizational_unit | ManagedOrganizationalUnit | Does the OU exist and have the required Control Tower baseline? |
| owner, cost_center, data_classification | account_tags / custom_fields | Are values required, approved and traceable? |
| customization | account_customizations_name | Does the folder exist in the pinned customization repository? |
| pci_scope | custom_fields / payments controls | Is the security owner approval attached? |
| monthly_budget_usd | Baseline input | Does the account type have the correct budget policy? |

#### Troubleshooting the local exercise

| Symptom | Likely cause | What to check |
|---|---|---|
| jq is not found | jq is not installed or PATH is incomplete | Run jq --version and install the package |
| manifest is not valid JSON | Missing comma, quote or closing brace | Run jq empty accounts.json and inspect the reported line/column |
| duplicate value found | Two records reuse an identifier | Search module_name, account_email and account_name values |
| invalid account records | A required field is missing or has the wrong format | Compare the record with the sample contract and validator predicates |
| sandbox rule fails | Sandbox budget/customization/PCI metadata is inconsistent | Check all three sandbox-specific fields |
| payments rule fails | Payments metadata is incomplete or applied to the wrong account | Check OU, customization, classification and PCI flag together |
| positive test fails | The sample file or validator was changed incorrectly | Run the validator directly and inspect its error |
| negative test unexpectedly passes | A policy rule is missing or too permissive | Inspect the relevant jq predicate; add a regression test |

#### Completion evidence

Keep the following evidence with the learning exercise:

- The reviewed accounts.json manifest.
- The exact validator and test-runner contents.
- jq --version output.
- The positive validation output.
- The complete negative-test output.
- A reviewer-approved field mapping to the pinned AFT request interface.

This proves that request metadata can be checked locally. It does **not** prove that Control Tower is configured, an OU exists, AFT is healthy, an AWS account was created, or a baseline was applied. Those require a separately approved AWS integration exercise, which is outside Meridian's current no-deploy scope.


### 18.10.2 Build the account-local baseline — connected Terraform example

The previous section showed individual resources. This worked example connects them into one account-local baseline so you can follow the inputs, resource graph, validation rules and review evidence together.

**What this example owns**

- A deterministic IAM account alias.
- EBS encryption by default in the Region selected by the AFT-generated provider context.
- An optional customer-managed default EBS KMS key. When no key ARN is supplied, AWS's default EBS encryption key remains in use.
- Account-level S3 Block Public Access.
- A monthly AWS Budget with actual and forecast notifications.

**What it deliberately does not own**

- Organization CloudTrail, Control Tower-managed AWS Config recorder/delivery channel, GuardDuty/Security Hub delegated administration, or organization-wide conformance packs.
- KMS key creation or key policy design. The key is a separately governed security resource; this baseline only points EBS at an already-approved regional key.
- Default VPC deletion. That is a separate, dependency-aware cleanup operation and must never be hidden inside routine account vending.
- IAM Identity Center permission sets, SCPs, or organization-level tag policies.

This separation matters: a member-account customization should not race Control Tower or create a second owner for an organization control.

#### A. Understand the resource graph before reading the code

~~~text
AFT account customization execution
              |
              v
     AWS provider context
     (target member account + Region)
              |
      +-------+--------+------------------+
      |                |                  |
      v                v                  v
 IAM account alias  EBS encryption   S3 account-level
                    by default       public access block

              Monthly AWS Budget
              (account-level cost guardrail)
~~~

The provider context is the security boundary. AFT assumes the appropriate execution role in the target member account; the same Terraform code is then evaluated against the configured Region. Do not add a hard-coded provider profile or personal access keys to this customization. The exact provider/backend template must come from the pinned AFT release and its generated repository context.

#### B. Target repository layout

~~~text
aft-global-customizations/
└── terraform/
    ├── providers.tf.jinja       # AFT-generated provider context
    ├── backend.tf.jinja         # AFT-generated remote state context
    ├── versions.tf              # Terraform and AWS provider constraints
    ├── variables.tf             # Inputs and input validation
    ├── account-baseline.tf      # Account-local resources
    └── outputs.tf               # Non-secret evidence for review
~~~

The global customization repository is used because these controls apply to every account enrolled in the global baseline. If a control is only for payments or data accounts, put it in the matching account-customization folder instead. Do not copy the same resource into both repositories.

The Jinja files are AFT templates, not ordinary Terraform files. Their exact contents are release-dependent. Keep them from the pinned AFT repository/template and do not replace them with guessed provider or backend configuration.

#### C. Pin the language and provider contract

versions.tf:

~~~hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 5.0, < 7.0"
    }
  }
}
~~~

This is a compatibility constraint, not a reproducible provider lock. In the real customization repository, commit .terraform.lock.hcl after resolving and reviewing the provider version supported by the selected AFT release. CI must use the committed lock file with terraform init -lockfile=readonly so a routine run cannot silently upgrade the provider.

The blueprint does not establish a single tested AWS provider patch release. Inventing one would create false precision. Before implementation, the platform team must choose the exact AFT release, Terraform runtime and provider version as one tested compatibility set.

#### D. Define and validate the inputs

variables.tf:

~~~hcl
variable "account_name" {
  description = "Short, lowercase Meridian account identifier used in resource names."
  type        = string

  validation {
    condition     = can(regex("^[a-z0-9]+(-[a-z0-9]+)*$", var.account_name))
    error_message = "account_name must contain lowercase letters or digits separated by single hyphens."
  }
}

variable "account_alias" {
  description = "Globally unique AWS account alias; include the 12-digit account ID."
  type        = string

  validation {
    condition     = can(regex("^[a-z0-9][a-z0-9-]{2,62}$", var.account_alias))
    error_message = "account_alias must be 3-63 lowercase letters, digits or hyphens, and start with a letter or digit."
  }
}

variable "monthly_budget_usd" {
  description = "Approved monthly account budget in USD. Sandbox accounts use 300."
  type        = number

  validation {
    condition     = var.monthly_budget_usd > 0
    error_message = "monthly_budget_usd must be greater than zero."
  }
}

variable "budget_alert_emails" {
  description = "Controlled distribution-list addresses for budget notifications."
  type        = set(string)

  validation {
    condition     = length(var.budget_alert_emails) > 0
    error_message = "At least one controlled budget alert distribution list is required."
  }

  validation {
    condition = alltrue([
      for address in var.budget_alert_emails :
      can(regex("^[^@[:space:]]+@[^@[:space:]]+\\.[^@[:space:]]+$", address))
    ])
    error_message = "Every budget alert recipient must look like an email address."
  }
}

variable "ebs_default_kms_key_arn" {
  description = "Optional approved KMS key ARN in this same Region. Null keeps the AWS-managed EBS key."
  type        = string
  default     = null

  validation {
    condition = (
      var.ebs_default_kms_key_arn == null ||
      can(regex("^arn:[^:]+:kms:[^:]+:[0-9]{12}:key/.+$", var.ebs_default_kms_key_arn))
    )
    error_message = "ebs_default_kms_key_arn must be null or a KMS key ARN."
  }
}
~~~

Read the validations as guardrails on input data:

1. type rejects the wrong kind of value before resource creation.
2. validation adds a business rule that Terraform's basic type system cannot express.
3. var.* reads the input supplied by the AFT customization context.
4. null means the optional customer-managed key is intentionally not configured.

The email expression is a basic typo check, not proof that a mailbox exists or that the distribution list is approved. Ownership and recipient approval remain a human governance check.

#### E. Declare the account-local resources

account-baseline.tf:

~~~hcl
resource "aws_iam_account_alias" "this" {
  account_alias = var.account_alias
}

resource "aws_ebs_encryption_by_default" "this" {
  enabled = true
}

resource "aws_ebs_default_kms_key" "customer_managed" {
  count   = var.ebs_default_kms_key_arn == null ? 0 : 1
  key_arn = var.ebs_default_kms_key_arn
}

resource "aws_s3_account_public_access_block" "this" {
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_budgets_budget" "monthly" {
  name         = "meridian-monthly-\${var.account_name}"
  budget_type  = "COST"
  limit_amount = tostring(var.monthly_budget_usd)
  limit_unit   = "USD"
  time_unit    = "MONTHLY"

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 80
    threshold_type             = "PERCENTAGE"
    notification_type          = "ACTUAL"
    subscriber_email_addresses = sort(tolist(var.budget_alert_emails))
  }

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 100
    threshold_type             = "PERCENTAGE"
    notification_type          = "FORECASTED"
    subscriber_email_addresses = sort(tolist(var.budget_alert_emails))
  }
}
~~~

**How Terraform connects these resources to the inputs**

- var.account_alias is the explicit alias. AWS account aliases are globally unique, so the account ID suffix avoids collisions between environments.
- aws_ebs_encryption_by_default is regional. The same customization must execute in each approved Region to establish the setting in both us-east-1 and us-west-2.
- count is a Terraform meta-argument. It creates zero instances when the key ARN is null, and one instance when a key ARN is supplied. This is not a runtime if statement.
- aws_ebs_default_kms_key references a key; it does not create the key. The key must already exist in the same Region, and its key policy must authorize the required EBS use.
- The S3 resource configures account-level public-access protections. It does not make every bucket policy correct, and it does not replace bucket-level controls or access reviews.
- aws_budgets_budget creates notifications, not a hard spending cap. Alerts are not an instantaneous kill switch; service usage can continue after a threshold is crossed.
- tostring makes the numeric budget amount explicit as the string expected by the provider schema.
- sort(tolist(...)) makes the set of recipients a deterministic list for a stable plan.

#### F. Supply values through a reviewed environment input

A sample non-production input file might look like this:

nonprod.auto.tfvars:

~~~hcl
account_name       = "dev"
account_alias      = "meridian-dev-123456789012"
monthly_budget_usd = 300

budget_alert_emails = [
  "cloud-finops@example.invalid"
]

ebs_default_kms_key_arn = null
~~~

The .invalid domain is reserved for examples. Replace it only with a verified, approved distribution list in the real environment. Do not put personal addresses or secrets in version control.

For the payments account, the account-specific values should be supplied by its approved customization path and change-control record. Do not infer PCI scope from an account name alone; the account request, data classification and security approval must agree.

#### G. Understand the execution order

1. AFT enrolls/provisions the account and invokes the global customization using its generated execution context.
2. Terraform initializes with the generated backend and provider templates and the committed provider lock file.
3. Terraform validates the input types and validation rules.
4. Terraform builds a dependency graph. The alias, EBS setting, S3 public-access block and budget are independent resources in this example; Terraform may create them concurrently.
5. If a customer-managed EBS key ARN is supplied, the key-reference resource is created in addition to the EBS encryption setting. The key itself must already be provisioned and usable.
6. The AFT customization run records its result. The platform team reviews the run status and the resulting account configuration evidence.

Do not add artificial depends_on edges between independent resources. Dependencies should express real prerequisites, not merely force a visually sequential apply.

#### H. Validate locally without touching AWS

Run these checks from the customization repository after using the exact templates and provider version selected for the pinned AFT release:

~~~bash
# 1. Check formatting without changing files.
terraform fmt -check -recursive

# 2. Initialize provider plugins and backend-independent validation.
# The exact AFT-generated backend template must be handled as documented
# for the pinned AFT release; do not replace it with a guessed backend.
terraform init -backend=false -lockfile=readonly

# 3. Validate the Terraform configuration and provider schemas.
terraform validate

# 4. Inspect the resolved provider selection.
terraform providers
~~~

These commands do not create AWS resources. terraform init may download provider packages, but terraform validate is a local configuration/schema check. It does not prove that the target account role can perform the actions, that a KMS key policy is correct, or that AWS accepts the change.

If the repository contains unrendered Jinja templates, do not point Terraform at them and assume they are valid HCL. Use the rendering mechanism documented for the pinned AFT release, or validate a local fixture with equivalent provider configuration while clearly labelling it as a fixture. Never commit rendered credentials or account-specific secrets.

#### I. Negative tests and expected outcomes

| Test input or condition | Expected result | Why it matters |
|---|---|---|
| account_name = "Prod Apps" | Terraform input validation fails | Account identifiers must be deterministic slugs. |
| Alias contains uppercase letters or underscores | Terraform input validation fails | AWS alias naming contract is enforced before execution. |
| monthly_budget_usd = 0 | Terraform input validation fails | A zero budget is not an approved account budget. |
| Empty budget_alert_emails | Terraform input validation fails | A budget with no notification owner is incomplete. |
| Malformed key ARN | Terraform input validation fails | Prevents an obvious malformed reference. |
| Valid-looking ARN for a key in another Region | Static validation may pass; AWS/provider operation must fail or be rejected | ARN shape alone cannot establish Region, existence or key policy. |
| Customer-managed key is omitted | No aws_ebs_default_kms_key instance | AWS-managed EBS key remains the selected default. |
| Existing account alias is owned by another account | Apply would fail | Alias uniqueness is enforced by AWS, not by the local regex. |
| Budget notification email is syntactically valid but unapproved | Terraform may accept it; governance review must reject it | Syntax is not authorization. |

Do not use terraform plan as a substitute for these negative input tests if it would require access to an actual account. Where the pinned Terraform version supports terraform test, add module tests for input validation and resource-count behavior in CI; keep AWS integration tests in a separately approved test account.

#### J. Review evidence and completion gate

Before treating this baseline as ready for an AFT customization run, retain:

- The account request ID, account ID, target OU, account owner and approved Regions.
- The AFT release, Terraform version, AWS provider version and committed lock-file hash.
- The reviewed input values, with no secrets or personal recipient addresses in the artifact.
- Successful formatting, initialization and validation logs from the pinned toolchain.
- A reviewed plan generated only in an approved account context, with the account ID and commit SHA attached.
- Evidence that EBS encryption is enabled in each approved Region, S3 account-level Block Public Access has all four settings enabled, and the expected budget notifications are configured.
- Evidence that Control Tower-managed CloudTrail and Config resources were not duplicated or replaced.

**Do not claim completion from terraform validate alone.** It proves that Terraform can parse and validate the configuration against the selected provider schema. It does not prove AWS-side permissions, successful AFT execution, security effectiveness, or production readiness.

### 18.10.3 Build the central security control plane — organization and Region workflow

This section connects the short central-security contract into a reviewable implementation. It explains which account owns administration, which Region-specific tasks must be repeated, how new accounts become covered, and what evidence proves coverage. It remains a no-deploy exercise: the AWS CLI commands below are reference commands only and must not be executed in this repository workflow.

#### A. First understand the account and trust boundaries

Meridian uses a dedicated security account (the account inventory calls this security-audit) as the delegated administration and findings aggregation boundary. The Organizations management account remains responsible for organization governance and for registering delegated administrators. The security account operates the supported security services after delegation.

~~~text
AWS Organizations management account
  |
  |-- approves / registers delegated administrators
  |-- enables trusted service access where required
  |-- owns organization-level governance
  |
  +------ delegated administration ------+
                                         |
                                  security-audit account
                                  |
                    +----------------+------------------+
                    |                |                  |
                    v                v                  v
                GuardDuty       Security Hub        Inspector
                    |                |                  |
                    +----------------+------------------+
                                     |
                           centralized security findings
                                     |
                          incident / security workflow
                                     |
                     ticket, alert, triage, owner, evidence

Member accounts (workloads, data, payments, sandboxes)
  |        |          |            |
  +--------+----------+------------+
       service-specific enrollment
       in each approved Region
~~~

Delegation is not the same thing as enabling a service in every member account. It establishes which member account can administer that service for the organization. Each service still has its own Region, enrollment, auto-enable and coverage behavior. AWS describes this delegated-administrator pattern as a way to keep security administration out of the Organizations management account. See the [AWS Security Reference Architecture guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/management-account.html) and [security tooling account guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/security-tooling.html).

#### B. Create a service-by-Region coverage contract

Do not use one boolean called security_enabled. It hides important differences between services. Use an explicit coverage record for each service, Region and account scope.

security-coverage.json:

~~~json
{
  "organization": "meridian",
  "management_account_role": "organization-governance",
  "delegated_admin_account": "security-audit",
  "regions": ["us-east-1", "us-west-2"],
  "services": [
    {
      "name": "guardduty",
      "service_principal": "guardduty.amazonaws.com",
      "scope": "all-governed-accounts",
      "regions": ["us-east-1", "us-west-2"],
      "new_account_enrollment": "auto-enable",
      "findings_destination": "security-audit"
    },
    {
      "name": "securityhub",
      "service_principal": "securityhub.amazonaws.com",
      "scope": "all-governed-accounts",
      "regions": ["us-east-1", "us-west-2"],
      "new_account_enrollment": "central-configuration-policy",
      "findings_destination": "security-audit"
    },
    {
      "name": "inspector",
      "service_principal": "inspector2.amazonaws.com",
      "scope": "all-governed-accounts",
      "regions": ["us-east-1", "us-west-2"],
      "new_account_enrollment": "organization-auto-enable",
      "findings_destination": "security-audit"
    },
    {
      "name": "access-analyzer",
      "service_principal": "access-analyzer.amazonaws.com",
      "scope": "organization-external-access",
      "regions": ["us-east-1", "us-west-2"],
      "new_account_enrollment": "organization-analyzer",
      "findings_destination": "security-audit"
    },
    {
      "name": "macie",
      "service_principal": "macie.amazonaws.com",
      "scope": "data-and-approved-sensitive-data-accounts",
      "regions": ["us-east-1", "us-west-2"],
      "new_account_enrollment": "explicit-data-scope",
      "findings_destination": "security-audit"
    },
    {
      "name": "config-conformance",
      "service_principal": "config-multiaccountsetup.amazonaws.com",
      "scope": "approved-organization-ou-and-account-targets",
      "regions": ["us-east-1", "us-west-2"],
      "new_account_enrollment": "organization-conformance-pack",
      "findings_destination": "security-audit"
    }
  ]
}
~~~

This file is an intended coverage contract, not an AWS API payload. The values for service principal, account scope and enrollment method must be checked against the chosen AWS service feature and current Region support before a production rollout. It is deliberately explicit that Macie is not enabled indiscriminately across every sandbox.

Why this file is useful:

- It makes Region coverage testable instead of relying on a console screenshot.
- It records that Macie has a narrower account scope than GuardDuty or Security Hub.
- It prevents a new account from being called protected merely because it appears in Organizations.
- It gives CI a stable object to compare with read-only inventory exports from the two Regions.

#### C. Understand delegation and regional setup as separate stages

Use this order for every service:

1. Management-account authorization: verify the organization management account has approved the service and the intended security-audit account.
2. Trusted access and delegation: enable the service's Organizations integration and register the intended delegated administrator using that service's supported process.
3. Regional administrator initialization: initialize the service in us-east-1 and us-west-2 where supported. Many security services are regional; registering the administrator in one Region does not prove coverage in the other.
4. Member enrollment: enroll existing accounts and define how future accounts are enrolled. Do not assume that turning on auto-enable retroactively fixes every existing member.
5. Policy/configuration: configure the service's standards, coverage options, exclusions and approved OU/account scope.
6. Findings and operations: confirm findings arrive centrally, owners receive them, and the incident workflow can track them to closure.
7. Continuous reconciliation: compare organization account inventory against each service's member inventory and report missing, suspended, opted-out or failed accounts.

For example, GuardDuty's delegated administrator and member relationships are regional. AWS instructs administrators to designate and manage the service in each desired Region. Macie also requires repeating organization integration in each Region, and its new-account auto-enable behavior is a separate setting. See [GuardDuty organization management](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_organizations.html), [Macie organization integration](https://docs.aws.amazon.com/macie/latest/user/accounts-mgmt-ao-integrate.html) and [Macie multi-Region considerations](https://docs.aws.amazon.com/macie/latest/user/accounts-mgmt-ao-notes.html).

#### D. Service-specific implementation decisions

| Service | What the platform team configures | What must be proven |
|---|---|---|
| GuardDuty | Delegated administrator, detector in each approved Region, organization membership, auto-enable configuration, protection plans selected by policy | Every governed account is a member in both Regions; new-account behavior is enabled; findings are visible centrally |
| Security Hub | Delegated administrator, selected standards/control set, central configuration policies and target OUs/accounts, aggregation Region and linked Region behavior | The intended accounts and Regions are enabled; standards are active; control exceptions have owner, reason and expiry |
| Inspector | Delegated administrator, supported resource coverage (EC2, ECR, Lambda as applicable), organization auto-enable | Expected resource types are covered; newly enrolled accounts join; coverage gaps are visible |
| IAM Access Analyzer | Organization-level external-access analyzer in the security account; separate account-scoped analyzers only where the design requires account-local zone-of-trust findings | Organization analyzer exists in each intended Region; findings are reviewed; account-scoped analyzer needs are not confused with organization scope |
| Macie | Delegated administrator, approved data-account membership, automated discovery/job scope, exclusions, retention and cost controls | Only approved data accounts are enrolled; S3 inventory/classification coverage is understood; new data accounts follow the enrollment process |
| AWS Config conformance packs | Organization conformance pack templates and target OU/account exclusions, deployed in each supported Region through the approved management/delegated-admin path | Every intended account has a successful deployment status; failed and excluded accounts are explained; recorder prerequisites are satisfied |

**Important service distinctions**

- GuardDuty is regional. A delegated administrator configured in one Region is not proof of administration in the second Region.
- Macie is regional and requires the same designated administrator account across Regions. The management account makes the designation separately in each Region.
- AWS Config organization conformance-pack operations are Region-specific. The organization deployment must be performed in each Region where the rules are required. AWS also documents a recorder prerequisite for newly added accounts and a bounded retry window if a recorder is absent.
- IAM Access Analyzer organization scope means the organization is the zone of trust. It identifies supported resources shared outside that trust boundary; it is not a general-purpose scanner for every internal permission path. If account-scoped findings are required, define and deploy those separately.
- Security Hub standards and controls create findings; they do not automatically remediate every finding. Exceptions need a named risk owner and an expiry date.

AWS references: [AWS Config organization conformance packs](https://docs.aws.amazon.com/config/latest/developerguide/conformance-pack-organization-apis.html), [IAM Access Analyzer organization findings](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-findings.html), [Access Analyzer delegated administrator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-delegated-administrator-add.html).

#### E. Example operator command shapes — reference only, do not execute

The commands below illustrate the distinction between organization-level registration and regional service configuration. They are not a deployment script. Do not paste the whole block into a terminal: the no-deploy boundary remains in force.

Read-only inspection examples:

~~~bash
# Confirm the organization identity from an approved read-only session.
aws organizations describe-organization

# Inspect delegated administrators registered for a service principal.
aws organizations list-delegated-administrators \
  --service-principal guardduty.amazonaws.com

# Inspect organization accounts; compare the result with the approved account inventory.
aws organizations list-accounts

# Query the service in an explicitly selected Region using the appropriate
# service-specific read-only list/describe operation and role.
~~~

A delegation operation is a management-account change, not a member-account Terraform resource. For example, AWS documents service-specific trusted-access and delegated-admin prerequisites for GuardDuty and Macie. The exact sequence differs by service; do not assume that one generic Organizations command fully enables every service feature. Consult the service's current delegation procedure before any real change.

AWS Config is a separate case: organization conformance packs use organization-level Config APIs, and the operation is Region-specific. AWS documents PutOrganizationConformancePack as the organization deployment operation and notes that a management account or delegated administrator can call it. This project does not call it.

#### F. Define how findings reach the incident workflow

A finding is useful only if it reaches a person or team that can act on it. Define the routing contract before enabling every detector.

~~~text
Security service finding
        |
        v
Service-native finding store / Security Hub
        |
        v
Regional EventBridge rule
        |
        v
Central security event bus or approved ingestion endpoint
        |
        +----> durable queue / dead-letter queue
        |
        v
Normalizer and deduplication
        |
        +----> ticket with account, Region, resource, severity,
        |      control ID, first-seen and last-seen timestamps
        |
        +----> on-call notification for urgent findings
        |
        v
Owner acknowledgement -> investigation -> remediation
        |
        v
Closure evidence / accepted-risk record with expiry
~~~

The implementation must define, not merely assume:

- Event source and event schema for each service.
- Which Region emits the event and where it is aggregated.
- Idempotency key (for example, service + finding ID + account + Region).
- Retry policy, queue retention and dead-letter handling.
- Severity mapping and escalation policy.
- Ticket owner mapping using account/service ownership metadata.
- Suppression rules and their expiry/approval process.
- Evidence retention and audit access.
- A periodic reconciliation job for findings that were not delivered to the ticketing system.

Do not treat an EventBridge rule as durable storage or as proof of end-to-end delivery. The queue/target, permissions, retry behavior, dead-letter path and downstream consumer all require independent tests.

#### G. Validate the coverage contract locally

The following checks operate only on the JSON file. They do not query or modify AWS.

~~~bash
# Confirm JSON syntax.
jq -e . security-coverage.json >/dev/null

# Confirm the two architecture Regions are represented in the document.
jq -e '.regions == ["us-east-1", "us-west-2"]' security-coverage.json

# Ensure each listed service has both Regions.
jq -e '
  all(.services[];
    (.regions | sort) == ["us-east-1", "us-west-2"]
  )
' security-coverage.json

# Ensure Macie is explicitly scoped more narrowly than all governed accounts.
jq -e '
  [.services[] | select(.name == "macie") | .scope]
  == ["data-and-approved-sensitive-data-accounts"]
' security-coverage.json

# Ensure every service routes to the central security account.
jq -e 'all(.services[]; .findings_destination == "security-audit")' security-coverage.json
~~~

Expected result: each command exits with status 0 for the example file. A non-zero status means the coverage contract no longer matches the architecture assumptions and should block the documentation/CI check.

Add negative tests for these cases:

| Deliberate defect | Expected result |
|---|---|
| Remove us-west-2 from GuardDuty | Region coverage test fails |
| Change Macie scope to all governed accounts | Macie scope test fails |
| Remove findings_destination from Inspector | Central routing test fails |
| Duplicate a service name | A uniqueness test fails |
| Add a Region outside the approved architecture list | Region allowlist test fails |
| Mark a service auto-enable without recording its service-specific prerequisites | Human review fails; do not infer complete enrollment |

#### H. Production readiness evidence

Before any future controlled rollout, the evidence package must contain:

1. Approved delegated-administrator account ID and service list.
2. Trusted-access and delegated-admin status for each service.
3. Regional service initialization and member-account coverage for both us-east-1 and us-west-2.
4. Explicit list of Macie-in-scope accounts and documented exclusions.
5. AWS Config conformance-pack deployment status per account and Region, including failures and exclusions.
6. Security Hub standards/control status and all accepted exceptions with owner and expiry.
7. A tested sample finding from each enabled service through to a ticket or equivalent incident record.
8. Evidence that the queue/DLQ and retry path work during downstream unavailability.
9. A reconciliation report showing that every eligible Organizations account is either covered or has an approved exception.
10. Recovery procedure for changing a delegated administrator, including service-specific impact assessment.

**Completion rule:** do not mark the central security control plane complete because the delegated administrator is registered. Completion requires regional coverage, member enrollment, findings delivery, operational ownership and an auditable exception process.

### 18.11 Increment 1 completion gate

Increment 1 is complete only when all evidence exists:

- Approved ADR for AFT management-account placement and final account count.
- Approved Control Tower home Region and governed Region list.
- Approved OU/account manifest including all 14 squad sandboxes.
- Pinned AFT, Terraform distribution/version, AWS provider and VCS compatibility matrix.
- Four AFT repository contracts and protected-branch settings.
- Account request schema tests and customization-folder mapping tests.
- Baseline ownership matrix with Control Tower-managed resources excluded from duplicate Terraform ownership.
- Central security delegated-admin and Config conformance-pack design.
- SCP policy tests with positive and negative cases.
- Static checks passing against the pinned toolchain; no AWS plan/apply required.

**Status:** implementation contract and representative account-local Terraform resources are documented. No AFT, Control Tower, AWS Organizations, IAM, security services or accounts have been deployed or changed.

### 18.12 Primary references

- [AWS Control Tower — deploy AFT](https://docs.aws.amazon.com/controltower/latest/userguide/aft-getting-started.html)
- [AWS Control Tower — provision an account with AFT](https://docs.aws.amazon.com/controltower/latest/userguide/aft-provision-account.html)
- [AWS Control Tower — AFT account customizations](https://docs.aws.amazon.com/controltower/latest/userguide/aft-account-customization-options.html)
- [AWS Control Tower — landing-zone setup and managed-resource warning](https://docs.aws.amazon.com/prescriptive-guidance/latest/designing-control-tower-landing-zone/setup.html)
- [AWS Control Tower — Region behavior](https://docs.aws.amazon.com/controltower/latest/userguide/region-how.html)


---

## 19. Network foundation — IPAM, VPCs, Transit Gateway and inspection

### Beginner walkthrough — trace a packet, not just a Terraform module

#### The problem this layer solves

A VPC is a logically isolated network in one AWS Region. A subnet is a range of IP addresses inside that VPC, placed in one Availability Zone. A route table decides the next hop for traffic leaving a subnet. Security groups are stateful virtual firewalls attached to network interfaces; Network ACLs are stateless subnet-level filters. These controls solve different problems and must not be treated as interchangeable.

Meridian has many accounts and two Regions. The network design must prevent overlapping IP ranges, keep payment traffic isolated, provide controlled shared services, inspect egress and preserve a usable path during regional recovery.

#### The packet path in plain language

For an application pod calling an approved external service, the conceptual path is: pod network interface → node/VPC networking → subnet route table → Transit Gateway attachment → inspection route domain → Network Firewall policy → approved egress path. The return path must be symmetric through the stateful inspection appliance. A route existing in one direction is not enough.

For service-to-service traffic between accounts, the path depends on VPC routes, TGW attachment association/propagation, TGW route-table entries, security groups, firewall policy and application authentication. A TGW route table chooses connectivity; it does not inspect or authorize the application request.

#### Learn the network building blocks

- **IPAM:** central inventory and allocator for CIDR blocks. It prevents two VPCs from receiving overlapping address ranges.
- **VPC:** account/Region network boundary.
- **Availability Zone:** independent failure domain. Subnets are AZ-specific; use all three planned AZs.
- **Public subnet:** has a route to an Internet Gateway. In this design, only explicitly approved edge/NAT components belong here; application nodes do not.
- **Private application subnet:** hosts internal workloads and internal load balancers.
- **Database subnet:** isolated subnet group for data services; it should not be directly internet-routable.
- **Transit Gateway (TGW):** regional network hub connecting VPC attachments. Its route tables segment connectivity.
- **AWS RAM:** shares selected network resources, such as TGW, with other accounts.
- **Network Firewall:** stateful/stateless traffic inspection and policy enforcement.
- **Route 53 Resolver:** DNS resolution and forwarding between VPCs and corporate/on-premises DNS.

#### Why the /16 is not a subnet

The blueprint assigns a /16 VPC range per account/Region. That is the parent address block. It must be divided into smaller non-overlapping subnet CIDRs across three AZs. The example subnet ranges are illustrative allocations, not a second source of truth. The actual implementation should calculate child ranges from the IPAM-assigned VPC CIDR and validate that every subnet is inside the parent, unique and mapped to the intended AZ.

#### Build and verify in dependency order

1. Define IPAM pools and allocation rules centrally.
2. Allocate a VPC CIDR to one account/Region.
3. Define subnet sizes and AZ mapping; calculate ranges from the allocation.
4. Create VPC endpoints, route tables and security boundaries.
5. Create TGW and RAM sharing in the network-hub account.
6. Create VPC attachments; explicitly associate each attachment with the correct TGW route table.
7. Add only the required propagation/static routes.
8. Insert inspection and DNS services, then validate forward and return paths.
9. Test prohibited paths, especially prod-to-nonprod and broad access into payments.

Do not begin with the TGW because it is visually central. IP allocation and subnet design are prerequisites.

#### Common failure modes

- **Overlapping CIDRs:** peering/attachment connectivity becomes ambiguous or impossible. Catch this in the IPAM allocation test, before creating VPCs.
- **Wrong TGW association:** an attachment lands in a route domain with broader access than intended.
- **Missing return route:** one-way reachability or intermittent timeouts.
- **Asymmetric firewall routing:** stateful inspection drops return traffic.
- **DNS works in one VPC only:** Resolver rules/endpoints and security groups are incomplete.
- **Private subnet with unintended internet path:** inspect all route tables and NAT/IGW paths; subnet names are not security controls.

#### No-deploy exercise and evidence

Use a local CIDR test to prove every planned VPC and subnet is non-overlapping and contained by its parent. Represent TGW associations, propagations and allowed flows as data, then test that payments cannot be reached from non-payment workloads except through the explicitly approved payment API path. Record route intent and negative-test output. Static tests cannot prove AWS Reachability Analyzer, firewall behavior or real packet symmetry; those require controlled non-production integration tests.

### Execution sequence

1. Assign account, network and security ownership in [19.1](#191-ownership).
2. Allocate non-overlapping CIDRs through IPAM in [19.2](#192-ipam-address-plan).
3. Derive three-AZ subnet ranges and validate their mapping in [19.3](#193-three-az-subnet-layout).
4. Define the IPAM-backed VPC and subnet configuration in [19.4](#194-terraform-pattern--ipam-backed-vpc-and-derived-subnets).
5. Specify route-table responsibilities before creating attachments in [19.5](#195-route-table-responsibilities).
6. Design TGW segmentation and implement the TGW/RAM pattern in [19.6](#196-transit-gateway-topology-and-segmentation) and [19.7](#197-terraform-pattern--tgw-and-ram).
7. Add payment egress inspection, DNS controls and central flow logs in [19.8](#198-centralized-payment-egress-inspection), [19.9](#199-route-53-resolver-and-dns-firewall) and [19.10](#1910-vpc-flow-logs--central-delivery).
8. Define cross-Region connectivity and explicit security boundaries in [19.11](#1911-cross-region-connectivity-and-dr) and [19.12](#1912-network-security-boundaries).
9. Prove intended and forbidden paths with the [connectivity matrix](#1913-connectivity-matrix), [validation tests](#1914-no-deploy-validation-and-acceptance-tests) and [completion gate](#1916-increment-2-completion-gate).


**Scope:** production network implementation contract at the blueprint's scale. Code is representative and must be pinned/schema-validated before any future deployment. No resources are deployed by this increment.

### 19.1 Ownership

| Component | Owner | Responsibility |
|---|---|---|
| VPC IPAM | network-hub | Organization-wide CIDR allocation and overlap detection |
| Regional Transit Gateway | network-hub | Private connectivity and route segmentation |
| AWS RAM | network-hub | Share approved TGWs and IPAM pools |
| Inspection VPC / Network Firewall | network-hub | Central payment egress inspection |
| Resolver / DNS Firewall | network-hub | DNS forwarding and domain filtering |
| Workload VPC/subnets | workload account | Local routing, endpoints and approved NAT/TGW paths |
| Flow Logs destination | log-archive | Central retention, encryption and access logging |

No public IPs on EKS nodes, pods, databases, caches or internal services. Internet-facing entry remains in the approved edge architecture.

### 19.2 IPAM address plan

The blueprint reserves 172.16.0.0/12 for corporate offices and VPN clients. Never overlap this range with AWS, partner, acquisition or future Region networks.

| Network | CIDR | Region / purpose |
|---|---:|---|
| Corporate / VPN | 172.16.0.0/12 | Reserved |
| network-hub | 10.0.0.0/16 | us-east-1 |
| shared-services | 10.1.0.0/16 | us-east-1 |
| dev | 10.10.0.0/16 | us-east-1 |
| staging | 10.11.0.0/16 | us-east-1 |
| perf | 10.12.0.0/16 | us-east-1 |
| prod-apps primary | 10.20.0.0/16 | us-east-1 |
| prod-apps DR | 10.21.0.0/16 | us-west-2 |
| prod-payments primary | 10.30.0.0/16 | us-east-1 |
| prod-payments DR | 10.31.0.0/16 | us-west-2 |
| data-lake | 10.40.0.0/16 | us-east-1 |
| Future growth | 10.48.0.0/12 | Reserved |

This is the human-readable allocation manifest. Each VPC requests a /16 from its regional IPAM pool; subnet CIDRs are derived from the CIDR actually assigned by IPAM. Exact CIDRs needed for migration must first be reserved in IPAM.

IPAM hierarchy:
- Organization-wide private scope and top-level pool.
- Regional pools for us-east-1 and us-west-2.
- Child pools or allocation tags for prod, non-prod, payments and shared infrastructure.
- Pool locale matches the VPC Region.
- Allocation netmask limits and account permissions prevent unauthorized use of production/payment pools.
- Organization integration and delegated administration are owned by network-hub.
- Discovery detects unmanaged VPCs and overlap with on-premises ranges.
- Future growth blocks remain unavailable for normal allocations.

### 19.3 Three-AZ subnet layout

Blueprint production prod-apps example:

| Tier | Per-AZ prefix | Three-AZ ranges | Intended use |
|---|---:|---|---|
| Public edge | /24 | 10.20.0.0/24, 10.20.1.0/24, 10.20.2.0/24 | NAT Gateways / approved public edge |
| Intra | /24 | 10.20.3.0/24, 10.20.4.0/24, 10.20.5.0/24 | Internal ALBs and interface endpoints |
| Data | /22 | 10.20.8.0/22, 10.20.12.0/22, 10.20.16.0/22 | Aurora, ElastiCache, OpenSearch, MSK |
| Transit | /28 | 10.20.20.0/28, 10.20.20.16/28, 10.20.20.32/28 | TGW/inspection attachment subnets where required |
| App | /19 | 10.20.32.0/19, 10.20.64.0/19, 10.20.96.0/19 | EKS nodes and pod IPs |

The app tier provides 24,576 addresses across three AZs, matching the blueprint's envelope for roughly 170 nodes and up to 1,600 pods at event peak. AWS reserves addresses in each subnet; validate usable IPs, prefix delegation, warm IP targets, node surge and rollout overlap.

Rules:
- Public subnets are not general-purpose workload subnets.
- Use one NAT Gateway per AZ for distributed NAT egress; private subnets use same-AZ NAT.
- Intra subnets have no direct IGW default route.
- Data subnets have no IGW route; database SGs allow only named app sources and ports.
- Transit subnets are reserved for attachment/inspection routing, not workload ENIs.
- Add S3/DynamoDB gateway endpoints and interface endpoints for AWS APIs actually used (ECR, STS, Secrets Manager, CloudWatch Logs, KMS, SSM, etc.). Restrict endpoint policies.
- Enable VPC DNS support/hostnames and Flow Logs in every VPC, including DR.
- Use AZ IDs in cross-account manifests where possible because AZ letters can map differently between accounts.
- Apply internal load balancer and Karpenter tags only where the corresponding cluster uses them.

### 19.4 Terraform pattern — IPAM-backed VPC and derived subnets

This direct-resource example shows the relationship between IPAM allocation and subnet CIDRs. It avoids hard-coded subnet CIDRs copied from the PDF.

~~~hcl
terraform {
  required_version = ">= 1.11.0, < 2.0.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      # Replace with the centrally approved exact provider pin.
      version = ">= 6.59, < 7.0"
    }
  }
}

variable "ipam_pool_id" { type = string }
variable "vpc_name" { type = string }

data "aws_availability_zones" "available" {
  state = "available"
}

locals {
  azs = slice(data.aws_availability_zones.available.names, 0, 3)
  public_netnums = [0, 1, 2] # /16 -> /24
  intra_netnums  = [3, 4, 5] # /16 -> /24
  data_netnums   = [2, 3, 4] # /16 -> /22
  app_netnums    = [1, 2, 3] # /16 -> /19
}

resource "aws_vpc" "this" {
  ipv4_ipam_pool_id   = var.ipam_pool_id
  ipv4_netmask_length = 16
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags = { Name = var.vpc_name }
}

resource "aws_subnet" "public" {
  count = 3
  vpc_id = aws_vpc.this.id
  availability_zone = local.azs[count.index]
  cidr_block = cidrsubnet(aws_vpc.this.cidr_block, 8, local.public_netnums[count.index])
  map_public_ip_on_launch = false
  tags = { Name = format("%s-public-%s", var.vpc_name, local.azs[count.index]), Tier = "public-edge" }
}

resource "aws_subnet" "intra" {
  count = 3
  vpc_id = aws_vpc.this.id
  availability_zone = local.azs[count.index]
  cidr_block = cidrsubnet(aws_vpc.this.cidr_block, 8, local.intra_netnums[count.index])
  tags = { Name = format("%s-intra-%s", var.vpc_name, local.azs[count.index]), Tier = "intra" }
}

resource "aws_subnet" "data" {
  count = 3
  vpc_id = aws_vpc.this.id
  availability_zone = local.azs[count.index]
  cidr_block = cidrsubnet(aws_vpc.this.cidr_block, 6, local.data_netnums[count.index])
  tags = { Name = format("%s-data-%s", var.vpc_name, local.azs[count.index]), Tier = "data" }
}

resource "aws_subnet" "app" {
  count = 3
  vpc_id = aws_vpc.this.id
  availability_zone = local.azs[count.index]
  cidr_block = cidrsubnet(aws_vpc.this.cidr_block, 3, local.app_netnums[count.index])
  tags = {
    Name = format("%s-app-%s", var.vpc_name, local.azs[count.index])
    Tier = "app"
    "kubernetes.io/role/internal-elb" = "1"
  }
}

output "allocated_vpc_cidr" { value = aws_vpc.this.cidr_block }
output "subnet_cidrs" {
  value = {
    public = aws_subnet.public[*].cidr_block
    intra  = aws_subnet.intra[*].cidr_block
    data   = aws_subnet.data[*].cidr_block
    app    = aws_subnet.app[*].cidr_block
  }
}
~~~

This is a subnet-allocation pattern, not a complete VPC module. IGW, NAT, route tables, endpoints, Flow Logs, TGW attachment and SGs are separate. Transit /28 subnets can use cidrsubnet(vpc_cidr, 12, 320/321/322) only after those netnums are reserved in the approved manifest; for a 10.x.0.0/16 VPC they resolve to the .20.0/28, .20.16/28 and .20.32/28 ranges. The actual implementation must use an exact approved provider pin and validate all generated subnets for uniqueness, containment and overlap.

### 19.5 Route-table responsibilities

| Route table | Required routes | Must not contain |
|---|---|---|
| Public edge | VPC local; default to IGW | Direct exposure of workload subnets |
| App | VPC local; endpoints; approved same-AZ NAT or TGW inspection | IGW default |
| Data | VPC local; approved private service routes | IGW/general Internet default |
| Intra | VPC local; endpoint/internal service routes | IGW default |
| TGW attachment | VPC local; required TGW/inspection routes | Unreviewed catch-all routes |

A route table forwards packets; it is not a firewall. SGs are the primary stateful workload control. NACLs are stateless and should be used only for documented subnet boundaries.

### 19.6 Transit Gateway topology and segmentation

Deploy one regional TGW in network-hub per Region. Share it with approved accounts using AWS RAM. Workload accounts create VPC attachments; network-hub controls acceptance, route-table association, propagation and static routes.

**Important correction to the PDF:** one TGW attachment can be associated with only one TGW route table. It can propagate routes into multiple tables, but that is not the same as having two associations. The PDF's statement that one shared-services attachment is "attached to both" prod and non-prod tables needs an explicit design decision.

**ADR-NET-001 — shared-services connectivity**

Preferred: retain the shared-services AWS account but split connectivity into separate VPCs/attachments for platform-prod and platform-nonprod, with separate CIDRs and trust boundaries. This is stronger isolation for CI runners and Argo CD.

Alternative: one shared-services VPC attachment associated with a dedicated shared route table, with its prefix selectively propagated into prod and non-prod tables. Its own route table must be carefully designed because it may reach both zones. SG/firewall policy must constrain initiation, and negative tests must prove isolation.

Do not model one attachment as having two route-table associations.

| TGW table | Associated attachments | Installed routes | Intended reachability |
|---|---|---|---|
| rt-prod-apps | prod-apps | prod-apps and explicitly approved private-service routes | Apps production only; no payments/data/non-prod by default |
| rt-prod-payments | prod-payments | payment prefix plus static default route to inspection | PCI/payment boundary; default deny except inspected egress |
| rt-data | data-lake | data-lake and approved producer prefixes | Data services only; no broad transit |
| rt-dev | dev | dev prefix and explicitly approved shared-service prefixes | Dev only; no staging/perf/prod by default |
| rt-staging | staging | staging prefix and explicitly approved shared-service prefixes | Staging only; no dev/perf/prod by default |
| rt-perf | perf | perf prefix and explicitly approved shared-service prefixes | Performance only; no dev/staging/prod by default |
| rt-inspection | network-hub inspection attachment | payment return prefix and approved inspection routes | Controlled inspection/egress |

The shared-services attachment is intentionally not assigned a CIDR or included in this route table example. ADR-NET-001 must decide whether to split it into production and non-production VPCs; reserve their CIDRs through IPAM before adding their attachments and propagation rules.

Do not propagate every attachment into every table or add a broad 10.0.0.0/8 route. Payments-to-apps is denied by default and opened only for named services, ports and destinations. A route is not application authorization.

### 19.7 Terraform pattern — TGW and RAM

Representative ownership excerpt; attachment acceptance and complete route matrix are intentionally separate.

~~~hcl
resource "aws_ec2_transit_gateway" "regional" {
  description                     = "Meridian regional network hub"
  amazon_side_asn                 = 64520
  auto_accept_shared_attachments = "disable"
  default_route_table_association = "disable"
  default_route_table_propagation = "disable"
  dns_support                     = "enable"
  vpn_ecmp_support                = "enable"
  tags = { Name = format("meridian-%s", var.aws_region), Environment = "network" }
}

resource "aws_ec2_transit_gateway_route_table" "prod_apps" {
  transit_gateway_id = aws_ec2_transit_gateway.regional.id
  tags = { Name = "rt-prod-apps" }
}

resource "aws_ec2_transit_gateway_route_table" "prod_payments" {
  transit_gateway_id = aws_ec2_transit_gateway.regional.id
  tags = { Name = "rt-prod-payments" }
}

resource "aws_ec2_transit_gateway_route_table" "data" {
  transit_gateway_id = aws_ec2_transit_gateway.regional.id
  tags = { Name = "rt-data" }
}

resource "aws_ec2_transit_gateway_route_table" "dev" {
  transit_gateway_id = aws_ec2_transit_gateway.regional.id
  tags = { Name = "rt-dev" }
}

resource "aws_ec2_transit_gateway_route_table" "staging" {
  transit_gateway_id = aws_ec2_transit_gateway.regional.id
  tags = { Name = "rt-staging" }
}

resource "aws_ec2_transit_gateway_route_table" "perf" {
  transit_gateway_id = aws_ec2_transit_gateway.regional.id
  tags = { Name = "rt-perf" }
}

resource "aws_ec2_transit_gateway_route_table" "inspection" {
  transit_gateway_id = aws_ec2_transit_gateway.regional.id
  tags = { Name = "rt-inspection" }
}

resource "aws_ram_resource_share" "tgw" {
  name                      = format("meridian-%s-tgw", var.aws_region)
  allow_external_principals = false
}

resource "aws_ram_resource_association" "tgw" {
  resource_arn       = aws_ec2_transit_gateway.regional.arn
  resource_share_arn = aws_ram_resource_share.tgw.arn
}

resource "aws_ram_principal_association" "organization" {
  principal          = data.aws_organizations_organization.current.arn
  resource_share_arn = aws_ram_resource_share.tgw.arn
}
~~~

RAM sharing must be limited to approved Organization/OUs/accounts, with Organizations integration enabled. Workload account state owns the VPC and attachment request. Network account state owns TGW route-table association, propagation and static routes. Never let two states manage the same association or route.

Enable appliance mode on the dedicated inspection VPC attachment where required to keep both directions of a flow on the same AZ path. Do not enable it indiscriminately on every spoke.

### 19.7.1 Build and validate the Transit Gateway route policy — complete worked example

The Terraform in 19.7 creates the regional TGW and route-table containers. That is only the foundation. The security boundary is created by the combination of **one association per attachment**, selective route propagation, explicit static routes and the routes in each VPC subnet table.

This worked example turns that intent into a reviewable policy file and a local validator. It deliberately models the currently allocated network-hub and workload VPCs in `us-east-1`; create and review a separate regional policy for `us-west-2`. Inter-Region TGW peering is a separate, static-route design and is not inferred from this file.

**A key distinction:** an attachment's association selects the TGW route table used for packets arriving from that attachment. Propagation installs that attachment's advertised routes into one or more TGW route tables. One attachment can be associated with only one TGW route table, but can propagate to multiple tables. Do not confuse association with propagation. See [AWS Transit Gateway route-table behavior](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html).

#### A. Resolve the non-production segmentation decision first

The earlier summary table used a single `rt-nonprod` label for dev, staging and performance. That label is too coarse if the requirement is that dev must not reach staging or performance by default. If all three attachments share one route table and all three VPC prefixes are propagated into it, the TGW itself has routes between those environments.

For this implementation, use separate route tables:
- `rt-dev`, `rt-staging` and `rt-perf` isolate the three workload environments.
- Each environment propagates only its own VPC prefix into its route table.
- Dev, staging and perf do **not** propagate their routes into each other's tables.

This is a real design refinement, not just a naming change. Update the architecture diagram, Terraform resources and connectivity matrix together when adopting it. A shared platform-services path is intentionally omitted from this worked example until ADR-NET-001 assigns approved CIDRs and decides whether shared services are split into production and non-production VPCs. Do not invent extra /16 allocations for those VPCs.

For production applications, the sample keeps `rt-prod-apps` separate from payments and data. The approved app-to-payment API path should use a narrowly published private service (for example, AWS PrivateLink) or another explicitly approved service boundary; do not propagate the entire payments VPC CIDR into the application route domain and call that a service-level restriction. Security groups and application authentication still enforce the service/port identity.

#### B. Trace the intended attachment model

~~~text
                         us-east-1 Transit Gateway
                                    |
      +-----------------------------+-----------------------------+
      |                             |                             |
  rt-prod-apps                rt-prod-payments                 rt-data
      |                             |                             |
  prod-apps VPC               payments VPC                    data VPC
                                    |
                                    | default route
                                    v
                              network-hub VPC
                              inspection path
                                    |
                              Network Firewall
                                    |
                                NAT / IGW

  rt-dev <--> dev VPC
  rt-staging <--> staging VPC
  rt-perf <--> perf VPC
~~~

The diagram shows route domains, not a claim that every pair of boxes can initiate traffic. The manifest below is the authoritative example for association and propagation. Security groups, firewall rules, VPC subnet routes and application authorization remain separate controls.

#### C. Create the policy directory

~~~bash
mkdir -p meridian-tgw-preflight
cd meridian-tgw-preflight
python3 --version
~~~

Use Python 3.9 or newer. The validator uses only the standard library. No Terraform provider, AWS CLI, credentials or network access are needed.

#### D. Create tgw-policy.json

This example records the route tables, attachment associations, propagation destinations and static routes. The CIDRs are taken from the currently documented regional VPC allocation plan; the attachment IDs are symbolic names because AWS has not been deployed.

~~~json
{
  "schema_version": "1.0",
  "region": "us-east-1",
  "controls": {
    "default_route_table_association": false,
    "default_route_table_propagation": false,
    "auto_accept_shared_attachments": false
  },
  "route_tables": [
    "rt-prod-apps",
    "rt-prod-payments",
    "rt-data",
    "rt-dev",
    "rt-staging",
    "rt-perf",
    "rt-inspection"
  ],
  "attachments": [
    {
      "name": "prod-apps-use1",
      "cidr": "10.20.0.0/16",
      "region": "us-east-1",
      "associations": ["rt-prod-apps"],
      "propagate_to": ["rt-prod-apps"],
      "appliance_mode": false
    },
    {
      "name": "prod-payments-use1",
      "cidr": "10.30.0.0/16",
      "region": "us-east-1",
      "associations": ["rt-prod-payments"],
      "propagate_to": ["rt-prod-payments", "rt-inspection"],
      "appliance_mode": false
    },
    {
      "name": "data-lake-use1",
      "cidr": "10.40.0.0/16",
      "region": "us-east-1",
      "associations": ["rt-data"],
      "propagate_to": ["rt-data"],
      "appliance_mode": false
    },
    {
      "name": "dev-use1",
      "cidr": "10.10.0.0/16",
      "region": "us-east-1",
      "associations": ["rt-dev"],
      "propagate_to": ["rt-dev"],
      "appliance_mode": false
    },
    {
      "name": "staging-use1",
      "cidr": "10.11.0.0/16",
      "region": "us-east-1",
      "associations": ["rt-staging"],
      "propagate_to": ["rt-staging"],
      "appliance_mode": false
    },
    {
      "name": "perf-use1",
      "cidr": "10.12.0.0/16",
      "region": "us-east-1",
      "associations": ["rt-perf"],
      "propagate_to": ["rt-perf"],
      "appliance_mode": false
    },
    {
      "name": "network-hub-use1",
      "cidr": "10.0.0.0/16",
      "region": "us-east-1",
      "associations": ["rt-inspection"],
      "propagate_to": ["rt-inspection"],
      "appliance_mode": true
    }
  ],
  "static_routes": [
    {
      "route_table": "rt-prod-payments",
      "destination": "0.0.0.0/0",
      "target_attachment": "network-hub-use1",
      "type": "static"
    }
  ],
  "approved_propagation": {
    "prod-apps-use1": ["rt-prod-apps"],
    "prod-payments-use1": ["rt-prod-payments", "rt-inspection"],
    "data-lake-use1": ["rt-data"],
    "dev-use1": ["rt-dev"],
    "staging-use1": ["rt-staging"],
    "perf-use1": ["rt-perf"],
    "network-hub-use1": ["rt-inspection"]
  }
}
~~~

Important details:
- `associations` is an array so the validator can detect zero or multiple associations instead of assuming the input is correct.
- `propagate_to` is compared with a separately reviewed allowlist. A route cannot silently appear in a new trust zone just because someone added a string to the attachment.
- The payments default route points to the network-hub inspection attachment. In this documented CIDR plan, network-hub owns 10.0.0.0/16. If inspection is later moved into a separate VPC, allocate its CIDR through IPAM and update the manifest; do not reuse an unapproved range.
- The payment VPC route table must also send the relevant traffic to the TGW, and the network-hub subnet route tables must steer traffic through the correct firewall endpoint and back to the TGW. A TGW policy file cannot prove those VPC-level routes.

**Do not associate one network-hub attachment with two route tables.** This example treats the currently allocated `network-hub-use1` VPC as the inspection attachment and associates it with `rt-inspection`. It therefore does not also create an `rt-network-services` association for the same VPC. If Resolver/operations services need a separate routing domain, give them a separately allocated VPC and attachment through IPAM, or document and approve the shared route-domain trade-off. The shared-services VPC is also omitted until ADR-NET-001 assigns its production/non-production CIDRs.

#### E. Create validate-tgw-policy.py

~~~python
#!/usr/bin/env python3
import json
import sys
from ipaddress import ip_network
from pathlib import Path


def fail(message):
    print(f"FAIL: {message}", file=sys.stderr)
    raise SystemExit(1)


def load_policy(path):
    try:
        with Path(path).open(encoding="utf-8") as file:
            return json.load(file)
    except FileNotFoundError:
        fail(f"policy file not found: {path}")
    except json.JSONDecodeError as error:
        fail(f"invalid JSON at line {error.lineno}: {error.msg}")


def main(path):
    policy = load_policy(path)

    if policy.get("schema_version") != "1.0":
        fail("schema_version must be 1.0")

    region = policy.get("region")
    controls = policy.get("controls", {})
    route_tables = policy.get("route_tables")
    attachments = policy.get("attachments")
    static_routes = policy.get("static_routes")
    approved = policy.get("approved_propagation")

    if region != "us-east-1":
        fail("this worked example validates us-east-1; build a separate Region-specific policy for us-west-2")

    required_controls = (
        "default_route_table_association",
        "default_route_table_propagation",
        "auto_accept_shared_attachments",
    )
    for control in required_controls:
        if controls.get(control) is not False:
            fail(f"{control} must be explicitly false")

    if not isinstance(route_tables, list) or not route_tables:
        fail("route_tables must be a non-empty array")
    if len(route_tables) != len(set(route_tables)):
        fail("duplicate TGW route-table name")

    if not isinstance(attachments, list) or not attachments:
        fail("attachments must be a non-empty array")
    if not isinstance(static_routes, list):
        fail("static_routes must be an array")
    if not isinstance(approved, dict):
        fail("approved_propagation must be an object")

    known_tables = set(route_tables)
    attachment_by_name = {}
    networks = []

    for attachment in attachments:
        name = attachment.get("name")
        if not isinstance(name, str) or not name:
            fail("every attachment needs a name")
        if name in attachment_by_name:
            fail(f"duplicate attachment name: {name}")
        attachment_by_name[name] = attachment

        if attachment.get("region") != region:
            fail(f"{name} is in a different Region from this policy")

        try:
            network = ip_network(attachment.get("cidr", ""), strict=True)
        except ValueError as error:
            fail(f"{name} has an invalid CIDR: {error}")

        if network.version != 4:
            fail(f"{name} must use IPv4 in this example")
        for other_name, other_network in networks:
            if network.overlaps(other_network):
                fail(f"attachment CIDR overlap: {name} overlaps {other_name}")
        networks.append((name, network))

        associations = attachment.get("associations")
        if not isinstance(associations, list) or len(associations) != 1:
            fail(f"{name} must have exactly one TGW route-table association")
        if associations[0] not in known_tables:
            fail(f"{name} is associated with an unknown route table")

        actual = attachment.get("propagate_to")
        expected = approved.get(name)
        if not isinstance(actual, list) or not isinstance(expected, list):
            fail(f"{name} needs explicit propagation and allowlist arrays")
        if len(actual) != len(set(actual)):
            fail(f"{name} has duplicate propagation targets")
        if set(actual) != set(expected):
            fail(
                f"{name} propagation mismatch; "
                f"expected {sorted(expected)}, got {sorted(actual)}"
            )
        unknown = set(actual) - known_tables
        if unknown:
            fail(f"{name} propagates to unknown route tables: {sorted(unknown)}")

    if set(approved) != set(attachment_by_name):
        fail("approved_propagation must contain exactly the declared attachments")

    inspection = attachment_by_name.get("network-hub-use1")
    if inspection is None:
        fail("network-hub-use1 inspection attachment is required")
    if inspection.get("appliance_mode") is not True:
        fail("network-hub inspection attachment must enable appliance mode")

    seen_routes = set()
    for route in static_routes:
        table = route.get("route_table")
        target = route.get("target_attachment")
        destination = route.get("destination")
        if table not in known_tables:
            fail(f"static route references unknown route table: {table}")
        if target not in attachment_by_name:
            fail(f"static route references unknown attachment: {target}")
        try:
            prefix = ip_network(destination, strict=True)
        except ValueError as error:
            fail(f"invalid static route destination {destination}: {error}")

        route_key = (table, str(prefix))
        if route_key in seen_routes:
            fail(f"duplicate static route {table} -> {prefix}")
        seen_routes.add(route_key)

        if prefix == ip_network("0.0.0.0/0"):
            if table != "rt-prod-payments" or target != "network-hub-use1":
                fail("default route is allowed only from rt-prod-payments to network-hub-use1")
        elif table == "rt-prod-payments" and target != "network-hub-use1":
            fail("payment static routes must target the approved inspection attachment")

    print(f"PASS: {len(route_tables)} unique TGW route tables declared.")
    print(f"PASS: {len(attachments)} attachments have one association each.")
    print("PASS: every attachment's propagation exactly matches its approved allowlist.")
    print("PASS: VPC attachment CIDRs are valid and non-overlapping.")
    print("PASS: default TGW association, propagation and auto-accept are disabled.")
    print("PASS: payments default route points only to the inspection attachment.")
    print("PASS: network-hub inspection attachment has appliance mode enabled.")
    print(f"PASS: {len(static_routes)} static routes passed policy checks.")


if __name__ == "__main__":
    policy_path = sys.argv[1] if len(sys.argv) > 1 else "tgw-policy.json"
    main(policy_path)
~~~

#### F. Run the policy validator

~~~bash
python3 validate-tgw-policy.py tgw-policy.json
~~~

Expected output:

~~~text
PASS: 7 unique TGW route tables declared.
PASS: 7 attachments have one association each.
PASS: every attachment's propagation exactly matches its approved allowlist.
PASS: VPC attachment CIDRs are valid and non-overlapping.
PASS: default TGW association, propagation and auto-accept are disabled.
PASS: payments default route points only to the inspection attachment.
PASS: network-hub inspection attachment has appliance mode enabled.
PASS: 1 static routes passed policy checks.
~~~

#### G. Prove that unsafe changes are rejected

Install `jq` if needed (`sudo apt-get install --yes jq`). Each test writes a temporary file and expects the validator to fail.

~~~bash
# 1. Attempt to propagate dev routes into the production route domain.
jq '.attachments |= map(if .name == "dev-use1" then .propagate_to += ["rt-prod-apps"] else . end)' \
  tgw-policy.json > /tmp/tgw-dev-to-prod.json
if python3 validate-tgw-policy.py /tmp/tgw-dev-to-prod.json; then
  echo "ERROR: dev-to-prod propagation was accepted"; exit 1
else
  echo "PASS: dev-to-prod propagation was rejected"
fi

# 2. Attempt to associate one attachment with two route tables.
jq '.attachments |= map(if .name == "dev-use1" then .associations += ["rt-staging"] else . end)' \
  tgw-policy.json > /tmp/tgw-two-associations.json
if python3 validate-tgw-policy.py /tmp/tgw-two-associations.json; then
  echo "ERROR: multiple associations were accepted"; exit 1
else
  echo "PASS: multiple associations were rejected"
fi

# 3. Attempt to send payment default egress around inspection.
jq '.static_routes[0].target_attachment = "prod-apps-use1"' \
  tgw-policy.json > /tmp/tgw-payment-bypass.json
if python3 validate-tgw-policy.py /tmp/tgw-payment-bypass.json; then
  echo "ERROR: payment inspection bypass was accepted"; exit 1
else
  echo "PASS: payment inspection bypass was rejected"
fi

# 4. Disable appliance mode on the inspection attachment.
jq '.attachments |= map(if .name == "network-hub-use1" then .appliance_mode = false else . end)' \
  tgw-policy.json > /tmp/tgw-appliance-mode.json
if python3 validate-tgw-policy.py /tmp/tgw-appliance-mode.json; then
  echo "ERROR: missing inspection appliance mode was accepted"; exit 1
else
  echo "PASS: missing inspection appliance mode was rejected"
fi

# 5. Add a broad default route to the dev route table.
jq '.static_routes += [{"route_table":"rt-dev","destination":"0.0.0.0/0","target_attachment":"network-hub-use1","type":"static"}]' \
  tgw-policy.json > /tmp/tgw-dev-default.json
if python3 validate-tgw-policy.py /tmp/tgw-dev-default.json; then
  echo "ERROR: dev default route was accepted"; exit 1
else
  echo "PASS: dev default route was rejected"
fi
~~~

A successful negative test prints its `PASS` line. If a test unexpectedly succeeds, the shell exits with an error and the policy must not be approved.

#### H. Understand what the validator proves — and what it does not

- It proves that each declared attachment has one route-table association. AWS enforces the same one-association rule; the local check catches policy mistakes before an API call.
- It proves that the declared propagation set exactly matches the reviewed allowlist. This prevents accidental route sharing into an unapproved route domain.
- It checks the VPC CIDRs in this regional manifest. The organization-wide CIDR preflight from 19.15.1 must still include every account, sandbox, corporate and partner range.
- It checks that the only default route in this example is the payments route to inspection. It does not prove the firewall policy allows or denies a particular application.
- It checks the inspection attachment's appliance-mode intent. AWS Network Firewall requires symmetric forward and return routing; appliance mode alone is not sufficient. The TGW route tables and network-hub subnet route tables must send both directions through the same inspection path. See [AWS guidance on asymmetric routing](https://docs.aws.amazon.com/network-firewall/latest/developerguide/asymmetric-routing.html).
- It does not simulate AWS route evaluation, longest-prefix matching, blackhole behavior, security groups, NACLs, DNS, NAT, firewall state or packet flow. Do not call it a reachability test.

For a future approved non-production integration test, compare the manifest with read-only TGW inventory, inspect every association/propagation/static route, run AWS Reachability Analyzer for supported VPC paths, and test firewall logs using known-good and known-denied flows. A successful local validator is a preflight gate, not production network proof.

#### I. Production implementation sequence

1. Approve the route-domain design and ADR for shared services, environment isolation and payment service access.
2. Create the regional TGW with default association, propagation and automatic acceptance disabled.
3. Share the TGW through RAM only with approved accounts/OUs. Keep attachment acceptance under network-hub control.
4. Create each VPC attachment in its owning workload account and submit its attachment ID and owner metadata to network-hub.
5. Validate the attachment's account, Region, VPC CIDR, environment, data classification and requested route domain.
6. Associate the attachment with exactly one approved TGW route table.
7. Enable only the propagations in the reviewed policy. Create static routes only through the controlled network-hub state.
8. For payments, verify the forward path to inspection and the return path from inspection to the payment attachment; confirm appliance mode and AZ-local firewall routing.
9. Verify both allowed and forbidden flows using route inspection, Reachability Analyzer where supported, security-group/firewall tests and application-level checks.
10. Export the resulting attachment/route inventory and compare it with the policy file. Alert on drift.

**Ownership rule:** workload account Terraform owns the VPC and attachment request. Network-hub Terraform owns TGW route tables, attachment associations, propagation and static routes. Do not manage the same association or propagation from two Terraform states.

### 19.8 Centralized payment egress inspection

The blueprint intentionally uses two egress models:
- prod-apps and non-prod: same-AZ NAT Gateway per AZ plus private AWS service endpoints.
- prod-payments: centralized AWS Network Firewall in network-hub with an explicit allowlist for processor, fraud vendor and required AWS services.

**Current AWS option to evaluate separately:** AWS now also supports a native Transit Gateway network-function attachment for AWS Network Firewall. This can remove the need to operate a dedicated inspection VPC and its endpoint subnet routing; the native attachment uses static TGW routes and manages appliance-mode behavior. Meridian's current blueprint and the worked example in 19.7.1 retain the dedicated network-hub inspection VPC. Do not mix the two routing models. Record a separate ADR before changing to the native attachment. See [AWS Transit Gateway Network Firewall integration](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html) and [AWS deployment model guidance](https://aws.amazon.com/blogs/networking-and-content-delivery/deployment-models-for-aws-network-firewall-transit-gateway-attachment-and-multiple-vpc-endpoints/).

Payment flow: payment subnet -> TGW -> inspection VPC -> Network Firewall endpoint in same AZ -> egress/NAT -> IGW. Return traffic must traverse the corresponding NAT, firewall endpoint and TGW path. Exact route tables depend on the chosen inspection topology. Preserve source identity until inspection, use AZ-local endpoints and keep both directions on the same firewall endpoint. Network Firewall does not support asymmetric routing; use TGW appliance mode for the inspection attachment and validate forward/return routes.

Firewall policy:
- Default deny payment egress.
- Allow only approved destinations/domains and ports supported by the selected rule type.
- Separate processor, fraud provider, AWS endpoint and operational rules.
- No wildcard any/any rule.
- TLS inspection is a separate decision involving certificate trust, privacy, compatibility and performance; domain allowlisting does not decrypt TLS.
- Log flow/alert events centrally.
- Each exception has owner, business reason, destination, protocol/port, expiry and test evidence.
- Test DNS, SNI/domain behavior, IPv4/IPv6, retries, failover and vendor endpoint changes.
- Prefer PrivateLink/private endpoints where supported.

Standard workloads use same-AZ NAT plus endpoints. Endpoint policies and security groups must restrict access. DNS Firewall applies to VPC Resolver queries, not direct-IP traffic.

### 19.9 Route 53 Resolver and DNS Firewall

Network-hub owns shared Resolver rules and endpoint infrastructure. Every workload VPC associates only the rules and DNS Firewall groups it needs.

- Inbound Resolver endpoints in at least two AZs for corporate clients resolving AWS private zones.
- Outbound Resolver endpoints in at least two AZs for VPC clients resolving approved corporate namespaces.
- Conditional forwarding for explicit namespaces; share rules through RAM and associate only with intended VPCs.
- Associate private hosted zones only with VPCs that need them.
- Prevent forwarding loops between corporate DNS and Resolver.
- Endpoint SGs allow TCP/UDP 53 only from approved sources.
- Associate DNS Firewall rule groups with every governed VPC.
- Use explicit allow rules for required domains and threat-domain deny lists.
- Define fail-open/fail-closed behavior per workload risk; payments need explicit decision and test.
- Centralize Resolver query and DNS Firewall logs.
- Test allowed/blocked domains, direct-IP egress and resolver failure.

DNS Firewall filters DNS queries using VPC Resolver; it is not a complete egress firewall.

### 19.10 VPC Flow Logs — central delivery

Enable VPC Flow Logs for all interfaces in every VPC, including network-hub and DR. Use an approved format with account, interface, source/destination, ports, protocol, packets, bytes, timestamps, action, status and VPC/subnet/instance IDs where supported.

- Destination: dedicated S3 bucket/prefix in log-archive, partitioned by account, Region and date.
- SSE-KMS; key policy permits delivery and approved log readers only.
- Bucket policy allows the Flow Logs delivery service to write only to the expected prefix, constrained by source account/ARN where supported.
- Bucket-owner-enforced ownership, Block Public Access, versioning and approved lifecycle/retention.
- Register the layout with the query/catalog layer (for example Athena).
- Alert on missing delivery, rejected-record spikes, unexpected egress bytes and Flow Log configuration changes.
- Flow Logs are best-effort telemetry, not packet capture; they do not replace firewall or application logs.

~~~hcl
resource "aws_flow_log" "vpc" {
  vpc_id               = aws_vpc.this.id
  traffic_type         = "ALL"
  log_destination_type = "s3"
  log_destination      = var.central_flow_logs_bucket_arn
  max_aggregation_interval = 60

  destination_options {
    file_format                = "parquet"
    hive_compatible_partitions = true
    per_hour_partition         = true
  }

  tags = { Name = format("%s-flow-logs", var.vpc_name), ManagedBy = "terraform" }
}
~~~

The central bucket, KMS key and bucket policy are separate resources in log-archive. Validate the provider/API destination options and ensure prefix/bucket/KMS policies match the delivery path.

### 19.11 Cross-Region connectivity and DR

Create a TGW in us-east-1 and another in us-west-2. Use TGW peering only for approved replication and DR-management flows; do not treat it as a transitive global router.

- Peering routes are static; document both directions and every prefix.
- Routes from VPC attachments in one Region do not automatically propagate through peering into the other Region.
- Keep primary/DR CIDRs distinct: prod-apps 10.20.0.0/16 vs 10.21.0.0/16; payments 10.30.0.0/16 vs 10.31.0.0/16.
- Permit only replication, health, deployment and DR-control flows.
- Define route activation, DNS switching, write fencing and failback in the DR runbook.
- Test Region failure without ad-hoc route creation or CIDR discovery.
- Separate data-plane replication from management-plane access and log route changes.

### 19.12 Network security boundaries

| Layer | Responsibility | Example |
|---|---|---|
| Organization/account | Prevent unapproved network changes | Restrict TGW, RAM, IGW, EIP, peering and IPAM mutation |
| VPC/subnet | Route segmentation | Dedicated route tables; no public IP on workloads |
| Security group | Stateful workload allow rules | App-to-database from named app SGs |
| NACL | Optional stateless guardrail | Documented coarse subnet boundary only |
| TGW | Inter-VPC segmentation | Separate prod, per-environment non-prod and inspection tables |
| Network Firewall | Central inspection | Payment egress allowlist |
| DNS Firewall | Domain filtering | Block malicious domains |
| Endpoint policy | AWS API boundary | Restrict S3/ECR/Secrets Manager |
| Logging | Detection/audit | Flow, firewall and Resolver logs |

Network-hub is a high-impact control plane. Restrict console access, require strong federation/MFA, separate deployment roles, protect Terraform state, alert on route/attachment/firewall changes and test break-glass access.

### 19.13 Connectivity matrix

| Source | Destination | Default | Enforcement |
|---|---|---|---|
| dev | staging/perf | Deny unless approved | TGW route + SG + negative test |
| non-prod | prod-apps/payments | Deny | No propagated route |
| prod-apps | prod-payments | Deny by default | Named service flows only |
| prod-payments | Internet | Deny by default | Central firewall allowlist + NAT |
| prod-apps/non-prod | Internet | Controlled | Same-AZ NAT, endpoints, DNS Firewall |
| workload VPC | Resolver | DNS only | Endpoint SG + route + DNS Firewall |
| corporate DNS | Resolver inbound | DNS only | VPN/DX route + endpoint SG |
| workload VPC | log-archive S3 | Delivery only | Flow Logs service + bucket/KMS policy |
| prod Region | DR Region | Deny by default | Explicit replication/DR routes |
| platform | EKS API | Environment-scoped | Trust-zone VPCs and scoped identity |

A TGW route does not authorize application traffic. A security-group rule does not create a route. Test both.

### 19.14 No-deploy validation and acceptance tests

CI must validate network intent without AWS credentials or apply:

1. CIDR manifest has no overlap across VPCs, corporate/VPN ranges, DR and reserved blocks.
2. Every VPC requests /16 from the correct regional IPAM pool.
3. Every subnet is contained in its VPC and allocated in three AZs.
4. App /19, data /22, public/intra /24 and transit /28 sizes match the approved plan.
5. Public IP assignment is disabled for workload subnets.
6. Data route tables have no IGW/general Internet route.
7. Private defaults point only to approved same-AZ NAT or TGW inspection.
8. rt-prod-apps, rt-prod-payments and rt-data have no non-production routes; rt-dev, rt-staging and rt-perf have no production or cross-environment routes by default.
9. TGW default association/propagation is disabled; every attachment has one explicit association.
10. No unapproved peering, IGW, EIP, public subnet or route exists.
11. Inspection forward/return paths are symmetric and appliance mode is enabled where required.
12. Payment egress has no broad allow rule; exceptions have owner/expiry.
13. Resolver/DNS Firewall covers governed VPCs and has no forwarding loops.
14. Every VPC has Flow Logs to log-archive with scoped S3/KMS policy.
15. DR static routes contain only approved prefixes.

**Example static CIDR test (Python standard library)**

~~~python
from ipaddress import ip_network

vpcs = {
    "network-hub-use1": "10.0.0.0/16",
    "shared-services-use1": "10.1.0.0/16",
    "dev-use1": "10.10.0.0/16",
    "staging-use1": "10.11.0.0/16",
    "perf-use1": "10.12.0.0/16",
    "prod-apps-use1": "10.20.0.0/16",
    "prod-apps-usw2": "10.21.0.0/16",
    "prod-payments-use1": "10.30.0.0/16",
    "prod-payments-usw2": "10.31.0.0/16",
    "data-lake-use1": "10.40.0.0/16",
}

reserved = [ip_network("172.16.0.0/12"), ip_network("10.48.0.0/12")]
networks = {name: ip_network(cidr) for name, cidr in vpcs.items()}
items = list(networks.items())

for index, (name, network) in enumerate(items):
    assert network.prefixlen == 16, f"{name} must be /16"
    for other_name, other in items[index + 1:]:
        assert not network.overlaps(other), f"{name} overlaps {other_name}"
    for block in reserved:
        assert not network.overlaps(block), f"{name} overlaps reserved {block}"

print(f"Validated {len(networks)} VPC CIDRs and {len(reserved)} reserved ranges.")
~~~

This validates only the illustrative manifest. Production CI must load the same source-of-truth manifest as Terraform and include all squad sandboxes, Regions, on-premises ranges and reservations.

**Negative tests:** dev cannot reach prod; non-prod cannot reach payment egress; prod-apps cannot reach payment data except named flows; payments cannot bypass firewall; workloads cannot bypass DNS Firewall with an unapproved resolver; workloads cannot write directly to central Flow Logs bucket; non-network accounts cannot mutate TGW/RAM/IPAM; DR peering cannot reach unapproved prod subnets.

**Positive tests:** approved app-to-database ports work; approved apps-to-payments flow works and is logged; payment egress to approved vendors traverses inspection; Resolver forwarding works only for approved namespaces; AWS endpoints work without unnecessary NAT; Flow Logs are queryable; approved DR flows work in both Regions.

### 19.15 Runbooks and evidence

Rehearse IPAM exhaustion/overlap, TGW attachment and route failures, route blackholes, asymmetric firewall routing, firewall exception/rollback, Resolver health/forwarding loops, DNS false positives, Flow Logs delivery/S3/KMS failures, and TGW peering/DR failback.

Retain plan, route diff, attachment IDs, policy diff, approvers, validation output and commit SHA. Alert on VPC CIDR, subnet route, TGW association/propagation/static route, RAM share, firewall, Resolver, DNS Firewall and Flow Logs changes.

### 19.15.1 Complete local CIDR and subnet preflight — worked example

The earlier CIDR example showed the intended subnet ranges, but a reader still had to translate the plan into a repeatable check. This exercise closes that gap. You will create one JSON source-of-truth file and one Python validator. The validator uses Python's built-in `ipaddress` library; no third-party package, AWS credential or network connection is required.

This is still a **static design check**. It does not allocate an IPAM block, create a VPC or prove that the live AWS IPAM pool has capacity.

#### First, correct the transit subnet calculation

There is an important arithmetic correction to the illustrative expression in Section 19.4. For a /16 VPC divided into /28 subnets, the netnums for the three documented transit ranges are **320, 321 and 322**, not 1280, 1281 and 1282:

| Desired transit subnet | Correct expression |
|---|---|
| 10.20.20.0/28 | `cidrsubnet("10.20.0.0/16", 12, 320)` |
| 10.20.20.16/28 | `cidrsubnet("10.20.0.0/16", 12, 321)` |
| 10.20.20.32/28 | `cidrsubnet("10.20.0.0/16", 12, 322)` |

Why? A /16 contains 65,536 addresses. A /28 contains 16 addresses. Therefore there are 4,096 /28 blocks in a /16. The netnum is the zero-based block number: the first block at 10.20.0.0/28 is 0; the block beginning at 10.20.20.0 is 320. The validator below calculates the child networks instead of relying on mental arithmetic.

#### Step 1 — understand the input and output

The input describes:
- The Regions allowed by the architecture.
- Address ranges reserved for corporate/VPN and future AWS growth.
- Every currently named VPC in the network allocation plan.
- The subnet sizes and zero-based subnet indexes used for each VPC.

The output is a validation result and a printed subnet allocation table. The JSON is the input contract; the Python script reads it and checks the contract. Do not maintain a second hand-edited list of calculated subnet CIDRs.

```text
network-preflight/
├── network-plan.json
└── validate-network-plan.py

network-plan.json
      |
      v
validate-network-plan.py
      |
      +--> VPC CIDR and Region checks
      +--> corporate / reserved-range overlap checks
      +--> child subnet calculation
      +--> subnet containment and overlap checks
      |
      v
PASS / FAIL + calculated CIDRs
```

#### Step 2 — create the exercise directory and check Python

Run these commands in WSL Ubuntu or another Linux shell:

~~~bash
mkdir -p meridian-network-preflight
cd meridian-network-preflight
python3 --version
~~~

Use Python 3.9 or newer for this exercise. On Ubuntu, install the interpreter only if it is missing:

~~~bash
sudo apt-get update
sudo apt-get install --yes python3
python3 --version
~~~

The script uses only modules included with Python. You do not need to install `pip`, Terraform, the AWS CLI or a Python package.

#### Step 3 — create network-plan.json

Create this complete example. It includes the ten VPCs currently named in the guide's allocation plan. The /16 values are the architecture's illustrative allocations; a production allocation must be reconciled with the complete account inventory, all 14 squad sandboxes, on-premises networks, partner networks and any additional VPCs before approval.

~~~json
{
  "schema_version": "1.0",
  "approved_regions": ["us-east-1", "us-west-2"],
  "reserved_ranges": [
    {"name": "corporate-vpn", "cidr": "172.16.0.0/12"},
    {"name": "future-growth", "cidr": "10.48.0.0/12"}
  ],
  "vpcs": [
    {"name": "network-hub-use1", "region": "us-east-1", "cidr": "10.0.0.0/16"},
    {"name": "shared-services-use1", "region": "us-east-1", "cidr": "10.1.0.0/16"},
    {"name": "dev-use1", "region": "us-east-1", "cidr": "10.10.0.0/16"},
    {"name": "staging-use1", "region": "us-east-1", "cidr": "10.11.0.0/16"},
    {"name": "perf-use1", "region": "us-east-1", "cidr": "10.12.0.0/16"},
    {"name": "prod-apps-use1", "region": "us-east-1", "cidr": "10.20.0.0/16"},
    {"name": "prod-apps-usw2", "region": "us-west-2", "cidr": "10.21.0.0/16"},
    {"name": "prod-payments-use1", "region": "us-east-1", "cidr": "10.30.0.0/16"},
    {"name": "prod-payments-usw2", "region": "us-west-2", "cidr": "10.31.0.0/16"},
    {"name": "data-lake-use1", "region": "us-east-1", "cidr": "10.40.0.0/16"}
  ],
  "subnet_plan": {
    "public":  {"new_prefix": 24, "netnums": [0, 1, 2]},
    "intra":   {"new_prefix": 24, "netnums": [3, 4, 5]},
    "data":    {"new_prefix": 22, "netnums": [2, 3, 4]},
    "transit": {"new_prefix": 28, "netnums": [320, 321, 322]},
    "app":     {"new_prefix": 19, "netnums": [1, 2, 3]}
  },
  "availability_zones": ["az-a", "az-b", "az-c"]
}
~~~

The labels `az-a`, `az-b` and `az-c` are logical slots, not literal AWS AZ names. At implementation time, map them to the approved AZ IDs for each account. AZ letters can map to different physical zones across accounts.

#### Step 4 — create validate-network-plan.py

Create the validator exactly as shown:

~~~python
#!/usr/bin/env python3
import json
import sys
from ipaddress import ip_network
from pathlib import Path


def fail(message):
    print(f"FAIL: {message}", file=sys.stderr)
    raise SystemExit(1)


def load_manifest(path):
    try:
        with Path(path).open(encoding="utf-8") as file:
            return json.load(file)
    except FileNotFoundError:
        fail(f"manifest not found: {path}")
    except json.JSONDecodeError as error:
        fail(f"invalid JSON at line {error.lineno}: {error.msg}")


def parse_network(value, label):
    try:
        return ip_network(value, strict=True)
    except ValueError as error:
        fail(f"{label} is not a valid network CIDR: {error}")


def main(path):
    manifest = load_manifest(path)

    if manifest.get("schema_version") != "1.0":
        fail("schema_version must be 1.0")

    approved_regions = manifest.get("approved_regions")
    vpc_records = manifest.get("vpcs")
    reserved_records = manifest.get("reserved_ranges")
    subnet_plan = manifest.get("subnet_plan")
    azs = manifest.get("availability_zones")

    if not isinstance(approved_regions, list) or not approved_regions:
        fail("approved_regions must be a non-empty array")
    if not isinstance(vpc_records, list) or not vpc_records:
        fail("vpcs must be a non-empty array")
    if not isinstance(reserved_records, list):
        fail("reserved_ranges must be an array")
    if not isinstance(subnet_plan, dict) or not subnet_plan:
        fail("subnet_plan must be a non-empty object")
    if not isinstance(azs, list) or len(azs) != 3 or len(set(azs)) != 3:
        fail("availability_zones must contain exactly three unique AZ slots")

    reserved = []
    for item in reserved_records:
        network = parse_network(item["cidr"], item["name"])
        reserved.append((item["name"], network))

    vpcs = []
    names = set()

    for item in vpc_records:
        name = item.get("name")
        region = item.get("region")
        if not isinstance(name, str) or not name:
            fail("every VPC must have a non-empty name")
        if name in names:
            fail(f"duplicate VPC name: {name}")
        names.add(name)

        if region not in approved_regions:
            fail(f"{name} uses unapproved Region: {region}")

        network = parse_network(item.get("cidr", ""), name)
        if network.version != 4:
            fail(f"{name} must use IPv4 in this exercise")
        if network.prefixlen != 16:
            fail(f"{name} must receive a /16 from its regional IPAM pool")

        for reserved_name, reserved_network in reserved:
            if network.overlaps(reserved_network):
                fail(f"{name} overlaps reserved range {reserved_name} ({reserved_network})")

        vpcs.append((name, region, network))

    # A VPC CIDR must be unique across this organization-wide plan.
    for index, (name, _, network) in enumerate(vpcs):
        for other_name, _, other_network in vpcs[index + 1:]:
            if network.overlaps(other_network):
                fail(f"VPC overlap: {name} ({network}) overlaps {other_name} ({other_network})")

    total_subnets = 0
    for vpc_name, _, vpc_network in vpcs:
        vpc_subnets = []

        for tier, specification in subnet_plan.items():
            new_prefix = specification.get("new_prefix")
            netnums = specification.get("netnums")

            if not isinstance(new_prefix, int) or not vpc_network.prefixlen < new_prefix <= 32:
                fail(f"{vpc_name}/{tier}: new_prefix must be longer than the VPC prefix")
            if not isinstance(netnums, list) or len(netnums) != 3:
                fail(f"{vpc_name}/{tier}: exactly three subnet netnums are required")

            available_blocks = 2 ** (new_prefix - vpc_network.prefixlen)
            if len(set(netnums)) != 3:
                fail(f"{vpc_name}/{tier}: duplicate subnet netnum")
            for netnum in netnums:
                if not isinstance(netnum, int) or netnum < 0 or netnum >= available_blocks:
                    fail(f"{vpc_name}/{tier}: netnum {netnum} is outside the {available_blocks} available blocks")

            for az, netnum in zip(azs, netnums):
                # subnets() returns child networks in ascending address order.
                subnet = next(
                    child for index, child in enumerate(
                        vpc_network.subnets(new_prefix=new_prefix)
                    ) if index == netnum
                )

                if not subnet.subnet_of(vpc_network):
                    fail(f"{vpc_name}/{tier}/{az}: subnet is outside its VPC")
                for other_tier, other_subnet in vpc_subnets:
                    if subnet.overlaps(other_subnet):
                        fail(
                            f"{vpc_name}: {tier}/{az} ({subnet}) overlaps "
                            f"{other_tier} ({other_subnet})"
                        )

                vpc_subnets.append((f"{tier}/{az}", subnet))
                total_subnets += 1

    print(f"PASS: {len(vpcs)} VPC CIDRs are unique, non-overlapping /16 allocations.")
    print(f"PASS: {len(reserved)} reserved ranges do not overlap any VPC.")
    print(f"PASS: {total_subnets} child subnets are valid, contained and non-overlapping.")
    print("PASS: all VPCs use approved Regions and a three-AZ subnet plan.")
    print()
    print("Calculated subnets for prod-apps-use1:")
    sample = next(network for name, _, network in vpcs if name == "prod-apps-use1")
    for tier, specification in subnet_plan.items():
        children = list(sample.subnets(new_prefix=specification["new_prefix"]))
        for az, netnum in zip(azs, specification["netnums"]):
            print(f"  {tier:8} {az}: {children[netnum]}")


if __name__ == "__main__":
    manifest_path = sys.argv[1] if len(sys.argv) > 1 else "network-plan.json"
    main(manifest_path)
~~~

#### Step 5 — run the validator

Run:

~~~bash
python3 validate-network-plan.py network-plan.json
~~~

Expected summary:

~~~text
PASS: 10 VPC CIDRs are unique, non-overlapping /16 allocations.
PASS: 2 reserved ranges do not overlap any VPC.
PASS: 150 child subnets are valid, contained and non-overlapping.
PASS: all VPCs use approved Regions and a three-AZ subnet plan.
~~~

The calculated prod-apps-use1 ranges must include:

| Tier | AZ A | AZ B | AZ C |
|---|---|---|---|
| Public | 10.20.0.0/24 | 10.20.1.0/24 | 10.20.2.0/24 |
| Intra | 10.20.3.0/24 | 10.20.4.0/24 | 10.20.5.0/24 |
| Data | 10.20.8.0/22 | 10.20.12.0/22 | 10.20.16.0/22 |
| Transit | 10.20.20.0/28 | 10.20.20.16/28 | 10.20.20.32/28 |
| App | 10.20.32.0/19 | 10.20.64.0/19 | 10.20.96.0/19 |

#### Step 6 — understand the Python without needing prior Python experience

- `import json` reads the JSON manifest. `ip_network` understands CIDR notation and can calculate/compare address ranges.
- `load_manifest()` opens the file and converts its JSON text into Python dictionaries and lists. A dictionary is a set of key/value pairs; a list is an ordered collection.
- `parse_network()` converts text such as `10.20.0.0/16` into a network object. `strict=True` rejects a CIDR whose supplied address has host bits set instead of silently normalizing it.
- `names` is a set. A set keeps unique values, so it is useful for detecting duplicate VPC names and AZ slots.
- `network.overlaps(other_network)` checks whether two address ranges intersect. `subnet_of()` proves a child range is inside its parent VPC.
- `network.subnets(new_prefix=...)` generates the possible child ranges. The netnum selects one child by its zero-based position.
- `zip(azs, netnums)` pairs the first subnet index with the first AZ slot, the second with the second, and so on.
- `fail()` prints a useful error and exits with a non-zero status. CI treats that as a failed check.
- The script does not use boto3, the AWS CLI or credentials. It cannot see live IPAM allocations or AWS route tables.

#### Step 7 — prove that bad plans are rejected

These tests create temporary invalid copies. They do not modify the original manifest.

~~~bash
# Test 1: make two VPCs overlap. The validator must fail.
jq '.vpcs[1].cidr = .vpcs[0].cidr' network-plan.json > /tmp/network-overlap.json
if python3 validate-network-plan.py /tmp/network-overlap.json; then
  echo "ERROR: overlapping VPCs were accepted"
  exit 1
else
  echo "PASS: overlapping VPC test was rejected"
fi

# Test 2: use a Region outside the approved architecture.
jq '.vpcs[0].region = "eu-west-1"' network-plan.json > /tmp/network-region.json
if python3 validate-network-plan.py /tmp/network-region.json; then
  echo "ERROR: unapproved Region was accepted"
  exit 1
else
  echo "PASS: unapproved Region test was rejected"
fi

# Test 3: allocate a /20 instead of the required /16.
jq '.vpcs[0].cidr = "10.0.0.0/20"' network-plan.json > /tmp/network-prefix.json
if python3 validate-network-plan.py /tmp/network-prefix.json; then
  echo "ERROR: incorrect VPC prefix was accepted"
  exit 1
else
  echo "PASS: incorrect VPC prefix test was rejected"
fi

# Test 4: give two AZs the same child subnet index.
jq '.subnet_plan.app.netnums = [1, 1, 3]' network-plan.json > /tmp/network-subnet-duplicate.json
if python3 validate-network-plan.py /tmp/network-subnet-duplicate.json; then
  echo "ERROR: duplicate subnet indexes were accepted"
  exit 1
else
  echo "PASS: duplicate subnet index test was rejected"
fi
~~~

Each invalid test should print its `PASS: ... was rejected` line. If the validator unexpectedly accepts an invalid file, the wrapper exits non-zero and the preflight must not be considered complete.

#### What this exercise still cannot prove

- The live IPAM pool exists, has the expected locale, has free capacity or permits the intended account to allocate.
- Every account, sandbox, partner and on-premises CIDR is present in the manifest.
- The selected AZ IDs are available and consistent with the account's network design.
- AWS has created the subnets with the expected route tables, NACLs, endpoints and security groups.
- TGW routes, Network Firewall endpoints and return paths are correct.
- The chosen EKS node/pod density fits after AWS-reserved addresses, ENI limits, prefix delegation, rollout surge and AZ failure are accounted for.

Before a real rollout, generate the manifest from the approved IPAM inventory, reconcile it against every account/Region, run the same static checks in CI, then add controlled non-production AWS integration tests such as IPAM allocation checks and Reachability Analyzer. This repository's no-deploy workflow stops before those mutations.

### 19.16 Increment 2 completion gate

- IPAM hierarchy, delegated administration, regional pools and allocation permissions approved.
- CIDR manifest includes all workload/sandbox VPCs and passes overlap tests.
- Subnets derive from actual IPAM-assigned CIDRs.
- Three-AZ sizing validated against EKS node/pod scale.
- ADR-NET-001 resolves shared-services connectivity.
- TGW ownership, explicit association and propagation tested.
- Prod/non-prod isolation passes in both directions.
- Payment egress is symmetric, AZ-resilient and default-deny.
- Resolver/DNS Firewall and forwarding tested.
- Flow Logs central delivery, encryption, retention and query access tested.
- DR routes and failover/failback rehearsed.
- Static validation runs without AWS credentials; future plan/apply is separately approved.

**Status:** network implementation contract, Terraform patterns and acceptance criteria documented. No IPAM pools, VPCs, subnets, TGWs, RAM shares, firewalls, Resolver endpoints, routes or Flow Logs have been deployed or changed.

### 19.17 Primary references

- [AWS VPC IPAM overview](https://docs.aws.amazon.com/vpc/latest/ipam/what-it-is-ipam.html)
- [Terraform AWS provider — VPC with IPAM](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc)
- [AWS Transit Gateway association and propagation](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html)
- [AWS Prescriptive Guidance — centralized TGW inspection](https://docs.aws.amazon.com/prescriptive-guidance/latest/robust-network-design-control-tower/transit-gateway.html)
- [AWS Network Firewall — asymmetric routing](https://docs.aws.amazon.com/network-firewall/latest/developerguide/asymmetric-routing.html)
- [Route 53 Resolver DNS Firewall](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall-vpc-protections.html)
- [Terraform AWS provider — VPC Flow Logs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/flow_log)
- [AWS RAM resource sharing](https://docs.aws.amazon.com/ram/latest/userguide/working-with-sharing.html)


---

## 20. EKS foundation — cluster fleet, identity, compute and operations

### Beginner walkthrough — understand what Kubernetes is managing on AWS

#### Start with the layers

Kubernetes is the system that schedules and manages containers. Amazon EKS operates the Kubernetes control plane for you; Meridian still owns cluster configuration, worker compute, networking, identity, add-ons, workload policies and upgrades.

- **Cluster/control plane:** Kubernetes API and controllers that store desired state and make scheduling decisions.
- **Node:** a VM (EC2 instance) that runs pods. In this design Karpenter provisions nodes from approved capacity definitions.
- **Pod:** the smallest schedulable Kubernetes unit, usually one application container plus tightly coupled sidecars.
- **Deployment:** declares the desired number and version of stateless application pods.
- **Service:** stable in-cluster network identity for a changing set of pods.
- **Namespace:** logical grouping, not a hard security boundary by itself.
- **Add-on/controller:** software extending cluster capabilities, such as VPC CNI, CoreDNS, EBS CSI, AWS Load Balancer Controller and Karpenter.

EKS does not automatically make workloads secure or highly available. The platform team must define access, network policies, pod security, capacity, observability and recovery.

#### Why Meridian has nine production clusters

The production fleet separates non-production and production management planes, non-production stages, performance testing, production applications and production payments across two Regions. This is an intentional blast-radius and operational boundary. It contains two management clusters plus seven workload clusters. The practical lab substitutes one small `platform-hub` for the two production management clusters; it is not the production topology.

Each cluster needs an inventory record: account, Region, environment, purpose, Kubernetes version, endpoint mode, encryption key, subnet IDs, node pools, add-ons, identity owners, upgrade window, backup/recovery expectation and cost owner.

#### Trace a workload from Git to a running pod

A developer merges application code. CI builds and scans an image, signs it and publishes it to ECR. A reviewed GitOps change updates the desired image digest. Argo CD compares Git's desired state with the cluster's observed state and applies the approved manifests. The Kubernetes scheduler places pods on nodes with sufficient CPU, memory, architecture and topology. Karpenter observes unschedulable pods and provisions a matching node. Readiness probes determine when the pod can receive traffic.

This distinction matters: **Argo CD changes Kubernetes desired state; Karpenter supplies compute; neither builds or approves the application artifact.**

#### Workload identity: two identities, two purposes

A Kubernetes service account identifies a workload inside the cluster. AWS IAM authorizes calls to AWS APIs. EKS Pod Identity associates the Kubernetes identity with an IAM role under tightly scoped trust conditions. The Pod Identity Agent and supported AWS SDK credential provider path are required. Do not confuse this with the Kubernetes API bearer token used by a pod to call Kubernetes itself. Disable automatic Kubernetes token mounting for workloads that do not need Kubernetes API access, but verify the Pod Identity credential path separately.

#### Capacity is a scheduling problem, not only an EC2 count

Kubernetes schedules based on pod resource requests, not observed average CPU alone. A cluster can have spare CPU and still fail to schedule a pod because memory, architecture, taints, topology spread, pod density, IP addresses or a PVC constraint is unavailable. Model requests and limits for every service, then test the fleet against normal and event peak envelopes. The blueprint's ~550 normal peak and up to 1,600 event peak pods are planning constraints, not proof that the selected node shapes can fit them.

#### Build order and failure cases

1. Finalize cluster inventory, account/Region ownership and version policy.
2. Define VPC/subnet dependencies and private API endpoint access.
3. Define encryption, EKS access entries and administrative roles.
4. Install required managed add-ons in dependency order.
5. Configure workload identity and prove least privilege.
6. Configure Karpenter NodePools/EC2NodeClasses and disruption budgets.
7. Add namespace, quota, admission, network and pod-security controls.
8. Onboard workloads through GitOps only after platform health checks pass.

Typical failures include pods stuck Pending (requests/taints/architecture/IP capacity), AccessDenied from a bad Pod Identity trust or permission policy, image pull failures (ECR/network/role), DNS failures (CoreDNS/VPC resolver), and nodes that never join (bootstrap, security group, endpoint or IAM issue). Troubleshooting must start from the symptom and inspect pod events, scheduler messages, node conditions, controller logs and AWS identity/network dependencies—never blindly increase node count.

#### No-deploy exercise and evidence

Render and schema-validate the manifests against the pinned Kubernetes and CRD versions. Unit-test NodePool constraints and Pod Identity trust conditions. Create negative tests proving an unapproved service account cannot assume the role and a payments namespace cannot use an apps-only role. These checks validate configuration logic, not an actual EKS control plane, scheduler or AWS credential exchange. A production gate requires a disposable non-production cluster test and measured load/upgrade exercises.

### Execution sequence

1. Confirm the nine-cluster production fleet, account placement and owners in [20.1](#201-cluster-fleet-and-ownership).
2. Pin supported Kubernetes and add-on versions in [20.2](#202-version-and-release-policy).
3. Configure the private control plane, encryption and access entries in [20.3](#203-cluster-control-plane--private-api-encryption-and-access-entries).
4. Add and pin core EKS add-ons in [20.4](#204-eks-add-ons-and-vpc-cni).
5. Establish least-privilege workload identity with Pod Identity in [20.5](#205-workload-identity--eks-pod-identity).
6. Configure Karpenter roles, queue, NodePools, NodeClasses and disruption policy in [20.6](#206-karpenter-architecture-and-bootstrap).
7. Prove capacity headroom and scheduling constraints in [20.7](#207-capacity-headroom-and-scheduling).
8. Bootstrap platform add-ons, then enforce namespace/workload isolation in [20.8](#208-platform-add-ons--bootstrap-and-gitops-ownership) and [20.9](#209-namespace-and-workload-isolation).
9. Define upgrade, troubleshooting and static acceptance procedures in [20.10](#2010-cluster-upgrades-and-lifecycle), [20.11](#2011-operations-and-troubleshooting) and [20.12](#2012-no-deploy-validation-and-acceptance-criteria).
10. Stop at the [increment 3 completion gate](#2013-increment-3-completion-gate).


**Scope:** document the nine-cluster production EKS target, with a separate one-hub practical-lab variant. This section documents the cluster baseline and representative Terraform/Kubernetes configuration. It is not a request to create clusters. No AWS resources or Kubernetes objects are deployed.

### 20.1 Cluster fleet and ownership

| Cluster | Account | Region | Purpose | Capacity intent |
|---|---|---|---|---|
| mgmt-nonprod | shared-services | TBD before provisioning | Non-production Argo CD management for dev, staging and perf | Size after controller-load and recovery testing |
| mgmt-prod | shared-services | TBD before provisioning | Production Argo CD management for all four production workload clusters | Size after controller-load and recovery testing |
| dev | dev | us-east-1 | Developer integration | Elastic, cost-controlled |
| staging | staging | us-east-1 | Release rehearsal and production-like validation | Production-compatible, smaller |
| perf | perf | us-east-1 | Load, soak and capacity tests | Dedicated, scheduled |
| prod-apps-use1 | prod-apps | us-east-1 | Non-payment production services | ~70 steady nodes, up to ~170 event envelope |
| prod-apps-usw2 | prod-apps | us-west-2 | Warm standby for non-payment services | ~20 nodes |
| prod-pay-use1 | prod-payments | us-east-1 | Payment, wallet and refund services | ~12 nodes |
| prod-pay-usw2 | prod-payments | us-west-2 | Payment DR | ~6 nodes |

The nine-cluster production count and workload-node estimates are planning inputs, not measured capacity. The two management-cluster Regions and node capacities are intentionally unresolved until approved. Standardize cluster suffixes in the machine-readable inventory before generating resources. Validate workload nodes with requests, pod density, load tests and actual instance limits; size management nodes against Argo CD reconciliation, repository volume, API rate limits and recovery requirements.

**Ownership boundaries**

- Terraform layer 20-eks owns the EKS control plane, cluster security group, KMS encryption, access entries, managed system node group, EKS add-ons, Pod Identity associations and Karpenter bootstrap dependencies.
- Karpenter owns EC2 capacity for its NodePools; it does not own the EKS control plane or system node group.
- Argo CD owns Kubernetes add-ons and workloads after bootstrap handoff. Terraform must not continuously fight Argo CD for the same Kubernetes objects.
- Application squads own Deployments, Services, HPAs, PDBs and service-specific Pod Identity permissions within their namespaces.
- Platform SRE owns cluster-wide policy, admission, CNI, node provisioning and cluster lifecycle.
- Payments has separate account, cluster, IAM roles, KMS keys, ECR access policy and network boundary. No cross-cluster admin shortcut.

### 20.2 Version and release policy

The PDF's example uses Kubernetes 1.34. That is not a safe hard-coded production version for a new deployment on 18 December 2026: AWS currently lists 1.34 in extended support, with standard support ending 2 December 2026. Select a currently supported standard-support version after checking the live EKS version calendar, add-on compatibility and Karpenter support. At this documentation pass, AWS lists 1.35, 1.36 and 1.37 in standard support; use 1.36 as a conservative initial candidate only if all required add-ons and controllers certify it. Re-check this decision at implementation time.

Rules:
- One Kubernetes minor version per fleet release train, with staging/perf soak before production.
- Pin exact EKS module, AWS provider, Kubernetes add-on, Karpenter chart, Karpenter CRDs and controller image versions.
- Do not use most_recent=true for production add-ons; resolve versions from the EKS add-on compatibility API and commit the exact version.
- Never skip Kubernetes minor versions during normal upgrades.
- Upgrade control plane, add-ons, Karpenter controller/CRDs and worker AMIs in a tested sequence; validate deprecated APIs and admission webhooks first.
- Track standard-support and extended-support dates; do not silently pay extended-support pricing.
- Keep a machine-readable compatibility matrix in the release PR: Kubernetes version, EKS platform version, VPC CNI, CoreDNS, kube-proxy, Pod Identity Agent, EBS CSI, Karpenter, AWS Load Balancer Controller and policy/observability agents.

### 20.3 Cluster control plane — private API, encryption and access entries

The Kubernetes API endpoint is private-only. Humans, GitHub Actions deployment roles and Argo CD reach it through the approved network path (VPN/Direct Connect/TGW or approved management-cluster connectivity). Do not enable a public endpoint as a convenience for a laptop or hosted CI runner.

Private endpoint prerequisites:
- VPC DNS support and hostnames enabled.
- Private routing from approved operator and platform networks.
- Cluster security group rules allow the Kubernetes API only from approved operator/platform security groups and node paths.
- Private DNS resolution and endpoint connectivity tested from every authorized source.
- Required AWS service endpoints exist for a no-Internet cluster (ECR API/DKR, S3, STS where used, EKS Auth for Pod Identity, EC2, SSM, CloudWatch Logs, KMS and additional controller dependencies).
- Do not confuse the EKS Kubernetes API endpoint with an AWS PrivateLink interface endpoint.

Use EKS API authentication only (authentication_mode = API), not the legacy aws-auth ConfigMap. Disable automatic creator-admin permissions; explicitly define every access entry in code. This is an intentional one-way design choice because an EKS cluster cannot switch back to a mode that removes the EKS API access-entry capability.

Representative cluster module excerpt. It uses the community EKS module and pins a specific module release; provider and module versions must be upgraded only through a reviewed compatibility PR.

~~~hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "21.29.0"

  name               = var.cluster_name
  kubernetes_version = var.kubernetes_version

  vpc_id     = var.vpc_id
  subnet_ids = var.app_subnet_ids

  endpoint_public_access  = false
  endpoint_private_access = true

  enabled_log_types = ["api", "audit", "authenticator"]

  encryption_config = {
    resources        = ["secrets"]
    provider_key_arn = var.eks_secrets_kms_key_arn
  }

  authentication_mode                      = "API"
  enable_cluster_creator_admin_permissions = false

  access_entries = {
    sre_platform = {
      principal_arn = var.sre_platform_role_arn
      policy_associations = {
        cluster_admin = {
          policy_arn = "arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy"
          access_scope = { type = "cluster" }
        }
      }
    }

    developers = {
      principal_arn = var.developer_role_arn
      policy_associations = {
        view = {
          policy_arn = "arn:aws:eks::aws:cluster-access-policy/AmazonEKSViewPolicy"
          access_scope = {
            type       = "namespace"
            namespaces = ["team-*"]
          }
        }
      }
    }
  }

  eks_managed_node_groups = {
    system = {
      name           = "system"
      instance_types = ["m7g.large"]
      ami_type       = "BOTTLEROCKET_ARM_64"
      min_size       = 3
      max_size       = 4
      desired_size   = 3

      labels = { "meridian.io/node-role" = "system" }
      taints = {
        critical = {
          key    = "CriticalAddonsOnly"
          value  = "true"
          effect = "NO_SCHEDULE"
        }
      }
    }
  }

  tags = {
    Environment = var.environment
    ManagedBy   = "terraform"
    Platform    = "meridian"
  }
}
~~~

The module interface and provider schema must be checked against the exact lockfile before implementation. Validate the module's encryption input name, add-on input types and access-entry policy schema; do not copy a module example into a different major release.

**Access design**

| Principal | Access | Scope |
|---|---|---|
| SRE production role | Cluster admin for approved operational group | JIT, time-bound, audited |
| Developer role | View | Team namespaces only |
| CI plan role | AWS read/describe only | No Kubernetes write |
| CI deploy role | Deploy approved GitOps change | Environment/namespace-scoped |
| Argo CD hub role | Assume spoke argocd-deployer role | Only target cluster and project |
| Karpenter controller | EC2 capacity discovery/launch and interruption reads | Dedicated controller role |
| Break-glass role | Emergency cluster administration | Separate approval, alert and session recording |

The example's SRE cluster-admin association is a platform role, not a standing human permission set. Human access should be just-in-time and least-privilege. Developer access is view-only and namespace-scoped; do not grant developers cluster-admin. Use custom Kubernetes RBAC groups when AWS-managed access policies are too broad.

### 20.3.1 Build one EKS cluster in dependency order

The Terraform module in 20.3 describes the shape of a cluster. This subsection explains how the pieces depend on one another. Use `prod-apps-use1` as the example target, but do not create it: the same pattern is reviewed separately for every cluster in the fleet. The account, Region, VPC, subnets, KMS key and IAM roles must come from approved earlier implementation increments—not from values guessed while writing the cluster stack.

#### Before Terraform is allowed to manage the cluster

The cluster stack has prerequisites in other parts of the platform. Treat each as a separately reviewed contract.

| Dependency | What must already exist | Evidence to collect |
|---|---|---|
| Account baseline | Correct AWS account, OU, guardrails, execution role, CloudTrail/Config and required service quotas | Account ID/OU/owner record; baseline readiness report |
| Region | Region enabled and approved for this workload | Approved Region inventory |
| Network | VPC, private subnets in three AZs, route tables, DNS support, cluster/node security-group design and required VPC endpoints | CIDR/subnet map; route and endpoint review; free-IP capacity |
| Encryption | Customer-managed KMS key for Kubernetes secret encryption, with key policy and rotation/ownership approved | Key ARN, policy review and key-owner record |
| IAM | EKS cluster role, managed-node role and narrowly scoped operator/automation roles | Trust-policy review and IAM Access Analyzer findings |
| State | Remote Terraform backend, encryption, locking and isolated state key for this cluster | Backend initialization evidence and state-access negative test |
| Version matrix | Supported Kubernetes version and compatible add-on/controller versions | Reviewed compatibility matrix from 20.2 |

Do not proceed if a prerequisite is merely described in a ticket but has no owner, approved identifier and validation evidence. For example, a private subnet with no route to the required AWS service endpoints can produce a cluster that exists but cannot bootstrap its nodes or controllers.

#### The dependency sequence

The following order separates AWS infrastructure from Kubernetes objects. This matters because Terraform cannot reliably configure a Kubernetes provider against a cluster that has not yet been created and made reachable.

| Order | Layer | Creates or configures | Must be true before the next layer |
|---:|---|---|---|
| 1 | Account and network inputs | Reads approved account, VPC, private subnet, security-group and endpoint IDs | IDs belong to the intended account and Region; all three AZs are represented |
| 2 | Encryption and IAM | KMS key reference, EKS cluster role, node role and policy attachments | Trust principals and permissions pass review; no broad administrator policy |
| 3 | EKS control plane | Cluster, private API endpoint, control-plane logging, secret encryption and access-entry authentication | Cluster reaches ACTIVE; private DNS/API path works from approved operator network |
| 4 | Initial compute | Small managed system node group on private subnets | Nodes join and become Ready; system capacity is not starved by application workloads |
| 5 | Core managed add-ons | VPC CNI, CoreDNS, kube-proxy, EBS CSI and Pod Identity Agent at compatible pinned versions | Add-ons report ACTIVE/healthy; DNS and pod networking tests pass |
| 6 | Cluster access | Explicit access entries and namespace-scoped Kubernetes RBAC | Approved SRE/operator access succeeds; unapproved role access is denied |
| 7 | Capacity automation | Karpenter controller role, interruption queue, NodeClass and NodePool | Controller is healthy; test workload schedules only onto approved capacity |
| 8 | Platform controls | Admission, policy engine, observability agents, secrets integration and GitOps bootstrap | Policies enforce; telemetry arrives; ownership transfers cleanly to Argo CD |
| 9 | Workload onboarding | Namespaces, quotas, network policies and service Applications | Workload-specific readiness, security and rollback gates pass |

**Important:** this is the logical dependency order, not a claim that every item belongs in one Terraform state. Keep foundational network, IAM, cluster and Kubernetes add-on ownership in separate state boundaries where that reduces blast radius and prevents provider bootstrap cycles. The repository's exact module/state layout must be reviewed before implementation.

#### Step 1 — establish the cluster input contract

Create an environment-specific input record from approved inventory. Do not place credentials or secret values in this file.

Illustrative input file: `infra-live/prod-apps/us-east-1/20-eks/cluster.auto.tfvars`

```hcl
cluster_name             = "prod-apps-use1"
environment              = "prod"
aws_region               = "us-east-1"
kubernetes_version       = "REPLACE_WITH_APPROVED_SUPPORTED_VERSION"
vpc_id                   = "vpc-REPLACE_WITH_APPROVED_ID"
app_subnet_ids           = [
  "subnet-REPLACE_AZ_A",
  "subnet-REPLACE_AZ_B",
  "subnet-REPLACE_AZ_C"
]
eks_secrets_kms_key_arn  = "arn:aws:kms:us-east-1:123456789012:key/REPLACE"
sre_platform_role_arn    = "arn:aws:iam::123456789012:role/meridian-prod-sre"
developer_role_arn       = "arn:aws:iam::123456789012:role/meridian-prod-readonly"
```

The values above are deliberately placeholders. The subnet IDs must resolve to private subnets in three distinct Availability Zones in the `prod-apps` account. Do not commit a real account identifier or environment secret into a public repository. In a private implementation repository, source non-secret identifiers from the approved inventory/state outputs and validate them before planning.

A useful preflight checklist is:

- [ ] The AWS caller identity is the intended Terraform execution role in the intended account.
- [ ] The selected Region is `us-east-1` for this cluster.
- [ ] The VPC ID belongs to that account and Region.
- [ ] Exactly the approved private subnet set is supplied and spans three AZs.
- [ ] The KMS key is enabled and its key policy permits the EKS service path and approved administrators.
- [ ] The cluster role trust policy trusts the EKS service, not human users or application pods.
- [ ] The node role has only the permissions required for worker-node operation and approved add-ons.
- [ ] The remote state key is unique to this cluster and access is limited to its owning pipeline/team.

#### Step 2 — create the cluster control plane, then wait for readiness

Use the EKS module pattern in 20.3 with the reviewed module/provider lockfile. Keep the cluster endpoint private. Enable the required control-plane logs and envelope encryption for Kubernetes Secrets. The cluster's AWS IAM role is assumed by the EKS service; it is not the role that application pods use to call AWS APIs.

A successful Terraform plan is not proof that the control plane is reachable. The post-creation acceptance checks for a real non-production integration run would include:

```bash
aws sts get-caller-identity

aws eks describe-cluster \
  --name prod-apps-use1 \
  --region us-east-1 \
  --query 'cluster.{status:status,version:version,endpoint:endpoint,logging:logging.clusterLogging}'

aws eks list-access-entries \
  --cluster-name prod-apps-use1 \
  --region us-east-1
```

Expected observations: the caller is the approved role/account; cluster status is `ACTIVE`; the version matches the approved matrix; the endpoint is private-only; required log types are enabled; and access entries contain only approved principals. These are commands for a separately approved integration environment, not commands to run against production as part of this no-deploy exercise.

If the cluster is ACTIVE but the API cannot be reached, investigate private DNS resolution, VPN/Direct Connect/TGW routes, security-group rules and the operator's source network. Do not temporarily enable public endpoint access to bypass the problem.

#### Step 3 — bring up only the initial system capacity

The EKS control plane is managed by AWS; it does not itself provide worker capacity for CoreDNS, networking agents or controllers. The initial managed system node group supplies a small, stable foundation. Keep it separate from Karpenter-managed application capacity.

The example in 20.3 uses three system nodes as a starting pattern, not a final sizing result. Confirm the chosen architecture is supported by every required add-on and controller. The example uses ARM-based Bottlerocket; do not mix ARM nodes with x86-only images or unverified DaemonSets. If an application requires another architecture, declare that requirement in its scheduling constraints and provide a compatible NodePool.

In a real integration test, verify:
- The managed node group reaches ACTIVE and instances register with the expected labels.
- Nodes are Ready and distributed across the intended AZs.
- Core system pods have sufficient requests and are not blocked by the system-node taint.
- Node security groups permit only the documented control-plane, DNS and service paths.
- The private subnets have enough IP headroom for nodes, pods and load-balancer targets.

A node group that is ACTIVE while nodes remain NotReady is not a successful cluster bootstrap. Inspect node events, kubelet/bootstrap logs, subnet IP availability, security-group paths, IAM permissions and API endpoint reachability.

#### Step 4 — install core add-ons in a controlled order

Use the add-on compatibility matrix from 20.2 and the detailed configuration in 20.4. Pin versions; never let a production plan silently select the newest add-on release. Confirm the VPC CNI configuration before increasing pod density or enabling network policy.

The initial acceptance order is:
1. VPC CNI is healthy and pods receive routable addresses from the intended subnet design.
2. CoreDNS is healthy and pods can resolve approved internal names.
3. kube-proxy is healthy and Service networking works.
4. EBS CSI is healthy and a disposable test PVC can bind in an approved test cluster.
5. Pod Identity Agent is healthy and a dedicated test workload can obtain only its intended role credentials.

Do not test credential access by printing credentials into logs or terminal transcripts. Test authorization by calling a harmless, explicitly permitted API operation and a second operation that must be denied; retain only the API result and CloudTrail evidence, never the secret credential material.

#### Step 5 — prove human and automation access boundaries

Create access entries only for named roles in the approved access matrix. EKS authentication answers who may authenticate; Kubernetes RBAC and EKS access policies determine what that principal may do. Avoid a single shared administrator role for developers, CI, Argo CD and Karpenter.

Required negative tests include:
- A developer role cannot list Secrets or create workloads in another squad's namespace.
- A CI plan role cannot mutate Kubernetes resources.
- A GitOps deployment role cannot administer cluster-scoped resources unless a specific reviewed platform Application requires it.
- A payments principal cannot access the non-payment cluster, and an apps principal cannot administer payments.
- A removed/expired access entry no longer grants cluster access after the approved revocation process completes.

Record the expected denial as a successful security test. Do not “fix” a denied test by broadening the role until it passes.

#### Step 6 — hand off to Karpenter and GitOps without split ownership

Keep the initial system node group available for critical system pods. Karpenter's controller needs its own Pod Identity or approved IAM role, interruption handling and narrowly scoped EC2 launch permissions. Its NodePools/EC2NodeClasses must constrain instance families, architectures, capacity types, subnets, security groups, AMIs, labels and taints to the approved fleet design.

After Karpenter and the core add-ons are healthy, bootstrap Argo CD using the controlled management-cluster process in Section 21. Define a clear ownership handoff:
- Terraform owns AWS resources and the bootstrap boundary.
- Argo CD owns Kubernetes add-ons and workload manifests after handoff.
- Karpenter owns the EC2 capacity it provisions through its NodePools.
- Application teams own service-level resources within approved namespace boundaries.

Never have Terraform and Argo CD continuously reconcile the same Kubernetes object. That creates competing controllers and unpredictable drift correction.

#### Step 7 — produce a cluster acceptance record

For each of the nine production clusters, retain a review record with these fields:

| Evidence | Required result |
|---|---|
| Identity | Account, Region, cluster ARN and execution-role identity match inventory |
| Network | Private API reachable only from approved paths; subnet/AZ and endpoint checks pass |
| Encryption/logging | Secret encryption key and required control-plane logs are configured |
| Access | Approved roles work at intended scope; negative access tests are denied |
| Nodes | System nodes Ready across intended AZs; architecture and taints match design |
| Add-ons | Pinned versions and health status match the compatibility matrix |
| Pod networking/DNS | Disposable test pod obtains expected network identity and resolves approved names |
| Workload identity | Allowed API call succeeds; disallowed API call is denied |
| Capacity | Karpenter provisions only approved capacity; interruption/disruption behavior is tested |
| Operations | Dashboards, alerts, upgrade owner, recovery owner and support runbook are recorded |

For `mgmt-nonprod` and `mgmt-prod`, add Argo controller reconciliation load, repository availability, spoke connectivity, backup/restore and management-cluster recovery evidence. Do not assume the workload-cluster acceptance record is sufficient for a management hub.

#### No-deploy validation for this repository

The following checks are safe static/documentation checks when run in a local copy with the required tools installed. They do not contact AWS or create resources:

```bash
terraform fmt -check -recursive
terraform -chdir=infra-live/prod-apps/us-east-1/20-eks init -backend=false
terraform -chdir=infra-live/prod-apps/us-east-1/20-eks validate
```

The directory above is a proposed future implementation-repository path, not a directory currently present in this documentation repository. Therefore these commands cannot be reported as passing here. When the actual Terraform files exist, initialize against a mocked/local validation configuration or the approved remote backend as appropriate; never use `-backend=false` as evidence that remote state, locking or IAM access works.

For the current documentation-only PR, validate the code fences, heading order, links and consistency with the nine-cluster inventory. A future implementation repository must additionally run provider/module schema checks, policy tests, plan review and non-production integration tests. Production apply remains outside this guide's scope.

### 20.4 EKS add-ons and VPC CNI

Install core managed add-ons before compute. Pin exact add-on versions in the environment's compatibility manifest.

| Add-on | Responsibility | Important configuration |
|---|---|---|
| VPC CNI | Pod IP allocation, ENI management and network policy | Prefix delegation; network policy enabled; dedicated CNI IAM role |
| CoreDNS | Cluster DNS | At least two replicas; topology spread; capacity sized with cluster |
| kube-proxy | Kubernetes Service dataplane | Compatible with control-plane version |
| EKS Pod Identity Agent | Delivers workload IAM credentials | Installed before workloads requiring Pod Identity |
| EBS CSI | Persistent block volumes | Dedicated controller Pod Identity role; encrypted StorageClasses |
| Metrics Server | Resource metrics for HPA | Availability and API aggregation health |

Representative add-on map; exact versions are injected from the approved compatibility manifest:

~~~hcl
addons = {
  vpc-cni = {
    addon_version            = var.addon_versions.vpc_cni
    before_compute           = true
    most_recent              = false
    service_account_role_arn = var.vpc_cni_role_arn
    configuration_values = jsonencode({
      enableNetworkPolicy = "true"
      env = {
        ENABLE_PREFIX_DELEGATION = "true"
        WARM_PREFIX_TARGET       = "1"
      }
    })
  }

  coredns = {
    addon_version  = var.addon_versions.coredns
    before_compute = true
    most_recent    = false
  }

  kube-proxy = {
    addon_version  = var.addon_versions.kube_proxy
    before_compute = true
    most_recent    = false
  }

  eks-pod-identity-agent = {
    addon_version  = var.addon_versions.pod_identity_agent
    before_compute = true
    most_recent    = false
  }

  aws-ebs-csi-driver = {
    addon_version            = var.addon_versions.ebs_csi
    most_recent              = false
    service_account_role_arn = var.ebs_csi_role_arn
  }

  metrics-server = {
    addon_version = var.addon_versions.metrics_server
    most_recent   = false
  }
}
~~~

Do not attach VPC CNI permissions to the general node role. The CNI has its own IAM role. Prefix delegation increases pod IP capacity on supported Nitro instances, but subnet capacity is still finite: monitor free IPs, warm-prefix allocation, per-instance ENI limits and AZ imbalance. Validate the /19 app subnet plan from Section 19 against real pod requests and rollout surge; the CIDR alone does not guarantee sufficient pod density.

### 20.5 Workload identity — EKS Pod Identity

Use one IAM role per service account/workload, not one broad role per namespace or cluster. EKS Pod Identity is the default for supported workloads. It maps a cluster/namespace/service-account tuple to an IAM role through an EKS API association; the service account does not need an IAM role annotation.

Trust policy pattern:

~~~hcl
data "aws_iam_policy_document" "orders_pod_trust" {
  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRole", "sts:TagSession"]

    principals {
      type        = "Service"
      identifiers = ["pods.eks.amazonaws.com"]
    }

    condition {
      test     = "StringEquals"
      variable = "aws:RequestTag/eks-cluster-arn"
      values   = [var.eks_cluster_arn]
    }

    condition {
      test     = "StringEquals"
      variable = "aws:RequestTag/kubernetes-namespace"
      values   = ["orders"]
    }

    condition {
      test     = "StringEquals"
      variable = "aws:RequestTag/kubernetes-service-account"
      values   = ["orders"]
    }
  }
}

resource "aws_iam_role" "orders" {
  name               = "orders-\${var.environment}-\${var.aws_region}"
  assume_role_policy = data.aws_iam_policy_document.orders_pod_trust.json
}

resource "aws_iam_role_policy" "orders_data_access" {
  name   = "orders-specific-data-access"
  role   = aws_iam_role.orders.id
  policy = data.aws_iam_policy_document.orders_data_access.json
}

resource "aws_eks_pod_identity_association" "orders" {
  cluster_name    = var.cluster_name
  namespace       = "orders"
  service_account = "orders"
  role_arn        = aws_iam_role.orders.arn
}
~~~

Kubernetes service account:

~~~yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: orders
  namespace: orders
automountServiceAccountToken: false
~~~

Pod template:

~~~yaml
spec:
  serviceAccountName: orders
  containers:
    - name: orders
      image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/orders@sha256:REPLACE_WITH_DIGEST
~~~

The role policy grants only exact resource actions needed by that service. Do not put AWS credentials in Secrets, ConfigMaps, environment variables or images. Restrict node IMDS access so pods cannot fall back to the node instance profile. Ensure SDK versions support the Pod Identity credential provider. In isolated private clusters, provide the EKS Auth VPC endpoint (com.amazonaws.<region>.eks-auth) and other required AWS endpoints.

For cross-account access, the workload role may assume a narrowly scoped target role in the data or shared-services account. The target role trust policy names the source role, and the source role has sts:AssumeRole for that exact target. Avoid wildcard account or role trust.

### 20.6 Karpenter architecture and bootstrap

Karpenter is responsible for elastic workload capacity. It runs on the small managed system node group because it cannot provision the nodes on which it must itself start. The system group is on-demand and must survive Karpenter replacement, Spot interruption and NodePool scale-to-zero.

**Capacity pools from the blueprint**

| NodePool | Workloads | Capacity | Instance policy |
|---|---|---|---|
| critical | Tier 0 checkout, order, inventory, auth | On-demand only | Graviton m/c families; dedicated labels/taints |
| general | Tier 1–3 stateless services | Spot first, on-demand fallback | m/c/r families; ARM and x86 fallback |
| batch | Reports, cron, ML feature jobs | Spot only | Broad family/size flexibility; workload-specific tolerations |

The critical pool is not a generic escape hatch. Tier 0 pods explicitly tolerate its taint and select its label. General workloads must not tolerate the critical taint.

**Karpenter controller prerequisites**
- Dedicated controller IAM role with documented Karpenter permissions, trust scoped to the controller's Pod Identity association.
- Controller runs only on the managed system node group.
- SQS interruption queue plus EventBridge rules for Spot interruption, scheduled changes and instance state events.
- Controller configured with the exact queue name.
- EC2NodeClass subnet and security-group selectors match only the intended cluster VPC.
- Node IAM role is separate from controller IAM role; nodes receive only node/bootstrap/ECR pull permissions.
- AMI, chart, CRDs and controller versions are pinned and upgraded together.
- Capacity limits cap runaway provisioning; EC2 quotas and subnet free IPs are checked before a flash-sale event.
- Karpenter controller has topology spread and sufficient replicas for the cluster's availability target; all replicas remain on stable system capacity.

**EC2NodeClass — production template**

This is a rendered manifest contract. The release pipeline supplies the approved Bottlerocket AMI ID/version and role name; REPLACE values are not valid production values.

~~~yaml
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: bottlerocket
spec:
  # Pin the approved EKS-optimized Bottlerocket release. Alias selection
  # resolves an architecture-compatible AMI for the selected instance type.
  amiSelectorTerms:
    - alias: bottlerocket@REPLACE_WITH_PINNED_RELEASE_VERSION
  role: KarpenterNodeRole-prod-apps-use1
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: prod-apps-use1
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: prod-apps-use1
  blockDeviceMappings:
    - deviceName: /dev/xvdb
      ebs:
        volumeSize: 60Gi
        volumeType: gp3
        encrypted: true
        deleteOnTermination: true
  metadataOptions:
    httpTokens: required
    httpPutResponseHopLimit: 1
~~~

Use an approved AMI ID or exact version, not latest, in production. Stage the new AMI in non-production, run node conformance and workload soak tests, then promote the same AMI ID through production. Confirm Bottlerocket device mapping against the selected AMI before rollout. IMDSv2 is mandatory; hop limit 1 reduces pod access to node credentials but must be validated with the CNI and host-networked agents.

**NodePool — critical on-demand**

~~~yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: critical
spec:
  template:
    metadata:
      labels:
        workload-tier: critical
    spec:
      taints:
        - key: workload-tier
          value: critical
          effect: NoSchedule
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: bottlerocket
      requirements:
        - key: kubernetes.io/arch
          operator: In
          values: ["arm64"]
        - key: kubernetes.io/os
          operator: In
          values: ["linux"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["m", "c"]
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["6"]
      expireAfter: 336h
      terminationGracePeriod: 30m
  limits:
    cpu: "320"
    memory: 1280Gi
  disruption:
    consolidationPolicy: WhenEmpty
    budgets:
      - nodes: "1"
~~~

**NodePool — general Spot-first with on-demand fallback**

~~~yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
spec:
  template:
    metadata:
      labels:
        workload-tier: general
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: bottlerocket
      requirements:
        - key: kubernetes.io/arch
          operator: In
          values: ["arm64", "amd64"]
        - key: kubernetes.io/os
          operator: In
          values: ["linux"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["m", "c", "r"]
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["6"]
        - key: karpenter.k8s.aws/instance-cpu
          operator: In
          values: ["4", "8", "16"]
      expireAfter: 336h
      terminationGracePeriod: 30m
  limits:
    cpu: "1400"
    memory: 5600Gi
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 5m
    budgets:
      - nodes: "10%"
      - nodes: "0"
        schedule: "0 22 * * *"
        duration: 5h
~~~

**NodePool — batch Spot-only**

~~~yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: batch
spec:
  template:
    metadata:
      labels:
        workload-tier: batch
    spec:
      taints:
        - key: workload-tier
          value: batch
          effect: NoSchedule
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: bottlerocket
      requirements:
        - key: kubernetes.io/os
          operator: In
          values: ["linux"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["6"]
      expireAfter: 336h
      terminationGracePeriod: 30m
  limits:
    cpu: "256"
    memory: 1024Gi
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 10m
    budgets:
      - nodes: "10%"
~~~

NodePool limits above are starting guardrails, not proof of capacity. Recalculate for each cluster, especially payments and DR. Karpenter capacity limits are per NodePool and must be reconciled against EC2 service quotas, subnet IP capacity, account budgets and event peak. Avoid one unrestricted pool that can consume every instance family or all available quota.

**Spot safety contract**
- Critical checkout/payment authorization paths never depend on Spot.
- General Spot workloads have at least three replicas spread across AZs where the SLO requires it, readiness/liveness probes, graceful termination and a PDB.
- Batch jobs checkpoint progress, are idempotent and can restart; queue visibility timeout exceeds expected graceful shutdown.
- SQS/EventBridge interruption handling is installed and tested before enabling Spot.
- PDBs protect voluntary drains but do not make an application resilient to every involuntary failure. Application retry and multi-AZ replicas remain necessary.
- Test interruption and consolidation in staging/perf with real workload behavior.

### 20.7 Capacity headroom and scheduling

The blueprint proposes low-priority pause pods reserving roughly 10% spare capacity because node provisioning takes longer than an abrupt flash-sale ramp. Treat this as a measurable capacity strategy, not a default deployment.

Before enabling:
- Derive CPU/memory requests from load tests, not limits or developer estimates.
- Compute spare capacity by AZ and instance family.
- Ensure headroom pods are lower priority than all production workloads and can be preempted immediately.
- Keep enough subnet IPs and EC2 quota for current nodes and replacement surge.
- Verify the scheduler can place real pods on intended instance types.
- Alert if headroom falls below target or remains unscheduled.
- Model the extra cost and avoid running it in dev/staging by default.

The PDF's illustrative 14 pods x 4 vCPU = 56 vCPU is a large reserve. Do not copy this number into production without validating the event ramp, per-AZ failure scenario and cost model.

### 20.8 Platform add-ons — bootstrap and GitOps ownership

Terraform creates the cluster and minimal bootstrap set; Argo CD takes ownership of platform add-ons and applications after the cluster is reachable. There must be one owner per Kubernetes object.

| Add-on | Responsibility | Ownership / guardrail |
|---|---|---|
| Karpenter | Node provisioning | Helm/Argo after system nodes and IAM bootstrap exist |
| AWS Load Balancer Controller | ALB/NLB from Kubernetes resources | Dedicated Pod Identity; scoped subnet and SG discovery |
| External Secrets Operator | Secrets Manager to Kubernetes | Dedicated Pod Identity; namespace/secret allowlist |
| ExternalDNS | Route 53 records | Dedicated role; environment-specific hosted-zone IDs |
| cert-manager | Internal certificate lifecycle | Internal issuers only; public edge certs via ACM |
| Kyverno | Admission policies | Platform-owned; audit mode before enforce |
| KEDA | Queue/cron-driven scaling | Dedicated metrics/queue permissions; scale bounds |
| Argo Rollouts | Canary/blue-green | Application-owned rollout specs; ingress integration tested |
| OTel Collector / Prometheus agent / Fluent Bit | Telemetry export | Resource limits, sampling and cardinality budgets |
| NodeLocal DNSCache | DNS latency and load | DaemonSet; verify VPC DNS and CoreDNS path |

Install CRDs before controllers; controllers before custom resources; policy audit before enforcement; platform controllers before application workloads. Use Argo sync waves and health checks, but do not let Argo prune persistent data or cluster-critical resources. Keep allowEmpty=false and explicitly protect CRDs, namespaces and resources with external lifecycles.

### 20.9 Namespace and workload isolation

- Namespaces align to team/service ownership, not arbitrary technical tiers.
- Apply Pod Security Standards restricted baseline by default; document narrow exceptions.
- Enforce non-root, read-only root filesystem where compatible, seccomp RuntimeDefault, dropped Linux capabilities and no privileged containers.
- Require CPU/memory requests and limits; set LimitRanges and ResourceQuotas per namespace.
- Default-deny NetworkPolicies; explicitly allow ingress/egress required by service dependencies, DNS and telemetry.
- Require topology spread constraints for Tier 0/1 replicas across three AZs.
- Set PDBs for disruption-sensitive services; ensure minAvailable does not block cluster maintenance indefinitely.
- Use HPA for CPU/memory or custom metrics; use KEDA for queue lag/event triggers. Set min/max replicas and scale-to-zero only for workloads that tolerate cold start.
- Use immutable image digests, signed-image verification and approved ECR repositories.
- Mount secrets from Secrets Manager via External Secrets; do not commit plaintext values.
- Set automountServiceAccountToken=false for pods that do not need Kubernetes API access.
- Use separate service accounts and Pod Identity roles per workload.

### 20.10 Cluster upgrades and lifecycle

1. Update the version compatibility matrix and inspect deprecated APIs, admission webhooks, CRDs and controller release notes.
2. Upgrade dev; run API compatibility, deployment and policy tests.
3. Upgrade staging; run end-to-end release and rollback tests.
4. Upgrade perf; execute representative peak load, soak, autoscaling, PDB and interruption tests.
5. Upgrade each management hub in a controlled window; preserve Argo access and recovery path.
6. Upgrade prod-apps DR and prod-payments DR first, validate warm-standby readiness, then primary production clusters in controlled waves.
7. Update managed add-ons and Karpenter in the order required by the compatibility matrix.
8. Roll Karpenter nodes with pinned AMI and disruption budgets; ensure replacement capacity exists before voluntary termination.
9. Validate data-plane connectivity, IAM, DNS, ingress, metrics, traces and GitOps health.
10. Record evidence and hold a rollback decision point before the next cluster.

Do not upgrade both production Regions simultaneously. A Kubernetes control-plane rollback is not the normal recovery plan; AWS supports a limited rollback window for certain upgrades, but incompatible API/data changes and add-on state may not be reversible. Prefer tested forward fixes and a documented recovery/failover plan.

### 20.11 Operations and troubleshooting

| Symptom | First checks | Common failure domain |
|---|---|---|
| Pod Pending | Events, requests, affinity, taints, PDB, NodePool limits | Scheduler / capacity |
| Karpenter does not launch | Controller logs, NodePool readiness, EC2NodeClass conditions, IAM, SQS, EC2 quota | Bootstrap / IAM / quota |
| Node launches but NotReady | kubelet bootstrap, private EKS endpoint, DNS, security groups, CNI | Network / node role |
| Pod stuck ContainerCreating | VPC CNI logs, subnet free IPs, prefix allocation, ECR pull | CNI / subnet / registry |
| Pod AccessDenied | Pod Identity association, service account, trust, role policy, EKS Auth endpoint, SDK | Workload identity |
| DNS intermittent | NodeLocal DNSCache, CoreDNS, Resolver, DNS Firewall, conntrack | DNS |
| ALB target unhealthy | Controller events, target type, pod readiness, health path, SG and NetworkPolicy | Ingress / network |
| EBS volume won't mount | CSI controller identity, AZ, KMS grant, PVC events | Storage |
| Rollout stalls | Argo Rollouts analysis, metrics, PDB, readiness, target health | Delivery / application |
| Spot disruption causes outage | Replica count, topology spread, PDB, termination handling, queue | Resilience / scheduling |

Diagnostic commands (read-only):

~~~bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.lastTimestamp
kubectl get nodepools,ec2nodeclasses
kubectl describe nodepool general
kubectl describe pod -n <namespace> <pod>
kubectl logs -n karpenter deployment/karpenter --since=30m
aws eks describe-cluster --name <cluster> --region <region>
aws eks list-addons --cluster-name <cluster> --region <region>
~~~

Never paste secret values, projected tokens, kubeconfig credentials or unredacted application environment output into tickets.

### 20.12 No-deploy validation and acceptance criteria

Static checks run in CI without AWS credentials:
- Terraform fmt, validate and provider/module lockfile verification.
- Terraform plan is not run against live state in this documentation-only increment.
- Parse the production cluster inventory and assert exactly nine clusters with expected account/Region mapping; validate management-cluster Regions are explicitly approved.
- Assert prod-apps and payments are separate accounts and clusters in both Regions.
- Assert public EKS API endpoint access is disabled for every cluster.
- Assert API authentication mode is API and creator-admin permissions are disabled.
- Assert encryption configuration references the environment's dedicated EKS KMS key.
- Assert every cluster has explicit access entries and no wildcard/standing developer admin.
- Assert every cluster has pinned compatible add-on versions; no production most_recent=true.
- Assert VPC CNI has dedicated IAM role, prefix delegation and network policy enabled.
- Assert Pod Identity agent is installed before workloads; every service account role is least-privilege.
- Assert every NodePool has CPU/memory limits and disruption budgets.
- Assert critical pool is on-demand only; batch pool Spot-only; general supports approved fallback.
- Assert NodeClass selects only the cluster's subnets and security groups and requires IMDSv2.
- Assert interruption SQS/EventBridge exists before Spot is enabled.
- Assert production AMI is pinned, not latest.
- Assert every namespace has quota, default-deny network policy and required Pod Security settings.
- Assert Tier 0 services have topology spread, readiness/liveness probes and PDBs.
- Assert cluster upgrade order and rollback evidence are attached to release PR.

**Live acceptance tests required before any future production approval**
- Operator and Argo CD connectivity to the private API succeeds only from approved networks.
- Unapproved internet source cannot reach the Kubernetes API endpoint.
- Developer role cannot list secrets, mutate workloads or access other team namespaces.
- SRE JIT role receives only approved time-bound admin and is audited.
- Pod Identity returns the expected role; unrelated service account cannot assume it.
- Pod cannot retrieve the node instance profile credentials.
- Karpenter provisions critical on-demand, general Spot/on-demand and batch Spot capacity as intended.
- Simulated Spot interruption drains safely; critical services remain available.
- Node replacement works with a pinned AMI; disruption budget prevents excessive simultaneous replacement.
- VPC CNI prefix allocation survives event-scale pod churn without subnet exhaustion.
- NetworkPolicy blocks unapproved east-west traffic.
- Admission policy rejects privileged/unsigned/unapproved images.
- EBS CSI provisions and attaches encrypted volumes in supported AZs.
- Argo Rollouts canary abort and rollback behave correctly with ALB health checks.
- Cluster upgrade passes conformance, application, load, observability and DR checks.

### 20.13 Increment 3 completion gate

- Nine-cluster production inventory and account/Region mapping approved; management-cluster Regions and capacity approved.
- Supported Kubernetes minor and exact compatibility matrix committed.
- Terraform module/provider versions pinned and schema-validated.
- Private endpoint routing and access-entry authorization tested.
- KMS encryption and audit logging enabled.
- Managed system node groups stable and Karpenter runs only on them.
- Pod Identity proven for each platform controller and workload role.
- Critical/general/batch NodePools meet capacity, cost and disruption requirements.
- CNI prefix delegation, subnet headroom and network policy pass scale tests.
- Add-on ownership transfers cleanly from Terraform bootstrap to Argo CD.
- Upgrade, interruption, rollback and DR rehearsals have evidence.
- No-deploy checks pass; no AWS apply or cluster deployment is performed as part of this increment.

**Status:** EKS architecture, Terraform/Kubernetes implementation patterns, operating model and acceptance gates documented. No EKS clusters, node groups, IAM roles, add-ons, Pod Identity associations, Karpenter resources or Kubernetes workloads have been created or changed.

### 20.14 Primary references

- [AWS EKS cluster endpoint access](https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html)
- [AWS EKS Kubernetes version lifecycle](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html)
- [AWS EKS access entries](https://docs.aws.amazon.com/eks/latest/userguide/access-entries.html)
- [AWS EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)
- [AWS EKS private-cluster requirements](https://docs.aws.amazon.com/eks/latest/userguide/private-clusters.html)
- [AWS EKS VPC CNI best practices](https://docs.aws.amazon.com/eks/latest/best-practices/vpc-cni.html)
- [Terraform EKS module 21.29.0](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/21.29.0)
- [Terraform Pod Identity association](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_pod_identity_association)
- [Karpenter NodePools](https://karpenter.sh/docs/concepts/nodepools/)
- [Karpenter disruption and interruption handling](https://karpenter.sh/docs/concepts/disruption/)


---

## 21. Application delivery — CI, artifact trust, GitOps and progressive release

### Beginner walkthrough — separate source code, artifact, desired state and runtime

#### Four different things are involved

1. **Source code:** the application and its tests in the developer repository.
2. **Artifact:** the immutable container image produced by CI and stored in ECR. A digest identifies exact image content; a mutable tag such as latest does not.
3. **Desired state:** version-controlled Kubernetes configuration in the GitOps repository. It declares which image digest and configuration should run in each environment.
4. **Runtime state:** what Kubernetes is actually running now.

The delivery system connects these four states while preserving review, identity, provenance and rollback. A successful image build is not a deployment. A successful GitOps sync is not proof that the application is healthy.

#### Follow one release

A pull request runs tests and static checks. After merge, a protected workflow obtains short-lived AWS credentials through GitHub OIDC. It builds the image, scans it, creates an SBOM, signs the digest and emits provenance. The image is pushed to ECR. A promotion process opens a GitOps change containing the immutable digest. Review and policy gates approve promotion. Argo CD reconciles the GitOps repository into the target cluster. Argo Rollouts gradually shifts traffic while analysis checks service health. Failed analysis pauses or aborts the rollout; the operator follows the rollback runbook.

#### Why OIDC and immutable digests matter

GitHub OIDC allows AWS to trust a narrowly scoped workflow identity without storing a long-lived AWS access key in GitHub. The trust policy should constrain repository, branch/environment and audience. ECR permissions should be limited to the required repositories and actions. The image digest ties deployment to exact bytes; signatures and provenance provide evidence about who built those bytes and how.

A signature alone does not guarantee that an image is safe. Admission policy must verify the expected signer/identity and provenance policy, and the rollout must still monitor runtime behavior.

#### Understand the GitOps control loop

Argo CD continuously compares Git's declared state with Kubernetes state. If someone manually edits a managed object, Argo may detect drift and restore Git's desired configuration. This is why emergency changes need a documented process and follow-up Git commit; otherwise the controller can undo the manual fix. AppProjects, cluster registration and repository credentials are security boundaries, not just organizational conveniences.

#### Progressive delivery in practical terms

A canary sends a small, controlled portion of traffic to a new version before expanding. Analysis should compare meaningful signals—error rate, latency, saturation and business outcomes—against an agreed baseline. A rollout needs explicit pause windows, minimum sample counts, abort thresholds, manual approval points and a safe stable revision. Do not treat a syntactically valid Rollout object as proof that its metrics query is correct.

#### Failure cases

- OIDC subject is too broad: another branch/repository may obtain credentials.
- Workflow has write permissions it does not need: compromise can mutate source or releases.
- Mutable image tag is promoted: the running bytes can change without a Git diff.
- SBOM/signature is produced but not verified at admission: trust evidence is decorative.
- Argo has cluster-admin everywhere: compromise of a delivery hub has excessive blast radius.
- Canary analysis has no samples or wrong labels: rollout may stall or approve incorrectly.
- GitOps rollback restores manifests but not a destructive database migration: application and schema compatibility must be designed together.

#### No-deploy exercise and evidence

Build a mocked pipeline contract that asserts permissions, required test/scan/sign steps, digest-only promotion and protected environments. Validate workflow YAML and policy expressions. Unit-test positive and negative OIDC claims and canary query fixtures. Do not execute AWS login, push to ECR or sync Argo in this no-deploy repository. A real acceptance gate needs a sandbox AWS account, disposable cluster, test registry, signature verification and an observed canary/rollback exercise.

### Execution sequence

1. Trace the complete source-to-production delivery contract in [21.1](#211-end-to-end-delivery-contract).
2. Establish repository ownership, GitHub-to-AWS OIDC and runner isolation in [21.2](#212-repository-and-ownership-model), [21.3](#213-github-to-aws-identity-and-ecr-permissions) and [21.4](#214-runner-architecture-and-build-isolation).
3. Define reusable workflows and build/test contracts in [21.5](#215-reusable-workflow-contract).
4. Build, scan, sign and attest immutable artifacts in [21.6](#216-image-construction-scanning-signatures-and-provenance).
5. Promote by updating the GitOps repository through a controlled bot in [21.7](#217-promotion-bot-and-gitops-repository-update).
6. Configure the two Argo CD hubs, cluster registration and GitOps repository structure in [21.8](#218-argo-cd-hub-topology-and-cluster-registration) and [21.9](#219-gitops-repository-structure-and-cluster-metadata).
7. Define ApplicationSets, AppProjects, sync order and golden-path charts in [21.10](#2110-applicationsets-appprojects-and-sync-safety), [21.11](#2111-sync-waves-add-on-order-and-object-ownership) and [21.12](#2112-golden-path-chart-contract).
8. Add canary analysis, release ordering, secrets and rollback behavior in [21.13](#2113-progressive-delivery-with-argo-rollouts) through [21.16](#2116-drift-rollback-and-emergency-operations).
9. Run no-deploy validation and stop at the [increment 4 completion gate](#2117-no-deploy-validation-and-acceptance-criteria).


**Purpose:** turn a reviewed change in one of the 45 service repositories into a verified immutable image, then promote that exact image through dev, staging and both production Regions. GitHub Actions builds and proves the artifact. The GitOps repository records desired state. Argo CD reconciles clusters. Argo Rollouts controls customer traffic. CI never receives Kubernetes credentials.

**No-deploy boundary:** these are implementation contracts. Do not run workflows against AWS, install controllers, create IAM roles, change DNS or sync applications as part of this increment.

### 21.1 End-to-end delivery contract

| Boundary | Input | Output | Authority |
|---|---|---|---|
| Source/review | Service source, tests, dependency locks | Approved commit | GitHub rulesets and CODEOWNERS |
| Build/attest | Approved source commit | ECR digest, SBOM, signature/provenance | Per-repository OIDC role |
| Promotion | Verified digest and test evidence | PR changing GitOps values | Narrow GitHub App |
| Reconciliation | Merged GitOps commit | Cluster state and traffic shift | Argo CD spoke role and Rollouts |

The immutable identity is repository@sha256:digest, not a mutable tag. Build once. Promote the same digest; never rebuild separately for staging, production or DR.

~~~text
45 service repositories
  PR → tests / lint / SAST / SCA / secret scan / contract checks
  merge to protected main
       ↓
  ephemeral runner → OIDC → one ECR push role
       ↓
  build linux/arm64 once → ECR digest
       ↓
  SBOM + provenance + signature + vulnerability decision
       ↓
  promotion bot opens platform-gitops PR (digest only)
       ↓
  dev auto-promotion → health + smoke test
       ↓
  staging promotion → 15-minute bake + smoke/contract tests
       ↓
  approved production PR → prod-apps-use1 canary → bake
       ↓
  prod-apps-usw2 canary → payments path separately approved
       ↓
  Argo CD sync → Rollouts → Prometheus analysis → complete or abort
~~~

### 21.2 Repository and ownership model

Use the blueprint's polyrepo model: about 60 repositories, 45 service repositories and shared platform repositories.

| Repository | Owner | Contents / authority |
|---|---|---|
| orders, catalogue, cart, etc. | Service squad | Source, tests, Dockerfile, small workflow caller |
| platform-ci | Platform engineering | Reusable workflows and composite actions |
| platform-charts | Platform engineering | Versioned golden-path Helm chart |
| platform-gitops | Platform + service CODEOWNERS | Cluster inventory, ApplicationSets, values and promotion history |
| platform-addons | Platform engineering | Controller charts and pinned configuration |
| infra-live / infra-modules | Cloud platform | AWS resources and IAM, not application releases |
| infra-policy | Security/platform | Admission, image trust and policy tests |
| runbooks / adr | Service owners + SRE | Operational procedures and decisions |

Branch rules require PRs, required checks, CODEOWNERS, linear history, no force pushes, and protected production Environments with named reviewers. Payment and infrastructure changes require two independent approvals. Pin reusable workflows and third-party actions to reviewed full commit SHAs. Use concurrency groups per service/environment/Region. Do not allow routine administrator bypass.

### 21.3 GitHub-to-AWS identity and ECR permissions

Create the GitHub OIDC provider in shared-services, which owns central ECR. Provider URL is https://token.actions.githubusercontent.com; audience is sts.amazonaws.com. Each service has a separate push role. Trust matches the exact organization, repository and protected branch or GitHub Environment subject. Never use a wildcard organization-wide subject.

~~~hcl
data "aws_iam_policy_document" "orders_ci_trust" {
  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [var.github_oidc_provider_arn]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:meridian/orders:ref:refs/heads/main"]
    }
  }
}
resource "aws_iam_role" "orders_ci_push" {
  name               = "ci-orders-ecr-push"
  assume_role_policy = data.aws_iam_policy_document.orders_ci_trust.json
}
~~~

For a GitHub Environment, the subject commonly becomes repo:ORG/REPO:environment:ENVIRONMENT; use the exact subject and protect that Environment. GitHub immutable subject claims may include organization/repository IDs for repositories created after 15 July 2026 or opted in to immutable claims. Inspect actual token claims and encode the exact subject; do not guess which format applies.

ECR authorization token requires Resource="*", while image write actions are scoped to one repository.

~~~hcl
data "aws_iam_policy_document" "orders_ecr_push" {
  statement {
    sid       = "GetEcrAuthorizationToken"
    effect    = "Allow"
    actions   = ["ecr:GetAuthorizationToken"]
    resources = ["*"]
  }
  statement {
    sid    = "PushOnlyOrdersRepository"
    effect = "Allow"
    actions = [
      "ecr:BatchCheckLayerAvailability",
      "ecr:InitiateLayerUpload",
      "ecr:UploadLayerPart",
      "ecr:CompleteLayerUpload",
      "ecr:PutImage",
      "ecr:BatchGetImage"
    ]
    resources = [var.orders_ecr_repository_arn]
  }
}
~~~

Use separate identities for PR verification (no AWS credentials), main-branch build (one ECR repository), promotion bot (GitHub App only), Terraform plan (account-specific read-only role), Terraform apply (separate protected role), and platform add-on release. An application build role must never assume a production Terraform or EKS administrator role.

### 21.4 Runner architecture and build isolation

The blueprint targets about 400 pipeline runs/day and uses ephemeral Graviton runners on shared-services EKS. Use Actions Runner Controller (ARC) scale sets or an equivalent supported ephemeral runner design.

| Pool | Work | Boundary |
|---|---|---|
| untrusted-pr | Fork-safe static checks | No AWS OIDC, internal network or secrets |
| trusted-ci | Tests and dependency checks | Ephemeral pod, restricted egress |
| release-sign | Publish and attest protected main commit | Exact repo OIDC role only |
| infra-plan | Terraform plan | Account-specific read-only role |
| infra-apply | Approved infrastructure change | Separate protected pool and approval |

Never run fork code on a runner that can reach private AWS endpoints. Destroy runner pods after each job; do not share writable workspaces or executable caches across trust boundaries. Build without a privileged Docker socket. Prefer rootless BuildKit or an isolated remote builder. If a build method requires privileged mode, isolate it as a separate high-risk service. Use ARM64 runners and build linux/arm64 for the Graviton fleet; AMD64 is an explicit service exception.

### 21.5 Reusable workflow contract

A service repository contains a small caller; it does not define its own AWS permissions, scanners, signing policy or release logic. Pin reusable workflows and third-party actions to reviewed full commit SHAs.

~~~yaml
name: service-ci
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  verify:
    uses: meridian/platform-ci/.github/workflows/service-ci.yml@REVIEWED_FULL_COMMIT_SHA
    with:
      service: orders
      language: java
      tier: 0
~~~

The reusable workflow runs unit/integration tests, lint, SAST, dependency and license checks, secret scanning, contract tests, backward-compatible migration checks and manifest validation. Only after all required jobs pass may the protected main-branch build job request OIDC credentials.

Illustrative build job contract (the platform team must replace placeholders and test the workflow against the pinned action versions):

~~~yaml
build:
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  needs: [test, security]
  runs-on: [self-hosted, linux, arm64, release-sign]
  permissions:
    contents: read
    id-token: write
  steps:
    - uses: actions/checkout@REVIEWED_FULL_COMMIT_SHA
      with:
        persist-credentials: false
    - uses: aws-actions/configure-aws-credentials@REVIEWED_FULL_COMMIT_SHA
      with:
        role-to-assume: SERVICE_SPECIFIC_ECR_PUSH_ROLE
        aws-region: us-east-1
    - uses: aws-actions/amazon-ecr-login@REVIEWED_FULL_COMMIT_SHA
    - uses: docker/build-push-action@REVIEWED_FULL_COMMIT_SHA
      with:
        context: .
        push: true
        platforms: linux/arm64
        tags: SERVICE_ECR_REPOSITORY:SOURCE_COMMIT_SHA
    - name: Generate SBOM and provenance
      run: make sbom provenance
~~~

This is a contract, not a drop-in workflow: implement the build digest output, make targets, action SHAs, runner labels, role variables and attestation commands in platform-ci. The job must fail closed if SBOM/provenance generation or publication fails. Only the build job gets id-token: write. That permission allows token retrieval; AWS authority comes from IAM trust and role policy.

### 21.6 Image construction, scanning, signatures and provenance

Platform engineering owns minimal Java, Node, Go and Python base images. Rebuild weekly and on critical CVE events. Each base image has pinned base digests, package locks, non-root runtime user, minimal runtime dependencies, scan results, SBOM, provenance, owner and support window.

~~~dockerfile
FROM 123456789012.dkr.ecr.us-east-1.amazonaws.com/base-java21-build@sha256:REPLACE_BUILD_BASE_DIGEST AS build
WORKDIR /src
COPY gradlew settings.gradle build.gradle ./
COPY gradle ./gradle
RUN ./gradlew --no-daemon dependencies
COPY src ./src
RUN ./gradlew --no-daemon bootJar

FROM 123456789012.dkr.ecr.us-east-1.amazonaws.com/base-java21@sha256:REPLACE_RUNTIME_BASE_DIGEST
WORKDIR /app
COPY --from=build --chown=10001:10001 /src/build/libs/app.jar /app/app.jar
USER 10001:10001
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "/app/app.jar"]
~~~

Artifact gate:
1. Build once from the approved source commit and push to the service's private ECR repository.
2. Resolve and persist the image digest.
3. Generate an SBOM (CycloneDX or SPDX) and provenance identifying source repository, commit, builder and invocation.
4. Scan image and dependencies. Block critical/high findings according to policy; exceptions need owner, expiry and compensating controls.
5. Sign the image and attach SBOM/provenance as OCI reference artifacts or the approved attestation store.
6. Verify signature, provenance identity and vulnerability decision before opening a GitOps promotion PR.
7. Re-scan on newly disclosed vulnerabilities; a previously approved image may be quarantined or blocked from new promotion.

**Signing decision:** Amazon ECR supports AWS Signer managed signing and manual signing. Prefer managed signing where supported by the account/Region and required policy. If Meridian standardizes on Cosign, document trust root, keyless identity or KMS key, signature storage, verification policy and key recovery. Do not mix signing systems without defining the authoritative verifier. An existing signature is not equivalent to an enforced signature check.

Admission policy verifies approved signer/identity and provenance before allowing production images. Test valid and deliberately unsigned/untrusted images in staging before production enforcement.

#### Admission-time image trust enforcement — proposed Kyverno/Cosign pattern

Section 21.6 says production admission must verify signatures and provenance. This subsection makes that control concrete. The blueprint does not mandate a policy engine or signing technology, so this is a **proposed implementation choice**, not a source-PDF requirement: use Kyverno ImageValidatingPolicy with Cosign keyless signatures for the Meridian GitHub Actions release workflow. Record the choice in an ADR before implementation. If the organization selects AWS Signer/Notation or another verifier instead, replace this policy and its tests rather than running two competing trust standards.

Kyverno's current documentation describes ImageValidatingPolicy as its image-signature and attestation policy type, while the older ClusterPolicy type is marked deprecated. Pin a supported Kyverno release and validate the policy against that release's installed CRD before promotion. References: [Kyverno ImageValidatingPolicy](https://kyverno.io/docs/policy-types/image-validating-policy/) and [Kyverno migration guidance](https://kyverno.io/docs/guides/migration-to-cel/).

**What admission must prove**

1. The image is from an approved Meridian ECR repository.
2. The image is referenced by digest, not a mutable tag.
3. The image has a valid signature from the exact protected GitHub Actions release workflow for that service.
4. A signed SLSA provenance attestation exists and verifies under the trusted signer.
5. If any check fails, the production admission request is denied after the policy has passed its staged rollout gates.

A valid signature proves that an accepted identity signed the artifact; it does not prove the source was reviewed, the workflow was safe, the image passed vulnerability policy, or the runtime is secure. Those controls remain separate gates in CI and runtime operations.

**Illustrative policy file:** platform-addons/kyverno/policies/verify-meridian-release-images.yaml

The example is scoped to the orders ECR repository in both production Regions. Add other services through reviewed policy data or generated policies; do not broaden the registry pattern to every image in every account. The workflow subject is an example and must exactly match the signing certificate identity produced by the pinned Cosign/GitHub Actions workflow.

```yaml
apiVersion: policies.kyverno.io/v1
kind: ImageValidatingPolicy
metadata:
  name: verify-orders-release-images
spec:
  validationActions:
    - Audit
  failurePolicy: Fail
  webhookConfiguration:
    timeoutSeconds: 15
  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["pods"]
      - apiGroups: ["apps"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["deployments", "statefulsets", "daemonsets"]
      - apiGroups: ["batch"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["jobs", "cronjobs"]
  matchImageReferences:
    - glob: "123456789012.dkr.ecr.us-east-1.amazonaws.com/orders*"
    - glob: "123456789012.dkr.ecr.us-west-2.amazonaws.com/orders*"
  validationConfigurations:
    required: true
    verifyDigest: true
    mutateDigest: false
  credentials:
    allowInsecureRegistry: false
    providers:
      - amazon
  attestors:
    - name: ordersRelease
      cosign:
        keyless:
          identities:
            - issuer: "https://token.actions.githubusercontent.com"
              subject: "https://github.com/meridian/orders/.github/workflows/release.yml@refs/heads/main"
          ctlog:
            url: "https://rekor.sigstore.dev"
  attestations:
    - name: ordersProvenance
      intoto:
        type: "https://slsa.dev/provenance/v1"
  validations:
    - expression: >-
        images.containers.map(image,
          verifyImageSignatures(image, [attestors.ordersRelease])
        ).all(result, result > 0)
      message: "Every orders image must have a valid signature from the approved release workflow."
    - expression: >-
        images.containers.map(image,
          verifyAttestationSignatures(
            image,
            attestations.ordersProvenance,
            [attestors.ordersRelease]
          )
        ).all(result, result > 0)
      message: "Every orders image must have a verifiable SLSA provenance attestation."
```

This policy is deliberately introduced in Audit mode. After positive and negative tests pass in a disposable staging cluster, review policy reports and webhook latency, then change the enforcement action to Deny through a separate reviewed promotion. The sample does not yet evaluate individual provenance predicate fields such as source repository, source commit, builder identity or build invocation. Add those CEL conditions only after the exact attestation schema emitted by CI is fixed and captured as a versioned test fixture. Do not claim provenance is trustworthy merely because an attestation object exists.

**Important implementation details**

- Replace the account ID and exact workflow identity with approved values. For payments, use a separate policy, payment ECR account and payment release identity; do not reuse the non-payment role or signer identity.
- Verify the actual Cosign certificate subject and issuer from a test signature. GitHub OIDC subject formats and workflow identity details must be observed, not guessed.
- The ECR registry must be reachable by the Kyverno verification components. Configure the supported AWS registry credential provider/permissions for the pinned Kyverno release; do not place a static ECR password in the policy or Git.
- Kyverno's admission webhook becomes a production dependency. Run multiple replicas across AZs, use a disruption budget and resource requests, monitor request latency/error metrics, and test ECR/Sigstore network failures. With fail-closed behavior, a verifier outage can block new pod/controller admissions; existing running pods continue, but rescheduling and scaling may be affected.
- Start in Audit mode, then enforce only after webhook availability, signature lookup, registry authentication, cache behavior, policy coverage and exception handling have been tested. Never use a broad namespace or registry exclusion to make a failed rollout appear healthy.
- Policy exceptions must be time-bound, owner-approved, narrowly scoped and audited. They must not become a permanent bypass for a service or namespace.

**Required negative and positive tests**

| Test fixture | Expected result |
|---|---|
| Orders image with approved digest, workflow signature and valid provenance | Allowed |
| Same image digest with no signature | Denied after enforcement |
| Image signed by a different GitHub repository/workflow | Denied |
| Image signed by an untrusted issuer | Denied |
| Image with a signature but no provenance attestation | Denied |
| Image with malformed or unverifiable provenance | Denied |
| Tag-only image reference | Rejected by the digest policy/verification configuration |
| Non-payment workload attempts to use a payments ECR repository | Denied by repository and identity boundary |
| Kyverno cannot reach ECR or transparency-log dependency | Admission failure is observable; no silent fail-open |
| Approved, time-bound exception | Only the named workload is exempt; expiry and owner are visible |

Use version-pinned Kyverno CLI tests with positive and negative resource fixtures, then repeat the same cases against a disposable EKS cluster with the real ECR registry, signer and admission webhook. A YAML parse or successful policy installation is not proof that a signature was checked. Retain policy test output, admission decisions, policy reports, webhook latency/error graphs and the exact image digest as release evidence.

ECR strategy:
- One repository per service, immutable release tags and lifecycle rules retaining deployed digests and attestations.
- Replicate images from us-east-1 to us-west-2; verify completion before DR promotion.
- Keep payment repositories and policies inside the payments account; do not expose payment images broadly to non-payment accounts.
- Spoke node roles receive read-only pull access to required repositories. Image pulls use node identity, not a broad application Pod Identity role.
- Pull-through cache is for approved upstream base images; production workloads use Meridian-owned scanned digests.
- Never expire an image while a cluster, rollback window or warm-standby environment may need it.

### 21.7 Promotion bot and GitOps repository update

The promotion bot is not an AWS principal. Use a GitHub App scoped to platform-gitops with contents read/write and pull_requests read/write only. It updates one service/environment values file and opens a PR. It must not merge production changes or bypass required checks.

~~~yaml
image:
  repository: 123456789012.dkr.ecr.us-east-1.amazonaws.com/orders
  digest: sha256:REPLACE_WITH_BUILD_DIGEST
release:
  sourceRepository: meridian/orders
  sourceCommit: REPLACE_WITH_GIT_COMMIT
  buildRun: REPLACE_WITH_GITHUB_RUN_ID
  sbomReference: REPLACE_WITH_SBOM_REFERENCE
  provenanceReference: REPLACE_WITH_PROVENANCE_REFERENCE
~~~

The chart consumes repository and digest; release metadata is retained for audit or annotations. Never store credentials, secret values or a mutable latest tag in Git.

| Transition | Trigger | Evidence | Merge policy |
|---|---|---|---|
| Main → dev | Verified build | Tests, scans, digest, SBOM, provenance, signature | Bot PR; auto-merge after checks |
| Dev → staging | Dev healthy 15 minutes | Smoke tests, service SLO, no rollback | Bot PR; auto-merge after checks |
| Staging → prod | Bake and contract tests pass | Release evidence and owner approval | Human-reviewed production PR |
| Prod use1 → usw2 | use1 canary and 30-minute bake pass | SLO health and ECR replication complete | Separate regional PR |
| Payment production | Payment-specific release gate | Two-person approval and PCI evidence | Separate payments approval |

Promotion is monotonic: an environment cannot advance to a digest that has not passed the prior gate. Rollback is a Git revert or reviewed digest reversion to the last known-good artifact; do not rebuild the old version. The bot compares current file content before writing and must not overwrite a newer release. Serialize promotions per service/environment.

### 21.8 Argo CD hub topology and cluster registration

**Production topology decision:** retain the two separate management clusters described in the PDF's GitOps section: `mgmt-nonprod` hosts `argocd-nonprod`; `mgmt-prod` hosts `argocd-prod`. The production fleet is therefore nine clusters (two management plus seven workload clusters). The single `platform-hub` is the practical-lab alternative only. The PDF's EKS inventory does not name both management clusters, so their Regions, node capacity, network placement, IAM, backup/rebuild design and cost must be approved before provisioning. Do not represent two Argo CD installations on one cluster as independent failure domains.

| Installation | Hosting | Managed spokes | Separation |
|---|---|---|---|
| argocd-nonprod | `mgmt-nonprod` management cluster | dev, staging, perf | Nonprod repo credentials, RBAC and spoke role |
| argocd-prod | `mgmt-prod` management cluster | prod-apps-use1/usw2, prod-pay-use1/usw2 | Prod-only credentials, RBAC and spoke role |

Separate management clusters provide cluster-level failure isolation, but they do not remove shared account, network, identity or Region dependencies. Back up each hub independently and test rebuilding each from Terraform bootstrap plus Git. Keep an approved emergency deployment path.

Each spoke has a dedicated argocd-spoke-deployer IAM role trusted only by its relevant hub role. The hub obtains short-lived credentials through an exec credential flow supported by the pinned Argo CD release and EKS authentication. The hub role can assume only exact spoke role ARNs; spoke Kubernetes RBAC grants only resources/namespaces allowed by AppProjects. Nonprod hub cannot assume production spoke roles. Payments role trusts only the production hub and remains inside the payments account boundary. Never distribute static kubeconfigs, long-lived tokens or cluster-admin credentials to GitHub Actions.

**Bootstrap handoff**
1. Terraform creates EKS, access entries, hub IAM role, spoke deployer roles and bootstrap namespaces.
2. Terraform installs pinned Argo CD and creates only the root Application.
3. Root Application reads protected platform-gitops.
4. Argo creates its configuration, registers authorized spokes, then installs add-ons and service Applications.
5. Terraform stops managing Kubernetes objects handed to Argo. One owner per object.
6. Recovery rebuilds the hub from Terraform bootstrap and Git; it must not depend on a manually saved kubeconfig.

### 21.9 GitOps repository structure and cluster metadata

~~~text
platform-gitops/
  bootstrap/
    nonprod-root.yaml
    prod-root.yaml
  clusters/
    dev/cluster.yaml
    staging/cluster.yaml
    perf/cluster.yaml
    prod-apps-use1/cluster.yaml
    prod-apps-usw2/cluster.yaml
    prod-pay-use1/cluster.yaml
    prod-pay-usw2/cluster.yaml
  projects/
    nonprod.yaml
    prod-apps.yaml
    prod-payments.yaml
  addons/
    00-crds/
    10-controllers/
    20-policies/
    30-observability/
  apps/
    orders/
      base.yaml
      values-dev.yaml
      values-staging.yaml
      values-prod-use1.yaml
      values-prod-usw2.yaml
    catalogue/
    cart/
  applicationsets/
    addons.yaml
    services-nonprod.yaml
    services-prod-apps.yaml
    services-prod-payments.yaml
~~~

Cluster metadata contains no credentials:

~~~yaml
name: prod-apps-use1
environment: prod
region: us-east-1
account: prod-apps
workload: apps
compliance: standard
clusterVersion: REPLACE_WITH_APPROVED_VERSION
~~~

Cluster labels are an authorization input. Only platform engineers may register clusters or change labels used by ApplicationSet selectors. A label change must not move a payment app into a non-payment cluster.

### 21.10 ApplicationSets, AppProjects and sync safety

Use separate generators and AppProjects for nonprod, non-payment production and payments. Do not use one wildcard project for every repository and cluster.

Illustrative production ApplicationSet; validate generated names and exact fields against the pinned Argo CD release:

~~~yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: prod-apps-services
  namespace: argocd-prod
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - matrix:
        generators:
          - clusters:
              selector:
                matchLabels:
                  environment: prod
                  workload: apps
                  account: prod-apps
          - git:
              repoURL: https://github.com/meridian/platform-gitops.git
              revision: main
              directories:
                - path: apps/*
  template:
    metadata:
      name: '{{.name}}-{{.path.basename}}'
    spec:
      project: prod-apps
      sources:
        - repoURL: https://github.com/meridian/platform-charts.git
          targetRevision: v2.7.0
          path: charts/service
          helm:
            valueFiles:
              - '$values/apps/{{.path.basename}}/base.yaml'
              - '$values/apps/{{.path.basename}}/values-prod-{{.metadata.labels.region}}.yaml'
        - repoURL: https://github.com/meridian/platform-gitops.git
          targetRevision: main
          ref: values
      destination:
        server: '{{.server}}'
        namespace: '{{.path.basename}}'
      syncPolicy:
        automated:
          enabled: true
          prune: false
          selfHeal: true
        syncOptions:
          - CreateNamespace=false
          - ServerSideApply=true
        retry:
          limit: 3
          backoff:
            duration: 30s
            factor: 2
            maxDuration: 5m
~~~

Production pruning is disabled by default. Deleting a folder from Git must not silently delete production resources. Resource retirement uses a separate reviewed procedure. If pruning is enabled for a stateless app, document its exact scope and protect PVCs, namespaces, CRDs, databases and external-lifecycle resources. Do not enable allowEmpty for production.

AppProject boundaries:
- prod-apps reads only platform-charts and platform-gitops; targets only registered non-payment production clusters and approved namespaces; cannot create cluster-scoped RBAC or CRDs.
- prod-payments targets only payment clusters/namespaces. Payment app folders have separate CODEOWNERS and two-person production review.
- nonprod targets only dev/staging/perf.
- Platform add-on projects alone can create CRDs, ClusterRoles, admission webhooks, StorageClasses and cluster-wide controllers.
- Service projects cannot mutate ResourceQuota, LimitRange, NetworkPolicy or Pod Security configuration owned by platform.
- Use explicit destination server/namespace allowlists. Do not assume wildcard destinations combined with negative namespace rules form a deny boundary.
- Squad groups can view/sync only their own nonprod project. Production sync authority remains with the approved promotion and designated SRE/platform roles.

### 21.11 Sync waves, add-on order and object ownership

| Wave | Resources | Gate |
|---:|---|---|
| -3 | Namespaces, quotas, Pod Security labels, network baseline | Namespace policy exists |
| -2 | CRDs and conversion prerequisites | CRDs established |
| -1 | Controllers/operators (Karpenter, ESO, AWS LB Controller, Kyverno, ExternalDNS, KEDA) | Controllers/webhooks healthy |
| 0 | Policies, issuers, telemetry collectors and shared services | Policy audit reviewed |
| 1 | Service config, ExternalSecret references and service accounts | Secrets/identity resolve |
| 2 | Application workloads and Services | Readiness and dependencies pass |
| 3 | Rollouts, traffic exposure and post-sync verification | Analysis and ingress healthy |

Install each controller's CRDs before its custom resources. Kyverno starts in audit mode; enforce only after violations and exceptions are reviewed.

| Object | Sole owner |
|---|---|
| EKS, IAM, KMS, network, Pod Identity associations | Terraform |
| Argo bootstrap installation/root Application | Terraform initially; Argo after handoff |
| Platform controllers, CRDs, policies, shared namespaces | Platform Argo project |
| Service Rollout/Deployment, Service, HPA, PDB | Service Application via golden-path chart |
| Secret value | AWS Secrets Manager; ESO creates Kubernetes projection |
| Database schema migration | Service migration process, not Argo pruning |
| ALB and target groups | AWS Load Balancer Controller |
| DNS records | ExternalDNS within hosted-zone allowlist |

### 21.12 Golden-path chart contract

The platform-charts repository publishes a versioned Helm chart. Each service supplies values rather than maintaining its own Deployment, Service, PDB and Rollout templates.

~~~yaml
service:
  name: orders
  owner: checkout
  tier: 0
  port: 8080
image:
  repository: 123456789012.dkr.ecr.us-east-1.amazonaws.com/orders
  digest: sha256:REQUIRED_IMMUTABLE_DIGEST
replicaPolicy:
  min: 3
  max: 60
resources:
  requests:
    cpu: 500m
    memory: 768Mi
  limits:
    cpu: "2"
    memory: 2Gi
availability:
  disruptionBudget:
    minAvailable: 2
  topologySpread:
    maxSkew: 1
    zones: 3
rollout:
  strategy: canary
  analysisProfile: tier-0
~~~

The chart fails rendering if digest is missing, repository is unapproved, resource requests are absent or Tier 0 availability requirements are unmet. Values cannot disable cluster security policy or create privileged pods.

### 21.13 Progressive delivery with Argo Rollouts

Argo Rollouts uses AWS Load Balancer Controller weighted target groups. Stable and canary Services select the appropriate ReplicaSets; Ingress references the Rollouts-managed traffic action. An ordinary Kubernetes Service alone does not provide weighted ALB routing.

~~~yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: orders
  namespace: orders
spec:
  replicas: 30
  selector:
    matchLabels: { app: orders }
  template:
    metadata:
      labels: { app: orders }
    spec:
      serviceAccountName: orders
      containers:
        - name: orders
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/orders@sha256:REQUIRED_DIGEST
          ports:
            - { name: http, containerPort: 8080 }
          readinessProbe:
            httpGet: { path: /ready, port: http }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /live, port: http }
            periodSeconds: 10
  strategy:
    canary:
      stableService: orders-stable
      canaryService: orders-canary
      trafficRouting:
        alb:
          ingress: orders
          servicePort: 80
      steps:
        - setWeight: 5
        - pause: { duration: 5m }
        - analysis:
            templates:
              - templateName: orders-release-health
            args:
              - name: canary-hash
                valueFrom:
                  podTemplateHashValue: Latest
        - setWeight: 25
        - pause: { duration: 10m }
        - analysis:
            templates:
              - templateName: orders-release-health
            args:
              - name: canary-hash
                valueFrom:
                  podTemplateHashValue: Latest
        - setWeight: 50
        - pause: { duration: 10m }
        - setWeight: 100
~~~

AnalysisTemplate contract (calibrate metric names, units and thresholds to actual service instrumentation and SLO):

~~~yaml
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: orders-release-health
  namespace: orders
spec:
  args:
    - name: canary-hash
  metrics:
    - name: server-error-ratio
      interval: 1m
      count: 5
      failureLimit: 1
      successCondition: result[0] < 0.01
      provider:
        prometheus:
          address: http://amp-proxy.observability:9090
          query: |
            sum(rate(http_server_requests_seconds_count{
              service="orders",
              rollouts_pod_template_hash="{{args.canary-hash}}",
              status=~"5.."
            }[2m]))
            /
            clamp_min(
              sum(rate(http_server_requests_seconds_count{
                service="orders",
                rollouts_pod_template_hash="{{args.canary-hash}}"
              }[2m])),
              0.001
            )
    - name: p99-latency
      interval: 1m
      count: 5
      failureLimit: 1
      successCondition: result[0] < 0.6
      provider:
        prometheus:
          address: http://amp-proxy.observability:9090
          query: |
            histogram_quantile(
              0.99,
              sum(rate(http_server_requests_seconds_bucket{
                service="orders",
                rollouts_pod_template_hash="{{args.canary-hash}}"
              }[2m])) by (le)
            )
~~~

This is a pattern, not a validated query: confirm instrumentation labels, histogram units, AMP query path, authentication proxy and low-traffic behavior. A zero-safe denominator does not make a low-sample canary statistically meaningful. Require minimum request volume or a longer analysis window for low-traffic services. Tier 2/3 may use shorter canaries or rolling updates when justified.

On analysis failure, Rollouts aborts the canary and returns traffic to stable. Verify ALB target health, readiness gates and traffic weights before declaring rollback complete. Notify owner/on-call with the failed query and rollout revision. Database changes are separate: use backward-compatible expand/contract migrations before app rollout; canary rollback cannot reverse destructive schema changes.

### 21.14 Release ordering across clusters and Regions

1. Auto-promote to dev after artifact verification.
2. Wait at least 15 minutes of healthy behavior; run smoke, contract and dependency checks.
3. Promote the same digest to staging and run production-shaped tests.
4. Open production GitOps PR; obtain service-owner approval and Tier 0 platform on-call approval. Payment services require separate two-person approval.
5. Merge production PR and sync prod-apps-use1; run canary and service-specific bake.
6. Observe a further 30-minute bake before regional promotion.
7. Confirm ECR replication and data/config readiness in us-west-2; promote the same digest to prod-apps-usw2.
8. Release payments only through its separate account, project, approval and change record.
9. Never deploy both production Regions simultaneously. Stop on SLO burn, error/latency regression, dependency failure or incomplete replication.

The blueprint's normal production window is weekdays 09:00–15:00 Eastern, with no Friday afternoon releases and peak-event freezes. Tier 0 hotfixes use the emergency change path with incident commander approval and retrospective review.

### 21.15 Secrets, DNS, ingress and controller boundaries

- Secrets Manager is the source of truth. Git contains ExternalSecret references, never secret values. ESO has a dedicated Pod Identity role scoped to exact secret ARNs.
- AWS Load Balancer Controller has its own role and is limited to intended VPC/subnets, security-group tags and approved Ingress classes. Use private ALBs for internal services; public edge is CloudFront/WAF to approved ALB origins.
- ExternalDNS uses a separate role per environment and explicit hosted-zone IDs. It may modify only approved record names/zones, not unrelated or payment zones.
- ACM manages public edge certificates. cert-manager handles internal certificates and webhook needs; avoid competing public certificate lifecycles.
- KEDA receives only metrics/queue permissions required by its scaler objects. Set replica bounds and queue-age alarms.
- Kyverno is platform-owned. Test policies with fixtures and audit reports before enforcing.
- OTel Collector, Prometheus agent and Fluent Bit have resource budgets, sampling/cardinality controls and explicit egress destinations.
- Every controller has a dedicated service account and Pod Identity role. No broad shared platform-controller role.

### 21.16 Drift, rollback and emergency operations

Argo CD compares live state with Git. selfHeal is appropriate for application-owned resources, not permission to erase resources with external lifecycles. Keep production pruning disabled by default and use a reviewed decommission procedure.

**Normal rollback**
1. Identify last known-good image digest and GitOps commit.
2. Revert the promotion commit or open a PR restoring the prior digest.
3. Argo reconciles desired digest; Rollouts returns traffic to stable as configured.
4. Verify error rate, latency, dependencies and customer-facing synthetic checks.
5. Preserve failed/recovered release metadata, rollout analysis and incident timeline.

**Emergency hotfix**
- Incident commander records severity, reason, approver and scope.
- Only the emergency release workflow/environment can promote a hotfix.
- Build, scan, provenance and signature requirements remain; emergency approval may shorten review timing, not disable artifact trust.
- Use a dedicated emergency GitOps PR and notify service/platform/security/payment stakeholders as applicable.
- Reconcile the normal branch after restoration and conduct retrospective review.

**Hub outage:** running workloads continue, but GitOps reconciliation and releases pause. Do not distribute static kubeconfigs. SRE rebuilds the hub from Terraform bootstrap, restores protected repo access, re-registers spokes and verifies root Applications. Direct emergency cluster action requires time-bound break-glass, full audit and immediate Git reconciliation.

### 21.17 No-deploy validation and acceptance criteria

Static CI checks (no AWS credentials or cluster access):
- Validate workflow YAML and reusable workflow contracts.
- Reject unpinned actions/workflows; require reviewed full commit SHAs.
- Assert only build job has id-token: write; PR jobs have no AWS role.
- Assert every OIDC trust has exact aud and sub conditions and each role is service-specific.
- Assert ECR write policies target one repository; other roles are pull-only.
- Assert production images use @sha256 digests, never latest or mutable release tags.
- Validate Dockerfiles for approved base digests, non-root user and multi-stage build.
- Validate SBOM/provenance outputs and signature-verification fixtures.
- Validate promotion modifies only intended service/environment file.
- Validate ApplicationSet output names/selectors against the nine-cluster production inventory.
- Validate AppProject source/destination/resource allowlists and reject service cluster-scoped resources.
- Validate prod, payments and nonprod selectors are mutually exclusive.
- Validate production pruning safeguards, sync-wave order and single object ownership.
- Validate Rollout/AnalysisTemplate schemas and PromQL against fixture metrics.
- Reject GitOps secrets, kubeconfigs, AWS keys and tokens.

Live acceptance tests required before production approval (not performed here):
- A different GitHub repository cannot assume orders ECR push role; PR cannot obtain AWS write credentials.
- Main build pushes one digest, creates SBOM/provenance and passes signature verification.
- Unsigned/untrusted image is rejected by staging admission.
- Promotion bot can update only allowed GitOps repository/files and cannot merge production PR.
- Nonprod Argo cannot assume production spoke role; payment access is isolated.
- Argo corrects a manually altered app field according to ownership policy.
- Removing a production app folder does not delete protected resources.
- Injected canary errors abort and return traffic to stable; healthy canary advances.
- Same digest reaches both Regions; ECR replication completes before DR rollout.
- Hub rebuild from Terraform bootstrap and Git restores applications.
- Emergency release/rollback preserves audit evidence and artifact verification.

### 21.18 Increment 4 completion gate

- Service repos use protected branch rules and reusable platform-ci contract.
- GitHub OIDC roles are scoped per repo/ref/environment and per ECR repository.
- Ephemeral runner pools are separated by trust level; untrusted code cannot reach AWS.
- One immutable ARM64 digest is built, scanned, attested and signed.
- ECR lifecycle and cross-Region replication preserve deployed/rollback artifacts.
- Promotion bot has GitOps PR permissions only and no cluster access.
- GitOps has separate nonprod, prod-apps and prod-payments boundaries.
- Two Argo installations and spoke access are isolated; shared-host-cluster ADR is accepted or replaced.
- ApplicationSets and AppProjects restrict repository, destination and resource kinds.
- Golden-path chart enforces immutable images, security defaults, resources and availability.
- Canary analysis and abort behavior are tested against real metrics and ALB routing.
- Regional ordering, bake periods, approvals and rollback evidence are documented.
- No AWS resources, EKS objects, GitHub secrets, DNS records or live deployments are created or changed.

**Status:** CI, artifact trust, GitOps promotion, Argo topology, progressive delivery, operating controls and acceptance gates documented. Examples remain implementation patterns until pinned action/controller/provider schemas, repository settings, IAM trust, chart rendering and integration tests are validated in a dedicated non-production environment.

### 21.19 Primary references

- [GitHub Actions OIDC with AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
- [GitHub OIDC subject claims](https://docs.github.com/en/actions/reference/security/oidc)
- [AWS IAM role for GitHub OIDC](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html)
- [Amazon ECR image signing](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-signing.html)
- [Amazon ECR private images and OCI artifacts](https://docs.aws.amazon.com/AmazonECR/latest/userguide/images.html)
- [Argo CD automated sync and pruning](https://argo-cd.readthedocs.io/en/latest/user-guide/auto_sync/)
- [Amazon EKS ApplicationSets](https://docs.aws.amazon.com/eks/latest/userguide/argocd-applicationsets.html)
- [Argo Rollouts ALB traffic management](https://github.com/argoproj/argo-rollouts/blob/master/docs/features/traffic-management/alb.md)
- [Argo Rollouts Prometheus analysis](https://argo-rollouts.readthedocs.io/en/stable/analysis/prometheus/)


---

## 22. Data platform — transactional stores, event streaming, cache, search, lake and recovery

### Beginner walkthrough — choose storage by the question the application asks

#### One database is not the answer to every problem

Meridian uses several data technologies because its services have different access patterns and correctness requirements:

- **Aurora PostgreSQL:** relational transactions, constraints and queries where consistency and relationships matter (orders, inventory, catalogue, identity and the separate payments context).
- **DynamoDB:** key-based, high-scale access patterns with predictable partition/sort-key queries.
- **Valkey:** low-latency cache. It is an optimization, not the authoritative record for an order or payment.
- **OpenSearch:** search and filtering over an indexed view. It can be rebuilt from authoritative data/events.
- **MSK/Kafka:** durable event stream that lets services communicate asynchronously. Events must define schema, key, retention and replay behavior.
- **S3 data lake:** durable object storage for analytics and governed datasets, not a replacement for transactional databases.

For every dataset, document its system of record, owner, classification, writer, readers, retention, encryption key, backup method, RPO/RTO and deletion behavior.

#### Understand the consistency boundaries

A database transaction is not automatically atomic across Aurora, DynamoDB, MSK, cache and search. For example, an order service may commit an order in Aurora and then publish an OrderCreated event. If the database commit succeeds but event publication fails, downstream services miss the event. The transactional outbox pattern writes the business change and an outbox row in the same database transaction; a publisher later delivers the event and marks it processed. Consumers must be idempotent because retries and duplicate delivery are normal distributed-systems behavior.

A cache can be stale. Search is eventually consistent. A Kafka consumer can replay. A database restore can lose writes after its recovery point. These are not implementation bugs by themselves; the design must make them safe and visible.

#### Capacity and connection management

The blueprint's traffic and event figures are platform-level planning inputs. Translate them into per-service read/write rates, payload sizes, hot keys, connection counts, storage growth, retention and peak multipliers. Aurora connection storms often happen when every pod opens a large connection pool during scale-out. Set pool limits, use RDS Proxy where justified, budget connections per service and test failover behavior. DynamoDB partition-key design must distribute load; a single hot key can throttle a table even when aggregate capacity appears sufficient.

#### Schema changes and event evolution

Use expand–migrate–contract for database changes: add backward-compatible schema, deploy code that can work with old and new shape, backfill/dual-read or dual-write carefully, then remove old schema only after every consumer is compatible. Event schemas need compatibility rules and versioned contracts. Never assume rolling back application code can reverse an irreversible data migration.

#### Recovery is more than enabling backups

A backup is useful only if it can be restored within the required RTO and RPO. Cross-Region replication, backup vault isolation, encryption-key access, credentials, network paths, cluster capacity and application validation all matter. A restore test should measure elapsed time and verify business invariants—not just show that an AWS restore API returned success. Payments recovery must also reconcile in-flight authorizations, idempotency keys and processor state before reopening writes.

#### No-deploy exercise and evidence

Create data ownership records and test fixtures for duplicate events, out-of-order events, consumer replay, stale cache, schema compatibility and failed outbox publication. Validate backup policies and restore runbook completeness statically. Mocked tests can prove consumer idempotency logic only if the actual application code is present; otherwise label them as contract tests. They cannot establish Aurora throughput, DynamoDB partition behavior, MSK replication lag or measured RTO/RPO. Those require representative non-production data and timed recovery exercises.

### Execution sequence

1. Assign data ownership and service boundaries, then confirm the sizing baseline in [22.1](#221-data-architecture-and-ownership) and [22.2](#222-sizing-baseline-from-the-blueprint).
2. Define Terraform ownership and state boundaries in [22.3](#223-terraform-ownership-and-module-boundaries).
3. Design Aurora clusters, connection management, database identity and safe schema migration in [22.4](#224-aurora-postgresql--cluster-contract) through [22.7](#227-schema-migration--expand-migrate-contract).
4. Define DynamoDB keys/replication, Valkey cache correctness, OpenSearch derived indexes and MSK event semantics in [22.8](#228-dynamodb--table-and-key-design) through [22.12](#2212-cross-region-event-replication).
5. Define S3 lake layout, lifecycle, immutable backups and restore tests in [22.13](#2213-s3--buckets-lake-layout-and-lifecycle) and [22.14](#2214-backup-immutability-and-restore-testing).
6. Specify regional data failover, observability, access and privacy controls in [22.15](#2215-regional-failover--data-plane-sequence) through [22.18](#2218-no-deploy-validation-and-acceptance-criteria).
7. Stop at the [increment 5 completion gate](#2219-increment-5-completion-gate).


**Purpose:** implement the data layer for a 10-million-user commerce platform without treating every workload as a database problem. Each store has one defined access pattern, owner, consistency model, scaling method, security boundary, backup method and recovery objective.

**No-deploy boundary:** this section is an implementation reference. It does not create AWS resources, database schemas, topics, buckets, replication, secrets or Kubernetes objects. Resource sizes below preserve the blueprint's planning baseline; they must be load-tested and cost-checked before approval.

### 22.1 Data architecture and ownership

| Store | Bounded context / purpose | Primary Region | Standby / recovery | Data authority |
|---|---|---|---|---|
| Aurora PostgreSQL orders | Orders, order items, state history | us-east-1 | Aurora Global Database secondary | Orders service |
| Aurora PostgreSQL inventory | Stock, reservations | us-east-1 | Aurora Global Database secondary | Inventory service |
| Aurora PostgreSQL catalogue | Listings, sellers, prices | us-east-1 | Aurora Global Database secondary | Catalogue service |
| Aurora PostgreSQL identity | User profiles, credentials, consent | us-east-1 | Aurora Global Database secondary | Identity service |
| Aurora PostgreSQL payments | Payment intents, refunds, processor tokens | us-east-1, prod-payments account | Aurora Global Database secondary in payments account | Payments service |
| DynamoDB | Carts, idempotency keys, rate-limit counters | Global table | us-west-2 replica | Owning service per table |
| Valkey sessions-cart | Sessions and cart read-through | us-east-1 | Global Datastore secondary | Session/cart services |
| Valkey hot-cache | Product pages, prices, promotions, search result cache | us-east-1 | Rebuildable / Global Datastore only where justified | Cache-aside clients |
| OpenSearch | Product and seller search | us-east-1 | Cross-cluster replication or snapshot restore | Search indexing pipeline |
| MSK | Order, inventory, catalogue and clickstream events | us-east-1 | MSK Replicator | Event producer owns event contract |
| S3 | Media, lake, logs, backups and state | Service/account-owned buckets | CRR where specified | Data domain / platform owner |

The database boundary is one Aurora cluster per bounded context, not one shared cluster for every microservice. The five clusters are separate security, scaling, backup and operational units. Payment data and its KMS keys, secrets, logs, network paths and backup copies remain in the payments account.

**Source-of-truth rule:** Aurora or DynamoDB owns transactional state. Kafka transports events; it is not a substitute for the transaction database. Valkey and OpenSearch are derived/read-optimized stores and must be rebuildable from authoritative data or snapshots. S3 lake tables are analytical records, not the checkout transaction path.

### 22.2 Sizing baseline from the blueprint

| Component | Primary sizing baseline | Standby baseline / notes |
|---|---|---|
| Aurora orders | Writer db.r7g.4xlarge, 2 same-class readers, I/O-Optimized | Global Database secondary reader; promote and scale after incident |
| Aurora inventory | Writer db.r7g.2xlarge, 2 readers | Global secondary |
| Aurora catalogue | Writer db.r7g.2xlarge, 3 readers | Global secondary |
| Aurora identity | Writer db.r7g.2xlarge, 2 readers | Global secondary |
| Aurora payments | Writer db.r7g.2xlarge, 2 readers, I/O-Optimized | Isolated Global secondary in payments account |
| RDS Proxy | One proxy per orders, catalogue and identity cluster, spread across 3 AZs | Recreate/validate proxy endpoints and IAM in DR |
| Valkey sessions-cart | 3 shards × cache.r7g.xlarge, one primary + two replicas per shard | Global Datastore secondary |
| Valkey hot-cache | 4 shards × cache.r7g.2xlarge, one primary + two replicas per shard | Rebuildable cache; warm after failover |
| OpenSearch | 3 m7g.large.search dedicated masters; 6 r7g.2xlarge.search data nodes, 2/AZ; 12 primary shards, 2 replicas | Cross-cluster replication or restore |
| MSK | 6 kafka.m7g.xlarge brokers, 2/AZ, replication factor 3, tiered storage | Replicator to standby cluster |
| DynamoDB | On-demand global tables, TTL where suitable | Multi-Region replication |

These are not universal AWS recommendations. They are the blueprint's event-safe starting assumptions. Recalculate from measured request rate, data size, write amplification, connection count, hot keys, partition skew, recovery capacity and failover headroom. Keep the surviving Region capable of carrying the committed recovery load; do not assume 30% standby compute can serve 100% traffic without a scale-up step.

### 22.3 Terraform ownership and module boundaries

Use Terraform for AWS data-plane resources and their IAM/network/encryption configuration. Use Argo CD for Kubernetes clients, migrations and ExternalSecret references. Application teams own logical schemas, table access patterns and event contracts; platform owns guardrails, backup policy and shared operational tooling.

~~~text
infra-live/
  prod-apps/
    us-east-1/
      data/
        aurora-orders/
        aurora-inventory/
        aurora-catalogue/
        aurora-identity/
        dynamodb/
        valkey/
        opensearch/
        msk/
        s3-lake/
    us-west-2/
      data-recovery/
  prod-payments/
    us-east-1/data/aurora-payments/
    us-west-2/data-recovery/aurora-payments/
  backup-vault/
    backup-policies/
    vault-lock/
infra-modules/
  aurora-postgresql/
  dynamodb-global-table/
  elasticache-valkey/
  opensearch-domain/
  msk-cluster/
  s3-secure-bucket/
  backup-plan/
~~~

Each live stack has a separate state key, execution role, KMS key policy and account boundary. Avoid a single monolithic Terraform state for all data services. Pin AWS provider and module versions in lockfiles; validate resource arguments against those exact versions. Do not let application CI modify database infrastructure.

### 22.4 Aurora PostgreSQL — cluster contract

Each cluster uses private DB subnets across three AZs, no public accessibility, TLS enforcement, a customer-managed KMS key, deletion protection, backup retention and Performance Insights. Security groups allow the DB port only from the corresponding service workload security group or RDS Proxy. Do not use broad VPC CIDRs as the database ingress rule.

Illustrative Terraform pattern for a cluster module (input names are the module's interface, not a claim that these are direct AWS provider arguments):

~~~hcl
module "orders_aurora" {
  source = "git::https://github.com/meridian/infra-modules.git//aurora-postgresql?ref=v1.4.0"

  name                    = "meridian-orders"
  database_name           = "orders"
  engine_version          = var.approved_aurora_postgresql_version
  instance_class          = "db.r7g.4xlarge"
  reader_instance_classes = ["db.r7g.4xlarge", "db.r7g.4xlarge"]
  subnet_ids              = module.network.database_subnet_ids
  security_group_ids      = [aws_security_group.orders_db.id]
  kms_key_arn             = aws_kms_key.orders_db.arn
  storage_mode            = "io-optimized"

  backup_retention_days   = 35
  deletion_protection     = true
  copy_tags_to_snapshot   = true
  performance_insights    = true
  performance_retention   = 31
  enhanced_monitoring     = 10

  global_database = {
    enabled                = true
    secondary_region       = "us-west-2"
    secondary_reader_class = "db.r7g.4xlarge"
  }
}
~~~

The module must create the cluster, writer and readers, subnet group, parameter group, log exports, monitoring role, alarms, KMS grants, proxy integration where applicable, backup settings and Global Database secondary. Keep primary and secondary Region stacks separate: the secondary resource lifecycle must not accidentally recreate or replace the primary cluster.

Cluster parameter group baseline (validate parameter names and apply methods against the selected Aurora PostgreSQL major version):

~~~hcl
resource "aws_rds_cluster_parameter_group" "orders" {
  name   = "meridian-orders-pg16"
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
~~~

Do not blindly apply the same parameter group to all five databases. Tune statement timeouts, logging and connection behavior per workload; measure query plans and lock contention. Avoid logging credentials, payment data, personal data or full SQL bind values.

**Storage choice:** I/O-Optimized for orders and payments as the blueprint's write-heavy/high-consequence stores; Standard for read-heavy catalogue. Review actual I/O cost share periodically; the blueprint suggests revisiting if I/O exceeds roughly 25% of database spend. Inventory sizing is governed by hot-row contention and reservation correctness, not simply total row count.

### 22.5 Connection management — prevent connection storms

The blueprint warns that 550 pods with a default Hikari pool of 10 would create 5,500 connections at normal peak, rising to 16,000 during a 3x event. That can exhaust PostgreSQL connections even when queries are fast.

Use RDS Proxy for orders, catalogue and identity, and small application pools. The payments path uses a separately designed connection policy inside the payments account; do not assume it inherits a proxy that the blueprint did not specify.

~~~yaml
spring:
  datasource:
    url: jdbc:postgresql://ORDERS_PROXY_ENDPOINT:5432/orders
    hikari:
      maximum-pool-size: 8
      minimum-idle: 2
      connection-timeout: 2000
      max-lifetime: 1500000
      leak-detection-threshold: 20000
  jpa:
    properties:
      hibernate.jdbc.time_zone: UTC
~~~

This is a per-pod starting point, not a fixed value for every service. Calculate the fleet-wide maximum:

**maximum application connections = replicas × pool maximum**

Then model proxy multiplexing, transaction pinning, reader endpoints, background jobs, migrations and failover. A connection proxy cannot multiplex every session feature or long-running transaction. Monitor client connections, database connections, borrow latency, queue depth, connection pinning and rejected connections. For Aurora PostgreSQL, review the documented RDS Proxy pinning conditions: session-state changes such as SET can pin a client session to a database connection and reduce multiplexing. Track DatabaseConnectionsCurrentlySessionPinned and validate the actual ORM/driver behavior under load; do not assume the proxy will reduce every client connection to a small fixed backend pool.

Operational controls:
- Use writer endpoint for writes and reader endpoint only for queries safe against replica lag.
- Keep transactions short; never hold a DB transaction while calling an external payment or shipping API.
- Use bounded retries with jitter only for transient failures; never retry a non-idempotent write blindly.
- Set statement and lock timeouts. Set application request deadlines shorter than upstream timeouts.
- Use PgBouncer only if its transaction/session semantics are understood; do not stack proxies without a reason.
- Migrations use a separate, short-lived database role and a serialized deployment job.
- Application roles have only required schema/table privileges; no superuser, rds_superuser or DDL in normal runtime.

### 22.6 Database authentication, secrets and rotation

Use Secrets Manager for application credentials and External Secrets Operator to project them into the namespace. Secrets are not stored in Git, image layers, Helm values or Terraform state as plaintext. Prefer managed master credentials where supported; application credentials remain separate least-privilege database users.

~~~sql
-- Illustrative orders runtime role; execute through controlled DBA migration.
CREATE ROLE orders_app LOGIN;
GRANT CONNECT ON DATABASE orders TO orders_app;
GRANT USAGE ON SCHEMA app TO orders_app;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA app TO orders_app;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA app TO orders_app;
ALTER DEFAULT PRIVILEGES IN SCHEMA app
  GRANT SELECT, INSERT, UPDATE ON TABLES TO orders_app;
~~~

Do not grant DELETE unless the service's data lifecycle requires it. Do not give the application role DDL. Database grants and default privileges need owner-role testing: PostgreSQL default privileges are scoped to the role creating future objects.

Rotation runbook:
1. Create/rotate a credential in Secrets Manager using the supported RDS rotation mechanism or a tested custom rotation Lambda.
2. Validate the new credential against a separate test connection.
3. Update the secret version; ESO refreshes the Kubernetes projection.
4. Applications reload credentials safely or roll pods in a controlled sequence.
5. Confirm old sessions drain and new sessions authenticate.
6. Revoke the old credential only after a measured overlap period.
7. Alert on rotation failure, stale secret version and authentication errors.

The blueprint's 30-day rotation interval is a target policy, not permission to rotate without testing application reload behavior. Keep break-glass DBA credentials separate, time-bound and audited.

### 22.7 Schema migration — expand, migrate, contract

Use Flyway (or one centrally approved migration framework) as a dedicated Kubernetes Job associated with the release. The job obtains a migration-only database role from Secrets Manager. It is not the application runtime identity.

~~~sql
-- Release N: additive change; old and new app versions both work.
ALTER TABLE app.orders ADD COLUMN fulfillment_state varchar(32);

-- Backfill in bounded batches using a resumable job, not one giant transaction.
-- Release N+1: application writes/reads the new field with compatibility fallback.
-- Release N+2: after old pods and rollback window are gone, remove old representation.
~~~

Rules:
- Expand first; deploy code compatible with both schemas; backfill in bounded batches; switch reads/writes; contract only in a later release.
- Avoid table rewrites, long exclusive locks and unbounded index builds during peak.
- Use CREATE INDEX CONCURRENTLY where supported; migration framework must account for PostgreSQL's transaction restrictions.
- Every migration has timeout, lock_timeout, statement_timeout, expected duration, rollback/forward-fix plan and owner.
- Never assume application rollback can reverse a destructive schema migration.
- Do not run migrations concurrently in every Region. In active-passive, migrate the authoritative primary and verify Global Database replication before enabling the new code in standby.
- Payment schema changes require payment owner and security review.

### 22.8 DynamoDB — table and key design

Use on-demand capacity for spiky carts, idempotency and rate-limit traffic as in the blueprint. Global tables replicate to us-west-2. Enable PITR, encryption with customer-managed KMS keys where required, deletion protection and TTL only for records with a real expiry policy.

Example table contracts:

| Table | Partition key | Sort key | Purpose / access pattern |
|---|---|---|---|
| carts | customer_id | cart_id | Read/update a customer's active carts |
| idempotency | scope#idempotency_key | operation | Return prior result for a retried operation |
| rate-limits | subject#window | counter | Bounded counter; shard hot keys if measured |
| session-index (only if needed) | session_id | created_at | Lookup session metadata |

Avoid hot partitions such as one constant partition key for all customers or a single global counter. Add GSIs only for demonstrated query patterns; every GSI adds write/storage cost and consistency trade-offs. Use sparse indexes for optional access patterns. Project only required attributes.

Illustrative Terraform table pattern:

~~~hcl
resource "aws_dynamodb_table" "idempotency" {
  name         = "meridian-idempotency"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "pk"
  range_key    = "sk"

  attribute {
    name = "pk"
    type = "S"
  }
  attribute {
    name = "sk"
    type = "S"
  }

  ttl {
    attribute_name = "expires_at"
    enabled        = true
  }

  point_in_time_recovery {
    enabled = true
  }

  server_side_encryption {
    enabled     = true
    kms_key_arn = aws_kms_key.dynamodb.arn
  }

  deletion_protection_enabled = true
}
~~~

This table example is a single-Region table pattern; Global Table replicas, stream settings, replica KMS keys and provider-specific replica configuration belong in the multi-Region module. Validate the exact provider schema version before use.

Idempotency behavior:
1. Client sends a stable idempotency key for one logical operation.
2. Service conditionally creates the record with request hash, status and result reference.
3. A duplicate request with the same key and same request hash returns the original result.
4. Same key with a different request hash is rejected as conflict.
5. Expired records are eligible for TTL deletion; TTL deletion is asynchronous, so application logic checks expires_at itself.
6. For payment/order operations, transactionally couple idempotency record and business state where feasible. A TTL table alone does not guarantee exactly-once external side effects.

Global tables are multi-Region active-active at the storage layer, not a magical global transaction. Concurrent writes to the same item can conflict under the configured consistency mode. Choose one writer Region per business entity or implement explicit conflict resolution and idempotency. During a regional incident, route clients to the healthy Region, monitor replication, and prevent stale clients from continuing writes to the old Region. Test global-table behavior and recovery semantics before promising zero data loss.

### 22.9 Valkey — cache tiers and correctness

Separate two cache clusters by purpose.

| Cluster | Blueprint baseline | Data policy |
|---|---|---|
| sessions-cart | 3 shards × cache.r7g.xlarge, one primary + two replicas per shard | Session/cart read-through; Global Datastore secondary |
| hot-cache | 4 shards × cache.r7g.2xlarge, one primary + two replicas per shard | Product/price/promo/search cache; disposable and rebuildable |

Cache-aside pattern:
1. Read from Valkey.
2. On miss, read the authoritative store.
3. Populate with bounded TTL and jitter.
4. On update, commit authoritative transaction first, then invalidate/update cache through an outbox/event.
5. Treat cache as stale/optional; never make cache availability a prerequisite for durable order correctness.

Rules:
- Do not cache payment authorization outcomes as authoritative state.
- Use per-key TTLs; jitter expiration to avoid synchronized stampedes.
- Add request coalescing/single-flight for expensive hot keys.
- Apply bounded retries and circuit breakers; fail open to source only when the source can handle the load.
- Protect against cache penetration with validated negative caching where safe.
- Use versioned keys or event-driven invalidation for price/promotion correctness.
- Never use KEYS or unbounded scans in production request paths; use bounded SCAN for maintenance.
- Use TLS, AUTH/ACL, private subnets, customer-managed KMS encryption at rest and a dedicated security group.
- Monitor evictions, memory fragmentation, hit ratio, command latency, replication lag, CPU and hot shards.
- Warm caches deliberately after failover. Do not assume the secondary contains every hot key or that all cached data is fresh.

Global Datastore replication is asynchronous. The sessions cluster has a seconds-level RPO target; cart durability must still be guaranteed by its authoritative data store, not cache replication.

### 22.10 OpenSearch — search index as a derived view

Blueprint baseline: three dedicated m7g.large.search masters and six r7g.2xlarge.search data nodes, two data nodes per AZ, 12 primary shards and two replicas. About 270 GB primary data is the planning target. Validate shard size, segment count, heap, query profile and ingest throughput; do not keep 12 shards forever if actual index volume changes materially.

Index pipeline:
- Catalogue transaction commits to Aurora.
- Transactional outbox emits a durable CatalogueChanged event.
- MSK carries the event; an idempotent indexer transforms it and writes to OpenSearch.
- Periodic reconciliation compares source-of-truth records and index documents.
- Full reindex builds a versioned index, validates document counts and representative queries, then atomically switches an alias.

~~~text
Aurora catalogue
   └── transactional outbox
         └── MSK catalogue topic
               └── indexer consumer group
                     └── OpenSearch catalogue-vN
                           └── alias: catalogue-read
~~~

Use aliases for zero/low-downtime reindex. Never let application services write directly to the search index as the only copy of catalogue data. Consumers must tolerate duplicate and out-of-order events; compare entity version or event sequence before applying an update.

Security and operations:
- Private VPC endpoints, TLS, fine-grained access control and IAM roles for service access.
- Separate indexer write role from search API read roles.
- No wildcard domain access policy.
- Snapshots hourly to an encrypted S3 repository; replicate snapshot bucket to us-west-2.
- Cross-cluster replication is asynchronous; monitor follower lag and shard health.
- Monitor JVM pressure, CPU, free storage, search latency, rejected requests, indexing latency, shard skew and cluster red/yellow status.
- Reindex is a recovery option, not an excuse to omit snapshots or test restores.

### 22.11 MSK — event backbone and delivery semantics

Blueprint baseline: six kafka.m7g.xlarge brokers, two per AZ, replication factor 3, tiered storage. Expected throughput is about 15 MB/s average and 45 MB/s event peak. Validate broker disk/network, partition count, request rate, retention, compression and consumer fan-out under replay load.

Topic ownership and baseline policy:

| Topic | Producer owner | Consumer examples | Contract |
|---|---|---|---|
| orders.events.v1 | Orders | Inventory, fulfilment, analytics | Order lifecycle events |
| inventory.events.v1 | Inventory | Catalogue availability, checkout | Reservation/stock changes |
| catalogue.events.v1 | Catalogue | Search indexer, cache invalidator | Product/listing changes |
| clickstream.v1 | Edge/event collector | Firehose, analytics | High-volume behavioral events |

Topic names and examples are logical contracts; finalize exact partition counts, retention and payload schemas from measured load. Use a schema registry or equivalent compatibility gate. Enforce backward-compatible schema evolution and reject incompatible producer changes in CI.

Producer/consumer requirements:
- Producers use idempotence and appropriate acknowledgements; replication factor 3 and min.insync.replicas=2 for critical topics.
- Consumers commit offsets only after durable processing; use bounded retries and a dead-letter/re-drive design.
- Delivery is at-least-once in common failure paths. Consumers must be idempotent; do not promise exactly-once across Aurora, Kafka and external payment APIs.
- Use the transactional outbox to atomically commit business state and event intent in Aurora; publish from an outbox relay/CDC connector.
- Keep payment-sensitive events in the payments boundary or publish only tokenized/minimized facts to shared topics after security review.
- Partition by aggregate key (e.g. order ID) when per-aggregate ordering matters; avoid a single global partition key.
- Set retention based on replay and regulatory requirements. Tiered storage is not a substitute for a tested archival and replay policy.
- Use TLS in transit, encryption at rest, IAM/SASL authentication and topic-level ACLs. Separate producer and consumer roles.

### 22.12 Cross-Region event replication

Use MSK Replicator for the order and inventory topics to the us-west-2 standby cluster. Define topic allowlists, consumer group offset synchronization behavior, replication lag alarms, schema compatibility and failover ownership. Do not mirror every topic by default; clickstream can be replayed from source or lake depending on the business need.

Failover must prevent split-brain producers:
1. Incident commander declares primary Region unavailable.
2. Stop or fence producers in the old Region when possible.
3. Confirm target topic replication/lag and select recovery point.
4. Promote consumers and producers in us-west-2 using the approved GitOps change.
5. Resume processing with idempotent consumers and reconciliation.
6. On failback, establish replication direction and reconcile duplicates before resuming primary.

A replicated topic may contain duplicates or lag. Event IDs, aggregate sequence numbers and consumer deduplication are part of the event contract. Never infer successful order processing solely from a Kafka offset.

### 22.13 S3 — buckets, lake layout and lifecycle

Use separate buckets and KMS keys by data class and account. Block all public access, enforce TLS, enable versioning where recovery requires it, use Object Lock for immutable logs/backups, and write access logs to a separate security-owned destination.

| Bucket / class | Content | Protection / lifecycle |
|---|---|---|
| meridian-media-prod | Product images, CloudFront origin | Private origin access, CRR to us-west-2, Intelligent-Tiering after 30 days |
| meridian-lake-raw | Clickstream and CDC from Firehose/MSK | Iceberg tables; 13 months hot then Glacier Instant Retrieval per approved retention |
| meridian-lake-curated | Cleaned, conformed analytics datasets | Partitioned Iceberg, catalogued in Glue |
| meridian-audit-logs | Security and access logs | Object Lock, separate security account |
| meridian-backup-export | Database exports and backup artifacts | Restricted writer, immutable retention, CRR |
| Terraform state buckets | State by account/environment | Versioning, KMS, lock mechanism, strict state access; never mix with application data |

Data lake path convention:

~~~text
s3://meridian-lake-raw/
  source=clickstream/
    event_date=YYYY-MM-DD/hour=HH/
  source=orders-cdc/
    event_date=YYYY-MM-DD/hour=HH/
  source=inventory-cdc/
    event_date=YYYY-MM-DD/hour=HH/
~~~

Use Parquet with compression for analytical files and Apache Iceberg table metadata for schema evolution, snapshots and partition evolution. Avoid tiny files: buffer Firehose/stream delivery to sensible object sizes and compact through scheduled jobs. Partition by query predicates such as event date and source; do not partition by high-cardinality user IDs.

Pipeline:
1. MSK/Firehose delivers raw events to the raw bucket.
2. Glue Data Catalog registers table metadata.
3. Validation jobs check schema, duplicates, late arrivals and PII classification.
4. Curated jobs transform into Iceberg tables.
5. Athena/approved analytics reads curated data through Lake Formation permissions.
6. Retention/lifecycle transitions data according to classification and legal hold.
7. Data quality and pipeline lag metrics alert the owning team.

Do not send payment credentials, authentication secrets or unnecessary personal data to clickstream. Tokenize or redact at collection. Apply Lake Formation/table/column controls and separate analyst roles. S3 object prefixes alone are not a sufficient data authorization boundary.

### 22.14 Backup, immutability and restore testing

Cross-Region replication is not backup: deletion, corruption or malicious writes can replicate. The blueprint therefore adds an isolated backup-vault account with AWS Backup, Vault Lock and daily copies. The production account must not be able to delete or shorten retention of protected recovery points.

| Store | Local protection | Cross-Region | Target RPO / RTO from blueprint |
|---|---|---|---|
| Aurora | PITR 35 days + daily snapshot | Global Database secondary + backup copy | Seconds (typically under 1s lag); managed switchover 1–5 min, unplanned decision-inclusive 15–30 min |
| DynamoDB | PITR 35 days | Global table | Seconds; client failover to healthy Region subject to write/conflict policy |
| Valkey sessions-cart | Daily snapshot | Global Datastore | Seconds for session replication; about 10 min recovery |
| Valkey hot-cache | Rebuild from source | Optional | Cache is disposable; warm after restore |
| OpenSearch | Hourly snapshot to S3 | Replicated snapshot bucket / CCR | About 1h RPO; 60–90 min restore/rebuild target |
| MSK | RF=3 across AZs | MSK Replicator | Seconds to minutes replication; about 10 min service recovery |
| S3 | Versioning, Object Lock where required | CRR + Replication Time Control for designated buckets | 15 min target for buckets configured with RTC |

AWS Backup policy baseline:
- Daily snapshots, 35-day retention for Tier 0/1; monthly recovery points retained for one year where required.
- Copy cross-Region to us-west-2 and cross-account into the isolated backup-vault account.
- Vault Lock compliance mode only after retention/legal requirements and recovery procedures are approved; compliance mode is intentionally difficult or impossible to reverse during the lock period.
- Deny production roles access to delete backup vaults, recovery points, backup plans or Vault Lock settings.
- Keep backup administrator access separate, MFA-protected and monitored.
- Enable PITR for Aurora and DynamoDB within the configured recovery window.
- S3 versioning and Object Lock for critical logs/backups; validate retention and legal holds.

**Restore test schedule**
- Weekly: restore latest Aurora snapshot into isolated staging/recovery account; validate schema, row counts, checksums and application smoke tests.
- Monthly: test DynamoDB point-in-time restore, S3 object recovery, OpenSearch snapshot restore and Valkey recovery.
- Quarterly: full Region failover exercise including Aurora promotion, MSK producer/consumer switch, EKS scale-up, secrets/KMS access, DNS/routing and customer synthetic checkout.
- Every exercise records measured RPO/RTO, missing/duplicate events, manual steps, approver and remediation owner.
- A successful backup job is not evidence of a successful restore.

Blueprint example: an orders database around 4 TB is expected to restore in approximately 45–60 minutes. Treat this as a planning estimate; record measured restore duration for the chosen engine version, instance class, Region and data volume.

### 22.15 Regional failover — data-plane sequence

Meridian is active-passive. Do not implement active-active writes for orders/inventory merely to reduce recovery time; consistency and duplicate side effects are higher risk than the blueprint's 30-minute Tier 0 RTO.

1. Incident commander declares regional failure and authorizes failover; this is a human decision.
2. Fence or stop writes in us-east-1 where possible to prevent split-brain.
3. Confirm Aurora Global Database lag and promote the secondary using the approved managed failover procedure. Payments owner confirms processor/in-flight authorization state before resuming payment writes.
4. Confirm DynamoDB global-table replication and apply the Region write-ownership policy.
5. Switch MSK producers/consumers to replicated topics; reconcile offsets, event IDs and aggregate sequence numbers.
6. Validate Valkey Global Datastore state; warm hot-cache from source data.
7. Verify OpenSearch follower/index health or restore from S3 snapshot.
8. Verify S3 CRR completion for required object prefixes and KMS decrypt access.
9. Apply pre-reviewed GitOps scale-up in us-west-2 (standby is about 30% of primary compute).
10. Route CloudFront origins/traffic through Route 53 Application Recovery Controller routing control or the approved routing mechanism; use the documented 60-second DNS TTL plan where relevant.
11. Run synthetic login, browse, cart, checkout, order status and payment checks.
12. Declare service restored only after business and technical health checks pass.

Failback is a separate planned change. Rebuild the former primary, re-establish replication in the intended direction, reconcile writes and event streams, test, then schedule controlled traffic return. Never automatically fail back immediately after a Region recovers.

### 22.16 Database and data-service observability

Every store has service-level dashboards, capacity signals, data correctness signals and actionable runbooks.

| Store | Critical signals | Page / ticket examples |
|---|---|---|
| Aurora | CPU, memory, free storage, connections, proxy borrow latency, replica lag, deadlocks, slow queries, failover events | Connection exhaustion, replica lag, storage risk, elevated transaction errors |
| DynamoDB | Throttles, consumed capacity, hot partition indicators, system errors, replication latency, conditional failures | Sustained throttling, global replication lag, unexpected write conflicts |
| Valkey | Memory, evictions, hit ratio, p99 command latency, replication lag, hot shard, failover | Eviction surge, primary failover, cache stampede |
| OpenSearch | Cluster status, JVM pressure, free storage, rejected requests, shard skew, indexing/search latency, follower lag | Red cluster, disk watermark, sustained query/indexing regression |
| MSK | Under-replicated partitions, offline partitions, broker disk, bytes in/out, consumer lag, request latency, replication lag | Under-replicated partitions above zero; Tier 0 consumer lag rising for 10 minutes |
| S3/lake | Replication pending bytes/time, failed replication, object age, delivery lag, Glue job failures, data quality failures | CRR SLA breach, pipeline freshness breach, failed compaction/quality run |

Define alerts from service SLOs and measured baselines, not generic CPU thresholds alone. Every alert links to a runbook and has an owner. Alert on data freshness and correctness as well as infrastructure health.

### 22.17 Data access, privacy and compliance guardrails

- Separate production data from dev/staging/perf. Use synthetic or irreversibly masked data outside production.
- Payment data remains in the payments account; never replicate payment secrets or raw sensitive payloads into shared analytics without approved minimization and controls.
- Use IAM database authentication for supported human/admin access where appropriate; application DB users remain least privilege and rotated.
- Use distinct KMS keys for Aurora clusters, DynamoDB tables, Valkey, OpenSearch, MSK, S3 and backup vaults. Key policies permit only required service roles and security administrators.
- Enable CloudTrail data events for sensitive S3 buckets and relevant DynamoDB tables where justified; route audit logs to the security account.
- Apply data classification, retention, deletion and legal-hold policies. TTL is not a compliance deletion guarantee because expiration is asynchronous.
- Mask/tokenize personal and payment-related fields before analytics ingestion. Restrict Lake Formation access at database/table/column/row levels as appropriate.
- Do not use production snapshots to seed developer environments without an approved de-identification pipeline.
- Break-glass DBA access is time-bound, approved, recorded and reviewed.

### 22.17.1 Data-service implementation sequence and account boundaries

The data platform is not one shared database estate. Each data service belongs to a workload account and has an explicit owner, data classification, network boundary, encryption key, backup policy and recovery procedure. The payments data path remains in the payments account. Shared-services may host central telemetry and artifact services, but it must not become a shortcut around payment data isolation.

**Implementation order for each data service**

1. Approve the data owner, classification, residency, retention, RPO/RTO and deletion policy.
2. Create account-local KMS keys and key policies. Separate encryption administrators from data operators.
3. Create private subnets/security groups and VPC endpoints required by the service. Prove no public route or unintended TGW path exists.
4. Create the managed service using a version-pinned Terraform module and account-local state.
5. Configure authentication and authorization before application onboarding. Prefer IAM/database authentication where supported; otherwise use Secrets Manager and tested rotation.
6. Create service-specific tables, schemas, topics, indexes and lifecycle policies. Use migration jobs and infrastructure PRs, not manual console changes.
7. Add service dashboards, alerts, audit logs, backup policy and cross-Region replication.
8. Run functional, authorization-negative, load, restore and failover tests in a disposable environment.
9. Record acceptance evidence and hand ownership to the service squad plus platform/SRE.

A module output is not an application contract. The service team must document connection endpoints, TLS requirements, credentials/identity, timeouts, retry behavior, schema compatibility, data ownership, and failure behavior.

**Recommended state ownership**

| State boundary | Owns | Must not own |
|---|---|---|
| Account/network | VPC, private subnets, routes, endpoints, security groups | DB schemas or application users |
| Data foundation | Aurora/DynamoDB/Valkey/MSK/OpenSearch resources, KMS integration, service-level monitoring | Kubernetes workload releases |
| Data access | IAM roles/policies, database grants, topic ACLs, collection access | Broad account administrator permissions |
| Application schema | Versioned migrations, indexes and table access patterns | Shared network or KMS keys |
| Backup/recovery | Backup plans, vault copies, restore automation and evidence | Routine application release lifecycle |

Do not force all resources into one state because they share a product name. Separate states where ownership, blast radius, lifecycle or provider bootstrap differs.

### 22.17.2 DynamoDB access patterns, idempotency and global-table safety

The blueprint uses DynamoDB for high-volume key-value access and global-table replication. Design tables from access patterns, not from a relational entity diagram. Before writing Terraform, list every query the service needs, its partition key, sort key, expected item size, write/read rate, TTL behavior and consistency requirement.

Example access-pattern record for an order-status table:

| Access pattern | Key design | Consistency / behavior |
|---|---|---|
| Read order by ID | PK = ORDER#<orderId>, SK = META | Strongly consistent local read when immediate confirmation is required |
| List order events | PK = ORDER#<orderId>, SK = EVENT#<timestamp>#<eventId> | Query by order partition; paginate |
| Find customer orders | GSI1PK = CUSTOMER#<customerId>, GSI1SK = CREATED#<timestamp>#<orderId> | Eventual GSI read; do not use for payment authorization |
| Idempotency lookup | PK = IDEMPOTENCY#<clientKey>, SK = REQUEST | Conditional put; retain beyond retry window |
| Expire temporary workflow state | TTL attribute = expiresAt | TTL is asynchronous cleanup, not a correctness timer |

Use conditional writes for idempotency and state transitions. A request with the same idempotency key and same payload returns the stored result; a reused key with a different payload is rejected. Store a payload hash and result reference, not sensitive request contents. TTL cleanup is eventually processed; application logic must check expiresAt itself.

**Global-table design warning:** the blueprint's two-Region pattern is not proof that every table can safely accept concurrent writes in both Regions. DynamoDB MREC replicates asynchronously and uses last-writer-wins conflict resolution at item level; concurrent changes to one item can overwrite one another. MREC is suitable only when the application can tolerate that behavior or enforces single-Region write ownership per entity. If the business requires stronger cross-Region consistency, evaluate MRSC's three-Region/witness requirements and latency/cost implications as a separate architecture decision; do not silently assume MRSC fits the two-Region Meridian topology. See [AWS global-table consistency modes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html) and [MREC design guidance](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-global-table-design.html).

For the active-passive blueprint, route writes for an entity to one designated writer Region. Keep the writer Region in a durable control-plane configuration and include a failover epoch/fencing token in state transitions where duplicate writers could cause business harm. The failover runbook must explicitly transfer writer ownership; a DNS change alone is not a data consistency mechanism.

Illustrative Terraform contract (module interface; verify exact AWS provider schema and module implementation before use):

~~~hcl
module "orders_table" {
  source = "git::https://github.com/meridian/infra-modules.git//dynamodb-global-table?ref=REVIEWED_MODULE_TAG"

  name                       = "orders"
  billing_mode               = "PAY_PER_REQUEST"
  hash_key                   = "PK"
  range_key                  = "SK"
  point_in_time_recovery     = true
  deletion_protection        = true
  server_side_encryption_key = aws_kms_key.orders_dynamodb.arn
  replicas                   = ["us-east-1", "us-west-2"]
  ttl_attribute              = "expiresAt"
  stream_enabled             = true
  stream_view_type           = "NEW_AND_OLD_IMAGES"
}
~~~

Do not enable streams, TTL or GSIs without documenting their consumer and cost. For each GSI, model the write amplification and hot-key risk. Use on-demand capacity during uncertain early traffic, then evaluate provisioned capacity with autoscaling only after workload data exists. Alarm on throttled requests, consumed capacity, system errors, conditional-check failures and replication latency.

### 22.17.3 MSK event contract, outbox and replay safety

Kafka is an event log, not a distributed transaction manager. The producer must not commit a database order and then publish an event in a separate unprotected step: a crash between those operations creates missing or duplicate events.

Use the transactional outbox pattern:
1. In one Aurora transaction, update the business record and insert an outbox row with a globally unique event ID, aggregate ID, aggregate version, event type and schema version.
2. A CDC publisher reads committed outbox rows and publishes to the approved MSK topic.
3. The consumer stores the processed event ID (or aggregate version) with its own state change in one transaction.
4. Duplicate deliveries are harmless because the consumer checks the event ID/sequence before applying side effects.
5. Outbox rows are retained until the publisher's confirmed progress and retention policy allow cleanup.

Do not claim end-to-end exactly-once delivery across Aurora, Kafka, consumers and external APIs. Design for at-least-once delivery with idempotent processing. Kafka producer idempotence and transactions improve Kafka-side guarantees, but they do not make an external payment API part of the same atomic transaction.

**Topic contract**

| Setting | Design rule |
|---|---|
| Partition key | Aggregate ID (for example orderId) to preserve per-order ordering |
| Replication factor | 3 across AZs for production topics |
| min.insync.replicas | 2 for critical topics; producer acks=all |
| Retention | Business/replay requirement, not an arbitrary default |
| Schema | Versioned Avro/Protobuf/JSON Schema with compatibility checks |
| ACL | Service-specific topic read/write identity; no shared superuser |
| Consumer group | Stable service identity; monitor lag and rebalance churn |
| PII | Avoid sensitive payloads; use references to controlled data stores |

Illustrative topic configuration (apply through the approved Kafka administration path and verify broker-version support):

~~~properties
cleanup.policy=delete
retention.ms=604800000
min.insync.replicas=2
max.message.bytes=1048576
unclean.leader.election.enable=false
~~~

Producer configuration should use idempotence, acks=all, bounded retries and delivery timeout. Consumer handlers must commit offsets only after durable side effects are committed. For long-running handlers, pause/resume partitions and bound in-flight work; do not let a single poison message block a partition forever. Send invalid messages to a controlled DLQ with original topic/partition/offset, schema version and failure reason, while excluding secrets and personal data.

**Cross-Region MSK Replicator is asynchronous.** Replicated topics do not guarantee that a consumer's exact offset or every in-flight record has arrived at the target Region at failover time. Use stable event IDs and aggregate versions, measure replication lag, define replay windows and reconcile duplicates/gaps after promotion. The failover procedure must switch producer and consumer ownership and prevent both Regions from executing the same business side effects.

### 22.17.4 Valkey and OpenSearch correctness boundaries

**Valkey**
- Cache-aside is the default: read cache, fetch source of truth on miss, populate with a bounded TTL.
- Invalidate or version cache entries after committed writes. Do not treat cache eviction as data loss.
- Use TTL jitter to avoid synchronized expiration and stampedes.
- Protect hot keys with request coalescing, bounded concurrency and fallback behavior.
- Use separate key prefixes and ACL identities by service; no shared unrestricted default user.
- Do not store payment secrets or authoritative order state only in cache.
- For session/cart Global Datastore, define conflict and session ownership behavior; test replication lag and stale reads before regional promotion.
- Capacity planning includes memory fragmentation, replicas, failover overhead and reserved headroom—not just logical dataset size.

**OpenSearch**
- Treat search indexes as derived data. Aurora/DynamoDB/event streams remain the authoritative source.
- Use deterministic document IDs and version/sequence controls so replay is idempotent.
- Define index templates, shard/replica counts, refresh interval and rollover/retention based on measured data volume and query patterns.
- Prefer alias-based reindex: build new versioned index, backfill, dual-write or replay changes, compare counts/sample queries, atomically switch read alias, retain old index for rollback.
- Do not perform destructive in-place mapping changes. A field type change generally requires a new index and reindex.
- Protect domain access with IAM/SAML/approved fine-grained access controls and private network policy.
- Snapshot to S3 and test restores; cross-Region replication or a replicated snapshot bucket does not replace a restore drill.

### 22.17.5 Data-service acceptance tests and evidence

For each database, stream, cache and search domain, test both successful behavior and the failure boundary.

| Test | Expected result | Evidence |
|---|---|---|
| Unapproved namespace connects to Aurora | Denied at network and database authorization layers | Security-group review, DB audit and negative connection result |
| Runtime DB role attempts DDL or DELETE | Denied unless explicitly approved for that service | SQL test output and grants snapshot |
| Expired/rotated DB credential | New credential works; old credential rejected after overlap | Rotation log and authentication evidence |
| Duplicate order command | One business order; repeated request returns same result | Idempotency record and integration test |
| Concurrent state transition | Conditional write prevents invalid transition | Test report and conditional-failure metric |
| MREC simultaneous write conflict | Behavior matches documented single-writer policy; conflict surfaced/reconciled | Conflict simulation and audit record |
| Kafka duplicate event | Consumer side effect occurs once | Processed-event ledger and consumer test |
| Kafka poison event | Bounded retry, DLQ evidence, partition continues safely | DLQ sample without sensitive data |
| MSK Region replication lag | Alert fires before RPO is breached | Lag metric and alert test |
| Valkey eviction/outage | Source-of-truth fallback preserves correctness | Cache-failure test |
| OpenSearch rebuild | New index reconciles before alias switch | Document-count/query comparison |
| Backup restore | Restored data passes integrity and application checks | Restore report and measured RTO/RPO |

A test is complete only when the expected result, observed result, timestamp, environment, commit/module version, evidence location and owner are recorded.

### 22.17.6 Data privacy and regulated-data handling

Classify fields before they enter logs, Kafka events, search documents, caches or analytics. Use tokenization or opaque references for payment data; do not copy cardholder data into generic logs, traces, search indexes or data lake raw zones. Data minimization is stronger than trying to redact every downstream copy.

For each data class, define:
- allowed storage services and Regions;
- encryption key owner and authorized decrypt principals;
- access approval and audit requirements;
- retention, deletion and legal-hold rules;
- backup retention and deletion semantics;
- masking/tokenization requirements for nonproduction;
- subject-access and deletion workflow where applicable;
- evidence required for PCI DSS, privacy and SOC 2 control testing.

The platform team supplies controls and evidence; the data owner and compliance/security functions approve classification and retention. This guide is not a compliance attestation.

### 22.18 No-deploy validation and acceptance criteria

Static validation (no AWS credentials):
- Validate Terraform formatting, provider lockfiles, module versions and plan schema.
- Check all database subnet groups are private and span required AZs.
- Reject public DB endpoints and security groups open to 0.0.0.0/0 or broad VPC ranges.
- Assert one Aurora cluster per bounded context and payments account isolation.
- Assert KMS encryption, deletion protection, backup retention and log exports.
- Validate DB role grants: no runtime superuser/DDL and no unapproved DELETE.
- Calculate maximum app connection count from pod replicas × pool size; compare against proxy/cluster limits.
- Validate migration jobs are serialized, use migration-only credentials and follow expand/contract policy.
- Check DynamoDB keys, TTL semantics, PITR, encryption and global replica configuration.
- Test idempotency behavior for duplicate and conflicting request hashes.
- Assert cache clients have TTLs, bounded timeouts and source-of-truth fallback; reject payment correctness depending on cache.
- Validate OpenSearch index templates, shard policy, aliases, snapshot repository and role separation.
- Validate MSK topic ACLs, replication factor, min ISR, schema compatibility and consumer idempotency fixtures.
- Check S3 public access block, TLS policy, KMS, versioning, Object Lock, lifecycle and replication rules.
- Verify lake schemas, PII classification, partition strategy, compaction and Lake Formation grants.
- Assert backup vault is cross-account, immutable under approved lock policy and inaccessible to production deletion roles.
- Validate runbook ownership, restore cadence and RPO/RTO measurement fields.

Live acceptance tests required before production:
- Load-test Aurora writer/readers and proxy at normal and 3x event load, including one-AZ loss and writer failover.
- Demonstrate no connection storm when 550 pods scale and validate proxy pinning/borrow latency.
- Run concurrent inventory reservation tests to prove no oversell under hot-key contention.
- Verify payment DB isolation and credential rotation without service interruption.
- Test DynamoDB hot-key behavior, idempotency replay, TTL handling and cross-Region conflict recovery.
- Fail over Valkey Global Datastore and verify session recovery; prove carts remain correct from durable storage.
- Rebuild OpenSearch from snapshot and from catalogue events; compare document counts and representative query quality.
- Kill MSK brokers, replay consumer offsets and validate duplicate-safe outbox processing.
- Restore S3 objects and Iceberg tables; validate retention, Object Lock and replication.
- Restore Aurora to isolated account and measure time; test backup-vault recovery with production credentials denied.
- Execute full Region failover and failback with business synthetic checks.
- Verify the measured RPO/RTO meets Tier 0/1 objectives; record evidence and remediation.

### 22.19 Increment 5 completion gate

- Five Aurora bounded-context clusters are isolated and correctly owned; payments stays in prod-payments.
- Writer/readers, I/O mode, proxy, parameter groups and monitoring match the approved workload profiles.
- Fleet connection math and proxy behavior are load-tested; Hikari pools remain bounded.
- Secrets rotation and migration role separation are tested.
- Expand/migrate/contract schema process supports safe application rollback.
- DynamoDB access patterns, idempotency, hot-key controls, PITR and Global Table semantics are tested.
- Valkey is treated as a cache/session layer, never the durable order/payment authority.
- OpenSearch is rebuildable from events/source and has tested snapshots.
- MSK topic contracts, outbox, consumer idempotency, replication and failover are tested.
- S3 lake, Iceberg, Glue/Athena, lifecycle, data governance and PII controls are implemented.
- Cross-account immutable backups and recurring restore drills meet measured objectives.
- Full active-passive data-plane failover and failback are rehearsed.
- No AWS resources, database writes, buckets, tables, topics, snapshots or live recovery actions were created or executed by this documentation increment.

**Status:** data-store architecture, ownership, baseline sizing, implementation patterns, security, backup, restore, failover and acceptance gates documented. The Terraform snippets are illustrative module contracts unless stated otherwise; they have not been provider-validated or applied. Load tests, restore tests, replication measurements and live DR drills remain outstanding.

### 22.20 Primary references

- [Amazon Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)
- [Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html)
- [Aurora PostgreSQL parameter groups](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Reference.ParameterGroups.html)
- [Amazon DynamoDB global tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html)
- [DynamoDB point-in-time recovery](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery.html)
- [ElastiCache Global Datastore](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Redis-Global-Datastore.html)
- [Amazon OpenSearch Service cross-cluster replication](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/replication.html)
- [Amazon MSK Replicator](https://docs.aws.amazon.com/msk/latest/developerguide/msk-replicator.html)
- [Amazon MSK IAM access control](https://docs.aws.amazon.com/msk/latest/developerguide/iam-authentication.html)
- [Amazon S3 replication time control](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-time-control.html)
- [AWS Backup Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html)
- [AWS Lake Formation permissions](https://docs.aws.amazon.com/lake-formation/latest/dg/lf-permissions-reference.html)


---

## 23. Observability, reliability operations, FinOps and the run model

### Beginner walkthrough — operate the service, not just the dashboards

#### Observability answers three different questions

- **Metrics:** how much, how often, how long, how many? Examples: request rate, error ratio, p95 latency, queue lag and pod restarts.
- **Logs:** what happened in an individual operation? Logs should be structured and carry correlation identifiers, but must not expose secrets, payment data or unnecessary personal information.
- **Traces:** where did a request spend time across service boundaries? Trace context must propagate through HTTP and messaging paths.

Metrics tell you that a service is unhealthy; logs and traces help explain why. None of these signals is useful if timestamps, service names, environment labels and trace IDs are inconsistent.

#### Start with user journeys and SLOs

An SLI is a measured indicator of service behavior, such as the percentage of successful checkout requests or the latency of a search request. An SLO is the target for that indicator over a defined window. An SLA is an external commitment and should not be casually equated with an internal SLO.

Define SLIs from critical user journeys—login, browse, cart, checkout, payment authorization and order status—rather than starting with whichever infrastructure metrics are easiest to collect. For each SLO specify numerator, denominator, exclusions, window, target, data source and owner. An error budget is the amount of unreliability allowed by the SLO; burning it quickly should change release and operational decisions.

#### Understand the telemetry path

Application instrumentation emits OpenTelemetry signals. Collectors receive, batch, enrich and export telemetry to the appropriate backends: metrics to AMP, dashboards through Managed Grafana, traces to Tempo and searchable logs to OpenSearch or the approved log platform. Each hop needs capacity, authentication, retry/queue behavior, sampling policy, retention and monitoring. The collector is itself production software and needs resource limits, redundancy and alerts.

The blueprint's ~12M active-series figure is a planning estimate. Cardinality grows when labels contain unbounded values such as user IDs, order IDs, raw URLs or request IDs. Keep those values in logs/traces where appropriate, not metric labels. Set cardinality budgets and test dashboards/alerts against representative traffic.

#### Alerts should cause an action

An alert needs a symptom, customer impact, severity, owner, runbook, notification route and expected response. Page on actionable symptoms and user-impacting conditions; use tickets or dashboards for lower-priority trends. Alerting on every pod restart creates noise and trains responders to ignore pages. Test the full route from rule evaluation through notification and acknowledgement.

#### Incident response and recovery

During an incident, establish an incident commander, communications lead and technical leads. Confirm impact, preserve a timeline, choose safe mitigations, communicate status and record decisions. A runbook must distinguish read-only diagnostics from mutating commands and state the approval needed for each action. After recovery, write a blameless review with contributing factors, detection gaps and tracked corrective actions.

#### FinOps is part of the operating model

Tagging alone does not create cost accountability. Allocate shared costs using an agreed model, track unit economics (for example, cost per order or per 1,000 checkout requests), set budgets and anomaly alerts, and review idle capacity, data transfer, NAT, logs, metrics retention and peak-event commitments. Cost reduction must not silently violate SLOs, recovery objectives or security controls.

#### No-deploy exercise and evidence

Use sample metric series and synthetic alert events to test SLO arithmetic, burn-rate alert expressions, routing rules and dashboard queries. Check that high-cardinality labels are rejected or normalized. Review a tabletop incident and record who owns each action. These exercises validate configuration and operational readiness artifacts; they do not prove telemetry delivery, alert latency, responder availability or actual recovery time. Those require an integrated non-production exercise and recurring game days.

### Execution sequence

1. Define service objectives, operational ownership and regional signal boundaries in [23.1](#231-operating-objectives-and-ownership) and [23.2](#232-signal-architecture-and-regional-boundaries).
2. Specify collection pipelines, telemetry contracts and cardinality controls in [23.3](#233-collection-pipeline-and-data-contracts) and [23.4](#234-metrics-cardinality-and-retention-controls).
3. Define SLIs/SLOs, alert routing, dashboards, logs, traces and synthetic monitoring in [23.5](#235-service-level-indicators-and-objectives) through [23.9](#239-synthetic-and-real-user-monitoring).
4. Establish incident response, service runbooks and change safety in [23.10](#2310-incident-response-operating-model) through [23.12](#2312-change-management-and-release-safety).
5. Implement cost allocation, optimization and peak-event capacity controls in [23.13](#2313-finops-allocation-and-showback) through [23.17](#2317-operational-calendar).
6. Review the [acceptance gates](#2318-acceptance-gates) and [no-deploy validation plan](#2319-validation-plan-no-deployment) before declaring the operating model designed.


This section turns the blueprint's monitoring and operating model into an implementable operating contract for the nine-cluster production fleet, 45 services, 14 product squads, 10-person platform team and two-Region production footprint. This is a documentation/configuration reference. No AWS resources, alert routes, dashboards, PagerDuty services or workloads are created by this change.

### 23.1 Operating objectives and ownership

Observability answers whether customers are affected, which service boundary is failing, and whether the platform is consuming its reliability budget. It is not a collection of CPU dashboards.

| Capability | Accountable owner | Responsible operator | Evidence |
|---|---|---|---|
| Service SLO, alerts, runbook and dashboard | Product squad | Service on-call | SLO report, alert tests, runbook |
| EKS, network, Argo CD and shared telemetry | Platform engineering | Platform on-call | Fleet dashboards, upgrade and incident records |
| Detection engineering and security response | Security | Security on-call | Findings, response timeline, audit evidence |
| Cost allocation and budgets | Platform + Finance | FinOps owner and squad leads | CUR-backed showback, budget alerts |
| SEV coordination and customer communications | Incident commander | Named incident roles | Timeline, status updates, post-incident review |

Every service must have a catalogue record containing service name, owning squad, technical owner, tier, repository, production namespaces/clusters, SLO dashboard, service dashboard, alert route, runbook, dependency map, data classification, cost centre and escalation policy. Missing ownership is a launch blocker.

Start with a version-controlled catalog-info.yaml in each service repository and a small service-template workflow. A Backstage deployment is optional; it is not a prerequisite for having a service catalogue.

### 23.2 Signal architecture and regional boundaries

The selected stack follows the blueprint:

- **Metrics:** Amazon Managed Service for Prometheus (AMP), with PromQL recording and alerting rules.
- **Dashboards:** Amazon Managed Grafana with federated SSO and folder/team permissions.
- **Logs:** CloudWatch Logs for AWS control-plane/service logs; OpenSearch for searchable application logs; S3 for governed cold retention.
- **Traces:** OpenTelemetry SDKs and collectors; Tempo on S3-backed storage as the selected trace backend. X-Ray is a valid managed alternative, but do not operate both as duplicate primary backends without a defined reason.
- **Collection:** OpenTelemetry Collector as a DaemonSet for node-local collection and a horizontally scaled gateway Deployment for processing/export.
- **Alert delivery:** AMP/Alertmanager or Grafana alerting with a single intentional evaluation path, routed to PagerDuty and Slack.
- **External checks:** CloudWatch Synthetics from three Regions/locations for customer journeys; CloudWatch RUM for browser performance and JavaScript errors.

The primary Region is us-east-1; us-west-2 is warm standby. Keep regional telemetry ingestion available in each Region so a primary-Region outage does not erase the signals needed to operate DR. Cross-Region dashboards may query both Regions, but application telemetry should not depend on a single central collector or a cross-Region network path.

The PDF's approximately 12 million active-series planning estimate is a capacity hypothesis, not a quota or a reason to emit high-cardinality labels. Measure actual series, sample rate, query load and ingestion cost during load tests.

### 23.3 Collection pipeline and data contracts

~~~text
Application SDK / Prometheus endpoint / node and AWS telemetry
                         |
              OTel Collector DaemonSet
          (batch, enrich, redact, filter)
                         |
            regional OTel gateway tier
          (HPA, queue, retry, memory limit)
              /          |           \
             /           |            \
          AMP          Tempo       log pipeline
       metrics         traces      CloudWatch /
                                    OpenSearch
                                         |
                                    S3 lifecycle
~~~

Collector responsibilities:

1. Attach stable resource attributes: service.name, service.namespace, deployment.environment, service.version, cloud.region, cloud.account.id, k8s.cluster.name, k8s.namespace.name and team.
2. Add trace context to logs where the application emits it; never use trace IDs, request IDs, user IDs, email addresses, order IDs or session IDs as metric labels.
3. Apply batch processors and bounded memory limits. Configure exporter queues and retry policies with finite limits so an unavailable backend cannot exhaust node memory.
4. Redact credentials, payment data, authentication headers, personal data and request bodies before export. Treat telemetry as potentially sensitive data.
5. Drop known noisy metrics and debug logs at source/collector only after confirming they are not required for security, billing or incident investigation.
6. Export collector self-telemetry and alert on queue saturation, refused spans, dropped records, exporter failures and memory pressure.

Use DaemonSets for node-local receivers and host/container context. Use gateway Deployments for tail sampling, central redaction, routing and backend export. Gateways require multiple replicas across AZs, a disruption budget, autoscaling and bounded queues. Avoid a single collector Deployment as a fleet-wide single point of failure.

A representative collector processor fragment (illustrative; validate component names and syntax against the pinned Collector distribution):

~~~yaml
processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512
    spike_limit_mib: 128
  batch:
    timeout: 5s
    send_batch_size: 8192
  attributes:
    actions:
      - key: http.request.header.authorization
        action: delete
~~~

Do not assume deleting a few attributes makes all telemetry safe. Establish an allowlist for exported attributes and test redaction using synthetic secrets and personal-data fixtures. Keep secrets out of collector configuration and use workload identity for AWS authentication.

### 23.4 Metrics cardinality and retention controls

Metric cardinality is a production cost and availability concern. Enforce these rules in service templates and code review:

- Allowed dimensions are bounded identifiers such as service, environment, Region, cluster, namespace, route template, status class and dependency name.
- Route labels must be templates such as /orders/{orderId}, never concrete paths.
- No unbounded labels: customer, account, user, email, IP, cart, order, trace, request or raw URL.
- Prefer histogram buckets appropriate to the SLO; do not create a unique histogram per tenant.
- Export business metrics as aggregate counters/gauges (orders accepted, payment authorization outcomes, queue age), not customer-level event streams.
- Set per-service metric budgets and alert on sudden series growth.

AMP retention is configured at workspace level. Current AWS documentation states 150 days by default and permits configuration up to 1,095 days; verify the selected retention against compliance and cost requirements before provisioning. Do not hard-code a retention claim into a module without checking the current service setting. See [AMP ingestion and retention](https://docs.aws.amazon.com/prometheus/latest/userguide/AMP-ingest-methods.html).

For each workspace, track active series, samples ingested, ingestion rate, rejected samples, query volume and estimated cost. A sudden series increase should alert before it creates a large bill or query degradation.

### 23.5 Service-level indicators and objectives

Define SLIs from customer-visible behavior and measure them at the edge and service boundary. Example initial objectives below are design targets; service owners must validate them against business requirements and dependency capabilities before adoption.

| Service tier | Availability objective | Latency objective | Error budget |
|---|---:|---|---|
| Tier 0 checkout, payments, login | 99.95% monthly | p95 under 300 ms for synchronous API paths; journey-specific | 0.05% |
| Tier 1 core commerce | 99.9% monthly | p95 under 500 ms for critical API paths | 0.1% |
| Tier 2 supporting | 99.5% monthly | Defined per user journey | 0.5% |
| Tier 3 internal/batch | Completion objective | Deadline/age objective | Defined per workload |

Do not apply one latency target to every endpoint. A payment authorization, catalogue search and overnight data export have different user expectations.

Example SLI recording rules (replace illustrative metric names with the service's actual instrumentation contract):

~~~yaml
groups:
  - name: checkout-sli
    interval: 30s
    rules:
      - record: service:http_requests:rate5m
        expr: sum by (service, route) (rate(http_server_requests_total[5m]))
      - record: service:http_errors:ratio5m
        expr: |
          sum by (service, route) (
            rate(http_server_requests_total{status_class=~"5xx"}[5m])
          )
          /
          clamp_min(
            sum by (service, route) (rate(http_server_requests_total[5m])),
            1
          )
~~~

Availability should be based on eligible customer requests and agreed exclusions, not pod readiness alone. A pod can be healthy while checkout is unusable because a payment provider or database dependency is failing.

Use multi-window, multi-burn-rate alerting for fast and slow budget consumption. A page means action is needed now; a ticket means investigate during working hours. Alert on symptoms (checkout failure rate, payment authorization latency, login success), then use saturation and dependency alerts to localize the cause.

Example policy intent:

- Fast burn: page the owning squad and platform on-call for Tier 0.
- Slow burn: create a ticket and notify the service owner.
- Error budget exhausted: pause routine feature releases for that service; allow reliability fixes and approved emergency changes.
- Repeated false-positive alert: fix the alert or remove it; do not train responders to ignore pages.

### 23.6 Alert routing and noise management

Every alert rule includes service, squad, tier, severity, runbook_url and a concise summary. Alert routes must map to a real owning rotation. An alert with no owner or runbook is not production-ready.

| Severity | Route | Expected response |
|---|---|---|
| Page / SEV1 | Service primary + platform primary; escalate per policy | Immediate acknowledgement |
| Page / SEV2 | Owning squad primary; platform if shared dependency | Immediate during on-call |
| Ticket / SEV3 | Squad queue | Business-hours triage |
| Informational | Dashboard/event stream | No page |

Group alerts by incident fingerprint and dependency to avoid paging every service for one shared outage. Use inhibition so a regional network or cluster outage suppresses derivative pod-level pages. Keep security detections on the security route; do not bury them in application noise.

Blueprint escalation policy: after 5 minutes without acknowledgement, page the secondary; after 15 minutes, escalate to the squad lead; after 30 minutes for Tier 0, escalate to the director. Treat these as policy targets to configure and test in the incident-management system, not as a claim that integrations already exist.

Operational alert tests must verify correct service/team labels, primary and secondary routing, acknowledgement and escalation, deduplication and inhibition, recovery notification, no secret/customer data in notifications, and working runbook/dashboard links.

### 23.7 Dashboards: standard set

Provide a consistent folder structure in Managed Grafana:

1. **Executive service health:** Tier 0 SLOs, active incidents, error-budget burn, customer journey synthetic checks.
2. **Service golden signals:** request rate, errors, latency percentiles, saturation, dependency latency and deploy annotations.
3. **EKS fleet:** API server health, node readiness, pending pods, pod restarts, HPA/KEDA state, Karpenter provisioning, CNI/IP pressure, DNS, storage and ingress.
4. **Data stores:** Aurora connections/replica lag/locks/storage, DynamoDB throttles and consumed capacity, MSK consumer lag/under-replicated partitions, Valkey evictions/memory, OpenSearch cluster health and indexing pressure.
5. **Delivery:** deployment frequency, lead time, change failure rate, rollback time, Argo sync health and Rollouts analysis outcomes.
6. **Telemetry health and cost:** collector queues/drops, AMP series and ingestion, log ingestion volume, trace sampling and storage growth.
7. **FinOps:** account/squad spend, forecast, shared-cost allocation, cost per order and cost per service.

Dashboards should link to the runbook, deployment and relevant traces/log searches. Add deployment annotations from Argo CD/Rollouts so latency and error changes can be correlated with releases. Restrict dashboards containing sensitive operational data through folder permissions and SSO groups.

### 23.8 Logging and trace conventions

Application logs are structured JSON to stdout/stderr. Required fields: timestamp, severity, service, environment, version, Region, trace ID, span ID, event name and a bounded error code. Do not log authorization headers, passwords, payment credentials, full card data, session tokens, full request/response bodies or unnecessary personal data.

Retention follows the blueprint's tiering intent: 14 days hot searchable, one year cold in S3, with longer or shorter retention only where legal, security and business requirements demand it. Configure explicit retention on every CloudWatch log group; never rely on an accidental never-expire default. Apply S3 lifecycle, encryption, access logging and object-lock controls where required by the data class.

Trace sampling must preserve errors and high-latency traces while sampling ordinary high-volume success traffic. Tail sampling belongs in the gateway tier and must be capacity-tested. Sampling policy is not a substitute for keeping audit/security events. Ensure trace propagation across HTTP and messaging boundaries, including Kafka headers and asynchronous outbox events.

### 23.9 Synthetic and real-user monitoring

CloudWatch Synthetics should exercise the customer journey from three independent locations/Regions. The checkout canary uses a dedicated synthetic account, non-production-safe payment method and test catalogue; it must never create real orders or charge real payment instruments. Keep secrets in a managed secret store and rotate them.

Measure at least landing page/catalogue availability, login success, cart update, checkout initiation, payment sandbox authorization and order confirmation visibility.

RUM collects Web Vitals and JavaScript errors with consent/privacy controls appropriate to the application. Do not capture form contents, credentials or personal fields. Correlate frontend sessions to backend traces only through privacy-reviewed pseudonymous identifiers.

### 23.10 Incident response operating model

The operating model is designed for 14 product squads, a 10-person platform team and a four-person security rotation. Each squad owns its services end to end: code, pipeline, dashboard, alerts, runbook, on-call and cost. Platform owns shared infrastructure and golden paths; it does not become the default owner of application defects.

Each squad maintains a primary and secondary one-week rotation. A rotation should normally have at least six trained participants; smaller squads pair with a compatible squad. Platform has a separate primary/secondary rotation for EKS, network, CI and Argo CD. Security maintains its own rotation. New responders shadow a complete rotation before taking the pager alone.

| Severity | Definition | Response and updates |
|---|---|---|
| SEV1 | Checkout, payments or login unavailable for a significant user share; confirmed material data/security breach | Incident commander, platform and affected squads; war room; executive notification; update every 15 minutes |
| SEV2 | Major feature degraded or Tier 0 SLO burning rapidly | Squad + platform as needed; update every 30 minutes |
| SEV3 | Limited impact with workaround | Squad business-hours response; daily update |

SEV1/SEV2 roles:
- **Incident commander:** coordinates, sets priorities and makes escalation decisions; does not become the primary debugger.
- **Operations lead:** coordinates technical mitigation and delegates work.
- **Communications lead:** status page, customer/support updates and internal cadence.
- **Scribe:** timeline, decisions, evidence and action items.

Principles: declare early and downgrade later; mitigate customer impact before root-cause analysis; communicate on schedule even when there is no material update; preserve evidence; never make destructive changes without the incident commander/operations lead understanding the risk.

### 23.11 Incident runbook skeleton

~~~markdown
# <Service> - <symptom>

## Impact
- Customer journey affected:
- Tier and SLO:
- Known blast radius:

## First five minutes
1. Acknowledge page and declare severity.
2. Open incident channel and assign commander/operations/scribe.
3. Check service SLO, synthetic checks and latest deployment.
4. Check dependency health and regional status.
5. Mitigate using the approved rollback, feature-flag or failover path.

## Diagnostics
- Service dashboard:
- Logs query:
- Trace search:
- Argo CD application:
- Dependency dashboards:

## Safe mitigations
- Roll back to known-good immutable digest.
- Disable the affected feature flag if approved.
- Shift traffic only through the documented routing procedure.
- Do not manually edit GitOps-owned resources.

## Recovery
- Verify customer journey from synthetic checks.
- Confirm error rate and latency return to SLO.
- Confirm queues drain and data consistency checks pass.
- Communicate resolution and monitor for recurrence.

## Follow-up
- Timeline and evidence:
- Root cause and contributing factors:
- Corrective actions, owners and due dates:
~~~

The runbook must state which actions are safe, which require approval, and which are prohibited. Database failover, payment replay, irreversible data repair and security containment require service-specific instructions and explicit authorization boundaries.

### 23.12 Change management and release safety

Routine production releases run on weekdays from 09:00 to 15:00 Eastern, with no Friday afternoon releases and a freeze during peak events. Tier 0 emergency hotfixes use a documented emergency change path with incident/change record, named approver and post-change review.

Never deploy both Regions simultaneously. Deploy to the primary Region, observe the bake window and SLOs, then promote to us-west-2. Canary analysis must stop promotion automatically when error, latency or saturation thresholds fail. A rollback restores a known-good image digest and compatible configuration; database schema changes must use expand/contract migration patterns so rollback does not require an unsafe reverse migration.

Argo CD owns desired state. A manual kubectl edit is not the normal hotfix mechanism and will be reconciled away. Emergency changes must be represented in Git immediately through the approved break-glass process and audited.

### 23.13 FinOps allocation and showback

Mandatory resource tags: env, service, squad, tier, data-class, cost-center. Enforce tags in Terraform policy checks and account guardrails where supported. EKS shared-node costs use split cost allocation data so costs can be attributed by pod CPU and memory requests.

Use the data-lake account as the central cost-analysis location:
- AWS Cost and Usage Report (CUR) 2.0 export;
- Athena tables over the export;
- Grafana squad dashboards;
- Cost Explorer for investigation and trend checks;
- AWS Budgets and Cost Anomaly Detection for guardrails;
- Infracost in Terraform pull requests for estimated monthly deltas.

Showback is the default: each squad sees monthly cost and discusses it in its squad review. Chargeback is a separate organizational decision, not a technical prerequisite. Allocate shared platform costs (network, observability and standby Region) using a documented usage share and display the method transparently.

Blueprint guardrails to encode:
- AWS Budgets per account and squad at 80% and 100% of forecast, notifying Slack and squad lead.
- Cost Anomaly Detection with the blueprint's USD 500/day minimum-impact starting point; tune it after observing actual baseline noise.
- Infracost on every Terraform pull request.
- Monthly cost increase above USD 2,000 requires platform approval; above USD 10,000 requires tech-lead approval.
- Sandbox monthly cap of USD 300 with a tested budget action/deny-policy mechanism. Budget actions are not instantaneous hard spending limits; document detection/enforcement latency, exclusions and break-glass access.
- Quarterly engineering leadership review: top cost movers, savings delivered, commitment coverage and year-end forecast.

Do not cut Tier 0 capacity, backup retention or DR safety margins to meet an arbitrary savings target.

### 23.14 Cost optimisation controls

Prioritise:
1. VPA recommendation mode and monthly per-squad request/right-sizing review.
2. Karpenter consolidation within disruption budgets and service availability constraints.
3. Topology-aware routing and VPC endpoints where they reduce unnecessary cross-AZ/NAT transfer.
4. Schedule non-production capacity down outside working hours only when no integration, test or support workload depends on it.
5. Drop telemetry noise at source while preserving incident and audit signals.
6. gp3 defaults, unattached-volume cleanup and snapshot lifecycle.
7. Move infrequently queried logs/data to S3/Athena rather than retaining everything in hot OpenSearch.
8. Revalidate warm-standby capacity annually against measured recovery objectives.

The blueprint's Black Friday estimate is approximately 2.3x EKS nodes for five days, a larger Aurora writer for one week and USD 25k–35k incremental event cost. Treat this as a planning estimate to validate with load tests and current AWS pricing, not a guaranteed quote. Pre-approved event spend prevents responders from hesitating to add required capacity.

### 23.15 Capacity and peak-event readiness

For the 10M-user / 45-service platform, readiness is a measured exercise:
- establish baseline and peak request rates per critical journey;
- run load tests with realistic cache hit rates, database connection pools, Kafka partition counts and downstream provider limits;
- validate pod, node, IP address, NAT, load balancer, database and queue headroom;
- validate autoscaling reaction time, not just final capacity;
- rehearse event pre-scaling and post-event scale-down;
- verify rate limits, circuit breakers, queue backpressure and graceful degradation;
- agree the event budget and approval path before the event.

Capacity dashboards show current, requested, allocatable and forecast capacity. A cluster that has enough CPU but has exhausted subnet IPs, file descriptors, database connections or Kafka partitions is not capacity-ready.

### 23.16 DORA and operational health measures

Report trends, not individual engineer rankings:

- Deployment frequency by service and tier.
- Lead time from approved change to production.
- Change failure rate, including rollback and hotfix events.
- Time to restore service after customer impact.
- SLO attainment and error-budget consumption.
- Page volume per on-call shift, percentage outside working hours and repeat-page rate.
- Alert actionability and false-positive rate.
- Runbook coverage and restore/DR drill completion.
- Cost per order, cost per service and cost per squad.

The blueprint's on-call health targets are fewer than two pages per shift and under 25% of pages outside working hours. Treat them as signals to improve automation, alert quality and service reliability—not as targets that discourage legitimate paging.

### 23.17 Operational calendar

| Cadence | Required activity |
|---|---|
| Daily | Review active incidents, Tier 0 SLO burn, failed deployments and high-severity security findings |
| Weekly | Review out-of-hours pages, repeat incidents, noisy alerts, open reliability actions and service ownership gaps |
| Monthly | Squad showback, rightsizing, AMP/log/trace ingestion review, budget forecast and commitment utilisation |
| Quarterly | Leadership cost review, restore/DR exercise, access review, alert-route test and service catalogue audit |
| Before peak event | Capacity/load rehearsal, dependency/provider confirmation, change freeze, event budget approval and rollback/failover rehearsal |
| After peak event | Scale down safely, reconcile spend, review SLOs and record lessons learned |

### 23.18 Acceptance gates

A service is not accepted into production until:
- [ ] It has a named owning squad, primary/secondary rotation and escalation route.
- [ ] Its catalogue record links repository, tier, SLO, dashboards, runbook and cost centre.
- [ ] It emits structured logs, request metrics and distributed traces with privacy-safe attributes.
- [ ] Its SLO and multi-window burn alerts are reviewed and tested.
- [ ] Its alerts route to the correct rotation and pass acknowledgement/escalation tests.
- [ ] Its dashboard shows golden signals, dependency health and deploy annotations.
- [ ] Its runbook has safe mitigations and an approved rollback path.
- [ ] Synthetic customer journeys and RUM privacy controls are validated.
- [ ] Telemetry retention, redaction, cardinality and cost budgets are configured.
- [ ] Its cost tags and showback attribution are present.
- [ ] It has participated in an incident exercise and a recovery test appropriate to its tier.

Platform acceptance additionally requires:
- [ ] All clusters and Regions have independent telemetry collection paths.
- [ ] Collector gateways are multi-AZ, autoscaled and protected by resource limits/PDBs.
- [ ] AMP/Grafana access is SSO-backed and least-privilege.
- [ ] Alert routing, inhibition, deduplication and recovery notifications are tested.
- [ ] Cost anomaly and budget notifications reach accountable owners.
- [ ] A loss of the primary Region does not remove the telemetry needed to operate the standby Region.

### 23.19 Validation plan (no deployment)

Static validation:
- YAML-parse all collector, alert and dashboard provisioning examples.
- Lint PromQL rules and evaluate them against synthetic fixture metrics.
- Validate every alert has the required labels, runbook and route.
- Scan example telemetry fixtures for seeded secrets and personal data.
- Check all service catalogue records have mandatory ownership and links.
- Validate Terraform/module schemas for AMP, Grafana, log groups, budget, CUR and anomaly resources against the pinned AWS provider.
- Run policy checks for mandatory tags, log retention and encryption.

Integration validation in a dedicated non-production account (future work, not performed here):
- Send synthetic metrics, logs and traces through the full regional pipeline.
- Simulate backend unavailability and verify bounded queues, retries and no collector memory runaway.
- Trigger test alerts and verify PagerDuty/Slack routing and escalation.
- Run a synthetic checkout journey without real customer/payment data.
- Generate a metric-cardinality spike and confirm alerting and cost visibility.
- Exercise dashboard access controls and cross-account data-source permissions.
- Rehearse primary-Region telemetry loss and confirm standby-region visibility.

### 23.20 References

- [AMP ingestion methods and retention](https://docs.aws.amazon.com/prometheus/latest/userguide/AMP-ingest-methods.html)
- [AMP managed collectors for EKS](https://docs.aws.amazon.com/prometheus/latest/userguide/AMP-collector.html)
- [AMP customer-managed collectors](https://docs.aws.amazon.com/prometheus/latest/userguide/self-managed-collectors.html)
- [ADOT metrics ingestion to AMP](https://docs.aws.amazon.com/prometheus/latest/userguide/AMP-onboard-ingest-metrics-OpenTelemetry.html)
- [Amazon Managed Grafana EKS monitoring solution](https://docs.aws.amazon.com/grafana/latest/userguide/solution-eks.html)
- [AMP cost optimisation](https://docs.aws.amazon.com/prometheus/latest/userguide/AMP-costs.html)
- [AMP pricing](https://aws.amazon.com/prometheus/pricing/)

**Status:** operating model, telemetry architecture, SLO patterns, alerting, incident response, FinOps, capacity and acceptance gates documented. Configuration fragments and policy thresholds are implementation patterns; they have not been applied, load-tested or integration-tested. PagerDuty/Slack integrations, actual dashboards, SLO baselines and service-level ownership data remain to be supplied and validated by the organization.

---

### 23.12 OpenTelemetry Collector deployment and telemetry failure handling

The collector is a production service, not a sidecar that can be ignored. Use the OpenTelemetry Collector distribution approved by the platform team, pin its image by digest, and split collection responsibilities between node-local agents and regional gateways. Agents collect local pod/node telemetry; gateways perform tail sampling, batching and export to the approved backends. Do not send every raw trace to every backend.

Illustrative gateway configuration (validate component availability against the exact pinned Collector distribution; this is a configuration pattern, not a ready-made deployment):

~~~yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_percentage: 75
    spike_limit_percentage: 15
  filter/drop-health:
    error_mode: ignore
    traces:
      span:
        - 'attributes["http.route"] == "/health"'
        - 'attributes["http.route"] == "/ready"'
  tail_sampling:
    decision_wait: 10s
    num_traces: 50000
    expected_new_traces_per_sec: 2000
    policies:
      - name: retain-errors
        type: status_code
        status_code:
          status_codes: [ERROR]
      - name: retain-slow
        type: latency
        latency:
          threshold_ms: 1000
      - name: baseline
        type: probabilistic
        probabilistic:
          sampling_percentage: 5
  batch:
    send_batch_size: 8192
    timeout: 5s

exporters:
  otlp/tempo:
    endpoint: tempo-gateway.observability.svc:4317
    tls:
      insecure: false
  prometheusremotewrite/amp:
    endpoint: https://aps-workspaces.us-east-1.amazonaws.com/workspaces/REPLACE/api/v1/remote_write
    auth:
      authenticator: sigv4auth

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, filter/drop-health, tail_sampling, batch]
      exporters: [otlp/tempo]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [prometheusremotewrite/amp]
~~~

The sample intentionally omits the SigV4 authenticator extension declaration, IAM role binding, TLS CA configuration, exporter retry/queue tuning and the exact supported component versions. Add these from the pinned Collector distribution and deployment chart. The sample also assumes a gateway topology in which all spans for one trace reach the same tail-sampling decision point; load balancing must use trace-aware routing, otherwise partial traces can be sampled inconsistently.

**Capacity and failure behavior**
- Size memory using measured span rate, average span size, tail-sampling decision window and expected trace fan-out. A collector restart can lose in-memory tail-sampling state.
- Use persistent sending queues only where the selected exporter and deployment model support durable storage; document queue storage, disk capacity and replay behavior.
- Monitor receiver accepted/refused spans, exporter sent/failed spans, queue size/capacity, memory limiter events, CPU, restarts and end-to-end telemetry freshness.
- A telemetry backend outage must not block customer requests. SDKs and collectors use bounded queues/timeouts; drop behavior is observable and documented.
- Keep audit/security logs on their required durable path. Trace sampling and metric relabeling must never suppress security evidence.
- Test collector rollout, gateway loss, AMP throttling, Tempo unavailability, queue saturation and recovery replay.

### 23.13 Prometheus recording rules and alert examples

The following rule examples complement the SLI definitions. They are illustrative: align metric names, labels and query windows with the actual instrumentation contract and test each expression with fixture data before paging.

~~~yaml
groups:
  - name: meridian-platform-alerts
    interval: 30s
    rules:
      - alert: CheckoutHighErrorRate
        expr: |
          sum(rate(http_server_requests_total{service="checkout",status_class="5xx"}[5m]))
          /
          clamp_min(sum(rate(http_server_requests_total{service="checkout"}[5m])), 1)
          > 0.02
        for: 5m
        labels:
          severity: page
          service: checkout
          tier: "0"
          squad: commerce
        annotations:
          summary: "Checkout 5xx rate exceeds 2%"
          runbook_url: "https://REPLACE_WITH_APPROVED_RUNBOOK"

      # Add AuroraConnectionPressure only after the CloudWatch-to-Prometheus
      # metric mapping is defined. Alert on current client/database connections
      # against the approved connection budget; do not divide unrelated metrics.

      - alert: KafkaConsumerLagGrowing
        expr: |
          sum by (cluster, topic, consumergroup) (kafka_consumergroup_lag)
          > 10000
        for: 10m
        labels:
          severity: page
          service: order-events
          tier: "0"
          squad: commerce
        annotations:
          summary: "Order event consumer lag exceeds the configured threshold"
~~~

The Aurora example above is a placeholder ratio and must not be used as a production alert: the numerator and denominator are not guaranteed to be compatible metrics. Replace it with a real connection-limit metric or a documented connection budget (connections / approved max_connections). Keep this explicit to prevent a copied example from silently generating meaningless alerts.

For AMP Alertmanager, note that Amazon Managed Service for Prometheus currently supports Amazon SNS as the Alertmanager receiver and routes to SNS topics in the same account. If the incident platform is in another account, use an approved SNS-to-event integration or a separately operated Alertmanager; do not assume arbitrary webhook receivers are supported. See [AMP Alertmanager documentation](https://docs.aws.amazon.com/prometheus/latest/userguide/AMP-alert-manager.html).

### 23.14 Telemetry cardinality, retention and access governance

The blueprint's approximately 12 million active series is a planning envelope, not a target to consume. Establish a per-team budget and alert before the account/workspace limit or cost threshold is reached.

- Ban unbounded labels such as user ID, order ID, email, session ID, raw URL, exception message and SQL text from metric dimensions.
- Normalize paths to route templates; use bounded status classes and error codes.
- Keep high-cardinality identifiers in traces/logs under privacy-approved controls, not Prometheus labels.
- Require service owner, environment, Region, tier and squad labels with controlled values.
- Review top series by metric and label before onboarding a service and after each major release.
- Use recording rules for frequently queried aggregations; avoid dashboards that repeatedly scan huge raw series.
- Define metric retention and downsampling/export separately from log and trace retention.
- Restrict query access to sensitive log groups, trace attributes and payment operational telemetry through SSO groups and audited roles.
- Test deletion/retention behavior against legal hold and incident evidence requirements before applying lifecycle policies.

### 23.15 FinOps implementation — cost allocation and showback

FinOps is a continuous engineering control. The blueprint's cost figures are planning estimates, not a verified AWS quote or a committed budget. Establish the measurement pipeline before setting hard per-squad chargeback targets.

**Implementation sequence**
1. Define mandatory cost-allocation tags and controlled values: `meridian:environment`, `meridian:owner`, `meridian:squad`, `meridian:service`, `meridian:data-class`, `meridian:cost-center`.
2. Enable Cost and Usage Reports (CUR 2.0) or the current approved Data Exports format in the payer/management account, delivered to a dedicated encrypted S3 bucket.
3. Apply bucket ownership, KMS key policy, versioning, lifecycle and access controls; restrict raw billing data to FinOps and finance roles.
4. Catalog the billing dataset in Glue and query it with Athena. Partition by billing period and use columnar formats where supported to control scan cost.
5. Join CUR line items to the account/OU/service inventory and tag dictionary. Keep unallocated/shared spend visible; do not silently distribute it.
6. Publish daily account/service/squad showback, monthly budget/forecast variance and unit economics such as cost per completed order.
7. Reconcile monthly totals to the AWS billing console/invoice before distributing reports.
8. Review savings plans/reservations, Graviton utilization, idle EBS/IPs/load balancers, NAT/data transfer, log ingestion, AMP series, OpenSearch hot storage and MSK broker utilization.
9. Every optimization includes owner, expected savings, operational risk, rollback and measured result.

**Allocation model**
- Direct costs: attribute to the tagged account/resource/service where possible.
- Shared platform costs: allocate by a published driver (cluster requests, runner minutes, telemetry ingestion, network bytes or agreed headcount) and retain the driver data.
- Unallocated costs: report as unallocated with an owner and remediation deadline.
- Credits, refunds, taxes and support fees: report separately; do not hide them in service unit costs.
- Data transfer and shared network inspection: show as a platform/shared line item with a transparent allocation formula.

**Budgets and anomaly response**
- Set account and workload budgets using approved forecast and variance thresholds, not arbitrary blanket shutdowns.
- Configure AWS Budgets notifications and Cost Anomaly Detection to finance/platform recipients.
- A budget alarm must create an investigation and owner assignment; it must not automatically terminate production capacity.
- Define a break-glass path for emergency scaling during Black Friday or incident recovery.
- Track forecast error, untagged spend, unallocated shared spend, cost per order and cost of telemetry per service.

**Cost evidence gate**
A monthly FinOps record contains CUR delivery freshness, reconciliation result, tag coverage, unallocated percentage, top five variances, forecast, unit-cost trend, optimization decisions and named owners. A dashboard without reconciled source data is not financial control evidence.

### 23.16 Compliance control and evidence register

This blueprint is not a compliance certification. The platform should provide technical controls and repeatable evidence, while the compliance/security owner determines applicability, control interpretation, audit period and retention.

| Control domain | Platform implementation evidence | Owner / review |
|---|---|---|
| Account governance | Organizations/Control Tower account inventory, SCPs, account vending logs, CloudTrail org trail | Cloud platform; quarterly |
| Identity and access | IAM Identity Center assignments, role trust reviews, access analyzer findings, access recertification | Security; quarterly |
| Network segmentation | IPAM allocation, TGW route tables, firewall policy, Reachability Analyzer and negative connectivity tests | Network/security; quarterly |
| Encryption and key control | KMS key inventory, key policies, rotation status, decrypt audit events | Security/data owners; quarterly |
| Vulnerability management | ECR scan reports, dependency/SAST findings, exception expiry and remediation SLA | Product security; per release/monthly |
| Artifact integrity | SBOM, signed image digest, provenance, admission decision and policy test report | Platform security; per release |
| Data protection | Classification, retention, backup jobs, Vault Lock state, restore test and deletion evidence | Data owner/compliance; monthly/quarterly |
| PCI scope | Payments account boundary, payment-flow data map, access review, segmentation test, key management and evidence of restricted logs | PCI owner/QSA; per audit plan |
| Privacy | Data inventory, purpose/retention, subject request workflow, masking, access logs and deletion evidence | Privacy owner; per policy |
| Incident response | Incident timeline, alert delivery tests, access to evidence, postmortem and corrective actions | SRE/security; per incident |
| Change management | PR approvals, CODEOWNERS, immutable workflow refs, plan/apply separation and deployment audit | Engineering governance; per change |
| Resilience | Backup restore evidence, measured RPO/RTO, failover/failback exercise and remediation | SRE/business continuity; quarterly |

Keep evidence in a restricted, tamper-evident repository with an index containing control ID, evidence owner, collection date, system/environment, retention, reviewer and source link. Avoid copying secrets, personal data or full payment records into audit evidence. Evidence collection should be automated where practical, but an automated green status is not a substitute for control-owner review.

### 23.17 Operational game-days and service ownership completion gate

Before a service is accepted into production:
- the squad owns the service, dashboard, SLO, alert, runbook, on-call and cost;
- the service has passed load tests at expected and event peak, including dependency saturation and recovery;
- a release rollback and schema compatibility drill has been completed;
- dependency outage, pod eviction, node replacement, AZ loss and telemetry-backend outage have been tested;
- the team has demonstrated a page acknowledgement, escalation, mitigation and customer communication;
- backup restore and regional recovery evidence exists for the data tier;
- security negative tests prove cross-squad and cross-account access is denied;
- all temporary exceptions have an owner and expiry.

A service is not production-ready because its deployment is green. It is ready when its owners can detect failure, explain impact, mitigate safely, recover data and demonstrate evidence.

## 24. Final blueprint audit: coverage, discrepancies and completion gates

> **Reading note:** Section 24 is a dated audit snapshot. Use Sections 25–26 and the current completion gates for later additions. Status rows below describe the audit snapshot, not an automatically refreshed live status.

**Audit scope:** Sections 1–23 of this guide were compared with the uploaded Meridian Production AWS Platform Blueprint (November 28, 2026), including its architecture, roadmap, hardening notes, operating model and day-two appendices. This is a documentation coverage audit, not a review of deployed infrastructure. No AWS account, Terraform state, Kubernetes cluster, CI workflow or production telemetry system was accessed or changed.

### 24.1 Overall assessment

The guide now provides an end-to-end architecture and implementation patterns for account vending, networking, Terraform layers, EKS, data stores, CI/supply chain, GitOps, progressive delivery, observability, backups/DR and FinOps.

It is **not a verified copy-and-run implementation**. Several controls remain high-level, and important acceptance evidence has not been built. Highest-priority gaps are edge protection and traffic recovery, admission-time supply-chain enforcement, compliance evidence mapping, automated restore/game-day procedures, and executable schema/plan validation.

Status definitions: **Covered** means design and responsibilities are represented; **Partial** means a control, artifact or test is missing; **Open** means no sufficiently concrete implementation is documented; **Decision required** means the source blueprint itself contains competing values or architectural choices.

### 24.2 Blueprint coverage matrix

| Blueprint capability | Current guide coverage | Status | Required closure |
|---|---|---|---|
| Organizations, Control Tower, AFT, account baselines | Sections 18–19 | Covered / decision required | Approve final account count, AFT account and OU ownership |
| IAM Identity Center, JIT, SCPs, delegated security | Sections 18–19 | Partial | Validate permission sets, JIT workflow, SCP tests and break-glass evidence |
| IPAM, VPCs, TGW segmentation, endpoints, firewall, DNS firewall, Flow Logs | Sections 1, 5, 19 | Partial | Validate complete route matrix, inspection paths and packet-flow tests |
| CloudFront, WAF, Shield Advanced, private ALB via VPC origin | Sections 1, 19 | Partial | Specify edge stack, WAF rules, Shield response ownership, origin restrictions and logs |
| Terraform layers 00–60, state, plan/apply, policy and drift | Sections 6, 14–16, 19 | Partial | Pin providers/modules; validate state recovery, drift, policy tests and approval boundaries |
| EKS, Karpenter, Bottlerocket, Graviton, workload identity, add-ons | Section 20 | Covered / validation open | Lock compatible versions and validate module/add-on/CRD schemas |
| Golden path, GitHub OIDC, ECR, SBOM, signing, provenance | Section 21 | Partial | Add private package proxy and admission enforcement test |
| Argo CD hub/spoke, ApplicationSets, Rollouts | Section 21 | Partial | Resolve management-cluster topology; validate registration, AppProjects and failover |
| Aurora, DynamoDB, Valkey, OpenSearch, MSK, S3 | Section 22 | Covered / validation open | Validate instance, storage, partition, table and consistency assumptions |
| Backups, Vault Lock, replication, restore | Sections 12, 22 | Partial | Automate weekly isolated restore, integrity checks, restore-time evidence and drills |
| AMP, Grafana, OTel, logs, traces, SLOs and alerts | Section 23 | Partial | Add external watchdog, persistent queues, workspace isolation and tested dashboards/routes |
| Reliability, capacity, load shedding, feature flags, game days | Sections 1, 20, 23 | Partial | Add game-day calendar, failure-injection scope, traffic-shedding policy and evidence |
| PCI DSS 4.0, SOC 2 Type II, CCPA/CPRA | Sections 18, 20–23 | Partial | Build control/evidence map, data inventory, retention/deletion workflow and owners |
| FinOps, CUR 2.0, budgets, anomalies, split allocation | Sections 13, 23 | Covered / validation open | Verify CUR pipeline, pod allocation, budget actions and showback calculations |
| L2 ticket/change/handover, Linux/DNS/TLS, Ansible/Jenkins | Sections 15, 23 | Partial / scope decision | Add only operational runbooks relevant to the selected production toolchain |

### 24.3 Critical missing implementation details

#### A. Edge protection and origin architecture

The blueprint's request path is CloudFront + WAF + Shield Advanced, using a CloudFront VPC origin to reach an internal ALB. The guide mentions CloudFront/WAF and internal load balancing but does not yet specify the complete edge control set.

Production closure requires:
- CloudFront distribution/origin architecture, TLS policy, cache behaviors, fail-closed origin restrictions and VPC-origin dependencies.
- WAF managed rule groups, rate rules, bot protection scope, count-to-block rollout, exception ownership and Firehose-to-S3 logging.
- Shield Advanced protected resources, DDoS response ownership, emergency contacts and runbook.
- Route 53 health checks and Application Recovery Controller routing controls, safety rules and operator authorization.
- ALB deletion protection, access logs, TLS policy, readiness gates and origin-only reachability.
- Edge synthetic checks and a tested origin failover.

Do not expose a public ALB as an undocumented shortcut if the intended design is a private origin.

#### B. Admission-time supply-chain enforcement

Section 21 covers build, scan, SBOM, signing and provenance, but production acceptance also requires admission-time digest verification. Add a concrete Kyverno policy contract that:
- accepts only approved registries and immutable image digests;
- verifies cosign signature and provenance identity against the expected repository/workflow;
- rejects unsigned, untrusted or revoked artifacts;
- starts in audit mode, measures violations, then moves to enforce mode;
- has a tested emergency digest-revocation and rollback procedure.

Add a private package proxy with namespace/allowlist rules to reduce dependency-confusion risk. Build, sign, promote, deploy and admit must remain distinct identities; Argo CD is the only normal production deployer.

#### C. Compliance and evidence

The guide references PCI isolation and security controls, but does not yet provide a complete PCI DSS 4.0 / SOC 2 Type II / CCPA/CPRA evidence map. Create a control register with control ID, requirement, technical enforcement, evidence source, retention, owner, review cadence and exception process.

Include cardholder-data flow and PCI boundary diagrams; tokenization boundaries; encryption/key ownership and rotation; secrets rotation; JIT and privileged-access review; vulnerability, provenance, patching and runtime detection evidence; data inventory/classification, retention and deletion workflow; privacy-reviewed telemetry; immutable audit logs; and periodic access recertification.

A control named in Terraform is not evidence that it is effective. Evidence must come from an observed test or configuration state and have an owner.

#### D. Disaster recovery and resilience exercises

The blueprint defines Tier 0 RTO 30 minutes and component-specific RPOs. Architecture and failover sequencing are documented, but operational acceptance needs repeatable exercises:
- quarterly human-authorized regional failover and planned failback;
- weekly isolated Aurora restore with row-count/integrity checks and measured restore duration;
- restore tests for DynamoDB, S3, OpenSearch, Terraform state and Git repositories;
- MSK replication lag and consumer offset/replay validation;
- payment processor reconciliation for in-flight authorizations;
- Route 53 ARC safety and break-glass rehearsal;
- game-day records with hypothesis, blast radius, abort conditions, timeline, evidence and corrective actions.

Do not claim an RTO/RPO is achieved until the complete business workflow—not merely database promotion—meets it in a timed exercise.

#### E. Monitoring the monitoring system

Complete Section 23 with persistent OTel exporter queues where supported by the selected collector/exporter/storage; independent external watchdog alerting so total AMP/Grafana/collector outage is detectable; isolated workspaces per environment and team-level Grafana roles; high-resolution versus downsampled retention; and a tested responder fallback when the primary observability Region is unavailable.

#### F. Terraform and platform operations

Before calling the infrastructure executable, add:
- provider/module version locks and reproducible toolchain manifest;
- fmt, validate, TFLint, security scanning and policy-as-code checks;
- plan artifact retention, approval provenance, apply-role separation and state-lock recovery;
- scheduled drift detection with reviewed remediation (never auto-apply drift);
- import/move/state-recovery procedures and tested state backup restore;
- dependency-aware apply ordering and blast-radius documentation per state;
- acceptance tests for route isolation, account guardrails, KMS policies, private endpoints and EKS access boundaries.

### 24.4 Source-document discrepancies that must remain visible

The uploaded blueprint itself contains multiple versions/figures. Do not silently pick whichever value looks convenient.

| Topic | Conflicting source statements | Treatment |
|---|---|---|
| Account count | Headline says about 14 accounts; detailed account/OU tables imply a different count when all management, security, log, network, shared, data, payment, workload and sandbox accounts are counted | Keep the account manifest as an ADR; obtain an approved final account list before vending |
| Argo management topology | Summary says a management cluster; detailed diagrams describe hub-and-spoke and multiple operational contexts | Keep the current topology decision explicit; the production target uses separate `mgmt-nonprod` and `mgmt-prod` clusters; the practical lab's single `platform-hub` is not an independent production failure-domain design |
| Aurora cluster count | Overview references four contexts in some places; detailed data section enumerates five including payments | Retain five bounded contexts until data owners approve consolidation |
| EKS version | Blueprint uses Kubernetes 1.34; AWS support lifecycle has moved beyond that as a standard-support choice | Re-check AWS lifecycle and add-on compatibility at implementation time |
| Black Friday incremental cost | Copies of the blueprint show USD 25k–35k and USD 60k–80k estimates | Treat as unresolved scenarios; produce current pricing model with Region, duration, storage, transfer and service assumptions |
| Black Friday node scale | Blueprint says about 2.3x nodes for five days; this is not a fixed pod/node count | Validate with representative load test and Karpenter capacity plan |
| Warm standby cost | Detailed section estimates USD 55k–70k/month; headline spend is approximately USD 450k/month | Track standby separately and validate replicated data/compute assumptions |

Earlier sections already record account, Argo and Aurora decisions in ADR form. This audit does not overwrite them; it identifies which need architecture-owner approval.

### 24.5 Prioritized completion backlog

**P0 — required before any production deployment**
1. Approve final AWS account/OU manifest and payments PCI boundary.
2. Complete CloudFront VPC origin, WAF, Shield Advanced, private ALB, Route 53 ARC and failover controls.
3. Implement Kyverno signature/provenance admission and private package proxy controls.
4. Complete PCI DSS 4.0, SOC 2 Type II and CCPA/CPRA control/evidence mapping.
5. Lock Terraform providers/modules and run schema, policy, plan and security validation across every layer.
6. Prove workload identity, network segmentation, encryption, secrets rotation and privileged-access boundaries.
7. Execute timed restore and regional DR exercises demonstrating Tier 0 RTO/RPO.

**P1 — required for operational readiness**
1. Build real AMP/Grafana dashboards, SLO rules, alert routes and external watchdog.
2. Implement OTel persistent-queue strategy and telemetry isolation by environment.
3. Automate backup restore verification and evidence reporting.
4. Run peak-load, AZ-loss, dependency-failure and regional failover game days.
5. Implement CUR 2.0, EKS split cost allocation, budgets, anomaly notifications and squad showback.
6. Complete per-service catalogue, on-call ownership, runbooks and escalation integration.

**P2 — maturity and optimisation**
1. Add automated dependency/SBOM policy and package-proxy reporting.
2. Tune telemetry retention, sampling, cardinality and cost per service.
3. Add recurring drift, access recertification and evidence collection reports.
4. Improve DORA, SLO and cost-per-order reporting using actual production data.
5. Revisit warm-standby sizing and commercial commitments after measured traffic.

### 24.6 Definition of done for this documentation project

The guide can be called a complete **implementation reference** only when:
- [ ] Every P0 item has a concrete design, named owner, implementation location and test procedure.
- [ ] Every architecture decision record has an approver and revisit trigger.
- [ ] Every Terraform example is compatible with pinned provider/module versions.
- [ ] CI, policy, YAML, Helm and Terraform examples pass static validation.
- [ ] A non-production integration environment proves identity, network, data, supply-chain, GitOps and observability flows.
- [ ] DR and restore exercises have timestamped evidence against required RTO/RPO.
- [ ] The guide distinguishes validated code from illustrative pseudocode and untested patterns.

It can be called **production-ready** only after the actual environment has been deployed, secured, load-tested, audited and operated through successful incident and recovery exercises. This documentation project alone cannot establish that status.

### 24.7.1 Documentation expansion status versus actual engineering completion

The following implementation topics now have substantially expanded walkthroughs in this guide:

| Topic | Documentation now includes | Still required before production |
|---|---|---|
| EKS cluster bootstrap | Dependency order, prerequisites, system node group, add-ons, access, Karpenter/GitOps handoff and acceptance record | Terraform modules, provider lockfile, policy checks, disposable EKS integration and production capacity tests |
| Service delivery | Orders vertical slice, digest promotion, Argo CD/Rollouts and admission-time signature/provenance pattern | Actual workflows, signer identity, exact Kyverno release/CRDs, ECR authentication, negative admission tests and rollout drills |
| Data platform | Aurora, DynamoDB, Valkey, OpenSearch, MSK, S3, outbox/idempotency, privacy, backup and data acceptance tests | Real modules/schemas, load tests, access tests, migration tests, measured restore/failover and data-owner approval |
| Observability | OTel gateway pattern, SLI/SLO, alert routing, dashboards, cardinality, incident operations and telemetry failure behavior | Pinned collector deployment, validated exporter configuration, dashboards/rules, paging integration, external synthetics and load tests |
| FinOps | CUR/Data Exports, S3/Glue/Athena showback, allocation drivers, budgets and cost evidence | Billing pipeline, tag coverage, finance reconciliation, account-specific cost allocation and approved budget thresholds |
| Compliance | PCI/privacy/SOC 2 evidence register and ownership model | Applicability decisions, control mapping, operating evidence, independent assessment and auditor/QSA review |
| Disaster recovery | Store-by-store restore, writer fencing, regional failover gates, game-day schedule and evidence template | Restore automation, isolated backup-vault test, measured RPO/RTO, full regional failover/failback and business sign-off |

This distinction is deliberate. The guide is now a much more complete learning and implementation specification; it is not an executable platform repository. A documentation section being complete does not close the corresponding production engineering gate.

### 24.7 Audit conclusion — historical snapshot

This audit records the guide's status when Section 24 was written. Sections 25 and 26 subsequently add edge implementation patterns and an orders-service vertical slice; therefore, the backlog above must be read together with Section 25.9 and the Section 26 acceptance checklist. Do not treat the historical statements in this section as a claim that later work is absent. Conversely, adding an example does not mean it has passed Terraform, Helm, Kubernetes, AWS integration, security or operational validation.

The current repository remains a documentation project, not an executable infrastructure repository. The P0/P1 items that still lack concrete implementation evidence remain open, especially admission-time artifact enforcement, compliance evidence, automated restore/DR proof, full DNS/ARC resources, payment-edge integration and toolchain/schema validation.


---

## 25. Technical validation increment — edge, schema corrections and execution gates

### Execution sequence

1. Review the corrected findings and ownership boundaries in [25.1](#251-findings-corrected) and [25.2](#252-edge-architecture-and-ownership).
2. Define the CloudFront-scope WAF policy, rollout mode and logging in [25.3](#253-cloudfront-scope-waf-provider-and-initial-observe-policy).
3. Configure the private ALB origin and CloudFront VPC origin in [25.4](#254-private-alb-and-cloudfront-vpc-origin).
4. Define Shield protection and the operator-controlled ARC failover contract in [25.5](#255-shield-advanced-and-response-ownership) and [25.6](#256-route-53-arc-failover-contract).
5. Run the static validation contract, review the acceptance matrix and track remaining P0 work in [25.7](#257-terraform-and-static-validation-contract) through [25.9](#259-remaining-p0-work).


**Scope:** Cross-section consistency review and implementation closure for the first P0 gaps. This remains a no-deploy reference. Provider schemas were compared with pinned documentation, but no Terraform init/validate, Helm lint, Kubernetes schema check, AWS API call, plan or apply was executed.

### 25.1 Findings corrected

| Finding | Risk | Correction |
|---|---|---|
| EKS module 21.29.0 used the wrong encryption input name | Terraform module input mismatch | Use encryption_config for module 21.29.0 |
| AWS provider constraint excluded v6.59 required by EKS module 21.29.0 | Module/provider dependency conflict; init fails | Raise shared AWS provider floor to 6.59 and commit the generated lockfile after compatibility validation |
| Earlier EKS example used v20 argument names while the main example used v21 | Conflicting implementation contracts | Align both examples to v21.29.0 names |
| Karpenter EC2NodeClass selected a custom AMI ID without amiFamily | Karpenter cannot infer Bottlerocket bootstrap behavior | Set amiFamily: Bottlerocket and validate AMI compatibility |
| Karpenter discovery tags differed from VPC tags | Karpenter may find no eligible subnet/security group | Normalize apps primary discovery tag to prod-apps-use1 |
| Pod Identity trust was not scoped to the service identity | Role could be reused by an unintended association | Require exact cluster ARN, namespace and service-account request tags |
| Rollout analysis queried a canary hash that was never passed | AnalysisRun can fail or query no canary series | Declare canary-hash and pass podTemplateHashValue: Latest |
| AWS-only workload enabled the default Kubernetes API token | Unnecessary token exposure | Disable automountServiceAccountToken; Pod Identity uses its own token path |
| TGW design put payments, data and apps in one production route table | Documented trust boundaries were not reflected in routing | Split route domains and require explicit routes plus firewall, SG and application authorization |

EKS Pod Identity still requires the Pod Identity Agent add-on, a supported AWS SDK, the association and a restricted IAM trust policy. Disabling the ordinary Kubernetes API token does not disable the Pod Identity token path. Verify the exact SDK and workload image before rollout.

### 25.2 Edge architecture and ownership

The blueprint request path is:

Route 53 → CloudFront → AWS WAF + Shield Advanced → CloudFront VPC origin → internal ALB → AWS Load Balancer Controller (IP targets) → ready Pods.

The ALB must be internal and in private subnets. CloudFront VPC origins create a service-managed network interface and security group. Do not edit that service-managed security group; add the required inbound reference on the ALB's own security group after the VPC origin is created.

Keep edge resources in the account that owns the relevant origin unless cross-account VPC-origin support, sharing and security ownership have been explicitly verified. The payments origin remains in the payments account and PCI boundary; do not silently route it through an apps-account ALB.

CloudFront VPC-origin prerequisites:
- The origin ALB must already be active and in private subnets.
- The VPC must have an internet gateway attached; private origin subnet routes do not need to send origin traffic through it.
- Keep at least one free IPv4 address in each subnet used by VPC-origin service-managed ENIs.
- Permit only the CloudFront VPC-origin service-managed security group to reach the ALB listener.
- Use HTTPS from CloudFront to the ALB, TLS 1.2 or later, an ACM certificate in the ALB Region, deletion protection and access logs.
- VPC origin does not replace application authentication, authorization or request validation.

### 25.3 CloudFront-scope WAF provider and initial observe policy

CloudFront-scope WAF resources must use the us-east-1 provider. New rules start in count mode; move to enforcement only after a representative traffic window and false-positive review.

~~~hcl
provider "aws" {
  region = var.workload_region
}

provider "aws" {
  alias  = "cloudfront"
  region = "us-east-1"
}

resource "aws_wafv2_web_acl" "edge" {
  provider = aws.cloudfront
  name     = "meridian-edge"
  scope    = "CLOUDFRONT"

  default_action {
    allow {}
  }

  rule {
    name     = "login-rate-limit"
    priority = 10

    action {
      count {}
    }

    statement {
      rate_based_statement {
        limit                 = 300
        evaluation_window_sec = 300
        aggregate_key_type    = "IP"

        scope_down_statement {
          byte_match_statement {
            search_string         = "/api/v1/auth/login"
            positional_constraint = "STARTS_WITH"

            field_to_match {
              uri_path {}
            }

            text_transformation {
              priority = 0
              type     = "NONE"
            }
          }
        }
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "login-rate-limit"
      sampled_requests_enabled   = true
    }
  }

  rule {
    name     = "aws-managed-common"
    priority = 100

    override_action {
      count {}
    }

    statement {
      managed_rule_group_statement {
        name        = "AWSManagedRulesCommonRuleSet"
        vendor_name = "AWS"
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "aws-managed-common"
      sampled_requests_enabled   = true
    }
  }

  rule {
    name     = "aws-managed-known-bad-inputs"
    priority = 110
    override_action { count {} }

    statement {
      managed_rule_group_statement {
        name        = "AWSManagedRulesKnownBadInputsRuleSet"
        vendor_name = "AWS"
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "aws-managed-known-bad-inputs"
      sampled_requests_enabled   = true
    }
  }

  rule {
    name     = "aws-managed-ip-reputation"
    priority = 120
    override_action { count {} }

    statement {
      managed_rule_group_statement {
        name        = "AWSManagedRulesAmazonIpReputationList"
        vendor_name = "AWS"
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "aws-managed-ip-reputation"
      sampled_requests_enabled   = true
    }
  }

  rule {
    name     = "aws-managed-sqli"
    priority = 130
    override_action { count {} }

    statement {
      managed_rule_group_statement {
        name        = "AWSManagedRulesSQLiRuleSet"
        vendor_name = "AWS"
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "aws-managed-sqli"
      sampled_requests_enabled   = true
    }
  }

  visibility_config {
    cloudwatch_metrics_enabled = true
    metric_name                = "meridian-edge"
    sampled_requests_enabled   = true
  }

  tags = var.tags
}
~~~

WAF logs are delivered to a pre-created Kinesis Data Firehose stream whose name uses the required AWS WAF logging prefix. The destination bucket must enforce encryption, retention and restricted access.

~~~hcl
resource "aws_wafv2_web_acl_logging_configuration" "edge" {
  provider                = aws.cloudfront
  resource_arn            = aws_wafv2_web_acl.edge.arn
  log_destination_configs = [var.waf_firehose_arn]

  redacted_fields {
    single_header {
      name = "authorization"
    }
  }

  redacted_fields {
    single_header {
      name = "cookie"
    }
  }
}
~~~

Observe for at least seven representative days. Review sampled requests and full WAF logs, add narrowly scoped exclusions with owners and expiry dates, then move rules from count to enforcement in separate reviewed changes. Add targeted Bot Control only after its scope, pricing and false-positive process are approved. Do not put all checkout traffic behind a newly blocking policy in one change.

### 25.4 Private ALB and CloudFront VPC origin

The ALB, listener, security group and target groups belong to the regional EKS/ingress layer. The distribution and WAF belong to the edge layer. Pass IDs and ARNs between states through reviewed outputs or a platform interface.

~~~hcl
resource "aws_cloudfront_vpc_origin" "apps_alb" {
  vpc_origin_endpoint_config {
    name                   = "meridian-prod-apps-use1-origin"
    arn                    = var.internal_alb_arn
    http_port              = 80
    https_port             = 443
    origin_protocol_policy = "https-only"

    origin_ssl_protocols {
      items    = ["TLSv1.2"]
      quantity = 1
    }
  }

  tags = var.tags
}

data "aws_cloudfront_cache_policy" "caching_disabled" {
  name = "Managed-CachingDisabled"
}

data "aws_cloudfront_origin_request_policy" "all_viewer" {
  # Preserve the viewer Host header so ALB/Ingress host-based routing works.
  name = "Managed-AllViewer"
}

resource "aws_cloudfront_distribution" "apps" {
  enabled         = true
  is_ipv6_enabled = true
  comment         = "Meridian production apps edge"
  aliases         = [var.api_fqdn]

  origin {
    domain_name = var.internal_alb_dns_name
    origin_id   = "prod-apps-private-alb"

    vpc_origin_config {
      vpc_origin_id            = aws_cloudfront_vpc_origin.apps_alb.id
      origin_keepalive_timeout = 5
      origin_read_timeout      = 30
    }
  }

  default_cache_behavior {
    target_origin_id       = "prod-apps-private-alb"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods        = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
    cached_methods         = ["GET", "HEAD"]
    compress               = true
    cache_policy_id          = data.aws_cloudfront_cache_policy.caching_disabled.id
    origin_request_policy_id = data.aws_cloudfront_origin_request_policy.all_viewer.id
  }

  viewer_certificate {
    acm_certificate_arn      = var.cloudfront_acm_certificate_arn
    ssl_support_method       = "sni-only"
    minimum_protocol_version = "TLSv1.2_2021"
  }

  logging_config {
    bucket          = var.cloudfront_logs_bucket_domain_name
    include_cookies = false
    prefix          = "cloudfront/"
  }

  web_acl_id   = aws_wafv2_web_acl.edge.arn
  http_version = "http2and3"

  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  tags = var.tags

  lifecycle {
    prevent_destroy = true
  }
}
~~~

Implementation notes:
- WAF ACL is created in us-east-1 and attached by ARN to the distribution.
- CloudFront viewer certificate must be in us-east-1. ALB origin certificate must be in the ALB Region; these are separate dependencies.
- Add ordered cache behaviors for versioned static assets and product images only after response headers, cookies, query strings, authorization headers and invalidation rules are reviewed. Never cache authenticated checkout, account, payment or personalized API responses.
- Add CloudFront logs according to approved data classification and retention. Do not log authorization headers, cookies, PAN or sensitive payloads.
- Add a response-headers policy for HSTS, content security policy and other application-approved headers.
- DNS alias records and ARC resources remain separate state dependencies.

### 25.5 Shield Advanced and response ownership

Create explicit Shield protections for the CloudFront distribution and public Route 53 hosted zone.

~~~hcl
resource "aws_shield_protection" "cloudfront" {
  name         = "meridian-prod-apps-cloudfront"
  resource_arn = aws_cloudfront_distribution.apps.arn
}

resource "aws_shield_protection" "public_zone" {
  name         = "meridian-public-hosted-zone"
  resource_arn = var.public_hosted_zone_arn
}

resource "aws_shield_protection" "internal_alb" {
  name         = "meridian-prod-apps-internal-alb"
  resource_arn = var.internal_alb_arn
}
~~~

Before enabling, confirm the Shield Advanced subscription and billing owner, 24x7 escalation contacts, DDoS response runbook, protected-resource inventory across both Regions and payments, and current cost estimate. The PDF's monthly price is not a current quote.

### 25.6 Route 53 ARC failover contract

Use ARC routing controls as the operator-controlled regional switch, with safety rules preventing both Regions from being active writers for the same business data. Keep routing-control cluster and data-plane endpoints documented outside the Region whose failure they are intended to survive.

Failover must require:
1. Incident commander declares failover and records the reason.
2. Verify Aurora promotion, DynamoDB writer ownership, MSK replication lag/replay, secrets/KMS, certificates, internal ALB health and minimum EKS capacity.
3. Fence the old primary: disable its routing control and scale Tier 0 writers/consumers to zero or otherwise prove write fencing.
4. Reconcile in-flight payment authorizations and idempotency.
5. Enable DR routing only after safety rules and independent health checks pass.
6. Validate external synthetic checkout/payment journeys before declaring recovery.
7. Treat failback as a separate approved change after data reconciliation and old-primary rebuild.

A Route 53 health check is not a substitute for ARC safety rules or data-writer fencing. Run quarterly failover and failback exercises; retain timestamps, approvals, measured RTO/RPO, integrity evidence and corrective actions.

### 25.7 Terraform and static validation contract

Pin Terraform, Terragrunt, provider and module versions. The EKS module 21.29.0 requires AWS provider 6.59 or later; a provider constraint capped below 6.0 makes the documented module set unsatisfiable. The shared provider constraint is therefore raised to >= 6.59, < 7.0. Commit the generated .terraform.lock.hcl from the approved toolchain after validating every module; the constraint alone does not pin a provider build. A lower-bound provider constraint is not reproducible. The approved pipeline must:
- run terraform fmt -check -recursive;
- run terraform init -backend=false and terraform validate for standalone modules;
- run terragrunt hclfmt --check and a no-apply Terragrunt validation path with mocked dependency outputs where supported;
- run TFLint with the AWS ruleset and a pinned version;
- run Checkov or Trivy config plus OPA/Conftest policies;
- validate YAML/JSON/Helm against pinned Kubernetes, Argo CD, Rollouts, Kyverno and Karpenter CRDs;
- retain plan JSON and human-readable plan artifacts with commit, actor, role, state key, lockfile hash and approval evidence;
- require a separate protected apply environment and apply role; PR jobs must not access production apply credentials;
- run scheduled drift detection as report-only; remediation is a reviewed code change, never automatic apply;
- test S3 state versioning, KMS access, lock acquisition and state restore.

Example static-only workflow:

~~~yaml
name: infrastructure-static-validation
on:
  pull_request:
    paths:
      - "infra-live/**"
      - "modules/**"
      - ".terraform.lock.hcl"
      - ".tflint.hcl"
      - "policies/**"

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@REVIEWED_FULL_COMMIT_SHA
        with:
          persist-credentials: false
      - uses: hashicorp/setup-terraform@REVIEWED_FULL_COMMIT_SHA
        with:
          terraform_version: "APPROVED_EXACT_VERSION"
          terraform_wrapper: false
      - name: Terraform formatting
        run: terraform fmt -check -recursive
      - name: TFLint
        uses: REVIEWED_TFLINT_ACTION_FULL_COMMIT_SHA
      - name: Terraform static security
        uses: REVIEWED_CHECKOV_ACTION_FULL_COMMIT_SHA
        with:
          directory: .
          framework: terraform
~~~

This is a policy template, not a drop-in workflow. Replace action placeholders only with reviewed immutable commit SHAs, pin runner/tool versions, and validate modules once per module. Terragrunt stacks need a separate job because their dependency graph and generated backend/provider files differ from standalone modules.

### 25.8 Acceptance matrix

| Test | Expected result | Evidence |
|---|---|---|
| Provider alias | WAF CLOUDFRONT resources use us-east-1 | Terraform plan/static inspection |
| WAF observe mode | Managed and rate rules count during observation | WAF sampled requests and logs |
| False-positive review | Legitimate checkout/login traffic is not blocked | Approved test report and exception register |
| VPC origin | CloudFront reaches private ALB over TLS 1.2; no public ALB exists | VPC-origin status, ALB scheme/subnets and SG review |
| Origin isolation | ALB listener accepts only CloudFront VPC-origin service SG | SG inspection and negative reachability test |
| API caching | Authenticated and payment APIs are not cached | Distribution behavior and response-header test |
| Shield | CloudFront and public zone are explicitly protected | Shield protection inventory |
| ARC | Only one Region can be an active writer | Quarterly timed game-day evidence |
| Pod Identity | Only exact cluster/namespace/service account can assume role | Trust-policy and positive/negative workload tests |
| Argo Rollouts | Canary hash resolves and query returns only canary samples | AnalysisRun success/failure test |
| Terraform | Modules validate with pinned toolchain and no backend access | CI artifacts and lockfile hash |
| TGW isolation | No broad payment or cross-environment path exists | Reachability Analyzer and negative connectivity tests |

### 25.9 Remaining P0 work

1. Kyverno admission policy with cosign signature and provenance verification, audit-to-enforce rollout and revoked-digest test.
2. Compliance control/evidence register for PCI DSS 4.0, SOC 2 Type II and CCPA/CPRA.
3. Restore automation and timed DR tests for Aurora, DynamoDB, S3, OpenSearch, MSK, Terraform state and Git.
4. Exact version lockfile and schema validation across every Terraform module, Helm chart and Kubernetes CRD.
5. Complete edge logging, DNS/ARC resources, private ALB listener/target-group contract and payments-account edge topology.

### 25.10 Disaster-recovery automation, restore validation and evidence

The DR design is not complete when replication is enabled. Meridian needs two distinct capabilities:

- **Restore:** recover a known-good copy into an isolated account/Region after deletion, corruption, ransomware or operator error.
- **Regional failover:** move service operation to the warm standby Region after an approved regional incident.

These paths have different objectives and must be tested independently. Replication is for availability; backups are for recovery from replicated corruption or malicious changes.

#### Recovery control plane and automation boundaries

Keep the recovery runbook, infrastructure code, signed artifacts, KMS/key ownership records, DNS/ARC routing-control details and evidence index outside the primary Region's failure domain. The isolated backup-vault account must not depend on production credentials to protect or restore recovery points.

Use a staged recovery workflow with human approval at destructive or data-authority transitions:

1. **Detect and declare:** external watchdog and customer synthetics detect impact; incident commander classifies the incident as service/AZ/Region/data corruption/security event.
2. **Choose the recovery path:** service recovery, restore from backup or regional failover. Record why the selected path meets the required RPO/RTO.
3. **Protect evidence:** preserve CloudTrail, Config, database logs, security alerts, relevant object versions and incident timeline. Security incident response controls evidence access.
4. **Authorize:** incident commander, data owner and security/backup owner approve the operation. Payment recovery additionally requires the payment owner.
5. **Provision isolated recovery:** use the approved recovery account/Region, known-good Terraform commit, provider lockfile, signed images and pre-approved KMS grants.
6. **Restore data:** restore the selected recovery point; never overwrite the only known-good copy.
7. **Validate integrity:** run engine-level checks, schema checks, row/record counts, checksums or domain invariants, referential/business checks and application smoke tests.
8. **Validate security:** verify encryption, IAM access, private endpoints, audit logging, malware/integrity controls and secret rotation.
9. **Reconcile writes/events:** determine the last durable transaction/event, replay only idempotent events, identify duplicates/gaps and obtain business owner approval.
10. **Release traffic:** only after data owner and service owner approve integrity and the incident commander authorizes routing.
11. **Capture evidence:** record start/end timestamps, selected recovery point, measured RPO/RTO, test results, approvers, commands/automation version and deviations.
12. **Improve:** create tracked corrective actions with owner and due date; repeat the failed test.

Automation may collect inventory, check prerequisites, start approved restore jobs and assemble evidence. It must not independently choose the authoritative database, delete recovery points, promote a writer, disable a Region's fence or switch customer traffic without the explicit approval gate.

#### Store-specific restore procedure

| Store | Restore action | Integrity checks before use |
|---|---|---|
| Aurora PostgreSQL | Restore snapshot/PITR to a new cluster in isolated recovery VPC; restore parameter/security configuration from code; apply only approved KMS key grants | Cluster status, schema/migration version, critical table counts, referential checks, latest committed order/payment invariants, application read/write test |
| DynamoDB | Point-in-time restore to a new table; restore indexes, TTL, streams, encryption and access configuration from code; do not overwrite original | Key/index definitions, item counts where feasible, sampled item checks, idempotency ledger, TTL semantics and conditional-write tests |
| S3 | Recover object versions or restore backup copy; validate bucket policy, KMS, Object Lock, replication and lifecycle configuration | Object inventory, version IDs, checksums/ETags where appropriate, manifest completeness and sample decrypt/read |
| OpenSearch | Restore snapshot to isolated domain or rebuild from authoritative source/events | Cluster health, index mappings/templates, shard allocation, document counts, alias targets and representative query results |
| MSK | Recreate/restore topic configuration and ACLs; use replicated topics or replay from durable source/outbox/archive | Partition count/config, schema compatibility, event ID/sequence continuity, duplicate handling, consumer lag and replay bounds |
| Valkey | Restore session/cart snapshot or promote healthy Global Datastore according to incident type; rebuild disposable hot cache | Session validity, cart durable-source reconciliation, TTL behavior, memory headroom and client failover |
| Terraform state | Recover exact state object version from S3 versioning after approval; preserve the damaged version for forensics | State lineage/serial, resource inventory, KMS decrypt, lock operation and read-only plan comparison |
| Git/GitOps | Rebuild from protected remote Git and signed commit/tag; verify pinned chart/image digests and branch protection | Commit signature/provenance, repo access, Argo desired-state diff and known-good release digest |

For Aurora, planned switchover and unplanned failover are not interchangeable. AWS documents planned switchover as a no-data-loss operation when clusters are healthy and synchronized; unplanned failover can lose transactions not yet replicated. The runbook must measure actual replication lag and record the selected operation. See [Aurora Global Database DR guidance](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html).

For DynamoDB MREC, do not equate asynchronous replication with zero RPO. AWS documents per-item last-writer-wins conflict resolution. A restored table or promoted Region must be checked against the single-writer/entity-ownership policy. See [DynamoDB global-table behavior](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html).

For AWS Backup Vault Lock, Compliance mode becomes immutable after the configured grace period. Test retention and restore procedures before starting that lock period; ensure no recovery point is accidentally retained forever. See [AWS Backup Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html).

#### Regional failover decision gates

Do not use a single health check as the failover trigger. Before promoting a data writer or changing routing, evaluate:

| Gate | Required evidence | Stop condition |
|---|---|---|
| Incident scope | Independent external synthetics, AWS health and service dependency view | Evidence indicates only a local workload issue that can be mitigated without Region failover |
| Write fencing | Old Region writer/consumers stopped or proven unable to commit side effects | Cannot prove single-writer ownership |
| Aurora | Secondary cluster healthy; replication lag known; promotion method approved | Unknown data loss exceeds business tolerance |
| DynamoDB | Local replica healthy; replication lag/conflict policy understood; writer ownership epoch changed | Concurrent writers could corrupt business state |
| MSK | Replication lag/offset gap measured; event replay plan approved | Duplicate side effects cannot be safely reconciled |
| Payments | Processor authorization/capture/refund state reconciled; idempotency controls ready | In-flight payment state is ambiguous |
| Standby capacity | EKS nodes/pods, IPs, quotas, ALB targets and dependencies meet minimum service capacity | Tier 0 capacity or network path not ready |
| Security | KMS decrypt, secrets, certificates and workload identity work in standby | Any required key/secret access is unverified |
| Routing | ARC safety rules and target health validated; old writer fenced | Safety rule cannot prove a single active writer |
| Business validation | Login, catalogue, cart, checkout, payment sandbox/approved test, order confirmation | Any critical journey fails |

#### Recovery exercise schedule

| Frequency | Exercise | Minimum scope |
|---|---|---|
| Weekly | Automated restore smoke | Restore one rotating critical dataset to isolated environment; schema and application read check |
| Monthly | Data service restore | Aurora PITR/snapshot, DynamoDB PITR, S3 version recovery, OpenSearch snapshot restore |
| Quarterly | Regional failover game day | EKS warm standby, Aurora promotion, DynamoDB writer transfer, MSK replay, secrets/KMS, edge routing and synthetic checkout |
| Semiannual | Backup-vault compromise scenario | Prove production roles cannot delete/shorten retention; recover using isolated backup administration |
| Annually | Full business continuity rehearsal | End-to-end service and people/process exercise including customer communications, payment reconciliation and failback |

Rotate the specific dataset/service each week so that every Tier 0/1 data domain is restored at least monthly. If a restore test fails, open a P0/P1 issue and repeat after remediation; do not mark the backup control green because the backup job succeeded.

#### Recovery evidence record

~~~yaml
exercise:
  id: DR-REPLACE-YYYY-NNN
  scenario: regional-failover
  environment: isolated-recovery
  primary_region: us-east-1
  recovery_region: us-west-2
  started_at_utc: REPLACE
  declared_at_utc: REPLACE
  service_restored_at_utc: REPLACE
  approved_by:
    incident_commander: REPLACE
    data_owner: REPLACE
    security_owner: REPLACE
  recovery_points:
    aurora: REPLACE_SNAPSHOT_OR_PITR_TIMESTAMP
    dynamodb: REPLACE_PITR_TIMESTAMP
    s3_manifest: REPLACE_OBJECT_VERSION_OR_MANIFEST
    opensearch: REPLACE_SNAPSHOT
  measured:
    rpo_seconds: REPLACE
    rto_seconds: REPLACE
    duplicate_events: REPLACE
    missing_events: REPLACE
  integrity_checks:
    schema: pass-or-fail
    critical_business_invariants: pass-or-fail
    payment_reconciliation: pass-or-fail
    synthetic_journey: pass-or-fail
  deviations: []
  corrective_actions:
    - owner: REPLACE
      due_date: REPLACE
      tracking_reference: REPLACE
~~~

The YAML above is an evidence template, not a generated test result. Keep real timestamps and evidence references in the restricted evidence system, not in a public repository.

**Validation boundary:** defects above were identified by comparing guide code/interfaces with pinned module/provider documentation and the source blueprint. No Terraform validation, Helm lint, Kubernetes schema validation, AWS API call, deployment, plan or apply was executed. Continue to label examples unvalidated until those checks run in a controlled non-production environment.

---

## 26. End-to-end orders service — from source commit to observed production

This worked example connects the platform pieces into one vertical slice. It uses a fictional `orders` service because orders are a Tier 0 business capability in the blueprint. The example is intentionally one service, not an attempt to write all 45 microservices.

**What this section proves:** how a developer change becomes an immutable image, how that image is promoted through Git, how Argo CD reconciles the desired state into EKS, how traffic reaches the pod, how the service accesses data, and how an operator detects and rolls back a bad release.

**What it does not prove:** that these files exist in the current repository, that the code has been built, or that AWS resources have been deployed. All code below is illustrative and requires version/schema validation. No real payment-card data is used; the payments gateway remains a separate account and trust boundary.

### 26.1 First understand the moving parts

| Part | Responsibility | Analogy |
|---|---|---|
| Application source | Implements the orders API and business rules | The recipe |
| Dockerfile | Packages the application and runtime | The sealed lunchbox |
| ECR | Stores immutable built images | The approved warehouse |
| GitHub Actions | Tests and builds the image, then publishes its digest | The factory quality line |
| Helm chart | Describes Kubernetes objects and configurable values | The deployment template |
| GitOps repository | Records the exact image digest and desired configuration | The approved order sheet |
| Argo CD | Compares Git desired state with the cluster and reconciles differences | The supervisor |
| EKS/Kubernetes | Schedules and runs the pods | The operating environment |
| ALB/Ingress | Routes approved HTTP traffic to ready pods | The reception desk |
| AMP/Grafana/OTel | Shows whether the service is healthy and where latency occurs | The instrument panel |

The source repository and GitOps repository are deliberately separate. Application developers change application code. A protected promotion workflow changes the GitOps repository to point to the exact image digest that passed tests and approvals.

### 26.2 Request flow

```mermaid
flowchart LR
  U[Customer] --> CF[CloudFront + WAF]
  CF --> ALB[Private ALB]
  ALB --> ING[AWS Load Balancer Controller / Ingress]
  ING --> SVC[Kubernetes Service]
  SVC --> POD[orders Pods]
  POD --> DB[(Orders Aurora context)]
  POD --> KAFKA[MSK order events]
  POD --> OTEL[OpenTelemetry]
  OTEL --> AMP[AMP metrics]
  OTEL --> TEMPO[Tempo traces]
  OTEL --> LOGS[Approved log pipeline]
```

The diagram is logical. The private ALB and CloudFront VPC-origin security contract is defined in Section 25. Payments processor calls are not drawn as a direct database connection: the orders service calls the approved payments API boundary, and the payments service owns the processor integration.

### 26.3 Example repository layout

```text
orders-service/
  app/
    main.py
  tests/
    test_health.py
  requirements.txt
  requirements-dev.txt
  Dockerfile
  .dockerignore
  .github/
    workflows/
      ci.yaml

platform-gitops/
  apps/
    orders/
      base/
        Chart.yaml
        values.yaml
        templates/
          deployment.yaml
          service.yaml
          serviceaccount.yaml
          pdb.yaml
          hpa.yaml
      environments/
        prod-use1/
          values.yaml
          application.yaml
```

Do not confuse this illustrative service repository with the current documentation repository. The folders above are the files a future implementation repository would create.

### 26.4 Build a tiny service before adding platform features

**File: `app/main.py` — complete minimal teaching example.**

```python
from fastapi import FastAPI
from pydantic import BaseModel
import os

app = FastAPI(title="Meridian Orders API")

class OrderRequest(BaseModel):
    customer_id: str
    sku: str
    quantity: int

@app.get("/health/live")
def live():
    return {"status": "alive"}

@app.get("/health/ready")
def ready():
    # In a real service, check required dependencies with a short timeout.
    # Do not make liveness depend on the database: that can cause restart loops.
    return {"status": "ready"}

@app.post("/orders")
def create_order(order: OrderRequest):
    # Teaching stub only. Real code must validate inventory, idempotency,
    # pricing, authorization and transaction boundaries.
    return {
        "status": "accepted",
        "customer_id": order.customer_id,
        "sku": order.sku,
        "quantity": order.quantity,
        "environment": os.getenv("APP_ENV", "local")
    }
```

Line-by-line concepts:

- `FastAPI` creates the HTTP application and maps Python functions to API routes.
- `OrderRequest` describes the expected request body. Pydantic rejects malformed input types.
- `/health/live` answers whether the process is alive. Kubernetes uses it to decide whether a container should be restarted.
- `/health/ready` answers whether the process is ready to receive traffic. A production implementation checks required dependencies without hanging.
- `/orders` is only a teaching stub. It does not write an order, reserve inventory, charge a customer or publish an event. Those business operations require a transaction/idempotency design and integration tests before this is a real service.

**File: `requirements.txt`**

```text
fastapi==0.115.12
uvicorn[standard]==0.34.0
```

**File: `requirements-dev.txt`**

```text
-r requirements.txt
pytest==8.3.5
httpx==0.28.1
```

These pins are illustrative, not a current approved dependency lock. A real repository should use a generated lock with hashes, dependency review and an approved update cadence.

**File: `tests/test_health.py`**

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_liveness():
    response = client.get("/health/live")
    assert response.status_code == 200
    assert response.json()["status"] == "alive"

def test_readiness():
    response = client.get("/health/ready")
    assert response.status_code == 200

def test_order_request_shape():
    response = client.post(
        "/orders",
        json={"customer_id": "customer-demo", "sku": "SKU-100", "quantity": 2},
    )
    assert response.status_code == 200
    assert response.json()["status"] == "accepted"
```

Run locally from the service repository:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
pytest -q
uvicorn app.main:app --host 127.0.0.1 --port 8080
```

Expected result: three tests pass; the local API listens on port 8080. These commands create a local Python virtual environment only. They do not contact AWS.

### 26.5 Package the application into a container

A container image packages the application and its runtime dependencies. The image is built once, identified by a digest and promoted unchanged. Do not rebuild a different image for production after testing the same source in dev.

**File: `Dockerfile` — complete illustrative multi-stage pattern.**

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt

FROM python:3.12-slim AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
WORKDIR /app
RUN addgroup --system app && adduser --system --ingroup app app
COPY --from=builder /wheels /wheels
COPY requirements.txt .
RUN pip install --no-cache-dir --no-index --find-links=/wheels -r requirements.txt \
    && rm -rf /wheels
COPY app/ ./app/
USER app
EXPOSE 8080
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

The builder stage downloads/builds wheels; the runtime stage contains only the runtime dependencies and application. Running as a non-root user reduces the impact of a process compromise. Production hardening should also pin the base image by digest, scan it, generate an SBOM, verify provenance, set a read-only root filesystem where compatible, drop Linux capabilities and apply CPU/memory limits.

**File: `.dockerignore`**

```text
.git
.venv
__pycache__
.pytest_cache
.env
*.pem
*.key
```

Local build/test commands:

```bash
docker build -t orders:local .
docker run --rm -p 8080:8080 orders:local
curl -fsS http://127.0.0.1:8080/health/ready
```

Expected result: Docker builds the image and curl returns a small JSON readiness response. Never include `.env`, credentials, private keys or local test data in the image.

### 26.6 CI: test, scan, publish and record the digest

CI should run on a pull request without AWS credentials. Publishing is a separate protected job that receives an OIDC token and assumes only the ECR publisher role. The production promotion role is separate again.

**Pipeline sequence**

1. Check out the exact commit.
2. Install the pinned language toolchain and dependencies.
3. Run unit tests and linting.
4. Scan dependencies and source for known vulnerabilities/secrets.
5. Build the image.
6. Generate an SBOM and scan the image.
7. Assume the non-production ECR publishing role through GitHub OIDC.
8. Push an immutable commit tag to ECR and capture the returned image digest.
9. Sign/attest the digest and store verification evidence.
10. Open a promotion PR to the GitOps repository with the digest, not a mutable tag.

**File: `.github/workflows/ci.yaml` — workflow outline, not drop-in production YAML.**

```yaml
name: orders-ci
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@REVIEWED_FULL_COMMIT_SHA
        with:
          persist-credentials: false
      - name: Set up Python
        uses: actions/setup-python@REVIEWED_FULL_COMMIT_SHA
        with:
          python-version: "3.12"
      - run: pip install -r requirements-dev.txt
      - run: pytest -q
      # Add pinned lint, secret, dependency and SAST tools.

  image:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: [test]
    permissions:
      contents: read
      id-token: write
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@REVIEWED_FULL_COMMIT_SHA
        with:
          persist-credentials: false
      # Add pinned Docker build, SBOM, scan, OIDC login and ECR push steps.
      # Capture and publish the immutable sha256 digest as a build artifact.
      # Sign/attest the digest before any GitOps promotion is opened.
```

This deliberately leaves registry login/push and signing steps as explicit additions because they depend on the selected immutable actions, ECR account ownership, role ARNs, signing identity and provenance format. Do not copy placeholder action references into a live workflow. The trust policy must bind the exact repository and protected environment, as described in Section 9.

**Digest versus tag:** `orders:main` can point to different images tomorrow. `orders@sha256:...` identifies one exact image. GitOps should deploy the digest produced by the successful CI run and verified by the admission policy.

### 26.7 Deploy the service through Helm and GitOps

Helm packages Kubernetes resources into a reusable chart. The chart is the template; the environment values file supplies settings for a particular cluster. GitOps stores the chart version/configuration and exact image digest that Argo CD should reconcile.

**File: `charts/orders/values.yaml` — base defaults.**

```yaml
replicaCount: 3

image:
  repository: ACCOUNT.dkr.ecr.us-east-1.amazonaws.com/orders
  digest: "sha256:REPLACE_WITH_VERIFIED_DIGEST"

service:
  port: 8080

resources:
  requests:
    cpu: 250m
    memory: 512Mi
  limits:
    cpu: "1"
    memory: 1Gi

serviceAccount:
  create: true
  name: orders

podDisruptionBudget:
  minAvailable: 2

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 30
  targetCPUUtilizationPercentage: 65
```

The values above are a starting point, not capacity sizing. Meridian's 10M-user and 18,000-request/second design envelope must be validated with service-specific load tests, database connection budgets, pod density, IP capacity and node scale-up timing. A single service's replicas cannot be derived from the company-wide pod count.

**File: `charts/orders/templates/deployment.yaml` — essential workload contract.**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app.kubernetes.io/name: orders
  template:
    metadata:
      labels:
        app.kubernetes.io/name: orders
    spec:
      serviceAccountName: {{ .Values.serviceAccount.name }}
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: orders
          image: "{{ .Values.image.repository }}@{{ .Values.image.digest }}"
          ports:
            - name: http
              containerPort: 8080
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          readinessProbe:
            httpGet:
              path: /health/ready
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health/live
              port: http
            periodSeconds: 10
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
```

The Kubernetes API token is disabled because this service does not need to call the Kubernetes API. AWS Pod Identity uses its own projected identity token path and still requires the Pod Identity Agent, association and supported SDK; validate this exact image/runtime combination before rollout.

**File: `charts/orders/templates/service.yaml`**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: orders
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: orders
  ports:
    - name: http
      port: 8080
      targetPort: http
```

**File: `charts/orders/templates/pdb.yaml`**

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: orders
spec:
  minAvailable: {{ .Values.podDisruptionBudget.minAvailable }}
  selector:
    matchLabels:
      app.kubernetes.io/name: orders
```

**File: `charts/orders/templates/hpa.yaml`**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: orders
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: orders
  minReplicas: {{ .Values.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.targetCPUUtilizationPercentage }}
```

The chart also needs a ServiceAccount template, NetworkPolicy, ingress/target-group contract and environment-specific configuration. Do not add database passwords to Helm values or Git. Use Secrets Manager plus the approved External Secrets integration or another reviewed secret-delivery pattern. IAM permissions belong to the service's Pod Identity role, not the node role.

#### Complete the workload identity, network and ingress contract

The earlier Deployment is not yet a complete application release. Kubernetes needs to know which service account the pod runs as, which AWS role that identity maps to, which network conversations are allowed, and how the load balancer sends traffic to the Service.

**Step 1 — create a dedicated Kubernetes ServiceAccount**

File: `charts/orders/templates/serviceaccount.yaml`

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: {{ .Values.serviceAccount.name }}
  namespace: {{ .Release.Namespace }}
automountServiceAccountToken: false
```

A ServiceAccount is the Kubernetes identity assigned to the pod. It is not automatically an AWS identity. With EKS Pod Identity, an association outside the chart maps the cluster, namespace and ServiceAccount name to an IAM role. Do not put an IAM access key or secret in this YAML.

**Step 2 — create the IAM role trust relationship**

The IAM role trust policy must trust the EKS Pod Identity service principal and allow only the required session actions. This is a partial policy pattern; add the account's permission boundary, organization conditions and role path according to the identity standard.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowEksPodIdentity",
      "Effect": "Allow",
      "Principal": {
        "Service": "pods.eks.amazonaws.com"
      },
      "Action": [
        "sts:AssumeRole",
        "sts:TagSession"
      ],
      "Condition": {
        "StringEquals": {
          "aws:SourceOrgId": "o-REPLACE_WITH_ORG_ID",
          "aws:RequestTag/kubernetes-namespace": "orders",
          "aws:RequestTag/kubernetes-service-account": "orders"
        }
      }
    }
  ]
}
```

For a multi-account organization, add the confused-deputy protection condition `aws:SourceOrgId` using the actual AWS Organizations ID. The example below also constrains the EKS session tags to the `orders` namespace and ServiceAccount. Replace the organization placeholder; do not remove these conditions without a reviewed security decision. AWS documents these condition keys for restricting which namespace and ServiceAccount can use a Pod Identity role. <https://docs.aws.amazon.com/eks/latest/userguide/pod-id-role.html>

The role's permissions policy is separate from its trust policy:

- The **trust policy** answers: which identity service may assume this role?
- The **permissions policy** answers: what may a pod using this role do?

For example, if the service reads one database credential from Secrets Manager, grant `secretsmanager:GetSecretValue` on that one secret ARN and only the required KMS decrypt permission on the key protecting it. If the service uses IAM database authentication, grant `rds-db:connect` only on the exact database user resource ARN. Do not grant broad `secretsmanager:*`, `rds:*` or `kms:*` permissions.

**Step 3 — associate the role with the EKS ServiceAccount**

File: `infra-live/prod-apps/us-east-1/20-eks-addons/pod-identity.tf`

```hcl
resource "aws_eks_pod_identity_association" "orders" {
  cluster_name    = var.cluster_name
  namespace       = "orders"
  service_account = "orders"
  role_arn        = aws_iam_role.orders_pod_identity.arn
}
```

This is an illustrative association; `aws_iam_role.orders_pod_identity` must be defined with the trust and least-privilege policies above. The EKS Pod Identity Agent add-on must be installed and healthy on the cluster, and the AWS SDK in the container must support the Pod Identity credential provider. The pod does not receive AWS permissions merely because the Terraform association exists: verify the agent, association, trust policy, role permissions and SDK behavior together.

**Step 4 — define a default-deny network policy**

A NetworkPolicy is a pod-level traffic policy. The following pattern denies all ingress and egress by default for pods selected by the policy. Add narrowly scoped allow policies for the actual ingress-controller namespace, DNS resolver and approved database/message endpoints.

File: `charts/orders/templates/networkpolicy-default-deny.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: orders-default-deny
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: orders
  policyTypes:
    - Ingress
    - Egress
```

A second policy must permit only the required flows. For example, DNS egress needs UDP and TCP port 53 to the cluster DNS pods; ingress needs the application port from the approved ingress-controller pods; database and MSK egress need the exact destination ranges and ports approved by the network design. Do not copy a broad `0.0.0.0/0` egress rule as a shortcut.

**Important EKS distinction:** Kubernetes NetworkPolicy objects have no effect unless the cluster's network implementation enforces them. Confirm the selected AWS VPC CNI network-policy feature or approved policy engine, its version and enforcement mode. Also test how policy enforcement interacts with security groups for pods, node security groups, DNS and cross-VPC destinations. A YAML object existing in the API is not proof that packets are blocked.

**Step 5 — expose the Service through the AWS Load Balancer Controller**

The Service remains `ClusterIP`; the Ingress asks the AWS Load Balancer Controller to provision/configure an ALB. The ALB should be internal for this private-origin pattern. The certificate ARN, subnet discovery tags and security-group contract must be supplied by the approved regional-origin stack.

File: `charts/orders/templates/ingress.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: orders
  annotations:
    alb.ingress.kubernetes.io/scheme: internal
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/backend-protocol: HTTP
    alb.ingress.kubernetes.io/healthcheck-path: /health/ready
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
    alb.ingress.kubernetes.io/certificate-arn: REPLACE_WITH_REGIONAL_CERTIFICATE_ARN
    alb.ingress.kubernetes.io/ssl-redirect: "443"
spec:
  ingressClassName: alb
  rules:
    - host: orders.internal.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: orders
                port:
                  number: 8080
```

This Ingress is an illustrative regional ALB origin, not the complete CloudFront configuration. The regional-origin layer must constrain inbound traffic to the approved CloudFront VPC-origin path (or another explicitly approved caller), and the ALB security group must not become broadly reachable from the VPC. The ALB controller's IAM role, subnet discovery, target health, listener policy, TLS policy, access logs and deletion protection must also be configured and tested. CloudFront VPC origin and the viewer-facing global edge are configured in the global-edge stack, not by this Ingress alone.

**Step 6 — add scheduling and disruption controls**

For a production service, replicas should spread across Availability Zones and nodes. Add topology spread constraints and a termination grace period to the Deployment pod spec:

```yaml
spec:
  terminationGracePeriodSeconds: 45
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: DoNotSchedule
      labelSelector:
        matchLabels:
          app.kubernetes.io/name: orders
    - maxSkew: 1
      topologyKey: kubernetes.io/hostname
      whenUnsatisfiable: ScheduleAnyway
      labelSelector:
        matchLabels:
          app.kubernetes.io/name: orders
```

These fields belong under `Deployment.spec.template.spec` alongside `serviceAccountName` and `containers`. The cluster must have enough eligible nodes and zones to satisfy the constraints; otherwise pods can remain Pending. Test node-drain behavior and graceful request shutdown before setting a strict disruption budget.

#### Step-by-step chart validation

Run these from the directory containing the Helm chart, using the pinned Helm and Kubernetes versions:

```bash
helm lint charts/orders
helm template orders charts/orders \
  --namespace orders \
  --set image.repository=123456789012.dkr.ecr.us-east-1.amazonaws.com/orders \
  --set image.digest=sha256:REPLACE_WITH_A_TEST_DIGEST
```

Expected result: lint reports no chart errors and template renders Kubernetes YAML. A placeholder digest may render but is not a deployable image. Next, validate the rendered manifests against the target Kubernetes API version and installed CRDs in CI. Then test the chart in a disposable non-production cluster.

Common symptoms:

| Symptom | Likely cause | First checks |
|---|---|---|
| Pod is `ImagePullBackOff` | Wrong image URI/digest or ECR pull path/permissions | Image exists in the target Region; node or image-pull identity has ECR pull access |
| Pod is `Pending` | Insufficient CPU/memory, AZ spread constraint or IP capacity | Pod events, node allocatable capacity, subnet free IPs and topology |
| Pod is `CrashLoopBackOff` | Process exits, config missing or read-only filesystem incompatibility | Previous container logs, exit code, mounted paths and startup behavior |
| Pod is Ready but ALB target is unhealthy | Health path/port mismatch or security-group path blocked | Target group health reason, readiness endpoint and ALB-to-pod path |
| Pod cannot read a secret | Pod Identity agent/association/trust/permissions/SDK issue | Agent pods, association, role trust, CloudTrail denial and SDK credential chain |
| DNS works but database connection fails | Route, SG, TLS, authentication or NetworkPolicy issue | DNS answer, route tables, SG/NACL, policy counters and database auth logs |

Do not resolve these symptoms by granting cluster-admin, attaching AdministratorAccess to the node role or opening all egress. Diagnose the failed layer and grant only the permission or route the service requires.

#### Database and event access

The production `orders` service should access only its own Aurora orders context and the approved MSK topics. The network path is private; the database security group permits the service's approved source security group on the database port. IAM/database authentication, TLS, connection pooling, schema migration and secret rotation are separate controls.

The service should use an idempotency key for order creation and an outbox/transactional publishing pattern so a committed order and its event cannot silently diverge. This sample API does not implement those controls; they are a required business-logic increment before any real customer traffic.

### 26.8 Register the app with Argo CD

A GitOps Application tells Argo CD which Git path contains the desired configuration and which registered cluster/namespace is the destination.

**File: `platform-gitops/apps/orders/environments/prod-use1/application.yaml` — illustrative Application.**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: orders-prod-use1
  namespace: argocd-prod
spec:
  project: prod-apps
  source:
    repoURL: https://github.com/meridian-org/platform-gitops.git
    targetRevision: main
    path: apps/orders/base
    helm:
      valueFiles:
        - environments/prod-use1/values.yaml
  destination:
    name: prod-apps-use1
    namespace: orders
  syncPolicy:
    automated:
      selfHeal: true
      prune: false
    syncOptions:
      - CreateNamespace=true
```

The target cluster must already be registered with the production Argo hub and constrained by the AppProject. The hub's private network path, cluster credentials/access entry and RBAC must be tested before this Application can sync. For production, protect the GitOps branch and require a reviewed promotion PR. Keep prune disabled until deletion behavior and resource ownership have been tested.

### 26.9 Release sequence and rollback

| Stage | Action | Gate |
|---|---|---|
| Pull request | Run tests, lint, security and policy checks | All required checks pass |
| Merge to main | Build, scan, sign and publish image | Immutable ECR digest and provenance exist |
| Dev | GitOps PR updates dev digest | Smoke tests pass |
| Staging | Promote the same digest | Integration, migration and rollback tests pass |
| Production primary | Approved PR changes prod-use1 digest | Canary health and SLO analysis pass |
| Production bake | Observe error, latency, saturation and business metrics | No error-budget burn beyond agreed thresholds |
| DR Region | Promote the same verified digest after primary bake | DR readiness and data compatibility pass |

A rollback is a Git change that restores the last known-good digest and compatible configuration. Argo CD then reconciles the cluster back to that declared version. Do not use a manual `kubectl set image` as the normal release path; it creates drift and Argo may revert it. Database changes must use expand/contract migrations so application rollback remains possible.

### 26.10 Observe the service

At minimum, the orders service should expose:

- **Metrics:** request count, error count, request duration histogram, in-flight requests, process saturation, dependency latency, database pool usage and queue publish failures.
- **Logs:** structured JSON with timestamp, severity, service, environment, trace ID and request ID. Never log credentials, payment data or unnecessary personal data.
- **Traces:** inbound HTTP span plus child spans for Aurora, MSK and downstream service calls. Propagate W3C trace context.
- **Business signals:** accepted orders, rejected orders, idempotency conflicts, order-to-event delay and synthetic checkout success.

Example SLI definitions:

```text
Availability SLI = successful eligible order API requests / all eligible order API requests
Latency SLI      = eligible order API requests completed within 1.5 seconds / all eligible requests
```

The blueprint's Tier 0 target is 99.95% availability and 1.5-second p99 latency for the money path. Agree exact request eligibility, maintenance treatment and measurement window before publishing an SLO. A pod being Ready does not prove that checkout works.

### 26.11 Failure drills and acceptance

| Failure injected in a controlled test | Expected behavior | Evidence to retain |
|---|---|---|
| Invalid request body | API rejects request without creating an order | Test output and application log |
| Pod process exits | Kubernetes restarts/replaces it; Service sends traffic only to ready pods | Pod events and synthetic check |
| One pod becomes unready | Traffic drains from that pod; remaining replicas serve requests | EndpointSlice and request success |
| New image fails readiness | Canary does not receive promotion; rollout pauses/aborts | Rollout status and AnalysisRun |
| Error rate rises after promotion | Rollback PR restores prior digest; Argo reconciles | Git history, rollout and SLO graph |
| Argo hub unavailable | Existing pods continue serving; deployments pause | Synthetic check and Argo recovery record |
| Aurora connection unavailable | Service fails safely, applies bounded retries/circuit breaker; no duplicate order | Dependency metrics and idempotency test |
| MSK publish delayed | Outbox remains retryable; order/event reconciliation catches lag | Outbox age and consumer-lag dashboard |
| Management-to-spoke route removed | Argo marks target unreachable; workload traffic continues | Route/Resolver evidence and Argo status |

**Completion checklist**

- [ ] The service API contract and business invariants are reviewed.
- [ ] Unit, integration and negative tests pass.
- [ ] Container runs as non-root and has no embedded secrets.
- [ ] Image is scanned, has an SBOM, is signed and has verifiable provenance.
- [ ] ECR digest is immutable and promotion uses the digest.
- [ ] Pod Identity role is least-privilege and tested with a denied-action case.
- [ ] Network policy and database security-group path are approved.
- [ ] Helm templates render against pinned Kubernetes APIs.
- [ ] Argo AppProject limits repository, destination and resource permissions.
- [ ] Canary analysis and rollback are tested with both success and failure.
- [ ] Metrics, logs, traces, SLOs, dashboards and alerts are reviewed.
- [ ] Backup, restore, DR and ownership runbooks are linked.
- [ ] Production acceptance evidence is approved by service, platform, security and operations owners.

**Do not call this example production-ready when the checklist is merely written.** The sample endpoint is intentionally a stub. A real orders service needs transaction semantics, inventory reservation, payment orchestration, idempotency, authorization, schema migration, data retention, load tests and PCI-boundary review before release.

---

