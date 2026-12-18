# Meridian — Production-Scale AWS Platform Implementation

> No-deploy implementation reference for the complete Production AWS Platform Blueprint. This is not a Kind demo or a single-service lab. It preserves the 10M-user scale, multi-account organization, two Regions, isolated payments boundary, EKS fleet, data platform, delivery hubs, observability and warm-standby DR. Configuration examples use placeholders. No AWS resources are created.

## 1. Scale contract

| Dimension | Blueprint target |
|---|---|
| Business | 10M users, 45 microservices, 14 squads |
| Accounts | 12 explicitly named core accounts; PDF headline says about 14; plus 14 squad sandboxes. Two core accounts remain unnamed and require an ADR |
| Regions | us-east-1 primary; us-west-2 warm standby |
| Network | IPAM, /16 VPC per account/Region, 3 AZs, TGW segmentation, central inspection |
| EKS | platform-hub, dev, staging, perf, prod-apps-use1/usw2, prod-pay-use1/usw2 |
| Nodes | apps primary ~70 steady/up to 170; apps DR ~20; payments primary ~12; payments DR ~6 |
| Pods | ~550 normal peak, up to 1,600 event peak; 45 services |
| Data | Five Aurora contexts, DynamoDB global tables, Valkey, OpenSearch, MSK, S3 lake |
| Delivery | GitHub Actions, ECR, OIDC, signed/scanned artifacts, two Argo CD hubs, Rollouts |
| Observability | AMP, Managed Grafana, OpenTelemetry, Tempo, OpenSearch; ~12M active series planning figure |
| DR | Warm standby in us-west-2, isolated backup-vault account, cross-Region replication |

**No-deploy boundary:** do not run terraform apply, terragrunt apply, AFT account vending, Control Tower enrollment, EKS/database creation, IAM mutation or DNS changes. Static validation and mocked tests are in scope. IDs, emails, domains and secrets are placeholders.

### PDF reconciliation and decisions still required
- **Accounts:** the detailed OU table names 12 core accounts (management; three security; two infrastructure; three non-production; two production; one data-lake) plus 14 squad sandboxes. The headline says about 14 AWS accounts. Do not invent two missing accounts; record the discrepancy for an ADR.
- **Argo CD:** the PDF describes one shared platform-hub cluster and two Argo CD hubs. This guide models two isolated installations on that cluster. If two clusters were intended, revise inventory and capacity.
- **Aurora:** four non-payment clusters (orders, inventory, catalogue, identity) belong to `prod-apps`; payments has its own database in `prod-payments`. That is five contexts across two accounts, not five clusters in one account.
- **Application nodes:** ~70 steady / up to 170 event capacity and the ~150 normal-peak reference need a workload-model reconciliation. Preserve the larger event envelope until load tests justify a change.
- **Cluster count:** eight total: platform-hub, dev, staging, perf, two apps-region clusters and two payments-region clusters.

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

TGW domains: rt-prod (prod-apps, prod-payments, data-lake, shared-services); rt-nonprod (dev, staging, perf, shared-services); rt-shared (network-hub inspection/DNS). TGW peering connects Regions for replication/DR. prod-apps→prod-payments is named service ports only, enforced by SG, Network Firewall and application auth.

**Route policy input**

~~~yaml
route_domains:
  rt-prod:
    attachments: [prod-apps, prod-payments, data-lake, shared-services]
    allowed_flows:
      - {from: prod-apps, to: shared-services, purpose: platform-control}
      - {from: prod-apps, to: data-lake, purpose: approved-analytics-export}
      - {from: prod-apps, to: prod-payments, purpose: payment-api-only, enforcement: [sg, firewall, app-auth]}
  rt-nonprod:
    attachments: [dev, staging, perf, shared-services]
  rt-shared:
    attachments: [network-hub]
    purpose: inspection-dns-controlled-egress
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

## 7. EKS fleet

| Cluster | Account/Region | Purpose | Nodes |
|---|---|---|---:|
| platform-hub | shared-services/use1 | Argo, Grafana, platform, CI | 6 |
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
  source = "terraform-aws-modules/eks/aws"
  version = "20.37.1"
  cluster_name = var.cluster_name
  cluster_version = var.kubernetes_version
  vpc_id = var.vpc_id
  subnet_ids = var.private_subnet_ids
  enable_irsa = true
  cluster_endpoint_public_access = false
  cluster_endpoint_private_access = true
  authentication_mode = "API"
  cluster_encryption_config = {
    provider_key_arn = var.eks_kms_key_arn
    resources = ["secrets"]
  }
  cluster_enabled_log_types = ["api","audit","authenticator","controllerManager","scheduler"]
  cluster_addons = {
    coredns = {most_recent = false}
    kube-proxy = {most_recent = false}
    vpc-cni = {most_recent = false}
    eks-pod-identity-agent = {most_recent = false}
    aws-ebs-csi-driver = {most_recent = false}
  }
  eks_managed_node_groups = {
    system = {
      name = "meridian-system"
      instance_types = var.system_instance_types
      capacity_type = "ON_DEMAND"
      min_size = 3
      max_size = 6
      desired_size = 3
      ami_type = "BOTTLEROCKET_x86_64"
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

| Order | Workstream | Evidence |
|---:|---|---|
| 1 | Architecture/ADRs | Account, cluster, Aurora inventories reconciled; CIDRs checked |
| 2 | Organizations/Control Tower/AFT | OU/account request; SCP allow/deny tests |
| 3 | Identity/security | Permission matrix, OIDC tests, logging/KMS checks |
| 4 | IPAM/network/TGW | Route matrix, overlap tests, firewall/DNS design |
| 5 | Terraform | State isolation, fmt/validate/TFLint/Checkov |
| 6 | EKS fleet | Eight-cluster inventory, node pools, admission, quotas, upgrade plan |
| 7 | Data | Five Aurora contexts, DynamoDB, Valkey, MSK, OpenSearch, S3, backup |
| 8 | Supply chain/CI | OIDC, pinned actions, SBOM, scan, signature/provenance |
| 9 | GitOps | Two hubs, AppProjects, ApplicationSets, canary/rollback |
| 10 | Observability | OTel pipelines, cardinality budget, SLO/alert tests |
| 11 | DR/operations | Restore/failover/failback runbooks and evidence |
| 12 | FinOps | Budgets, tags, allocation and cost thresholds |

A gate is complete only when code/tests exist and evidence is reviewed. No-deploy work cannot prove AWS integration, performance, achieved RTO/RPO, PCI compliance or production readiness.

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

**Status:** corrected implementation reference only; not a deployable infrastructure repository or proof of production readiness. The next code-bearing increment should be the organization/AFT control plane and 00-baseline/10-network layers, with static tests and mocked policy/plan checks only.

## 18. Implementation increment 1 — Organizations, Control Tower, AFT and account baseline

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
  required_version = ">= 1.6.1, < 2.0.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      # Replace with the centrally approved exact provider pin.
      version = ">= 5.90, < 6.0"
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

This is a subnet-allocation pattern, not a complete VPC module. IGW, NAT, route tables, endpoints, Flow Logs, TGW attachment and SGs are separate. Transit /28 subnets can use cidrsubnet(vpc_cidr, 12, 1280/1281/1282) only after those netnums are reserved in the approved manifest; for a 10.x.0.0/16 VPC they resolve to the .20.0/28, .20.16/28 and .20.32/28 ranges. The actual implementation must use an exact approved provider pin and validate all generated subnets for uniqueness, containment and overlap.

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
| rt-prod | prod-apps, prod-payments, data-lake, platform-prod | Approved prod/data/platform-prod and corporate prefixes | Production only; no non-prod |
| rt-nonprod | dev, staging, perf, platform-nonprod | Approved non-prod/platform-nonprod and corporate prefixes | Non-production only; no prod |
| rt-inspection | Inspection VPC | Spoke return prefixes and static inspection/default routes | Controlled inspection/egress |
| rt-network-services | network-hub | Only Resolver/inspection/operations prefixes | Network services, not unrestricted transit |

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

resource "aws_ec2_transit_gateway_route_table" "prod" {
  transit_gateway_id = aws_ec2_transit_gateway.regional.id
  tags = { Name = "rt-prod" }
}

resource "aws_ec2_transit_gateway_route_table" "nonprod" {
  transit_gateway_id = aws_ec2_transit_gateway.regional.id
  tags = { Name = "rt-nonprod" }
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

### 19.8 Centralized payment egress inspection

The blueprint intentionally uses two egress models:
- prod-apps and non-prod: same-AZ NAT Gateway per AZ plus private AWS service endpoints.
- prod-payments: centralized AWS Network Firewall in network-hub with an explicit allowlist for processor, fraud vendor and required AWS services.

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
| TGW | Inter-VPC segmentation | Separate prod/nonprod/inspection tables |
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
8. rt-prod has no non-prod routes and rt-nonprod has no prod routes.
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
