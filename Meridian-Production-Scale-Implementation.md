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
