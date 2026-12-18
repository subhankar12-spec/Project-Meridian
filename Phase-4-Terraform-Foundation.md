# Phase 4 – Terraform Foundation

**Project:** Meridian AWS DevOps and Platform Engineering Reference Architecture  
**Phase:** 4 of 18  
**Version:** 1.0  
**Status:** COMPLETED – reference documentation baseline  
**Last updated:** 2026-12-18  
**Next phase:** Phase 5 – Compute Platform (EKS)

> **Important scope boundary:** This chapter defines the Terraform engineering system for Meridian. It does not create AWS accounts, S3 buckets, IAM roles, OIDC providers, Terraform state, or any other AWS resources. All identifiers, account IDs, role ARNs, repository names, and example versions are illustrative placeholders unless explicitly stated as blueprint facts. Before implementation, validate every selected Terraform CLI, AWS provider, Terragrunt, module, and GitHub Action version against the current release and compatibility matrix.

---

## 1. Executive summary

Meridian manages AWS infrastructure through Terraform and Terragrunt, with Git as the source of truth and GitHub Actions as the controlled execution plane. Infrastructure is divided into small independent stacks so that a change to a service queue does not lock or risk the network, EKS, databases, or unrelated teams.

The blueprint's central Terraform decisions are:

- Three repositories with separate responsibilities:
  - `infra-modules`: reusable, versioned Terraform modules.
  - `infra-live`: account/Region/stack-specific module calls and inputs.
  - `infra-bootstrap`: foundational state storage and CI identity/roles, applied rarely under restricted platform-lead control.
- Terragrunt orchestrates the many small stacks and shares backend/provider configuration.
- Amazon S3 stores remote state, with versioning, encryption, restricted access, and cross-Region replication for recovery.
- S3-native state locking (`use_lockfile = true`) is the preferred locking method. DynamoDB locking is deprecated in current Terraform S3 backend documentation.
- GitHub Actions authenticates to AWS using OIDC and short-lived STS credentials; no permanent AWS access keys are stored in GitHub.
- Each AWS target account has separate `tf-plan` and `tf-apply` roles.
- Pull requests generate plans and policy/cost feedback; production apply requires a protected GitHub environment and human approval.
- Provider versions are locked in `.terraform.lock.hcl`; reusable module versions are explicitly pinned.
- The target architecture contains approximately 90 independent stacks, an estimate from the blueprint rather than a measured count.

**CTO decision:** Treat infrastructure as a software supply chain. The repositories, module releases, provider lock files, CI identities, saved plans, policy checks, approvals, state buckets, and audit trail are all production-critical platform components.

## 2. Objectives and expected outcomes

By the end of this phase, an engineer should be able to:

1. Explain Terraform's desired-state model, providers, resources, data sources, variables, outputs, modules, state, plans, and dependency graph.
2. Install and pin Terraform, AWS CLI, and Terragrunt consistently.
3. Organize module source and live infrastructure configuration across repositories.
4. Separate environments, accounts, Regions, and blast-radius boundaries into independent stacks.
5. Bootstrap and secure S3 remote state with encryption, versioning, least-privilege access, and native locking.
6. Use Terragrunt for shared backend/provider configuration and dependency orchestration.
7. Authenticate GitHub Actions to AWS through constrained OIDC trust.
8. Separate read/plan access from apply permissions.
9. Build a pull-request plan workflow and protected apply workflow.
10. Apply formatting, validation, testing, security, policy, and cost gates.
11. Detect drift and safely recover state without casually editing it.
12. Explain why a successful Terraform plan is not proof of application readiness or compliance.

## 3. Prerequisites and dependencies

This phase builds on:

- **Phase 0:** Meridian requirements, tagging, environment tiers, security principles, cost governance, and operational ownership.
- **Phase 1:** AWS Organizations, Control Tower, OUs, account inventory, `shared-services`, `network-hub`, `prod-apps`, `prod-payments`, `dev`, `staging`, and other target accounts.
- **Phase 2:** `tf-plan` and `tf-apply` role model, OIDC federation, least privilege, KMS key policy model, CloudTrail audit, break-glass, and workload identity.
- **Phase 3:** VPC, IPAM, subnet, TGW, endpoint, DNS, and network-security architecture that Terraform will later provision.

Required operator access for a real implementation:

- AWS CLI v2 configured with IAM Identity Center for human access.
- An approved Terraform CLI build.
- An approved Terragrunt release compatible with the selected Terraform version.
- Git and access to the approved GitHub organization/repositories.
- A sandbox AWS account for controlled exercises.
- Platform/security approval for state-bucket and CI-role bootstrap.

No production account credentials or state-bucket details are assumed in this chapter.

## 4. Terraform fundamentals

### 4.1 Infrastructure as code

Terraform describes infrastructure in declarative configuration. An engineer defines the intended resources and relationships; Terraform compares that configuration with its state and the provider's view of remote APIs, then proposes an execution plan.

The core loop is:

```text
Write HCL
   |
   v
terraform fmt / validate
   |
   v
terraform plan
   |
   v
Review proposed changes
   |
   v
terraform apply
   |
   v
Provider calls AWS APIs
   |
   v
AWS resources change; state is updated
```

Terraform is not a configuration-management agent continuously running inside AWS. A CI job or authorized operator executes it. Drift can therefore exist between runs and must be detected by scheduled plans and operational controls.

### 4.2 Core concepts

| Concept | Meaning | Meridian example |
|---|---|---|
| Provider | Plugin that talks to an API | `hashicorp/aws` |
| Resource | Object Terraform manages | VPC, S3 bucket, IAM role |
| Data source | Reads an existing object | Current AWS caller identity |
| Input variable | Parameter supplied to a module | `environment`, `vpc_cidr` |
| Local | Named expression inside a module | Standard resource tags |
| Output | Value exported to callers | `vpc_id`, subnet IDs |
| Module | Reusable group of Terraform resources | `vpc`, `aurora-postgres` |
| State | Mapping of Terraform addresses to real objects and attributes | A network stack's state object |
| Plan | Proposed actions based on config, state, and provider reads | Add endpoint, update route |
| Backend | Stores state and coordinates state operations | S3 |
| Workspace | Alternate state instance for one configuration | Not the primary Meridian account/environment boundary |
| Terragrunt unit/stack | Terraform configuration plus orchestration metadata | One account/Region/layer stack |

### 4.3 State is critical data

Terraform state can contain resource attributes, identifiers, and values that are sensitive even when marked `sensitive` in HCL. The `sensitive` marker primarily controls display; it does not remove the value from state or all plan artifacts.

Treat state and saved plan files as confidential production data:

- Encrypt at rest and in transit.
- Restrict read access, not only write access.
- Do not commit state or plan files to Git.
- Do not upload plan JSON to public artifacts.
- Limit artifact retention and access.
- Avoid passing secret values as Terraform inputs where a service can retrieve them at runtime.
- Do not print secrets in outputs, logs, test assertions, or CI summaries.

## 5. Version and toolchain management

### 5.1 Toolchain components

| Tool | Responsibility | Version policy |
|---|---|---|
| Terraform CLI | HCL evaluation, plan, state operations | Centrally approved version; pinned in runner image/tool-version file |
| AWS provider | AWS API integration | Explicit version constraint and committed lock file |
| Terragrunt | Stack configuration and orchestration | Approved release tested with selected Terraform CLI |
| AWS CLI v2 | Human bootstrap, diagnostics, SSO | Centrally managed current supported v2 release |
| TFLint | Terraform static linting | Pinned binary/action |
| Checkov | IaC security scanning | Pinned release |
| Conftest/OPA | Organization-specific policy checks | Pinned release and policy bundle |
| Infracost | Estimated cost delta | Pinned release and reviewed pricing assumptions |
| terraform-docs | Module documentation | Pinned release |
| Renovate | Dependency update PRs | Managed configuration and reviewer policy |

Do not float production tools to `latest`. The platform team publishes a tested toolchain image or manifest and updates it through a reviewed pull request.

### 5.2 Terraform version constraint

Example root-module declaration:

```hcl
terraform {
  # Example constraint only. Select the exact approved minor line
  # after validating all modules and provider requirements.
  required_version = ">= 1.10.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      # Example constraint: the root lock file selects exact builds.
      version = ">= 5.0, < 7.0"
    }
  }
}
```

The range above is illustrative, not a Meridian approved version. In production:

- Pick a tested Terraform minor line.
- Set a deliberate upper bound to avoid an unreviewed major upgrade.
- Constrain provider compatibility in root configurations.
- Commit `.terraform.lock.hcl` for every root module/stack where Terraform initializes providers.
- Upgrade providers through a PR, review release notes, run module tests, plan in dev, then promote to staging and production.
- Do not assume a provider lock file pins remote module versions; it does not. Pin module sources separately.

### 5.3 Install and verify

Install Terraform and Terragrunt using the organization's approved package manager, signed release process, or immutable runner image. Avoid unverified binaries from arbitrary download mirrors.

Verification commands:

```bash
terraform version
terragrunt --version
aws --version
git --version

terraform fmt -check -recursive
```

Expected result: commands return version information and formatting check exits successfully. Record the actual tool versions in CI logs and the release manifest.

### 5.4 Dependency lock file

`.terraform.lock.hcl` records selected provider versions and checksums. Commit it. Do not delete it to “fix” an initialization problem; diagnose the platform, architecture, checksum, provider constraint, or mirror issue.

Common commands:

```bash
terraform init
terraform providers
terraform providers lock -platform=linux_amd64 -platform=darwin_arm64
```

Generate checksums for all runner/developer platforms actually supported by the organization. Review lock-file diffs during provider upgrades.

## 6. Meridian repository architecture

The blueprint separates reusable modules, live deployment configuration, bootstrap foundations, and policy.

### 6.1 Repository responsibilities

| Repository | Contents | Change cadence | Reviewers |
|---|---|---|---|
| `infra-modules` | Reusable Terraform modules, tests, examples, generated docs; semantic-version tags | Weekly or as needed | Platform team; security/data/network specialists as relevant |
| `infra-live` | Account/Region/stack folders; module sources and inputs | Daily | Platform plus owning squad |
| `infra-bootstrap` | State buckets, KMS keys, OIDC provider/roles, baseline Terraform execution roles | Rarely | Platform leads and security |
| `infra-policy` | OPA/Conftest rules, Checkov custom checks, tag/region/resource restrictions | As needed | Platform and security |

**Bootstrap circularity:** the backend cannot depend on the state bucket that it is responsible for creating. Create the initial state bucket, KMS key, OIDC provider, and bootstrap roles through a tightly controlled one-time bootstrap procedure or a separate bootstrap state. Then migrate the bootstrap configuration to its remote backend. Record the initial operator, approval, account, and audit evidence. Never imply that Terraform can initialize a nonexistent S3 backend by itself.

### 6.2 Live repository structure

The blueprint's layered layout is preserved:

```text
infra-live/
├── root.hcl
├── _envcommon/
│   ├── eks.hcl
│   ├── aurora.hcl
│   └── service.hcl
├── dev/
│   ├── account.hcl
│   └── us-east-1/
│       ├── region.hcl
│       ├── 00-baseline/
│       ├── 10-network/
│       ├── 20-eks/
│       ├── 30-eks-addons/
│       ├── 40-data/
│       ├── 50-edge/
│       └── 60-services/
├── staging/
│   ├── account.hcl
│   └── us-east-1/...
├── perf/
│   ├── account.hcl
│   └── us-east-1/...
├── prod-apps/
│   ├── account.hcl
│   ├── us-east-1/
│   │   ├── region.hcl
│   │   ├── 00-baseline/
│   │   ├── 10-network/
│   │   ├── 20-eks/
│   │   ├── 30-eks-addons/
│   │   ├── 40-data/
│   │   ├── 50-edge/
│   │   └── 60-services/
│   └── us-west-2/...
├── prod-payments/
│   ├── account.hcl
│   └── us-east-1/...
└── shared-services/
    ├── account.hcl
    └── us-east-1/...
```

The blueprint uses `prod-apps`, `prod-payments`, and `us-west-2` DR. The tree above is representative, not an exhaustive listing of every account or squad. Add accounts from Phase 1 using the same pattern. Do not place payments resources in the `prod-apps` account merely to simplify the folder tree.

### 6.3 Layering and blast radius

A stack is one independently managed state. Meridian's layers:

| Layer | Directory | Typical resources | Change cadence / risk |
|---:|---|---|---|
| 00 | `00-baseline` | IAM roles, KMS, Config, GuardDuty, tag policies | Rare; high privilege |
| 10 | `10-network` | VPC, subnets, endpoints, TGW attachments, Route 53 zones | Rare; high blast radius |
| 20 | `20-eks` | EKS control plane, node IAM, Karpenter IAM/queue, cluster identity | Per cluster lifecycle |
| 30 | `30-eks-addons` | Argo CD bootstrap, AWS Load Balancer Controller, External Secrets, Karpenter Helm | Monthly or controlled release |
| 40 | `40-data` | Aurora, Valkey, OpenSearch, MSK, S3, backup plans | Weekly; data protection |
| 50 | `50-edge` | CloudFront, WAF, ACM, Shield configuration | Weekly |
| 60 | `60-services/<name>` | Per-service IAM, SQS, S3 prefix/bucket, DynamoDB table | Daily; squad-owned |

The approximately 90-stack estimate comes from the blueprint. Actual count will depend on account, Region, service, and environment decomposition.

**Design rule:** state boundaries follow ownership and blast radius, not merely folder convenience. A change in one service should not require locking the network or every database.

### 6.4 State-key strategy

Use a deterministic state key derived from account, Region, and stack path. Do not reuse the same key for two stacks.

Example key:

```text
prod-apps/us-east-1/10-network/terraform.tfstate
prod-apps/us-east-1/40-data/aurora-orders/terraform.tfstate
prod-payments/us-east-1/10-network/terraform.tfstate
```

The blueprint illustrates one state bucket per target account. Keep this account-local model unless a documented security/operations review approves a different centralization design. The bucket name must be globally unique; derive it from a controlled naming convention and account alias/identifier, not from an assumed fixed string.

## 7. Module engineering standards

### 7.1 Module design principles

One module should represent one capability, for example:

- `vpc`
- `eks-cluster`
- `aurora-postgres`
- `valkey`
- `msk-cluster`
- `service-queue`
- `kms-key`

Avoid one giant “marketplace” module that owns networking, compute, data, and services. Small capability modules can be tested, versioned, and promoted independently.

A module must:

- Be secure by default.
- Have explicit input types and validations.
- Avoid embedding account IDs, CIDRs, ARNs, passwords, or Region-specific secrets.
- Expose only useful outputs.
- Use stable resource addresses and deliberate lifecycle behaviour.
- Avoid unnecessary `depends_on`; use real references to express dependencies.
- Include `README.md`, examples, tests, and release notes.
- Avoid creating hidden resources or broad IAM permissions.
- Have clear ownership and support policy.

### 7.2 Example module layout

```text
infra-modules/
└── vpc/
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    ├── versions.tf
    ├── locals.tf
    ├── README.md
    ├── CHANGELOG.md
    ├── examples/
    │   └── production/
    └── tests/
        └── vpc.tftest.hcl
```

### 7.3 Example secure module interface

```hcl
variable "name" {
  description = "Name prefix for the VPC."
  type        = string

  validation {
    condition     = length(trimspace(var.name)) > 2
    error_message = "name must contain at least three non-space characters."
  }
}

variable "cidr_block" {
  description = "Approved non-overlapping VPC CIDR from IPAM."
  type        = string

  validation {
    condition     = can(cidrnetmask(var.cidr_block))
    error_message = "cidr_block must be a valid IPv4 CIDR."
  }
}

variable "environment" {
  description = "Environment classification."
  type        = string

  validation {
    condition     = contains(["dev", "staging", "perf", "prod"], var.environment)
    error_message = "environment must be dev, staging, perf, or prod."
  }
}

variable "tags" {
  description = "Additional approved resource tags."
  type        = map(string)
  default     = {}
}
```

This interface validates syntax and allowed values. It does not prove that the CIDR is globally unique or approved by IPAM; that requires a separate allocation/control process.

### 7.4 Example resource and outputs

```hcl
resource "aws_vpc" "this" {
  cidr_block           = var.cidr_block
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = merge(var.tags, {
    Name        = var.name
    Environment = var.environment
    ManagedBy   = "terraform"
  })

  lifecycle {
    precondition {
      condition     = var.environment != "prod" || length(var.cidr_block) > 0
      error_message = "Production VPC requires an approved CIDR input."
    }
  }
}

output "vpc_id" {
  description = "VPC identifier."
  value       = aws_vpc.this.id
}

output "vpc_cidr_block" {
  description = "Configured VPC CIDR."
  value       = aws_vpc.this.cidr_block
}
```

This is a teaching excerpt, not the complete Meridian VPC module. The complete module must include subnet, route, endpoint, flow-log, security, IPAM integration, and validation logic from Phase 3.

### 7.5 Module versioning and promotion

Tag module releases semantically, for example `vpc/v4.1.0`. A live stack pins the module source to a reviewed immutable tag or commit SHA.

Promotion sequence:

```text
Module change PR
   |
   v
fmt / validate / lint / unit tests
   |
   v
Integration tests in disposable account
   |
   v
Release immutable module tag
   |
   v
infra-live dev adopts version
   |
   v
staging adopts same version
   |
   v
perf and production adopt after approval
```

Do not automatically float production to a moving branch such as `main`. Module source version and provider version are separate dependencies and both require controlled upgrades.

## 8. Remote state architecture – Amazon S3

### 8.1 Why remote state

Remote state allows multiple authorized engineers and CI runs to use the same state, supports locking, centralizes access control, and provides recoverability. Local state is acceptable only for isolated learning exercises; it is not the Meridian team backend.

### 8.2 Meridian state-bucket baseline

Each target account receives a dedicated state bucket according to the blueprint's per-account model. Baseline controls:

- S3 Block Public Access enabled at account and bucket level.
- Bucket owner enforced object ownership; ACLs disabled.
- Versioning enabled.
- Default encryption using a customer-managed KMS key where approved.
- TLS-only bucket policy.
- Bucket policy restricted to the account's approved plan/apply roles and tightly controlled platform administrators.
- S3-native state locking enabled through `use_lockfile = true`.
- CloudTrail data-event coverage for state bucket access as justified by the audit design.
- S3 server access logging or an approved equivalent access audit mechanism.
- Lifecycle policy reviewed carefully; never expire current state or lock objects automatically.
- Cross-Region replication to the approved DR Region, with replication status and KMS permissions monitored.
- State recovery runbook and periodic restore exercise.
- Separate logging destination and security-account visibility.

**Do not enable Object Lock by default on the active Terraform state bucket.** Object Lock can make protected object versions immutable and may interfere with normal state updates or recovery operations. If immutability is required for audit evidence, replicate audit records or state snapshots into a separately governed evidence bucket with a legally approved retention policy. Object Lock is not a substitute for state versioning or tested recovery.

### 8.3 Example S3 backend

For a direct Terraform root module:

```hcl
terraform {
  backend "s3" {
    bucket       = "REPLACE_WITH_ACCOUNT_STATE_BUCKET"
    key          = "prod-apps/us-east-1/10-network/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    kms_key_id   = "arn:aws:kms:us-east-1:ACCOUNT_ID:key/KEY_ID"
    use_lockfile = true
  }
}
```

Backend blocks are initialized before ordinary resources are evaluated. Backend configuration cannot use normal input variables or resource references. Terragrunt can generate backend configuration from its configuration files, which is the preferred repeated-stack approach for Meridian.

### 8.4 S3 native locking

`use_lockfile = true` enables S3-native lock files. The backend creates a lock object associated with the state key. Terraform operations that need a lock coordinate through that object.

- Keep locking enabled for normal plan/apply workflows.
- Never use `-lock=false` to work around a lock conflict.
- A lock conflict should trigger investigation: identify the active workflow/operator, check job state and lock metadata, and confirm no process is still running.
- `force-unlock` is an exceptional recovery operation, not a routine command.
- DynamoDB-based locking is deprecated in current S3 backend documentation; do not build a new Meridian backend around DynamoDB locking.
- During migration from an older backend, follow Terraform's documented migration procedure and validate both locking and state integrity.

### 8.5 IAM permissions for state

The `tf-plan` role needs only the access required to read state and acquire/release the lock. The `tf-apply` role needs state read/write and lock operations plus resource permissions for its approved stack. Exact IAM actions depend on backend configuration and KMS usage; generate and validate least-privilege policies from the chosen bucket/key design.

Typical permission categories:

| Capability | Plan role | Apply role |
|---|---:|---:|
| Read state object | Yes | Yes |
| Write state object | No, except any backend-specific required operation confirmed by tests | Yes |
| Read lock object | Yes | Yes |
| Create/delete lock object | Yes | Yes |
| Decrypt KMS key | Yes, scoped to state key/context | Yes |
| Encrypt KMS key | Only if backend/lock behaviour requires it; verify | Yes |
| Create/update AWS infrastructure | No | Only resources owned by stack |
| Delete infrastructure | No | Explicitly scoped and gated |
| Change IAM roles/policies | No | Only if stack is authorized; high-risk controls separated |

The table is an access-design guide, not a copy-ready IAM policy. Validate backend calls using CloudTrail and IAM policy simulation in a non-production account.

### 8.6 State backup and recovery

- S3 Versioning protects prior object versions against accidental overwrite/deletion.
- Cross-Region Replication provides a recovery copy, but replication is asynchronous and does not automatically make the replica an immediately writable backend.
- Document bucket, KMS key, Region, replication role, recovery account, and access path.
- For recovery, stop all applies, identify the authoritative version, restore/copy the correct object under controlled change, verify KMS access and state lineage/serial, then run a refresh-only or normal plan as appropriate.
- Never edit state JSON manually.
- Never delete lock objects while a Terraform process may still be active.
- Test recovery in a non-production environment and record measured recovery time.

## 9. Terragrunt architecture

### 9.1 Why Terragrunt

Terragrunt reduces repeated backend/provider configuration and helps orchestrate dependencies across many Terraform units. It does not replace Terraform, providers, Git, state security, code review, or policy controls.

### 9.2 Root configuration

The blueprint demonstrates a root Terragrunt configuration that reads account and Region metadata, generates S3 backend and provider configuration, and applies standard tags. Current Terragrunt documentation supports a root configuration file pattern; teams should validate exact include syntax against the selected Terragrunt release.

Illustrative `root.hcl`:

```hcl
locals {
  account = read_terragrunt_config(find_in_parent_folders("account.hcl")).locals
  region  = read_terragrunt_config(find_in_parent_folders("region.hcl")).locals
}

remote_state {
  backend = "s3"

  generate = {
    path      = "backend.tf"
    if_exists = "overwrite_terragrunt"
  }

  config = {
    bucket       = local.account.tfstate_bucket
    key          = "${path_relative_to_include()}/terraform.tfstate"
    region       = local.account.tfstate_region
    encrypt      = true
    kms_key_id   = local.account.tfstate_kms_key_arn
    use_lockfile = true
  }
}

generate "provider" {
  path      = "provider.tf"
  if_exists = "overwrite_terragrunt"

  contents = <<EOF
provider "aws" {
  region = "${local.region.name}"

  assume_role {
    role_arn = "${local.account.terraform_role_arn}"
  }

  default_tags {
    tags = {
      environment = "${local.account.environment}"
      managed-by  = "terraform"
      repo        = "infra-live"
    }
  }
}
EOF
}
```

All account values are illustrative. The generated provider configuration assumes the job has authenticated to a trusted source role and is allowed to assume the target account role. Validate provider authentication chaining, role session name, external ID requirements if any, and account ID before running a write operation.

### 9.3 Account and Region metadata

Example `account.hcl`:

```hcl
locals {
  name                 = "prod-apps"
  environment          = "prod"
  account_id           = "REPLACE_WITH_ACCOUNT_ID"
  terraform_role_arn   = "arn:aws:iam::REPLACE_WITH_ACCOUNT_ID:role/tf-apply"
  plan_role_arn        = "arn:aws:iam::REPLACE_WITH_ACCOUNT_ID:role/tf-plan"
  tfstate_bucket       = "REPLACE_WITH_GLOBALLY_UNIQUE_STATE_BUCKET"
  tfstate_region       = "us-east-1"
  tfstate_kms_key_arn  = "arn:aws:kms:us-east-1:REPLACE_WITH_ACCOUNT_ID:key/REPLACE_WITH_KEY_ID"
}
```

Example `region.hcl`:

```hcl
locals {
  name = "us-east-1"
}
```

Never commit actual credentials or secret values in these files. Account IDs and ARNs are not passwords, but are still environment metadata and should follow the organization's information-classification policy.

### 9.4 Stack configuration

Example `prod-apps/us-east-1/10-network/terragrunt.hcl`:

```hcl
include "root" {
  path = find_in_parent_folders("root.hcl")
}

terraform {
  source = "git::https://github.com/ORG/infra-modules.git//vpc?ref=vpc/v4.1.0"
}

inputs = {
  name        = "prod-apps-use1"
  environment = "prod"
  cidr_block  = "REPLACE_WITH_IPAM_ALLOCATED_CIDR"
}
```

Use immutable release references. Confirm that the source URL and subdirectory are correct for the chosen Git hosting/authentication model. Prefer deploy keys or short-lived GitHub App credentials where private module source retrieval requires authentication; never place a personal access token in a URL.

### 9.5 Dependencies and outputs

A higher-level stack may read outputs from a lower-level stack:

```hcl
dependency "network" {
  config_path = "../../10-network"
}

inputs = {
  vpc_id              = dependency.network.outputs.vpc_id
  database_subnet_ids = dependency.network.outputs.database_subnet_ids
}
```

This creates a dependency relationship, not an implicit guarantee that the dependency has been deployed. A new stack may need mock outputs for validation or must be deployed in dependency order. Avoid `run --all apply` as a casual production command; Terragrunt may automatically add auto-approval for multi-unit apply workflows. Use explicit stack selection and approval controls.

### 9.6 Useful commands

```bash
# From a single stack directory
terragrunt init
terragrunt plan
terragrunt validate
terragrunt output

# Current Terragrunt multi-unit command form; use cautiously
terragrunt run --all plan

# Inspect dependency graph
terragrunt graph-dependencies

# Terraform state inspection via Terragrunt
terragrunt state list
terragrunt state show aws_vpc.this
```

Terragrunt CLI evolves. Validate the exact command and flags against the selected release before codifying them in CI. For production, prefer one changed stack per matrix job, explicit dependency discovery, and bounded concurrency.

## 10. AWS account and role model

### 10.1 Role separation

Each target account has two CI roles:

| Role | Intended use | Permissions |
|---|---|---|
| `tf-plan` | Pull-request plan | Read infrastructure APIs, read state, lock/unlock state; no infrastructure mutation |
| `tf-apply` | Approved merge-to-main deployment | State read/write/lock plus scoped resource changes for approved stacks |

The plan role is not a “dry-run” security boundary if it has broad write access; it must be genuinely read-only for infrastructure APIs. Some AWS APIs used by Terraform may be read operations with side effects or require special permissions; review resource-specific IAM actions.

### 10.2 Cross-account access flow

```text
GitHub Actions workflow
       |
       | GitHub OIDC JWT (short-lived)
       v
AWS IAM OIDC provider
       |
       | sts:AssumeRoleWithWebIdentity
       v
CI entry role / approved role
       |
       | sts:AssumeRole to target account
       +--------------------+
       |                    |
       v                    v
  tf-plan role          tf-apply role
  PR plan only          protected main + approval
       |                    |
       +------ S3 state ----+
                |
                v
        Terraform AWS provider
                |
                v
       Target account APIs
```

If the repository architecture instead trusts GitHub OIDC directly in each target account, document that alternative explicitly. Do not mix the two trust models or create unnecessarily broad cross-account role chains.

### 10.3 Account ID verification

Every pipeline must verify the effective account before planning or applying:

```bash
aws sts get-caller-identity
```

The workflow should compare the returned account ID with the stack's expected account ID and fail closed on mismatch. Include account alias, Region, stack path, role name, and Git SHA in the job summary.

## 11. GitHub Actions OIDC and CI workflow

### 11.1 OIDC principles

GitHub Actions receives a short-lived OIDC token for a workflow run. AWS IAM validates the token's issuer, audience, and subject claims, then issues temporary STS credentials. This removes the need to store permanent AWS access keys as GitHub secrets.

Trust policy requirements:

- Trust only `token.actions.githubusercontent.com`.
- Require audience `sts.amazonaws.com` unless a deliberate partition-specific audience is required.
- Restrict `sub` to the exact organization/repository and branch or protected environment.
- Avoid wildcard-only subjects.
- For production apply, use a protected GitHub environment with required reviewers and deployment-branch restrictions.
- Review GitHub's subject-claim format for repositories using immutable owner/repository IDs; do not assume every repository uses the same `sub` string.
- Limit workflow permissions to `id-token: write` and only the other permissions actually needed.
- Pin third-party actions to full commit SHAs and review updates.
- Use ephemeral or hardened self-hosted runners for privileged workflows; avoid shared untrusted runners for production apply.

### 11.2 Example OIDC trust policy

Illustrative trust policy for a production apply role using a GitHub environment:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:ORG/infra-live:environment:production"
        }
      }
    }
  ]
}
```

Replace all placeholders. If using immutable subject claims, use the exact claim format shown in the actual GitHub OIDC token configuration. The trust policy must be tested with the real repository and environment before use.

### 11.3 GitHub workflow permissions

Minimum starting point:

```yaml
permissions:
  contents: read
  id-token: write
```

Add `pull-requests: write` only if the workflow posts plan summaries to pull requests. Do not grant repository-wide write permissions by default.

### 11.4 Pipeline architecture

```text
Pull Request
    |
    v
Changed-stack detection
    |
    +--> fmt / validate / lint
    |
    +--> module tests / policy checks
    |
    v
Assume tf-plan via OIDC
    |
    v
Plan each affected stack (locking enabled)
    |
    +--> security policy (OPA / Checkov)
    +--> cost delta (Infracost)
    +--> plan summary and review
    |
    v
Protected merge to main
    |
    v
Protected production environment approval
    |
    v
Assume tf-apply via OIDC
    |
    v
Re-check account / Region / stack / commit
    |
    v
Generate fresh plan and apply that exact plan
    |
    v
Audit record, outputs, drift baseline
```

**Important plan/apply rule:** the exact saved plan approved by reviewers should be the one applied, when the workflow design supports safe artifact transfer and the plan is still valid. If the plan is regenerated at apply time, the new plan must be surfaced for review/approval because it may differ from the PR plan. Never claim that a regenerated plan is identical without comparing it. Saved plans are sensitive artifacts and must have restricted access and short retention.

### 11.5 Example workflow skeleton

This is a workflow design skeleton, not a drop-in pipeline. Pin actions to verified full commit SHAs and select runner labels, Terragrunt commands, stack detection scripts, role ARNs, artifact storage, and environment names for the actual organization.

```yaml
name: terraform

on:
  pull_request:
    paths:
      - "**/*.tf"
      - "**/*.hcl"
      - "infra-policy/**"
  push:
    branches: [main]
    paths:
      - "**/*.tf"
      - "**/*.hcl"
      - "infra-policy/**"

permissions:
  contents: read
  id-token: write

jobs:
  static-checks:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@FULL_COMMIT_SHA
        with:
          fetch-depth: 0
      - name: Terraform format
        run: terraform fmt -check -recursive
      - name: Validate changed modules/stacks
        run: ./scripts/validate-changed-stacks.sh

  plan:
    if: github.event_name == 'pull_request'
    needs: static-checks
    runs-on: [self-hosted, tf-runner]
    steps:
      - uses: actions/checkout@FULL_COMMIT_SHA
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@FULL_COMMIT_SHA
        with:
          role-to-assume: ${{ vars.TF_PLAN_ROLE_ARN }}
          aws-region: us-east-1
      - name: Verify identity
        run: ./scripts/assert-aws-account.sh "${{ vars.EXPECTED_AWS_ACCOUNT_ID }}"
      - name: Plan
        run: ./scripts/plan-affected-stacks.sh
      - name: Policy and cost checks
        run: ./scripts/evaluate-plan.sh

  apply:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: [static-checks, plan]
    environment: production
    runs-on: [self-hosted, tf-runner-prod]
    steps:
      - uses: actions/checkout@FULL_COMMIT_SHA
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@FULL_COMMIT_SHA
        with:
          role-to-assume: ${{ vars.TF_APPLY_ROLE_ARN }}
          aws-region: us-east-1
      - name: Verify identity
        run: ./scripts/assert-aws-account.sh "${{ vars.EXPECTED_AWS_ACCOUNT_ID }}"
      - name: Re-plan, approve and apply exact plan
        run: ./scripts/approved-apply.sh
```

Workflow syntax and action input names must be validated against the pinned GitHub Action versions. A matrix-based pipeline should set `max-parallel` to a safe value and prevent concurrent applies to the same state key.

### 11.6 Critical correction to the blueprint sample

The blueprint's illustrative PR command includes `-lock=false` on `terragrunt plan`. **Do not copy this into the Meridian production pipeline.** Disabling state locking allows concurrent Terraform operations to race against the same state. Keep locking enabled for normal plans and applies; solve lock contention by coordinating runs and investigating stale locks, not by disabling the safety control.

## 12. Policy as code, security scanning, and cost checks

### 12.1 Required checks

| Gate | Tooling | Example control |
|---|---|---|
| Formatting | `terraform fmt` | Canonical HCL formatting |
| Syntax and provider validation | `terraform validate`, `terraform init` | Valid configuration and installed dependencies |
| Static lint | TFLint | Deprecated arguments, suspicious constructs |
| Module tests | `terraform test` | Input validation, plan assertions, selected integration tests |
| Security scanning | Checkov | Public S3 prohibited, RDS encryption required |
| Organization policy | OPA/Conftest | Mandatory tags, approved Regions, allowed resource types |
| Cost analysis | Infracost | Estimated monthly delta and budget thresholds |
| Documentation | terraform-docs | README input/output documentation |
| Integration | Terratest or controlled account tests | Critical network/EKS/database module behaviour |

A scanner passing does not prove a design is secure. Rules need owners, tests, exception expiry, and a process to address false positives.

### 12.2 Mandatory tag policy

Meridian's common tags include:

- `environment`
- `service`
- `squad`
- `cost-center`
- `managed-by`
- `data-class` where applicable

The blueprint explicitly uses `environment`, `service`, `squad`, and `cost-center` as mandatory tags in its sample policy. Phase 0/1 governance may require additional tags; merge the canonical taxonomy rather than creating conflicting variants.

### 12.3 Example OPA policy sketch

```rego
package terraform.tags

required := {"environment", "service", "squad", "cost-center"}

deny[msg] {
  rc := input.resource_changes[_]
  rc.change.actions[_] == "create"
  startswith(rc.type, "aws_")
  rc.type != "aws_iam_policy_document"

  tags := object.get(rc.change.after, "tags", {})
  missing := required - {k | tags[k]}
  count(missing) > 0

  msg := sprintf("%s is missing required tags: %v", [rc.address, missing])
}
```

This is a simplified example. A production policy must account for provider `tags_all`, resources that do not support tags, computed/unknown values, nested tags, and resources with different tag semantics. Unit-test the policy with positive and negative plan fixtures.

### 12.4 Destructive-change policy

Flag or block:

- Destroy of restricted or production data resources.
- Removal/replacement of KMS keys.
- State bucket deletion or versioning suspension.
- Public exposure of data stores.
- Broad IAM privilege grants.
- Security-group ingress from `0.0.0.0/0` on administrative ports.
- Region or account drift from approved values.
- Removal of backups, deletion protection, encryption, or audit controls.

Use explicit break-glass exception workflow with named approver, reason, ticket, time limit, and post-change review. Do not create an exception label that automatically bypasses every policy.

### 12.5 Cost controls

- Run Infracost on pull requests and display the estimated monthly delta.
- Blueprint planning threshold: changes above USD 2,000/month require a second approver. Treat this as a proposed control pending Finance approval.
- Include environment, squad, service, and cost-center tags.
- Compare estimates with AWS Cost Explorer after deployment.
- Review NAT Gateway, data transfer, endpoints, logging, MSK, OpenSearch, and multi-Region replication costs.
- Do not treat an IaC cost estimate as an invoice or commitment quote.

## 13. AWS Console and CLI operations

### 13.1 Console: bootstrap S3 state bucket

Under the approved bootstrap operator identity:

1. Open AWS Console → target account → confirm account alias and account ID.
2. Open **Amazon S3 → Buckets → Create bucket**.
3. Choose the approved Region for the state bucket.
4. Use the centrally allocated globally unique name.
5. Keep **Block all public access** enabled.
6. Use **Bucket owner enforced** object ownership.
7. Enable **Bucket Versioning**.
8. Configure default SSE-KMS encryption with the approved customer-managed key.
9. Configure the bucket policy to enforce TLS and restrict access to approved Terraform roles.
10. Configure S3-native lockfile support in Terraform; no DynamoDB table is required for new stacks.
11. Configure replication only after the DR bucket, KMS permissions, and replication role are approved.
12. Enable the required audit and alerting coverage.
13. Record bucket name, Region, KMS key ARN, versioning state, replication state, and policy review in the bootstrap record.

The state bucket must be created before the first remote-backend initialization. Do not run the production stack against a local state file and later discard it.

### 13.2 CLI: inspect identity and state bucket

```bash
aws sts get-caller-identity

aws s3api get-public-access-block \
  --bucket REPLACE_WITH_STATE_BUCKET

aws s3api get-bucket-versioning \
  --bucket REPLACE_WITH_STATE_BUCKET

aws s3api get-bucket-encryption \
  --bucket REPLACE_WITH_STATE_BUCKET

aws s3api get-bucket-policy-status \
  --bucket REPLACE_WITH_STATE_BUCKET
```

These commands inspect current controls. Expected output should show public access blocked, versioning enabled, the approved encryption configuration, and public policy status false. Validate the bucket policy itself with `get-bucket-policy` in a secure terminal; do not paste sensitive policy details into public tickets.

### 13.3 CLI: Terraform workflow

```bash
terraform fmt -recursive
terraform init
terraform validate
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
```

Only run `apply` in an authorized non-production exercise or approved CI workflow. A saved plan can contain sensitive values. Do not commit `tfplan` or its JSON representation.

### 13.4 Console: GitHub environment protections

In the GitHub repository:

1. Open **Settings → Environments**.
2. Create a protected environment such as `production`.
3. Add required reviewers from platform/security ownership.
4. Restrict deployment branches/tags to approved branches.
5. Prevent self-review where supported and required by policy.
6. Keep environment secrets minimal; prefer AWS role ARNs as configuration variables and OIDC for credentials.
7. Review audit events and environment deployment history.

Exact UI labels may change; validate against current GitHub documentation.

## 14. State lifecycle and operational safety

### 14.1 Safe daily workflow

1. Engineer creates a feature branch.
2. Changes a module or stack and adds/updates tests.
3. Local formatting, validation, and static checks run.
4. Pull request identifies affected stacks and dependent stacks.
5. CI assumes the plan role through OIDC.
6. CI generates plans with locking enabled.
7. Policy, security, and cost checks run.
8. Reviewers inspect resource changes, IAM changes, destroy/replace actions, and costs.
9. Approved change merges to main.
10. Protected environment approval is obtained for production.
11. Apply workflow verifies account, Region, stack, commit, and plan provenance.
12. Approved plan is applied.
13. CI records the result and links the run to the change/ticket.
14. Monitoring and drift detection confirm expected outcome.

### 14.2 Drift detection

A scheduled workflow runs `plan -detailed-exitcode` for production stacks. Exit codes:

- `0`: no changes detected.
- `1`: error.
- `2`: changes present.

The workflow should report unexpected drift, not automatically apply it. Triage whether the difference is an emergency change, console edit, out-of-band service change, provider refresh difference, or code defect. Reconcile through a reviewed PR.

### 14.3 Importing existing resources

Use import blocks or `terraform import` in a controlled migration workflow after verifying the resource is not already managed by another state. Confirm resource address, account, Region, and state ownership. Then run a plan and reconcile configuration until Terraform proposes no unintended changes.

Do not import the same resource into multiple states. State ownership conflicts can lead to destructive changes.

### 14.4 State commands and emergency operations

```bash
terraform state list
terraform state show ADDRESS
terraform state pull
terraform state mv SOURCE DESTINATION
terraform state rm ADDRESS
terraform force-unlock LOCK_ID
```

These commands can have serious consequences. `state pull` can expose sensitive data; `state mv` and `state rm` change Terraform's state mapping; `force-unlock` can corrupt state if another process is active. Production use requires platform-lead approval, a backup/version checkpoint, recorded reason, and a reviewed recovery procedure. Prefer `moved` blocks for refactoring addresses and import blocks for adopting existing resources.

### 14.5 Destroy protection

- Use `prevent_destroy` selectively for state buckets, critical KMS keys, and data resources where it is appropriate.
- Use service-level deletion protection for databases.
- Use policy checks for restricted data destruction.
- Do not assume `prevent_destroy` is an organization-wide deletion control; removing the lifecycle rule from configuration can remove that protection.
- Never use `-target` as a routine workaround for a confusing dependency graph.
- Never manually edit production state JSON.

## 15. High availability and disaster recovery for Terraform itself

Terraform is a control plane dependency. Loss of state, source repositories, OIDC roles, or runner infrastructure can delay incident response.

Meridian baseline:

- S3 state versioning.
- Cross-Region state replication from primary to `us-west-2`.
- KMS key recovery/replication permissions designed and tested.
- Git repositories protected by branch rules and independent backup/retention strategy.
- Terraform module release tags immutable by governance.
- CI workflow and runner definitions stored as code.
- Recovery instructions available outside the systems they recover.
- A break-glass human workflow documented in Phase 2.
- Periodic state restore exercise and recorded RTO.
- Recovery access tested without relying on the normal production CI runner if that runner is unavailable.

A replicated state object is not automatically a functioning DR backend. Recovery must address bucket access, KMS decrypt, IAM roles, backend configuration, lock object handling, Region selection, and the possibility that replication lag means the latest state version has not arrived.

## 16. Monitoring and audit

Monitor:

- Terraform plan/apply failures and duration.
- Unexpected destroy/replace actions.
- State bucket access-denied events and unusual principals.
- KMS decrypt failures and key-policy changes.
- OIDC assume-role failures and unusual repository subjects.
- Production environment approvals and deployments.
- Drift detection results.
- Provider/module version changes.
- State replication failures and replication latency.
- S3 versioning or public-access control changes.
- Changes to Terraform execution roles and policies.

Audit evidence should link Git commit, PR, reviewers, workflow run, assumed role, AWS CloudTrail events, plan artifact identifier, approval, apply result, and resulting resource changes.

## 17. Cost considerations

Terraform itself has no per-resource AWS charge, but the platform it provisions and supporting controls do.

Potential costs:

- S3 state object versions and replication.
- KMS requests and key charges.
- S3 data events and CloudTrail storage.
- CI runner compute and artifact storage.
- Terratest disposable infrastructure.
- Infracost/third-party policy services.
- NAT/data transfer for private runners and provider downloads.
- Cross-Region replication and backup storage.

State volume is normally small compared with application infrastructure. Do not weaken security to save negligible state-storage cost. Track cost by account, environment, stack owner, and service.

## 18. Testing strategy

### 18.1 Test layers

1. **Static:** `terraform fmt`, `terraform validate`, TFLint.
2. **Unit/plan tests:** `terraform test` with plan-only assertions where appropriate.
3. **Module integration:** create disposable resources in isolated sandbox accounts.
4. **Policy tests:** positive/negative plan fixtures for OPA and Checkov.
5. **Pipeline tests:** prove PR can plan but cannot mutate resources; prove apply role is restricted to protected context.
6. **Backend tests:** locking, concurrent operation denial, version recovery, KMS permissions, replication.
7. **Drift tests:** controlled console change in sandbox should be detected by scheduled plan.
8. **Recovery tests:** restore an older state version in a test bucket and validate state consistency.

Terraform's test framework can create real infrastructure for apply-mode tests. Use explicit cleanup and cost limits. Never run destructive module integration tests in production accounts.

### 18.2 Acceptance scenarios

- A developer changes a service stack; unrelated stack states remain unlocked.
- A PR plan role cannot create or modify AWS infrastructure.
- Two simultaneous plans against one state are coordinated through locking.
- A production apply cannot run from a fork, arbitrary branch, or unprotected environment.
- An untrusted repository cannot assume Meridian roles through OIDC.
- The CI job fails if the AWS account ID does not match the stack metadata.
- An untagged resource is rejected by policy.
- Public S3 and unencrypted data resources are rejected.
- A state object can be recovered from version history in a test environment.
- A drift event creates an alert/issue but does not auto-apply changes.
- A provider upgrade changes `.terraform.lock.hcl` only through a reviewed PR.
- The production apply uses a reviewed plan and records approval/audit evidence.

## 19. Troubleshooting guide

| Symptom | Likely cause | Safe investigation |
|---|---|---|
| `AccessDenied` reading state | Wrong role, bucket policy, KMS policy, or account | Check `get-caller-identity`, bucket policy, KMS key policy, CloudTrail |
| `Error acquiring the state lock` | Concurrent run or stale lock | Identify active workflow; wait or follow approved stale-lock procedure |
| OIDC `Not authorized to perform sts:AssumeRoleWithWebIdentity` | `aud`/`sub` mismatch, provider missing, wrong environment subject | Inspect workflow context and trust policy; never broaden trust to `*` |
| Wrong AWS account | Incorrect role ARN or account metadata | Fail closed; compare STS account ID to expected account |
| Provider version changes unexpectedly | Missing lock file or unconstrained provider | Restore lock discipline and run controlled upgrade |
| Terragrunt dependency output unavailable | Dependency stack not yet deployed | Deploy in order or use test-only mock outputs |
| Plan shows unexpected destroy | Address/module refactor, changed input, provider behaviour, drift | Stop; inspect plan JSON and state/resource ownership |
| Backend initialization fails | Bucket/key/Region/KMS mismatch or permissions | Validate backend metadata and role permissions |
| State replication lag | Replication or KMS permission issue | Check replication status and CloudTrail; do not assume replica is current |
| `terraform validate` fails | Provider/module init missing or invalid HCL | Run init, inspect exact diagnostic, check version constraints |
| CI plan cannot download module | Private Git authentication or immutable ref error | Verify repository access and module source; do not embed PAT in URL |
| CI apply differs from PR plan | Plan regenerated, state changed, or inputs changed | Re-review the new plan; enforce plan provenance and state lock |

## 20. Common mistakes to avoid

- One monolithic state for the whole organization.
- Using Terraform workspaces as the only isolation boundary for production accounts.
- Committing state, plan files, credentials, or `.terraform/` directories.
- Omitting `.terraform.lock.hcl`.
- Using mutable module branches in production.
- Running `terraform apply` from laptops against production.
- Disabling state locking to avoid contention.
- Treating a plan role as read-only while granting resource mutation.
- Trusting all branches or repositories in GitHub OIDC.
- Using permanent AWS access keys in GitHub secrets.
- Running `terragrunt run --all apply` without understanding dependency and auto-approval semantics.
- Storing secrets in Terraform variables or outputs unnecessarily.
- Enabling Object Lock on active state without validating write/recovery compatibility.
- Treating cross-Region replication as tested DR.
- Automatically applying drift.
- Using `-target` or manual state edits as routine operations.
- Allowing a module to manage resources owned by another state.
- Assuming security scanner success proves the architecture is compliant.

## 21. Architecture decisions and clarifications

| ID | Decision | Rationale / status |
|---|---|---|
| ADR-016 | Separate `infra-modules`, `infra-live`, `infra-bootstrap`, and `infra-policy` repositories | Preserves module release governance, live configuration ownership, and bootstrap trust boundary; aligns with blueprint |
| ADR-017 | Small Terraform states by account/Region/layer/service blast radius | Avoids one global lock and limits accidental impact; approximately 90 stacks is blueprint estimate |
| ADR-018 | S3 remote state per target account with versioning, KMS encryption, restrictive policy, and CRR | Matches blueprint; bucket names, KMS key ARNs, and replication design remain implementation inputs |
| ADR-019 | Use S3-native lockfile (`use_lockfile = true`) for new state | Current Terraform S3 backend supports native locking; DynamoDB locking is deprecated |
| ADR-020 | Separate `tf-plan` and `tf-apply` roles | Enforces read/plan vs mutation boundary |
| ADR-021 | GitHub Actions OIDC; no long-lived AWS keys | Short-lived credentials and constrained trust claims |
| ADR-022 | Production applies only from protected main/environment with human approval | Prevents unreviewed changes and arbitrary branch deployment |
| ADR-023 | Pin toolchain, providers, modules, and GitHub Actions | Reproducibility and controlled supply-chain updates |
| ADR-024 | Plans retain state locking; blueprint `-lock=false` sample is rejected | Locking is required to avoid concurrent state operations |
| ADR-025 | No active-state Object Lock by default | Immutable retention can conflict with routine state writes/recovery; use a separate evidence archive if needed |
| ADR-026 | Drift detection reports and escalates; it does not auto-apply | Out-of-band change requires human diagnosis and reconciliation |

## 22. Assumptions and real-company validation register

Before implementation, validate:

1. Exact Terraform CLI, AWS provider, Terragrunt, and module release versions.
2. Whether all runners use the same supported OS/architecture and provider cache strategy.
3. Final account aliases, account IDs, Regions, and Terraform role ARNs.
4. Whether state buckets are per target account as blueprint indicates, and the exact bootstrap owner.
5. Globally unique bucket names, KMS keys, bucket policies, replication destination, and retention.
6. Whether GitHub OIDC roles are created in every target account or through a controlled central entry role.
7. GitHub organization/repository IDs and current OIDC `sub` claim format.
8. Protected environment names, reviewers, branch restrictions, runner isolation, and action SHA policy.
9. Actual module catalogue, maintainers, semantic versioning and release process.
10. Policy rules, exception process, approved Regions, resource families, and tag taxonomy.
11. Cost approval thresholds; USD 2,000/month is blueprint proposal, not approved Finance policy.
12. Stack ownership and dependency matrix; approximately 90 stacks is a planning estimate.
13. State recovery RTO/RPO, replication lag alerting, and evidence-retention obligations.
14. Whether any existing resources require import and state ownership reconciliation.
15. Security review of CI runner egress, module source retrieval, artifact storage, and state access.

## 23. Implementation sequence (when explicitly authorized)

1. Approve toolchain versions and immutable runner image.
2. Confirm bootstrap account/owner and one-time bootstrap procedure.
3. Create state bucket, KMS key, versioning, public-access blocks, policies, and replication controls.
4. Create GitHub OIDC provider and tightly scoped plan/apply roles.
5. Test role assumption and account-ID guard in a sandbox.
6. Create `infra-modules`, `infra-live`, `infra-bootstrap`, and `infra-policy` repository skeletons.
7. Implement a minimal low-risk module and its tests.
8. Configure Terragrunt root, account, Region, and single sandbox stack.
9. Validate remote state, native lock, state versioning, and recovery.
10. Build PR plan pipeline and prove plan role cannot mutate resources.
11. Add OPA/Checkov/Cost checks and protected apply workflow.
12. Exercise a complete dev stack lifecycle and drift test.
13. Promote the patterns to staging, perf, and production only after architecture/security review.
14. Document rollback/recovery runbooks and hand over to Phase 5 EKS infrastructure.

No step above has been executed in AWS as part of this documentation phase.

## 24. Acceptance criteria

The Phase 4 reference chapter is accepted when it documents:

- Terraform fundamentals, installation/versioning, providers and lock files.
- Meridian repositories, layered stacks, module standards and version promotion.
- S3 remote state, encryption, versioning, native locking, IAM access and recovery.
- Terragrunt root/account/Region/stack configuration and dependencies.
- GitHub OIDC trust and cross-account role model.
- Plan/apply separation, protected production workflow and plan safety.
- Formatting, validation, testing, security, policy, cost and drift controls.
- Console and CLI operations, troubleshooting, DR, cost, exercises, and validation gaps.

**Documentation acceptance:** met for Meridian reference architecture.  
**Deployment acceptance:** not applicable; no AWS resources were deployed.  
**Production adoption:** remains gated by the validation register and implementation approvals.

## 25. Completion checklist

- [x] Standalone Phase 4 chapter created.
- [x] Terraform and provider version-management strategy documented.
- [x] Repository and stack architecture documented.
- [x] Module standards and examples documented.
- [x] S3 remote state and native locking documented.
- [x] Terragrunt architecture and commands documented.
- [x] GitHub OIDC and plan/apply role separation documented.
- [x] CI, policy, security, cost, drift and recovery documented.
- [x] Console and CLI procedures included.
- [x] Blueprint lock-disabling sample corrected for production guidance.
- [x] Implementation assumptions and acceptance criteria documented.
- [x] Master Progress Tracker updated.
- [ ] AWS resources deployed (separate implementation activity; not authorized in this phase).

## 26. Knowledge-check questions

1. Why should a Terraform state represent a bounded blast radius?
2. What is the difference between a provider lock file and a module version pin?
3. Why can a Terraform `sensitive` value still be exposed through state?
4. What does S3-native `use_lockfile` protect against?
5. Why is `-lock=false` unsafe in a shared CI pipeline?
6. Why does remote backend bootstrap require a separate initial process?
7. What permissions should `tf-plan` not have?
8. How does GitHub OIDC avoid long-lived AWS credentials?
9. Why must the OIDC `sub` claim be narrowly constrained?
10. Why is a saved plan sensitive?
11. What is the difference between S3 versioning and cross-Region replication?
12. Why should drift detection alert rather than auto-apply?
13. Why is one state per service/layer safer than one organization-wide state?
14. What is the risk of `terragrunt run --all apply`?
15. Why is active-state Object Lock not automatically a good default?

## 27. Practical exercises

### Exercise A – Local Terraform fundamentals

Create a local-only Terraform configuration using the `random` provider. Run `fmt`, `init`, `validate`, `plan`, and `apply` in a disposable local exercise. Inspect state and destroy only the local test resource. Do not use production AWS credentials.

### Exercise B – Reusable module

Create a small module with typed inputs, validation, locals, outputs, examples, README, and a `terraform test` plan-only assertion. Publish a version tag in a test repository and consume that exact version from a root module.

### Exercise C – S3 backend sandbox

In a dedicated sandbox account, bootstrap an S3 state bucket with versioning, public access blocks, KMS encryption, a restrictive policy, and native locking. Confirm two concurrent operations cannot write the same state simultaneously. Test state-version recovery.

### Exercise D – OIDC permissions boundary

Create a sandbox GitHub OIDC role whose trust is restricted to one test repository and branch/environment. Prove that an untrusted branch/repository cannot assume it. Prove the plan role cannot create a resource.

### Exercise E – Stack isolation

Create two independent sandbox stacks. Run a plan in one and verify the other stack's state is not locked. Add a dependency output and test deployment ordering.

### Exercise F – Policy pipeline

Write a Conftest rule that rejects public S3 and missing mandatory tags. Test both allowed and denied plan JSON fixtures. Add an Infracost comment to a test PR.

## 28. Official references

Technical details were checked against the official documentation available on 2026-12-18. Re-check release-specific details before implementation.

- Terraform S3 backend and native locking: https://developer.hashicorp.com/terraform/language/backend/s3
- Terraform version constraints: https://developer.hashicorp.com/terraform/language/expressions/version-constraints
- Terraform provider requirements: https://developer.hashicorp.com/terraform/language/providers/requirements
- Terraform dependency lock file: https://developer.hashicorp.com/terraform/language/files/dependency-lock
- Terraform plan and saved-plan workflow: https://developer.hashicorp.com/terraform/tutorials/cli/plan
- Terraform test command: https://developer.hashicorp.com/terraform/cli/commands/test
- Terragrunt CLI run command: https://docs.terragrunt.com/reference/cli/commands/run/
- Terragrunt remote state: https://docs.terragrunt.com/features/units/state-backend/
- GitHub Actions OIDC for AWS: https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws
- AWS IAM guidance for GitHub OIDC trust policies: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html
- AWS S3 Object Lock: https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html

---

## Phase 4 final status

**COMPLETED** as a Meridian reference architecture and standalone technical documentation chapter.

No AWS infrastructure was deployed. State-bucket creation, IAM/OIDC setup, runner configuration, repository creation, and all Terraform applies remain separate implementation activities requiring explicit authorization and company-specific validation.

**Next phase:** Phase 5 – Compute Platform (EKS).
