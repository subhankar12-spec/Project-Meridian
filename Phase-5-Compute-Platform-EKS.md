# Phase 5 – Compute Platform (EKS)

**Project:** Meridian Commerce Platform  
**Phase:** 5 of 18  
**Status:** COMPLETED – reference documentation only  
**Document version:** 1.0  
**Last updated:** 18 December 2026  
**Primary Region:** `us-east-1`  
**Disaster-recovery Region:** `us-west-2`

> **Important scope statement:** This chapter is an architecture, implementation and operations handbook. It does not mean that an AWS account, EKS cluster, node group, load balancer or Kubernetes workload has been deployed. All Terraform and Kubernetes examples are illustrative starting points. Pin and validate versions, provider schemas, IAM permissions, quotas, AMI availability and regional support in a non-production account before adoption.

---

## 1. Objectives

By the end of this phase, an engineer should be able to:

1. Explain the EKS control plane, data plane, nodes, Pods, Deployments, Services, namespaces and scheduling.
2. Design the Meridian cluster fleet without creating an unnecessary cluster per squad.
3. Build an EKS cluster through the Phase 4 Terraform/Terragrunt delivery model.
4. Operate a small, resilient managed system node group and Karpenter-managed application capacity.
5. Understand NodePools, EC2NodeClasses, disruption budgets, Spot interruption handling and capacity headroom.
6. Install and lifecycle-manage EKS add-ons, ingress controllers and platform services without conflicting ownership.
7. Apply namespace isolation, resource governance, Pod Security Admission, network policies and workload identity.
8. Route customer traffic from CloudFront through a private ALB to Kubernetes Services and Pods.
9. Validate cluster health, capacity, networking, IAM, ingress and upgrade readiness.
10. Plan Kubernetes upgrades, node replacement and recovery safely.

## 2. Expected outcomes

The Phase 5 design baseline is:

- Managed EKS control plane in each environment/Region.
- Three-AZ production data plane in the primary Region.
- Private Kubernetes API endpoint; no public API endpoint for production.
- A small, on-demand EKS managed node group for critical platform components and Karpenter itself.
- Karpenter for elastic application and batch nodes.
- Bottlerocket as the preferred node operating system, subject to workload and operational compatibility.
- AWS VPC CNI for Pod networking and its supported Kubernetes NetworkPolicy implementation.
- EKS access entries as the primary IAM-principal access mechanism.
- EKS Pod Identity for application AWS permissions.
- Terraform creates the cluster and bootstraps platform add-ons; Argo CD becomes the ongoing owner of Git-managed Kubernetes add-on and workload configuration after a deliberate handoff.
- AWS Load Balancer Controller provisions internal ALBs from approved Kubernetes Ingress resources.
- Namespace-per-microservice tenancy with quotas, limits, default-deny network policies and restricted Pod Security Standards.
- Separate payments cluster in the dedicated payments account.

## 3. Source labels and decision discipline

This chapter distinguishes four kinds of statements:

- **Blueprint baseline:** explicitly stated in the uploaded *Production AWS Platform Blueprint*, Section 6, pages 35–43.
- **AWS/Kubernetes current guidance:** details checked against official AWS and Karpenter documentation as of 18 December 2026.
- **CTO recommendation:** implementation guardrails adopted to make the reference design operable.
- **Validation item:** a company-specific choice that cannot be established from the fictional Meridian blueprint.

The blueprint describes a reference architecture, not a copy-and-run installer. Its Kubernetes version and Terraform snippets are examples, not current-version declarations.

## 4. Prerequisites and dependencies

### 4.1 Earlier architecture inputs

The intended dependencies are:

- **Phase 1:** Organizations, workload accounts, account boundaries and governance.
- **Phase 2:** human access, CI roles, node roles, EKS Pod Identity, KMS and secrets policies.
- **Phase 3:** VPC, private application subnets in three AZs, route tables, security groups, VPC endpoints, Transit Gateway and DNS.
- **Phase 4:** Terraform module repository, Terragrunt live configuration, S3 remote state with locking, OIDC plan/apply roles and CI controls.

**Project-tracker qualification:** the current uploaded master instruction says to treat the project as a fresh restart and not rely on old phase-completion claims. The Phase 5 request is being handled explicitly, but the previous phase artifacts were not present in the current mounted file set for direct validation. Consequently, this chapter defines their required interfaces and flags the cross-phase validation as a pre-deployment gate. Do not interpret this chapter as proof that Phases 0–4 have been revalidated.

### 4.2 Required access and tools

- AWS CLI v2 with IAM Identity Center/SSO configured.
- `kubectl` compatible with the cluster Kubernetes version.
- Terraform and Terragrunt versions pinned in the repository toolchain.
- Helm and Git.
- `jq` and `yq` for command-line inspection.
- A private network path (VPN, Direct Connect, approved bastion or in-VPC runner) to the private Kubernetes API.
- Read-only production access by default; JIT approval for production mutation.

Never store AWS access keys or static Kubernetes credentials in developer workstations, CI variables, container images or repositories.

## 5. Kubernetes and EKS fundamentals

### 5.1 What Kubernetes does

Kubernetes is a declarative orchestration system. An operator declares the desired state—for example, 12 replicas of the `orders` service—and controllers continuously compare actual state with desired state and take corrective action.

Important objects:

| Object | Purpose |
|---|---|
| Cluster | Kubernetes API, control plane and worker capacity for a set of workloads |
| Node | Worker machine, normally an EC2 instance in this design |
| Pod | Smallest schedulable unit; one or more tightly coupled containers |
| Deployment | Declares a desired number of interchangeable Pods and manages rolling replacement |
| ReplicaSet | Maintains the Pod replica count for a Deployment |
| Service | Stable virtual endpoint and service discovery for a set of Pods |
| Ingress | HTTP/HTTPS routing intent; a controller implements it using a load balancer |
| Namespace | Logical grouping and policy boundary within a cluster |
| ConfigMap | Non-secret configuration data |
| Secret | Kubernetes API object for sensitive values; requires encryption, access control and careful handling |
| DaemonSet | Ensures a Pod runs on eligible nodes, often for node-level agents |
| StatefulSet | Stable identity/storage semantics for stateful workloads |
| Job/CronJob | Run-to-completion and scheduled workloads |
| HPA | Adjusts Pod replica count from metrics |
| PDB | Limits voluntary disruption of replicated workloads |
| NetworkPolicy | Defines allowed Pod ingress/egress when supported by the CNI implementation |
| ResourceQuota/LimitRange | Controls namespace resource consumption and default requests/limits |
| PriorityClass | Influences scheduling and preemption priority |

Kubernetes is not a database, a service mesh, a CI system or a substitute for application-level resilience. It can restart a failed process; it cannot make an unsafe database migration safe or guarantee that an application is stateless.

### 5.2 Control plane versus data plane

**Amazon EKS control plane** is AWS-operated. It includes the Kubernetes API server and control-plane components distributed across multiple Availability Zones. Customers configure and use it but do not manage its underlying EC2 instances.

**Data plane** is the compute on which customer Pods run. In Meridian's baseline, this is primarily EC2 worker nodes managed through EKS managed node groups and Karpenter.

The control plane and data plane have different failure modes:
- A control-plane/API issue affects scheduling and management operations; already-running Pods may continue serving traffic.
- A node, AZ, CNI or application failure affects the workloads on that capacity.
- A cluster upgrade is not the same operation as replacing worker nodes.
- EKS control-plane availability does not make an application highly available if all replicas are in one AZ or depend on one database endpoint.

### 5.3 Reconciliation model

A Deployment says “run N replicas.” The scheduler places Pods that fit on nodes. Kubelet starts the containers and reports status. If a Pod fails, controllers replace it. If no node can fit a Pod, it remains Pending; Karpenter can observe the unschedulable Pod and provision a suitable EC2 instance.

This is why accurate CPU/memory **requests** matter: the scheduler places Pods based on requests, not on the CPU usage an engineer hopes they will consume.

## 6. Meridian cluster architecture

### 6.1 Blueprint fleet inventory

The blueprint’s Section 6.1, page 35, specifies this inventory:

| Cluster | Account / Region | Purpose | Blueprint steady-state size |
|---|---|---|---:|
| `platform-hub` | shared-services / `us-east-1` | Argo CD hub, Grafana, Atlantis-style tooling, CI runners | 6 nodes |
| `prod-apps-use1` | prod-apps / `us-east-1` | All non-payment production workloads | ~70 nodes; up to 170 |
| `prod-apps-usw2` | prod-apps / `us-west-2` | Warm DR; same manifests at ~30% capacity | ~20 nodes |
| `prod-pay-use1` | prod-payments / `us-east-1` | Payment, wallet and refund services | ~12 nodes |
| `prod-pay-usw2` | prod-payments / `us-west-2` | Warm payments DR | ~6 nodes |
| `staging` | staging / `us-east-1` | Production-shaped rehearsal | ~25 nodes |
| `perf` | perf / `us-east-1` | Load/chaos tests, up to production scale | 0–170 nodes |
| `dev` | dev / `us-east-1` | Shared development; shuts down at night | ~10 nodes |

The blueprint also says one EKS cluster per environment per Region, three AZs, and namespaces—not clusters—as the normal team tenancy boundary. Payments is the explicit exception because its account/cluster separation reduces the compliance blast radius.

**Production-target reconciliation:** Phase 10's more detailed GitOps design specifies two separate management clusters: `mgmt-nonprod` and `mgmt-prod`. Use those two clusters in the production target instead of treating the single `platform-hub` inventory row as the complete management plane. The production fleet therefore contains nine clusters: two management clusters, three non-production workload clusters (`dev`, `staging`, `perf`) and four production workload clusters (apps and payments in both Regions). The single `platform-hub` remains the practical-lab topology only. The source PDF does not fully reconcile the inventory and GitOps diagrams; the Region, node capacity, network placement, IAM, backup/rebuild design and cost for both management clusters must be approved before provisioning. Do not invent those values.

**Interpretation:** the table is the blueprint's original planning inventory, not an instruction to create all clusters in one change. DR cluster sizes and readiness must be proven by recovery exercises.

### 6.2 Why not one cluster per squad?

Fourteen squads do not automatically require fourteen production clusters. Per-squad clusters multiply:
- Control-plane charges.
- Add-on installations and upgrades.
- Networking and access configuration.
- Monitoring, alerting and on-call burden.
- Version skew and operational drift.

Namespaces with enforced quotas, RBAC, network policies and workload identity are the default. Create a separate cluster only when there is a concrete regulatory, isolation, noisy-neighbour, availability or lifecycle reason.

### 6.3 High-level architecture

```text
                         Customers
                             |
                    Route 53 / CloudFront
                       WAF / Shield
                             |
                  CloudFront VPC Origin
                             |
                  Internal Application LB
                             |
                    Kubernetes Ingress
                             |
                       Service (ClusterIP)
                             |
                 Pods across three AZs
                             |
            +----------------+----------------+
            |                |                |
        AZ-a nodes        AZ-b nodes        AZ-c nodes
        system MNG        system MNG        system MNG
        Karpenter         Karpenter         Karpenter
            |                |                |
            +----------------+----------------+
                             |
              Private data and service endpoints

       EKS managed control plane (AWS-operated, multi-AZ)
       Private Kubernetes API endpoint; no public endpoint
```

The public entry point remains CloudFront. The ALB is internal and reached through the VPC origin pattern described in Phase 3. Do not create a public ALB as a shortcut.

### 6.4 Naming convention

Use stable names that encode workload, environment and Region:

- `prod-apps-use1`
- `prod-apps-usw2`
- `prod-pay-use1`
- `prod-pay-usw2`
- `platform-hub`
- `staging`, `perf`, `dev`

Keep cluster names, tags, IAM role names, Karpenter discovery tags, Terraform state keys and monitoring labels consistent. Avoid embedding transient release numbers in cluster names.

## 7. Cluster creation design

### 7.1 Cluster-level decisions

| Setting | Meridian decision | Reason |
|---|---|---|
| Kubernetes API endpoint | Private only in production | Restricts API reachability to VPC/connected networks |
| AZ coverage | Three AZs | AZ failure tolerance |
| Subnets | Private application subnets from Phase 3 | Nodes and Pods do not need public IPs |
| Control-plane logs | `api`, `audit`, `authenticator` enabled | Audit and troubleshooting |
| Secrets encryption | Customer-managed KMS key for Kubernetes Secrets | Encryption at rest and key governance |
| Authentication | EKS API access entries (`API`) | Terraform-managed principal access |
| Creator admin | Do not grant broad permanent creator-admin | Avoid hidden break-glass access |
| Node compute | Managed system group + Karpenter | Stable bootstrap and elastic application capacity |
| Pod networking | AWS VPC CNI | Native VPC IPs and AWS-supported NetworkPolicy option |
| Workload AWS identity | EKS Pod Identity | Per-service IAM roles and short-lived credentials |

The blueprint’s example uses Kubernetes `1.34` and `terraform-aws-modules/eks/aws` `~> 21.0`. Treat those as the blueprint’s illustrative values, not a claim that either is the correct release to deploy today. At implementation time, select a currently supported EKS Kubernetes version and pin a tested EKS module/provider version in the lock file.

### 7.2 Terraform stack ownership

Use the Phase 4 stack separation:

```text
infra-modules/
  modules/
    eks-cluster/
    eks-node-role/
    karpenter/
    eks-addons/
    eks-access/
    alb-controller/

infra-live/
  _envcommon/
    eks.hcl
    eks-addons.hcl
  prod-apps/
    account.hcl
    us-east-1/
      region.hcl
      20-eks/
        terragrunt.hcl
      30-eks-addons/
        terragrunt.hcl
  prod-payments/
    account.hcl
    us-east-1/
      region.hcl
      20-eks/
      30-eks-addons/
  staging/
  dev/
  perf/

platform-gitops/
  clusters/
    prod-apps-use1/
      platform/
      addons/
    prod-pay-use1/
      platform/
      addons/
  apps/
    orders/
    checkout/
```

**Layer `20-eks`:** EKS control plane, cluster IAM/security group, managed system node group, node IAM, Karpenter controller IAM/Pod Identity association, interruption SQS queue, KMS integration and access entries.

**Layer `30-eks-addons`:** add-on bootstrap and the initial GitOps handoff. The precise ownership boundary must be documented. Do not let Terraform and Argo CD continuously manage the same Kubernetes object.

**State boundary:** one independently deployable stack per account/Region/layer. A change to a service's Deployment must not require a change to the cluster state.

### 7.3 Example Terraform module skeleton

This is a conceptual excerpt based on the blueprint’s EKS module approach. Exact input names and types must be checked against the pinned module release before use.

```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 21.0" # Example pin from blueprint; verify before use.

  name               = var.cluster_name
  kubernetes_version = var.kubernetes_version

  vpc_id     = var.vpc_id
  subnet_ids = var.private_app_subnet_ids

  endpoint_public_access  = false
  endpoint_private_access = true

  enabled_log_types = [
    "api",
    "audit",
    "authenticator",
  ]

  authentication_mode                         = "API"
  enable_cluster_creator_admin_permissions    = false

  # Illustrative only: configure the exact KMS encryption
  # interface supported by the pinned module version.
  # Configure managed node groups and EKS add-ons in
  # dedicated inputs after validating their schemas.
}
```

Key points:
- `endpoint_public_access = false` removes the public Kubernetes API path.
- Private access requires a route from administrators and automation to the cluster VPC or a connected network.
- `authentication_mode = "API"` makes EKS access entries the source for IAM-principal cluster access.
- Do not assume the Terraform principal that created the cluster should retain cluster-admin rights.
- The actual EKS module has version-specific input schemas. Do not paste unverified attributes into production.

### 7.4 Managed node group example

The blueprint calls for a small, boring, on-demand system group. Its illustrative configuration is three to four `m7g.large` Graviton nodes using Bottlerocket ARM64, with a critical-add-ons taint.

```hcl
eks_managed_node_groups = {
  system = {
    name           = "system"
    instance_types = ["m7g.large"]
    ami_type       = "BOTTLEROCKET_ARM_64"

    min_size     = 3
    max_size     = 4
    desired_size = 3

    labels = {
      "node-role" = "system"
    }

    taints = {
      critical = {
        key    = "CriticalAddonsOnly"
        value  = "true"
        effect = "NO_SCHEDULE"
      }
    }
  }
}
```

**Important:** this is a module-shaped example, not guaranteed to match every module version. Validate the exact nested map schema. Ensure critical DaemonSets and Karpenter have tolerations and node affinity that allow them onto these nodes. Keep sufficient spare capacity for system add-ons and a rolling replacement.

### 7.5 KMS and secrets

EKS Kubernetes Secret encryption at rest protects the Kubernetes API datastore. It does not make an application Secret safe to expose to every namespace reader. Combine:
- KMS key policy and IAM permissions.
- Kubernetes RBAC scoped to required namespaces and Secret names.
- Secrets Manager as the external source of truth for sensitive runtime secrets.
- External Secrets Operator (ESO) or Secrets Store CSI Driver according to the chosen integration.
- Rotation, audit and incident procedures from Phase 2.

Do not put plaintext secret values in Terraform inputs, Git, Helm values or CI logs. Terraform state can contain sensitive values even when output is marked `sensitive`.

## 8. IAM and EKS access

### 8.1 Separate the identities

| Identity | Used by | Permissions |
|---|---|---|
| Cluster provisioning role | Terraform apply pipeline | Create/update cluster and associated AWS infrastructure |
| Read-only plan role | Terraform PR pipeline | Read state and AWS APIs needed for plan; no mutation |
| EKS node role | EC2 worker nodes | Minimum node bootstrap and image-pull permissions; Pod Identity agent requirement |
| Karpenter controller role | Karpenter controller Pod | Discover capacity, launch/terminate allowed instances, use interruption queue |
| Application role | One Kubernetes service account | Only the AWS actions/resources needed by that service |
| Human SRE role | JIT production operator | Approved operational access |
| Developer role | Engineers | View production by default; limited non-production write |
| Argo CD role | GitOps controller | Deploy approved manifests to target clusters/namespaces |

Never attach broad application permissions to the node instance profile. If a Pod can obtain the node role credentials, every workload on that node may inherit the same privilege boundary.

### 8.2 EKS access entries

Use EKS access entries rather than relying on manual edits to `aws-auth` for modern clusters. An access entry associates an IAM principal with cluster access. It can use:
- An AWS-managed EKS access policy, scoped cluster-wide or to namespaces; or
- Kubernetes groups that are bound through Kubernetes RBAC.

Illustrative CLI:

```bash
aws eks create-access-entry \
  --cluster-name prod-apps-use1 \
  --principal-arn arn:aws:iam::<ACCOUNT_ID>:role/MeridianSRE \
  --type STANDARD \
  --region us-east-1

aws eks associate-access-policy \
  --cluster-name prod-apps-use1 \
  --principal-arn arn:aws:iam::<ACCOUNT_ID>:role/MeridianSRE \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy \
  --access-scope type=cluster \
  --region us-east-1
```

The example policy is intentionally powerful and should be reserved for a JIT-controlled SRE role. Normal engineers should receive view access or namespace-scoped custom permissions. Do not grant cluster-admin to every platform engineer by default.

List and inspect entries:

```bash
aws eks list-access-entries \
  --cluster-name prod-apps-use1 \
  --region us-east-1

aws eks describe-access-entry \
  --cluster-name prod-apps-use1 \
  --principal-arn arn:aws:iam::<ACCOUNT_ID>:role/MeridianSRE \
  --region us-east-1
```

### 8.3 EKS Pod Identity

Pod Identity maps a Kubernetes service account to an IAM role through an EKS Pod Identity association. The Pod Identity Agent runs as a DaemonSet on eligible Linux EC2 worker nodes. The agent obtains temporary credentials from the EKS Auth API and exposes them to the SDK credential provider in the Pod.

Required Meridian checks:
- Install the `eks-pod-identity-agent` EKS add-on on standard EKS clusters.
- Ensure the node role allows `eks-auth:AssumeRoleForPodIdentity`.
- Ensure private nodes can reach the EKS Auth API through the `com.amazonaws.<region>.eks-auth` interface VPC endpoint when there is no internet egress.
- Validate the cluster Kubernetes/platform version and the agent/add-on compatibility.
- Use supported AWS SDK versions.
- Ensure earlier credentials in the SDK provider chain do not override the Pod Identity credentials.
- Exclude the agent's link-local credential endpoint from outbound proxy handling (`NO_PROXY`) where proxies are used.
- Pod Identity is for Linux EC2 worker nodes; it is not supported for Fargate Pods or Windows Pods.
- Do not install a second agent on EKS Auto Mode clusters; the capability is integrated there.

Example association:

```bash
aws eks create-pod-identity-association \
  --cluster-name prod-apps-use1 \
  --namespace orders \
  --service-account orders \
  --role-arn arn:aws:iam::<ACCOUNT_ID>:role/orders-pod-role \
  --region us-east-1
```

The association is eventually consistent. Create or update it as an infrastructure/configuration operation, not inside an application's critical request path.

Cross-account access should use a role in the target account with a narrowly constrained trust relationship, not a broad cross-account wildcard. Payments remains in its own account and cluster.

## 9. Networking and Pod IP capacity

### 9.1 AWS VPC CNI

The Amazon VPC CNI assigns VPC addresses to Pods and manages ENIs and warm IP/prefix pools on nodes. This gives Pods VPC-routable addresses, but it means Pod density is constrained by subnet address availability, ENI limits, instance type and CNI configuration.

The blueprint's VPC design gives each account/Region a large VPC and three-AZ subnet tiers. EKS nodes and Pod IPs use private application subnet space.

### 9.2 Prefix delegation

The blueprint enables prefix delegation and configures a warm prefix target. Prefix delegation can improve Pod IP allocation efficiency and increase the number of Pod addresses available per ENI, but it is not a magic fix for subnet exhaustion.

Before enabling:
1. Confirm the selected EC2 instance types support the required networking mode.
2. Ensure subnet CIDR blocks have contiguous free address space for prefixes.
3. Estimate Pod IP demand by AZ and node pool.
4. Review custom networking, security groups for Pods and IPv4/IPv6 implications.
5. Load-test Pod scale-up and monitor CNI allocation errors.

Do not allocate every Pod to a single AZ's address pool. A three-AZ cluster needs sufficient IP capacity in every AZ.

### 9.3 Private cluster endpoints and VPC endpoints

A private-only EKS cluster needs a complete network path for:
- Nodes to EKS control plane.
- Administrators and Argo CD to the private Kubernetes API.
- Nodes to ECR API and registry endpoints for image pulls.
- Nodes/Pods to EKS Auth for Pod Identity.
- CloudWatch/log delivery, STS and other AWS APIs used by agents/controllers.
- DNS resolution through the approved Route 53 Resolver design.
- Karpenter to EC2 APIs and its interruption queue.
- Application egress through the centralized network path.

Phase 3 owns the network and endpoint design. Phase 5 consumes those interfaces. Verify the exact set of interface/gateway endpoints and their security groups for each account and Region.

### 9.4 Security groups for Pods

Security Groups for Pods are an optional VPC CNI capability, not a default requirement for every service. Use them only when a workload needs an ENI-level security-group boundary that cannot be adequately expressed through Kubernetes NetworkPolicy and standard network controls.

They add IP/ENI consumption and configuration complexity. Test interactions with Pod Identity and the CNI settings. Do not apply SG-for-Pods broadly without a clear threat model and subnet-capacity analysis.

## 10. Node capacity with Karpenter

### 10.1 Why two capacity mechanisms?

Karpenter cannot run if there are no nodes to run its controller. Meridian therefore keeps a small managed node group for:
- Karpenter controller.
- CoreDNS and critical cluster services.
- Pod Identity Agent and essential DaemonSets.
- Essential observability and security agents.

Karpenter provisions the elastic nodes that run application and batch workloads. It observes unschedulable Pods, evaluates their resource requests and scheduling constraints, selects a suitable instance type and launches capacity.

This avoids making the cluster's only node-provisioning controller dependent on the nodes it must provision.

### 10.2 NodePool strategy

The blueprint defines three workload pools:

| NodePool | Workloads | Capacity type | Instance families |
|---|---|---|---|
| `critical` | Tier 0 checkout, order, inventory, auth | On-Demand only | Graviton `m`/`c` families |
| `general` | Tier 1–3 stateless services | Spot first, On-Demand fallback | Broad Graviton and x86 families |
| `batch` | Reports, cron and feature jobs | Spot only | Broad family/size flexibility |

The `general` pool must allow x86 where a service image or dependency is not ARM64 compatible. Container architecture compatibility is a Phase 7 concern; do not assume every image is multi-architecture.

### 10.3 Example NodePool and EC2NodeClass

The following shows the shape of the current Karpenter v1 API. Verify all fields against the pinned Karpenter release before use.

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
spec:
  template:
    metadata:
      labels:
        workload: general
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: bottlerocket
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
        - key: kubernetes.io/arch
          operator: In
          values: ["arm64", "amd64"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["m", "c", "r"]
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["6"]
  limits:
    cpu: "1400"
    memory: 5600Gi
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
  amiSelectorTerms:
    - alias: "bottlerocket@latest"
  role: KarpenterNodeRole-prod-apps-use1
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: prod-use1
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: prod-use1
  metadataOptions:
    httpTokens: required
    httpPutResponseHopLimit: 1
  blockDeviceMappings:
    - deviceName: /dev/xvdb
      ebs:
        volumeSize: 60Gi
        volumeType: gp3
        encrypted: true
```

Interpretation:
- NodePool requirements define the eligible instance architecture, capacity type and family.
- `limits` is a hard capacity ceiling and a cost guardrail. It must be sized from tested demand plus operational headroom.
- EC2NodeClass defines AWS-specific launch details: node IAM role, subnet/security group discovery, AMI and encrypted root/data storage.
- IMDSv2 is required and hop limit is restricted to reduce the ability of Pods to reach node metadata credentials.
- For production, pin or promote AMI releases through dev/staging soak before broad rollout. A floating `latest` selector can introduce an untested node image change.

### 10.4 Disruption, consolidation and expiry

Karpenter can consolidate underutilized nodes, replace drifted nodes and expire old nodes. This saves money and rolls security patches, but it can also evict workloads.

Guardrails:
- Tier 0 uses On-Demand and conservative disruption.
- Every replicated production workload has a tested PodDisruptionBudget and topology spread.
- Use Karpenter NodePool disruption budgets to limit voluntary node disruptions.
- Schedule a zero-disruption window for the business peak only after verifying Karpenter schedule/time-zone semantics for the pinned version.
- Understand that NodePool disruption budgets and PodDisruptionBudgets protect different layers: the former limits Karpenter node disruptions; the latter limits voluntary Pod eviction.
- Expiration is not a substitute for safe application shutdown. Configure termination grace, readiness draining and sufficient replica count.
- Test Spot interruption handling with a queue and interruption handler. Spot is for interruption-tolerant workloads only.

The blueprint uses 336 hours (14 days) as an example node expiry. Treat this as a policy proposal, not an immutable setting. The current Karpenter documentation describes disruption budgets and reasons; verify expiry semantics and interaction with budgets for the selected release.

### 10.5 Spot interruption handling

The Karpenter controller can use an SQS interruption queue to receive EC2 Spot interruption and related event signals. The platform stack must create the queue, IAM permissions and event delivery configuration. The controller drains affected nodes and provisions replacements when possible.

Do not use Spot for a workload unless:
- It has multiple replicas across AZs.
- It tolerates termination and retry.
- It has a PDB that does not block all evictions.
- It handles duplicate/replayed work safely.
- It has sufficient On-Demand fallback if the workload is business critical.

### 10.6 Flash-sale headroom

Karpenter reacts to pending Pods, but new EC2 capacity is not instantaneous. The blueprint proposes low-priority “pause” Pods that reserve about 10% headroom; real workloads preempt them when demand spikes.

This is a deliberate spend-for-latency trade-off. It must be validated with load tests and node startup measurements. Alternatives include scheduled pre-scaling, minimum NodePool capacity, warm pools where appropriate, and application-level queueing/admission controls. Do not assume a universal 60–90 second scale-up time; measure the full path from Pod Pending to readiness in each Region and instance family.

### 10.7 Sizing the fleet

Blueprint planning numbers:
- ~550 application Pods at normal peak.
- ~1,600 application Pods at event peak.
- ~70 worker nodes at normal peak.
- Up to ~170 worker nodes at event peak.
- Illustrative worker shape: 8 vCPU and 32 GiB.

These values need a capacity model built from:
- Per-service CPU/memory requests and observed p50/p95/p99.
- DaemonSet overhead and kube/system reservations.
- Pods per node and ENI/IP constraints.
- Instance-family availability by AZ.
- Pod topology spread and anti-affinity.
- Spot interruption/replacement assumptions.
- HPA/KEDA scaling rate and queue lag.
- Startup/readiness time and spare capacity.
- Failure of one AZ (capacity must fit in the remaining AZs).

A three-AZ fleet sized only for normal aggregate load may fail during an AZ outage if it cannot fit the surviving workload into two AZs. Test N+1/AZ-loss capacity explicitly.

## 11. Add-ons and ownership model

### 11.1 Core add-ons

The blueprint’s pages 40–41 list these cluster components:

| Component | Responsibility | Ownership/notes |
|---|---|---|
| VPC CNI | Pod networking, IPAM, NetworkPolicy | AWS EKS add-on; configure before compute |
| CoreDNS | Cluster DNS | AWS EKS add-on |
| kube-proxy | Kubernetes Service networking rules | AWS EKS add-on |
| EKS Pod Identity Agent | Workload credential delivery | AWS EKS add-on on standard EC2 clusters |
| EBS CSI Driver | Dynamic EBS volume integration | AWS EKS add-on |
| Metrics Server | Resource metrics for HPA | Validate version/support |
| Karpenter | Elastic node provisioning | Helm/Argo CD after bootstrap |
| AWS Load Balancer Controller | ALB/NLB resources from Kubernetes APIs | Pin chart/controller; IAM role |
| External Secrets Operator | Sync approved Secrets Manager values | IAM role per controller/namespace design |
| ExternalDNS | Route 53 records | Restrict to approved hosted zones |
| cert-manager | Internal certificate lifecycle/webhooks | Public edge certificates remain ACM |
| Kyverno | Admission policy | Policy-as-code |
| KEDA | Event/queue-driven scaling | Scale consumers on lag or schedule |
| Argo Rollouts | Canary/blue-green delivery | Phase 10 details |
| OpenTelemetry Collector | Telemetry export | Phase 11 details |
| Prometheus agent | Metrics collection | Phase 11 details |
| Fluent Bit | Log forwarding | Phase 11 details |
| NodeLocal DNSCache | Reduce DNS latency/load | Validate with VPC DNS topology |

Not every add-on belongs in the same Terraform resource. Prefer managed EKS add-ons where AWS supports and validates the component; use Helm/Argo CD for third-party controllers.

### 11.2 Single-writer ownership rule

The blueprint says Terraform installs platform add-ons once (layer 30), then Argo CD owns them. Implement this as a controlled handoff:
1. Terraform creates the cluster and the minimal bootstrap components needed to access it.
2. Terraform installs or enables the initial add-ons only where needed to make the cluster operable.
3. Argo CD is bootstrapped and adopts explicitly selected manifests/charts.
4. Terraform relinquishes ongoing ownership of the handed-off Kubernetes objects.
5. The GitOps repository pins chart versions, image versions and configuration.
6. Upgrades are pull requests with compatibility tests.

Never have Terraform Helm provider and Argo CD continuously reconcile the same release or Kubernetes resource. That causes drift, conflicting updates and confusing rollback behaviour.

### 11.3 Add-on compatibility

Before installing or upgrading:
- Query EKS add-on versions compatible with the target Kubernetes version.
- Verify compute-type compatibility (EC2, Fargate, Auto Mode).
- Verify required IAM permissions and Pod Identity/IRSA support.
- Review add-on configuration schema and conflict-resolution behaviour.
- Pin a tested version rather than using `most_recent = true` in production.
- Test add-on health and application behaviour in dev/staging before production.

The blueprint’s `most_recent = true` is useful as a demonstration, but it is not a safe production promotion policy.

### 11.4 Auto Mode distinction

Meridian's baseline is **standard EKS with customer-managed node groups and Karpenter**, not EKS Auto Mode. EKS Auto Mode integrates managed infrastructure capabilities and may provide Karpenter-based provisioning, load balancing, storage, networking and Pod Identity functionality. Do not mix Auto Mode and manually installed controllers/add-ons without explicitly designing the ownership boundary. In particular, do not install a duplicate Pod Identity Agent on Auto Mode clusters.

## 12. Ingress and load balancing

### 12.1 Meridian request path

1. Route 53 resolves the customer hostname to CloudFront.
2. CloudFront terminates TLS and applies WAF/Shield controls.
3. CloudFront VPC origin reaches an internal ALB.
4. AWS Load Balancer Controller reconciles approved Kubernetes Ingress objects into ALB configuration.
5. The ALB forwards to Pod IP targets (IP target mode) through a Kubernetes Service/target group binding.
6. Readiness gates ensure target registration/health aligns with Pod readiness.
7. The application calls internal services and private data stores.

The ALB has no public IP. Do not create an internet-facing ALB or bypass CloudFront.

### 12.2 Ingress example

Illustrative Kubernetes resource:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: orders
  namespace: orders
  annotations:
    alb.ingress.kubernetes.io/scheme: internal
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/healthcheck-path: /actuator/health/readiness
spec:
  ingressClassName: alb
  rules:
    - host: orders.internal.meridian.example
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

The annotations shown are a minimal illustration. Production requires explicit subnet discovery, security group policy, listener/redirect/TLS configuration, WAF/edge policy alignment, health check settings, access logging and approved hostname ownership. Public TLS is terminated at CloudFront/ACM in the edge design; internal TLS policy is a separate decision.

### 12.3 AWS Load Balancer Controller requirements

- Controller IAM permissions must be scoped and delivered through Pod Identity or another approved workload identity mechanism.
- The controller must discover only the intended private subnets.
- Security groups must permit traffic only from the intended CloudFront VPC origin path and approved internal callers.
- Target type `ip` sends traffic to Pod IPs and works with VPC-native Pod networking.
- Readiness gates and health checks must match application startup/readiness behaviour.
- ExternalDNS, if used, must be constrained to the environment's approved DNS zone.
- Controller version must match Kubernetes and AWS API compatibility.

## 13. Kubernetes tenancy and workload guardrails

### 13.1 Namespace per microservice

The blueprint uses one namespace per microservice. Examples:
- `orders`
- `checkout`
- `cart`
- `catalogue`
- `inventory`
- `payments-gateway` (in the separate payments cluster)

A namespace is a policy boundary, not a hard security boundary by itself. Combine it with RBAC, network policies, quotas, admission controls and IAM workload identity.

### 13.2 Namespace baseline

Each service namespace receives:
- ResourceQuota for CPU, memory, Pod count and relevant object counts.
- LimitRange for default requests/limits.
- Pod Security Admission labels set to `restricted` (with an explicit, reviewed exception process).
- Default-deny ingress and egress NetworkPolicy.
- Explicit DNS and service-to-service allow rules.
- ServiceAccount with no automatic token mount unless required.
- Pod Identity association only where AWS API access is required.
- Team-scoped RBAC in dev/staging; production deployment through Argo CD.
- PriorityClass aligned to service tier.
- PodDisruptionBudget and topology spread for replicated production services.

### 13.3 Default-deny NetworkPolicy

Example starter policy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: orders
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

This blocks Pod ingress/egress except traffic allowed by additional policies and any implementation-specific node exceptions. Follow it with explicit allows for DNS, ingress-controller/ALB health traffic and named upstream services. Test before applying to a namespace with existing production traffic.

The blueprint chooses AWS VPC CNI's NetworkPolicy support rather than adding a second CNI. This reduces operational components, but the VPC CNI NetworkPolicy feature must be explicitly enabled and supported by the installed version. Do not assume that a Kubernetes NetworkPolicy object is enforced merely because the API accepts it.

### 13.4 Pod Security Admission

Use the Kubernetes Pod Security Standards `restricted` profile as the default. It requires secure workload settings such as:
- Non-root execution.
- No privilege escalation.
- Seccomp profile.
- Read-only root filesystem where the application supports it.
- Drop unnecessary Linux capabilities.
- No privileged containers or host namespace access.

A service that cannot meet the baseline must have a time-bound, owner-approved exception and compensating controls. Avoid cluster-wide exemptions.

### 13.5 Resource requests and limits

- CPU requests drive scheduling; CPU limits can cause throttling.
- Memory limits are enforced and can cause OOM kills.
- A missing request allows a Pod to consume capacity without accurate scheduling.
- A request that is too high wastes capacity and causes pending Pods.
- A request that is too low causes contention and unstable latency.

The blueprint's Spring Boot example uses a 1 vCPU / 2 GiB request and memory limit, with no CPU limit to avoid throttling. This is an example for a particular service profile, not a universal default. Use measured JVM heap, native memory, sidecar and burst behaviour.

### 13.6 Scheduling and resilience

Use:
- `topologySpreadConstraints` across `topology.kubernetes.io/zone` and hostname.
- Anti-affinity for critical replicas where justified.
- PDBs that permit safe node maintenance while preserving service availability.
- PriorityClass for critical services.
- Taints/tolerations for dedicated pools.
- Startup, readiness and liveness probes with different purposes.
- Graceful termination and `preStop`/shutdown handling where required.

A PDB is not a guarantee against involuntary failures such as an AZ outage or node crash. Replicas and application-level retry/idempotency remain necessary.

## 14. Application autoscaling and scheduling

### 14.1 HPA

Horizontal Pod Autoscaler adjusts replicas based on metrics such as CPU or memory utilization relative to requests. It needs resource requests and a metrics pipeline.

Example concept:
- Minimum replicas sized to absorb baseline traffic.
- Maximum replicas limited by tested service and downstream capacity.
- CPU target selected from load tests and latency behaviour.
- Scale-up behaviour fast enough for demand ramps.
- Scale-down stabilization to avoid oscillation.

Do not set a large maximum replica count without verifying database connection pools, downstream quotas, IP capacity and Karpenter NodePool limits.

### 14.2 KEDA

KEDA can scale consumers from external signals such as Kafka lag or queue depth. It is appropriate for event-driven workloads, not a substitute for HPA on every HTTP service. Ensure that consumer scale-out does not overload downstream systems or create rebalancing storms.

### 14.3 Avoid competing autoscalers

Do not run multiple controllers that independently own the same replica count. If Argo Rollouts, HPA, KEDA or GitOps are involved, define which controller owns each field. Ensure Argo CD ignores or respects autoscaler-managed replicas where appropriate (Phase 10).

## 15. AWS Console implementation guide

Console labels may change. Use this as a navigation guide, then verify every selected option against the live console and current AWS documentation.

### 15.1 Create or inspect the cluster

1. Open **AWS Console → Amazon EKS → Clusters → Create cluster**.
2. Select the approved cluster name and supported Kubernetes version.
3. Select the existing VPC from Phase 3.
4. Select private application subnets in three AZs.
5. Configure the Kubernetes API endpoint for private access only.
6. Configure control-plane logging for API, audit and authenticator events.
7. Configure EKS access entries / API authentication.
8. Configure encryption for Kubernetes Secrets using the approved KMS key where supported by the selected configuration.
9. Review cluster security group rules and cluster IAM role.
10. Create the cluster through the approved IaC workflow, not by making an unmanaged production console change.

### 15.2 Add managed node group

1. EKS → Clusters → target cluster → **Compute** → **Add node group**.
2. Select the dedicated node IAM role.
3. Select the approved private subnets across three AZs.
4. Choose the approved instance type and Bottlerocket AMI type, if supported by the selected configuration.
5. Set minimum/desired/maximum counts.
6. Apply system labels and taints.
7. Configure update strategy and disruption tolerance.
8. Review scaling and node group health before adding workloads.

### 15.3 Add EKS add-ons

1. EKS → Clusters → target cluster → **Add-ons**.
2. Select the required add-on.
3. Check Kubernetes version and compute compatibility.
4. Select a pinned version.
5. Configure IAM role/Pod Identity requirements.
6. Review configuration values and conflict-resolution behaviour.
7. Apply first in dev and verify health before promoting.

### 15.4 Review access

1. EKS → Clusters → target cluster → **Access**.
2. Confirm authentication mode is EKS API.
3. Review access entries and access-policy associations.
4. Verify the SRE JIT role is scoped as intended.
5. Confirm developers have read-only production access.
6. Check that no unexpected administrator principal remains.

## 16. AWS CLI operations and verification

Set the context:

```bash
export AWS_REGION=us-east-1
export CLUSTER_NAME=prod-apps-use1

aws sts get-caller-identity
```

### 16.1 Describe cluster

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query 'cluster.{status:status,version:version,endpoint:endpoint,resourcesVpcConfig:resourcesVpcConfig,logging:logging}'
```

Expected:
- `status` is `ACTIVE`.
- Version matches the approved baseline.
- `endpoint` is present but public access is disabled.
- `resourcesVpcConfig.endpointPrivateAccess` is `true`.
- `resourcesVpcConfig.endpointPublicAccess` is `false`.
- Required log types are enabled.

### 16.2 Inspect node groups

```bash
aws eks list-nodegroups \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"

aws eks describe-nodegroup \
  --cluster-name "$CLUSTER_NAME" \
  --nodegroup-name system \
  --region "$AWS_REGION"
```

### 16.3 Configure kubectl

Run from an approved connected network:

```bash
aws eks update-kubeconfig \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --alias "$CLUSTER_NAME"

kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
```

A private endpoint will not be reachable from an arbitrary home internet connection. Use the approved VPN/Direct Connect/connected runner path.

### 16.4 Inspect add-ons

```bash
aws eks list-addons \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"

aws eks describe-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name vpc-cni \
  --region "$AWS_REGION"
```

### 16.5 Inspect Karpenter

```bash
kubectl get nodepools
kubectl get ec2nodeclasses
kubectl get nodeclaims
kubectl describe nodepool general
kubectl get events -A --sort-by=.lastTimestamp
```

Pending Pods and NodeClaims that fail to initialize often indicate invalid scheduling requirements, unavailable instance capacity, missing IAM permissions, bad subnet/security-group discovery or an AMI/bootstrap issue.

### 16.6 Inspect ingress

```bash
kubectl get ingress -A
kubectl get targetgroupbindings -A
kubectl logs -n kube-system deployment/aws-load-balancer-controller
```

Verify the ALB scheme is internal and the target group has healthy Pod IP targets.

## 17. Terraform/Terragrunt workflow

The Phase 4 pipeline remains the only normal production infrastructure deployment path.

Example from the relevant stack directory:

```bash
terragrunt init
terragrunt validate
terragrunt plan
```

The plan is reviewed in a pull request. The protected production apply job assumes the account-scoped `tf-apply` role through GitHub OIDC and applies the reviewed plan under state locking.

Rules:
- Do not use `-lock=false`.
- Do not use routine `-target` to work around dependency design.
- Do not run production applies from a personal workstation.
- Do not commit state, saved plan files or credentials.
- Do not regenerate a different plan at apply time without review.
- Do not let application squads modify the `20-eks` or network stack directly.
- Keep cluster and add-on changes in separate state boundaries.
- Pin module, provider, chart and add-on versions.
- Use a staged promotion: dev → staging → perf → DR → primary production, adjusted for the risk and the specific change.

## 18. Observability and operational signals

Phase 11 will define the complete telemetry platform. Phase 5 must still expose the signals required to operate the cluster.

### 18.1 Cluster and node signals

Monitor:
- Node Ready count and NotReady duration.
- Node CPU, memory, disk and ephemeral-storage pressure.
- Pod Pending count and Pending duration.
- Container restarts and OOMKilled events.
- Pod CPU throttling and memory working set.
- HPA desired/current replicas.
- Karpenter provisioning latency and failed NodeClaims.
- NodePool CPU/memory limits and utilization.
- Spot interruptions and replacement time.
- VPC CNI IP/prefix allocation errors and subnet free IPs.
- CoreDNS request latency, errors and saturation.
- API server request/error/latency metrics.
- ALB target health and request/target latency.

### 18.2 Logging

Enable EKS control-plane logs for:
- `api`
- `audit`
- `authenticator`

Ship workload/container logs through the approved Fluent Bit/CloudWatch/OpenSearch pipeline. Logs must include service, environment, namespace, cluster, Region and trace correlation identifiers where available. Apply retention, access and redaction policies centrally.

### 18.3 Alerts

Examples of alert conditions:
- Production Tier 0 replicas below safe minimum.
- A critical service has no ready Pods in one AZ.
- Pod Pending for longer than the service-specific scale-up objective.
- NodePool reaches its CPU/memory cap.
- Karpenter cannot launch capacity.
- Subnet IP headroom below the approved threshold.
- CoreDNS errors or latency exceed SLO thresholds.
- ALB target health falls below minimum.
- Cluster control-plane/API error rate rises.
- Add-on enters degraded state.
- A node upgrade is blocked by PDBs.

Alert thresholds must be based on measured baselines and SLOs, not copied blindly.

## 19. High availability and disaster recovery

### 19.1 Availability Zones

- Spread critical replicas across three AZs.
- Keep node and Pod capacity available in each AZ.
- Verify topology spread and PDBs.
- Confirm ALB target groups have healthy targets in multiple AZs.
- Test an AZ capacity-loss scenario.
- Validate data-layer AZ resilience separately in Phase 6.

### 19.2 Region strategy

Primary: `us-east-1`. DR: `us-west-2`.

The DR cluster should use the same GitOps manifests and approved platform versions, but can start at reduced capacity. The blueprint estimates about 30% capacity for `prod-apps-usw2`. This is a planning choice; actual warm capacity must be derived from the recovery runbook and load test.

A second EKS cluster does not automatically replicate:
- Databases and their data.
- Secrets and KMS keys.
- Container images.
- DNS and edge configuration.
- IAM roles and access entries.
- SQS interruption queues and event rules.
- GitOps state and required dependencies.

Those are cross-phase DR dependencies. Phase 12 will define the full recovery sequence and RTO/RPO validation.

### 19.3 Cluster rebuild

Treat cluster infrastructure as reproducible from Terraform and GitOps:
1. Recreate the VPC/cluster prerequisites if required.
2. Recreate the EKS control plane and access entries.
3. Install/hand off add-ons.
4. Provision node capacity.
5. Reconcile workloads from Git.
6. Reconnect to restored/replicated data services.
7. Validate traffic, SLOs and business transactions.

Do not claim that a cluster rebuild meets Tier 0 RTO until a timed exercise proves it.

## 20. Security hardening checklist

- Private-only production Kubernetes API endpoint.
- Private subnets for worker nodes.
- No public IPs on worker nodes.
- EKS access entries managed as code.
- No standing cluster-admin for general engineering.
- JIT production access and audit trail.
- Separate cluster/account for payments.
- Dedicated node role with minimum permissions.
- Per-service Pod Identity roles.
- Karpenter controller role constrained to intended resources and launch templates/instance profiles.
- IMDSv2 required; restrict Pod access to node metadata.
- Encrypted EBS volumes.
- KMS encryption for Kubernetes Secrets.
- Secrets Manager as source of truth for application secrets.
- Image provenance/scanning/signing handled in Phase 7/8.
- Pod Security Admission restricted baseline.
- Default-deny NetworkPolicy plus explicit allows.
- ResourceQuota and LimitRange in every application namespace.
- Admission policies to reject privileged/root/unbounded workloads.
- Audit logs retained in central log archive.
- Add-on and node AMI versions pinned and regularly patched.
- No manual production console drift.

## 21. Cost considerations

Primary EKS cost categories:
- EKS cluster control-plane charge per cluster-hour (check current regional pricing).
- EC2 worker instances.
- EBS volumes and snapshots.
- NAT Gateway and data transfer.
- Load balancers and LCU usage.
- CloudWatch log ingestion/retention.
- VPC endpoints and cross-AZ traffic.
- Karpenter headroom and overprovisioning.
- Spot interruption/replacement overhead.
- DR warm capacity.
- Support/extended Kubernetes version charges where applicable.

Cost controls:
- Avoid one cluster per squad without a real isolation need.
- Keep dev and perf capacity scheduled/off when idle where safe.
- Use Savings Plans for stable On-Demand baseline only after usage is measured.
- Use Spot for interruption-tolerant general/batch workloads.
- Keep Tier 0 On-Demand.
- Set NodePool CPU/memory caps.
- Tune requests and limits from telemetry.
- Consolidate nodes carefully.
- Tag cluster, node, namespace/service, squad and cost center.
- Allocate shared cluster costs using a documented method (requests, usage or agreed chargeback model).

The blueprint's overall cloud budget estimate is not a validated EKS cost quote. Build a separate cost model with the current AWS Pricing Calculator and real instance mix.

## 22. Upgrade and lifecycle management

### 22.1 Kubernetes upgrade cadence

The blueprint proposes reviewing/upgrading Kubernetes roughly every four months and never skipping a minor release. Current AWS guidance states that EKS standard support is time-limited and extended support costs more. Confirm the actual support calendar for the selected version at every planning cycle.

### 22.2 Upgrade sequence

1. Review EKS Upgrade Insights and cluster health.
2. Review Kubernetes release notes and deprecated API use.
3. Check CRDs and third-party controllers separately; not every custom API is covered by managed insights.
4. Check compatibility for VPC CNI, CoreDNS, kube-proxy, EBS CSI, Pod Identity Agent, Karpenter, AWS Load Balancer Controller, ESO, Kyverno and Argo components.
5. Upgrade dev and run functional tests.
6. Upgrade staging and run smoke/regression tests.
7. Upgrade perf and run load/chaos tests.
8. Upgrade DR cluster and observe.
9. Upgrade primary control plane one minor version at a time.
10. Upgrade managed node groups and Karpenter nodes with controlled disruption.
11. Upgrade add-ons and GitOps charts.
12. Verify application SLOs, node health, ingress and data connectivity.
13. Record the new version baseline in Terraform and GitOps.

EKS control-plane upgrades and node upgrades are separate. Running Pods may continue during a control-plane update, but scheduling and API operations still depend on control-plane health. Node replacement can disrupt workloads and must respect PDBs and graceful shutdown.

### 22.3 Node image patching

- Pin the tested Bottlerocket/AMI release in production.
- Promote a candidate AMI through dev/staging/perf.
- Use Karpenter drift/expiry for controlled replacement.
- Set conservative disruption budgets.
- Verify PDBs and spare capacity before rollout.
- Monitor node initialization and workload health.
- Maintain a stop/hold procedure if a new AMI causes regression.

## 23. Validation and test plan

### 23.1 Cluster acceptance tests

| Test | Expected result |
|---|---|
| Cluster status | `ACTIVE` |
| API endpoint | Private access true; public access false |
| AZ coverage | Three intended AZs represented in node capacity |
| Access entries | Only approved human/automation principals |
| Control-plane logging | API, audit and authenticator enabled |
| Node group | System nodes Ready and schedulable for required add-ons |
| Add-ons | All required add-ons healthy and version-pinned |
| Pod Identity | Test workload receives only its assigned role |
| NetworkPolicy | Unauthorized Pod-to-Pod flow blocked; approved flow succeeds |
| Namespace quotas | Over-quota workload rejected |
| Pod security | Restricted policy rejects privileged/root workload |
| Ingress | Internal ALB created; targets healthy; no public ALB |
| Karpenter | Pending test Pod provisions a compatible node |
| NodePool limits | Provisioning stops at configured cap |
| Spot | Test interruption drains safely and replacement capacity is available |
| AZ failure | Service remains available with remaining AZs |
| Upgrade rehearsal | Version and add-on upgrade completes without SLO breach |

### 23.2 Load and capacity tests

Use representative service mixes, not a single synthetic endpoint. Test:
- Normal peak and event peak traffic profiles.
- Step increases and sustained ramps.
- HPA/KEDA scaling response.
- Pod scheduling and Karpenter launch time.
- Subnet IP exhaustion boundaries.
- One-AZ loss while under load.
- Spot interruption during event traffic.
- Database and downstream saturation.
- Cold-start and JVM warm-up effects.
- ALB target registration/readiness.

Acceptance targets must be tied to Phase 0 service-tier SLOs and measured evidence. The blueprint's 550/1,600 Pod and 70/170 node numbers are hypotheses until these tests are completed.

## 24. Troubleshooting playbook

| Symptom | Likely causes | First checks |
|---|---|---|
| `kubectl` Unauthorized | Missing access entry, expired SSO session, wrong role | `aws sts get-caller-identity`; `aws eks list-access-entries` |
| `kubectl` timeout | Private API not reachable, DNS/route/SG issue | VPN/connected path, endpoint DNS, cluster SG, Resolver |
| Nodes fail to join | Node role, subnet, bootstrap, endpoint or security group | Node group events, EC2 status, EKS cluster describe |
| Pods stuck Pending | Insufficient CPU/memory, affinity/taint mismatch, NodePool limit | `kubectl describe pod`; Karpenter logs and NodeClaims |
| Karpenter launches no nodes | IAM/Pod Identity, EC2 quota, subnet discovery, no compatible instance | Controller logs, NodePool requirements, EC2 capacity |
| Pods fail to get IPs | Subnet exhaustion, ENI/IP limits, prefix allocation | CNI logs, subnet free IPs, prefix delegation configuration |
| `ImagePullBackOff` | ECR endpoint/permissions, wrong image architecture/tag | Pod events, node role ECR permissions, image manifest |
| DNS timeouts | CoreDNS overload, node-local DNS issue, VPC resolver path | CoreDNS logs/metrics, NodeLocal DNSCache, DNS policy |
| ALB not created | Controller IAM, ingress annotations, subnet tags | Controller logs, Ingress events, targetgroupbindings |
| ALB targets unhealthy | Readiness/health-check mismatch, SG, wrong port | Target group health, Pod readiness, controller events |
| Pod Identity credentials fail | Missing association, agent/endpoint, IAM trust or SDK chain | Agent DaemonSet, EKS Auth endpoint, node role, SDK |
| NetworkPolicy has no effect | VPC CNI feature not enabled/supported | CNI version/configuration and policy enforcement tests |
| Node drains stall | PDB blocks eviction, long termination grace | PDB status, Pod events, node drain logs |
| Upgrade blocked | Deprecated API, unhealthy add-on, PDB or capacity issue | EKS Upgrade Insights, CRDs, add-on compatibility |
| Node NotReady | Kubelet/CNI/disk/EC2 failure | `kubectl describe node`, EC2 status, node logs |

Useful commands:

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.lastTimestamp
kubectl describe pod <pod> -n <namespace>
kubectl describe node <node>
kubectl get pdb -A
kubectl get networkpolicy -A
kubectl get nodepools,ec2nodeclasses,nodeclaims
kubectl top nodes
kubectl top pods -A
```

Do not “fix” a production incident by granting cluster-admin broadly, disabling all network policies, removing PDBs or opening the API endpoint to the internet. Use a time-bound, approved mitigation and record the follow-up corrective action.

## 25. Common mistakes

1. Exposing the production Kubernetes API publicly for convenience.
2. Creating one cluster per squad without a measurable isolation requirement.
3. Running Karpenter only on Karpenter-managed nodes.
4. Using Spot for Tier 0 services.
5. Setting Pod requests too low or omitting them.
6. Setting a NodePool limit below the true peak/failure-recovery requirement.
7. Forgetting that Pod IPs consume subnet addresses.
8. Assuming NetworkPolicy is enforced without enabling supported VPC CNI policy support.
9. Giving all Pods the node IAM role.
10. Forgetting the EKS Auth VPC endpoint in a private cluster using Pod Identity.
11. Installing the Pod Identity Agent twice on EKS Auto Mode.
12. Allowing Terraform and Argo CD to own the same add-on.
13. Using `most_recent = true` for production add-ons without controlled promotion.
14. Using a floating `latest` AMI selector in production without a soak/promotion policy.
15. Assuming PDBs protect against involuntary AZ/node failures.
16. Assuming EKS control-plane upgrades automatically update nodes and add-ons.
17. Treating a second Region's cluster as complete DR without data, secrets, image, DNS and recovery tests.
18. Assuming a dedicated payments cluster automatically proves PCI compliance.

## 26. Production operating model and ownership

| Responsibility | Primary owner |
|---|---|
| EKS control plane, node groups, cluster networking | Platform engineering |
| Karpenter NodePools and node IAM | Platform engineering |
| Cluster add-ons and compatibility matrix | Platform engineering |
| Namespace quotas and golden-path templates | Platform engineering with service owners |
| Application requests/limits/probes/PDBs | Service squad |
| Service-specific Pod Identity IAM policy | Service owner + security review |
| Production cluster access | SRE via JIT approval |
| Payments cluster boundary | Payments platform owner + security/compliance |
| Upgrade calendar and execution | Platform engineering |
| SLOs and workload acceptance | Service owner + SRE |

Every production cluster should have an owner, runbook, version matrix, capacity budget, access review cadence, cost allocation and upgrade calendar.

## 27. Implementation sequence

Recommended implementation order for a real adoption:

1. Confirm Phase 1–4 interfaces: account IDs, VPC IDs, subnet IDs, KMS keys, node role boundaries, VPC endpoints, Terraform backend and OIDC roles.
2. Create a dev EKS cluster with private API endpoint.
3. Establish access entries and a tested private operator path.
4. Create the system managed node group.
5. Install VPC CNI/CoreDNS/kube-proxy and Pod Identity Agent as required.
6. Validate Pod IP allocation and EKS Auth connectivity.
7. Install Karpenter controller, interruption queue and NodePools.
8. Deploy a non-production sample workload and validate scaling.
9. Install AWS Load Balancer Controller and create an internal ALB.
10. Apply namespace baseline policies and Pod Security Admission.
11. Integrate logs/metrics and alerts.
12. Rehearse upgrades and AZ failure.
13. Promote the same module and GitOps patterns through staging/perf.
14. Create production and payments clusters only after security, cost and capacity gates.
15. Build DR clusters and validate the complete recovery path in Phase 12.

## 28. Assumptions and decisions requiring validation

| Item | Current baseline | Validation required |
|---|---|---|
| Kubernetes version | Blueprint example 1.34 | Choose supported version on implementation date |
| EKS module | Blueprint example `~> 21.0` | Confirm module release and provider schema |
| Karpenter | Customer-managed Karpenter | Pin compatible release and verify API schemas |
| Node OS | Bottlerocket | Validate agents, debugging workflow and architecture |
| Instance family | Graviton preferred; x86 fallback | Benchmark application compatibility/performance |
| Subnet sizing | Large private app subnets | IPAM, prefix capacity and per-AZ free IPs |
| NodePool cap | Example 1,400 vCPU / 5,600 GiB | Recalculate from load tests and cost limits |
| Event capacity | 1,600 Pods / 170 nodes | Load test and AZ-loss test |
| Headroom | About 10% | Measure ramp and startup latency |
| Add-on versions | Pinned in production | Compatibility matrix per cluster version |
| Pod Identity | Default workload identity | SDK, node role, endpoint and trust validation |
| Payments isolation | Dedicated account and cluster | Independent PCI assessor and legal review |
| DR size | About 30% for apps | Validate RTO/RPO and failover capacity |
| EKS cost | Not separately approved | Current pricing and actual instance mix |

## 29. Architecture decisions recorded in this phase

- **ADR-016 – Cluster tenancy:** shared cluster per environment/Region with namespace-level service tenancy; payments isolated in a dedicated account/cluster.
- **ADR-017 – Control-plane endpoint:** private-only Kubernetes API for production; operators and automation use connected networks.
- **ADR-018 – Compute model:** small On-Demand managed system node group plus Karpenter elastic workload pools.
- **ADR-019 – Node operating system:** Bottlerocket preferred for EC2 worker nodes, subject to compatibility and operations validation.
- **ADR-020 – Pod networking:** AWS VPC CNI retained; use its NetworkPolicy support rather than introducing a second CNI in the baseline.
- **ADR-021 – Workload identity:** EKS Pod Identity per service account; no broad node-role permissions for applications.
- **ADR-022 – Add-on ownership:** Terraform bootstrap followed by a deliberate Argo CD ownership handoff; one continuous owner per resource.
- **ADR-023 – Ingress:** internal ALB provisioned by AWS Load Balancer Controller; CloudFront VPC origin remains the public request path.

## 30. Acceptance criteria

The Phase 5 documentation is complete when it explains:
- EKS architecture and Kubernetes fundamentals.
- Cluster fleet, environment and Region topology.
- Terraform cluster creation and stack boundaries.
- Managed node groups and Karpenter.
- EKS add-ons and single-writer ownership.
- Ingress and internal ALB.
- Access entries and Pod Identity.
- Pod networking, IP planning and NetworkPolicy.
- Namespace tenancy, quotas, security and autoscaling.
- Console/CLI workflow, observability, upgrades, HA/DR, cost and troubleshooting.

**Documentation acceptance:** met by this chapter.

**Infrastructure acceptance:** not performed. No cluster or AWS resource deployment is claimed.

**Production-readiness acceptance:** not granted. Requires validation of previous-phase interfaces, live AWS versions, load tests, security review, DR exercise and business approvals.

## 31. Completion checklist

- [x] Objectives and outcomes documented.
- [x] Blueprint cluster fleet and cluster sizing assumptions captured.
- [x] EKS control plane and Kubernetes fundamentals explained.
- [x] Terraform stack and module approach covered.
- [x] Managed node group design documented.
- [x] Karpenter pools, limits, disruption and Spot covered.
- [x] Add-ons and ownership model documented.
- [x] Ingress and internal ALB flow documented.
- [x] EKS access entries and Pod Identity documented.
- [x] Pod networking, prefix delegation and network policies covered.
- [x] Namespaces, quotas, Pod Security and autoscaling covered.
- [x] Console and CLI operations included.
- [x] Observability, upgrades, HA/DR, cost and troubleshooting included.
- [x] Validation, acceptance, assumptions and ADRs included.
- [ ] Actual AWS deployment and live validation.
- [ ] Load test and AZ-loss capacity test.
- [ ] Production security/compliance approval.
- [ ] Full DR exercise.

## 32. Knowledge-check questions

1. What does EKS manage in the control plane, and what remains the customer's responsibility?
2. Why does Meridian use one shared cluster per environment/Region rather than one per squad?
3. Why must Karpenter run on capacity that it does not manage?
4. What is the difference between a managed node group and a Karpenter NodePool?
5. Why are CPU/memory requests essential to scheduling?
6. How does VPC CNI affect subnet IP planning?
7. What changes when prefix delegation is enabled?
8. Why is a private Kubernetes API endpoint not sufficient without an operator network path?
9. What are EKS access entries, and how do they differ from the `aws-auth` ConfigMap?
10. How does EKS Pod Identity obtain credentials for a Pod?
11. Why does a private cluster need the EKS Auth interface endpoint for Pod Identity?
12. Why must Tier 0 workloads avoid Spot capacity?
13. What is the difference between a PDB and a Karpenter NodePool disruption budget?
14. Why can Terraform and Argo CD conflict when both manage one add-on?
15. Why does an EKS control-plane upgrade not finish the entire cluster upgrade?
16. Why is a second Region's EKS cluster not, by itself, a DR solution?
17. What test proves that the fleet can survive the loss of one AZ at peak demand?
18. Why does a separate payments account/cluster not automatically establish PCI compliance?

## 33. Practical exercises

### Exercise A – Kubernetes fundamentals
Deploy a simple stateless web Deployment with three replicas, a ClusterIP Service and readiness/liveness probes in a dev cluster. Delete one Pod and observe reconciliation.

### Exercise B – Access entries
Create a read-only access entry for a developer role in a sandbox. Verify that it can list resources but cannot mutate a Deployment. Remove the entry through IaC.

### Exercise C – Karpenter
Deploy a test workload whose requests cannot fit on existing nodes. Observe the Pod Pending state, NodeClaim creation, EC2 launch, node registration and Pod scheduling. Reduce replicas and observe consolidation under a safe disruption policy.

### Exercise D – Pod Identity
Create a service account and a narrowly scoped role for reading one test object from a test S3 bucket. Verify the workload can read only the approved object and cannot access unrelated buckets. Confirm the application uses the Pod Identity credential provider.

### Exercise E – Network policy
Create two test namespaces. Apply default-deny policies, then allow DNS and one named service path. Prove that allowed traffic works and unrelated Pod-to-Pod traffic fails.

### Exercise F – Ingress
Create an internal ALB from a test Ingress. Confirm that its scheme is internal, its targets are healthy and it is not directly internet reachable.

### Exercise G – Resilience
Run a replicated test service across three AZs. Drain a node, then simulate an AZ capacity loss in a controlled environment. Verify service availability, rescheduling and recovery time.

### Exercise H – Upgrade rehearsal
Upgrade a dev cluster one Kubernetes minor version at a time. Check deprecated APIs, CRDs, add-on compatibility, node replacement and application SLOs. Record the exact observed downtime and issues.

## 34. Official references

AWS documentation and Karpenter references consulted on 18 December 2026. Re-check these pages at implementation time because supported versions, schemas and service behaviour change.

### Amazon EKS
- Cluster API endpoint access: https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html
- Create an EKS cluster: https://docs.aws.amazon.com/eks/latest/userguide/create-cluster.html
- EKS access entries: https://docs.aws.amazon.com/eks/latest/userguide/setting-up-access-entries.html
- EKS access policies: https://docs.aws.amazon.com/eks/latest/userguide/create-standard-access-entry-policy.html
- EKS Pod Identity: https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html
- Pod Identity Agent setup: https://docs.aws.amazon.com/eks/latest/userguide/pod-id-agent-setup.html
- Private clusters: https://docs.aws.amazon.com/eks/latest/userguide/private-clusters.html
- EKS add-on compatibility: https://docs.aws.amazon.com/eks/latest/userguide/addon-compat.html
- EKS add-ons: https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.html
- Managed node groups: https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html
- Managed node group updates: https://docs.aws.amazon.com/eks/latest/userguide/update-managed-node-group.html
- EKS version lifecycle: https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html
- Cluster upgrades: https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html
- EKS best practices – networking: https://docs.aws.amazon.com/eks/latest/best-practices/networking.html
- EKS best practices – IAM: https://docs.aws.amazon.com/eks/latest/best-practices/identity-and-access-management.html
- EKS best practices – network security: https://docs.aws.amazon.com/eks/latest/best-practices/network-security.html
- EKS VPC CNI: https://docs.aws.amazon.com/eks/latest/best-practices/vpc-cni.html
- EKS Auto Mode: https://docs.aws.amazon.com/eks/latest/best-practices/automode.html

### Karpenter
- Getting started: https://karpenter.sh/docs/getting-started/getting-started-with-karpenter/
- NodePools: https://karpenter.sh/docs/concepts/nodepools/
- EC2NodeClasses: https://karpenter.sh/docs/concepts/nodeclasses/
- Disruption: https://karpenter.sh/docs/concepts/disruption/

### Kubernetes
- Workloads: https://kubernetes.io/docs/concepts/workloads/
- Services and networking: https://kubernetes.io/docs/concepts/services-networking/
- Resource management: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/
- Network Policies: https://kubernetes.io/docs/concepts/services-networking/network-policies/
- Pod Security Standards: https://kubernetes.io/docs/concepts/security/pod-security-standards/
- Pod disruption budgets: https://kubernetes.io/docs/concepts/workloads/pods/disruptions/

---

**End of Phase 5 – Compute Platform (EKS).**


## Cluster inventory authority and Phase 10 reconciliation

The PDF contains two different levels of management-cluster detail. Its EKS inventory (Section 6.1, PDF page 37) lists one `platform-hub` in `shared-services/us-east-1`. Its GitOps section (Section 10.1, PDF pages 62–63) describes two dedicated management clusters: `mgmt-nonprod` and `mgmt-prod`.

Do not pretend these are the same topology. Use the following deliberately simple split:

- **Practical lab:** one small `platform-hub` for the single lab environment. This keeps the learning path affordable and avoids introducing a second control plane before there is a demonstrated need.
- **Production target:** two hubs as described in PDF Section 10.1: `mgmt-nonprod` manages dev/staging/perf; `mgmt-prod` manages all four production workload clusters. Both run in `shared-services`. This is the more explicit production GitOps design and is not a claim that the PDF's EKS inventory is already reconciled.

Before production provisioning, update the cluster inventory to include both hubs, their account/Region, node capacity, access roles, backup/rebuild path, Argo CD registrations and cost. Keep workload cluster names from Section 6.1: `prod-apps-use1`, `prod-apps-usw2`, `prod-pay-use1`, and `prod-pay-usw2`. Do not create production clusters merely to complete the lab.

For each cluster, record account, Region, purpose, node pools, minimum capacity after one-AZ loss, Argo CD owner, upgrade policy, recovery method and measured test evidence. Node counts in the blueprint are planning estimates, not validated capacity.
