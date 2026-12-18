# Phase 1 – AWS Account Architecture and Governance

**Project:** AWS Corporate Project – Meridian Commerce Platform  
**Phase:** 1 of 18  
**Status:** COMPLETED – reference architecture and implementation blueprint  
**Version:** 1.0  
**Date:** 2026-12-18  
**Depends on:** Phase 0 – Project Planning and Requirements (COMPLETED)  
**Next phase:** Phase 2 – IAM and Security Foundation

> **Scope boundary:** This chapter defines the organization, landing zone, account topology, OU hierarchy, governance policies, centralized account services, identity integration boundary, account vending workflow and validation model. It does not implement the detailed permission model, KMS architecture, workload identity, network CIDRs/VPCs or Terraform remote state; those belong to later phases. No AWS environment has been created by writing this chapter.

## 1. Executive architecture decision

**[CTO decision]** Meridian will use one AWS Organization with all features enabled, governed by AWS Control Tower, and use Account Factory for Terraform (AFT) as the standard GitOps account-vending mechanism. Accounts are the primary workload isolation, blast-radius, billing and policy boundaries. Organizational Units (OUs) group accounts by common governance requirements rather than by reporting line.

The organization will use dedicated accounts for management, security, log archive, backup vault, network hub, shared services, non-production environments, production applications, production payments and analytics/data lake. Each product squad receives a sandbox account under controlled lifecycle and budget policy. A dedicated AFT management account is recommended as an additional governance account.

The Meridian reference regions remain:
- Primary: `us-east-1`
- Disaster recovery: `us-west-2`

Control Tower home Region and enabled governed Regions must be chosen deliberately. For this reference design, use `us-east-1` as the Control Tower home Region, with `us-west-2` governed for the DR design, subject to Control Tower Region availability and current feature support.

**Key design principles**
1. Keep the Organizations management account free of application workloads.
2. Centralize security findings, audit logs and backup administration in dedicated accounts.
3. Separate production from non-production at the account boundary.
4. Isolate payment workloads in a dedicated account and dedicated EKS cluster as specified by the blueprint.
5. Use AFT pull requests for repeatable account creation and customization.
6. Apply preventive controls with SCPs and Control Tower controls; use detective controls for visibility and evidence.
7. Delegate service administration to member accounts where supported; avoid routine work in the management account.
8. Use IAM Identity Center for workforce access; detailed permission sets and role design are Phase 2.
9. Do not use long-lived IAM user access keys for human or automation access.
10. Treat account creation, OU movement, policy attachment and account closure as controlled changes with review and audit evidence.

## 2. Objectives and outcomes

By the end of this phase, the engineer should be able to:
- Explain AWS Organizations, accounts, OUs, SCPs and the Control Tower landing zone.
- Describe the Meridian account topology and the purpose of each account.
- Explain the management account's special security status.
- Explain how Control Tower and AFT work together.
- Design a repeatable account request and customization workflow.
- Define organization-wide mandatory baselines and OU-specific controls.
- Identify where security, logging, backup and network responsibilities live.
- Validate organization structure and account governance with console and CLI.
- Recognize the boundary between organization governance (Phase 1) and detailed identity/security implementation (Phase 2).

**Expected deliverables**
- Organization and OU hierarchy.
- Account inventory and purpose.
- Governance control matrix.
- Account naming, email and tagging conventions.
- Account vending workflow and repository structure.
- Sample SCP and account-request examples.
- Console/CLI verification runbook.
- Risks, decisions, acceptance criteria and exercises.

## 3. Prerequisites and inputs from Phase 0

Phase 0 established:
- Meridian is a North American commerce marketplace.
- Reference architecture uses roughly 14 product squads, 45 microservices and dedicated payments isolation.
- Primary/DR Regions are `us-east-1` and `us-west-2`.
- EKS, Terraform/Terragrunt, GitHub Actions, Argo CD and centralized observability are reference choices.
- The USD 450,000/month cloud estimate is a planning assumption, not an approved budget.
- The platform uses no long-lived credentials for CI or workloads.
- PCI DSS 4.0, SOC 2 Type II and CCPA/CPRA are target/compliance assumptions, not certifications.

Before a real organization is created, the company must have:
- An approved legal entity and billing owner.
- A controlled email/alias strategy for AWS account root identities and recovery.
- A domain and workforce identity source.
- Named cloud platform, security, finance and audit owners.
- A decision on AWS payer/contracting structure and support plan.
- Approved Region/data-residency requirements.
- A secure password manager and recovery process for the management account root user.
- A change-management repository and protected branch/review process.

Do not put actual account IDs, email addresses, credentials or secrets in public documentation. Use controlled aliases and placeholders in examples.

## 4. Core concepts

### 4.1 AWS account

An AWS account is a resource, security, billing and governance boundary. It has its own:
- IAM namespace and account-level service configuration.
- Resource quotas and service settings.
- Billing attribution (with consolidated billing through Organizations).
- Root user identity and recovery channel.
- CloudTrail/Config/GuardDuty integration context.
- Resource policies and network resources.

Accounts are stronger isolation boundaries than tags, VPCs or Kubernetes namespaces. They are not an absolute barrier against every possible cross-account trust or organization-level administrative action; permissions, resource policies, network paths and organization governance must still be designed correctly.

### 4.2 AWS Organizations

AWS Organizations centrally manages multiple AWS accounts. With all features enabled, the organization can use organization policies such as SCPs and integrate supported AWS services for centralized administration.

Important concepts:
- **Management account:** owns the organization and consolidated billing relationship; has special authority.
- **Member account:** an account governed by the organization.
- **Root:** top-level container for the organization; not the same as an account's root user.
- **OU:** logical grouping of accounts that share governance controls.
- **SCP:** maximum-permission boundary for principals in member accounts. It does not grant permissions and does not affect principals in the management account.
- **Delegated administrator:** a member account authorized to administer a supported integrated service.

### 4.3 AWS Control Tower

Control Tower establishes and governs a multi-account landing zone using AWS Organizations and integrated AWS services. It provides:
- Landing zone setup and ongoing governance.
- Foundational shared accounts (such as log archive and audit/security).
- Account Factory for provisioning member accounts.
- Mandatory and optional controls (preventive, detective and proactive, depending on control availability).
- Dashboard visibility into governed accounts and control compliance.
- Integration with IAM Identity Center, AWS CloudTrail and AWS Config.

Control Tower is not a replacement for all security engineering. It establishes governance foundations; service-specific identity, network, data, workload and runtime controls remain necessary.

### 4.4 Account Factory and AFT

- **Control Tower Account Factory** provisions governed accounts through the Control Tower workflow.
- **Account Factory for Terraform (AFT)** adds a Terraform/GitOps workflow for account requests and account customizations.
- An account request is code-reviewed and committed to the account-request repository.
- AFT runs its provisioning workflow, then account provisioning customizations.
- Account customizations install the standard baseline and workload-specific settings.

AFT is not the same as the Terraform modules that create VPCs, EKS clusters or application infrastructure. It provisions/customizes accounts; workload infrastructure is managed by the later Terraform platform.

**Current AWS documentation note:** AFT requires an existing Control Tower landing zone and a dedicated AFT management account. AWS recommends a separate OU for the AFT management account. AFT documentation also identifies supported Terraform distributions/versions and VCS choices; verify the current compatibility matrix and release notes before deployment.

## 5. Meridian organization topology

### 5.1 OU hierarchy

```text
AWS Organization (Meridian)
|
+-- Root
|   |
|   +-- Security
|   |   +-- security-audit
|   |   +-- log-archive
|   |   +-- backup-vault
|   |
|   +-- Infrastructure
|   |   +-- network-hub
|   |   +-- shared-services
|   |   +-- aft-management
|   |
|   +-- Workloads-NonProd
|   |   +-- dev
|   |   +-- staging
|   |   +-- perf
|   |
|   +-- Workloads-Prod
|   |   +-- prod-apps
|   |   +-- prod-payments
|   |
|   +-- Data
|   |   +-- data-lake
|   |
|   +-- Sandbox
|   |   +-- sandbox-<squad-01> ... sandbox-<squad-14>
|   |
|   +-- Suspended
|       +-- retired accounts (no active workloads)
|
+-- Management account (meridian-management)
    (organization root; no application workloads)
```

The management account is shown beside the OU tree for conceptual clarity: it is the organization owner and is not a normal workload member account inside an OU.

**OU rationale**
- `Security`: accounts that centralize audit, security monitoring and protected backup administration.
- `Infrastructure`: network, platform tooling and account automation services.
- `Workloads-NonProd`: development, staging and performance testing with shared non-production guardrails.
- `Workloads-Prod`: production workloads subject to stronger change, network and data controls.
- `Data`: analytics and data lake workloads separated from production transaction databases.
- `Sandbox`: short-lived or team-specific experiments with strict quotas, budget alerts and lifecycle automation.
- `Suspended`: parking area for accounts pending retirement; apply deny-by-default restrictions and preserve evidence before closure.

OUs should represent common control requirements, not team reporting structure. A squad may own services in multiple accounts without requiring a separate OU for every squad.

### 5.2 Account inventory

| OU / placement | Account name | Purpose | Workload policy |
|---|---|---|---|
| Organization | `meridian-management` | Organizations, consolidated billing, Control Tower orchestration and SCP administration | No workloads; highly restricted access |
| Security | `security-audit` | Delegated security administration, GuardDuty/Security Hub/Inspector aggregation and audit access | Security tooling only |
| Security | `log-archive` | Organization CloudTrail, AWS Config delivery where designed, VPC Flow Logs and access logs | Central immutable log storage |
| Security | `backup-vault` | Isolated cross-account/cross-Region AWS Backup vault copies | Backup administration and recovery only |
| Infrastructure | `network-hub` | Transit Gateway, centralized egress, Network Firewall, Route 53 Resolver and shared DNS | Network services only |
| Infrastructure | `shared-services` | ECR, GitHub runners, Argo CD hub, Grafana, Atlantis and shared platform tooling | Shared platform services |
| Infrastructure | `aft-management` | AFT pipeline and account-vending orchestration | Account automation only |
| Workloads-NonProd | `dev` | Developer integration and feature validation | Disposable; scheduled cost controls |
| Workloads-NonProd | `staging` | Production-shaped deployment rehearsal | Controlled test data; production-like config |
| Workloads-NonProd | `perf` | Load, stress and chaos testing | On-demand capacity; protected test windows |
| Workloads-Prod | `prod-apps` | Non-payment EKS workloads, ALB, Aurora, Valkey, OpenSearch and MSK | Production change controls |
| Workloads-Prod | `prod-payments` | Payment, wallet and refund services; dedicated EKS cluster and data boundary | Strictly isolated; PCI scope to be assessed |
| Data | `data-lake` | S3 lake, Glue, Athena and Redshift Serverless | Analytics must not directly access production databases |
| Sandbox | `sandbox-<squad>` | One isolated account per squad | USD 300/month planning cap; auto-close/cleanup when idle |
| Suspended | `retired-*` | Retired or quarantined accounts | Deny new resource creation; retain evidence |

### 5.3 Account-count ambiguity and resolution

The blueprint states “about 14 accounts” while its account table lists the foundational accounts plus one sandbox per 14 squads. These statements cannot both describe the full steady-state account inventory if each listed account is separate.

**[CTO decision]** Interpret “about 14” as the initial/core landing-zone footprint, not the final count including every squad sandbox. The table above contains:
- 12 foundational/operational accounts before AFT (management, 3 security, 2 infrastructure, 3 non-prod, 2 production, 1 data = 12; note the management account is included in this total).
- 1 dedicated AFT management account (recommended AWS operational separation).
- Up to 14 squad sandbox accounts.
- A suspended OU whose retired-account count is variable.

Thus the mature reference organization can reach approximately 27 active accounts (13 core plus 14 sandboxes), before retired accounts. If sandbox accounts are not all provisioned initially, the initial count is lower. This is a deliberate clarification, not a claim that the PDF explicitly says 27.

Do not collapse security, log archive, payments or production/non-production boundaries merely to force the account count to 14.

### 5.4 Why payments has its own account and cluster

The blueprint separates `prod-payments` from `prod-apps` and gives it a dedicated EKS cluster and data boundary. The reasons are:
- Reduce the number of systems and operators inside the payment security boundary.
- Apply different network egress and monitoring controls.
- Limit blast radius from non-payment workloads.
- Make cross-account access explicit and auditable.
- Support a more focused PCI assessment.

A separate account does not automatically make the payment environment PCI compliant or guarantee a particular SAQ category. Actual scope depends on payment-page implementation, processor integration, data flows, segmentation evidence and assessor/acquirer interpretation. No PAN or sensitive authentication data should be stored in Meridian systems by design.

## 6. Landing zone architecture

### 6.1 Bootstrap sequence

```text
Organization owner / approved cloud administrators
             |
             v
AWS Organizations (all features enabled)
             |
             v
AWS Control Tower landing zone
  |          |             |
  v          v             v
IAM Identity  Log archive   Audit/security
Center        account       account
  |
  v
Foundational OUs and mandatory controls
  |
  v
Dedicated AFT management account
  |
  v
AFT pipeline + account request repository
  |
  +----> Account provisioning
  |
  +----> Account customizations
              |
              +--> organization CloudTrail / Config
              +--> security service enrollment
              +--> baseline roles and access integration
              +--> approved tags and budgets
              +--> account-specific configuration
              +--> baseline validation
```

### 6.2 Management account safeguards

The management account is the most sensitive account in the organization.

**Mandatory operating rules**
- Do not deploy application or shared runtime workloads here.
- Do not use it for day-to-day engineering.
- Restrict console access to a very small number of organization administrators.
- Protect root credentials, MFA and recovery channels; do not use root for routine work.
- Use a monitored, documented break-glass process.
- Review management-account access monthly or quarterly.
- Do not create general-purpose access keys for the root user.
- Delegate supported security/service administration to member accounts.
- Protect the account from accidental member-account closure or departure using organization-level controls where applicable.
- Alert on root-user use, policy changes, account creation/deletion, delegated-admin changes and landing-zone modifications.

AWS Organizations SCPs do not constrain the management account. Therefore, management-account protection depends on restricted identity access, strong authentication, monitoring, change approval and operational controls.

### 6.3 Control Tower home Region and governed Regions

For Meridian:
- Home Region: `us-east-1`.
- Additional governed Region: `us-west-2`.
- Enable only Regions required by the platform and approved by legal/data governance.
- Establish a Region allow-list through preventive controls after reviewing global services, AWS service endpoints, support needs and Control Tower requirements.
- Confirm Control Tower support and Region availability at deployment time.

Do not blindly deny all other Regions without testing global services and organization operations. Region restriction policies must include documented exceptions for global services and approved control-plane operations.

## 7. Governance control model

### 7.1 Control categories

| Control type | Purpose | Example |
|---|---|---|
| Preventive | Stop a prohibited action before it succeeds | SCP denies disabling critical security services or leaving the organization |
| Detective | Detect noncompliant state or activity | AWS Config rules, Security Hub findings, CloudTrail alerts |
| Proactive | Validate a resource request before provisioning | CloudFormation Hooks/control checks where supported |
| Operational | Ensure accountable human process | Change approval, quarterly access review, break-glass review |

Control Tower controls have specific supported resources, Regions, OU applicability and implementation details. Select controls from the current Control Tower control catalog; do not assume every control is available for every OU or Region.

### 7.2 SCP design principles

An SCP:
- Defines the maximum permissions available to IAM principals in member accounts.
- Does not grant permissions.
- Does not affect the management account.
- Does not replace IAM identity policies, resource policies, permission boundaries or session policies.
- Can be attached to the organization root, OUs or individual accounts.
- Is inherited through the OU hierarchy.
- Must be tested carefully because a deny can block recovery and platform operations.

**Policy strategy**
1. Start with AWS Control Tower mandatory controls and AWS-managed recommended controls.
2. Add a small number of organization-wide SCPs for critical invariants.
3. Add OU-specific policies for production, sandbox and suspended accounts.
4. Test in a non-production OU before production rollout.
5. Maintain policy source in version control with peer review and automated validation.
6. Keep an approved exception process with owner, justification, expiry and compensating controls.
7. Never attach an untested deny policy to the organization root.

### 7.3 Example SCP: prevent member accounts leaving or closing

This illustrative policy prevents member accounts from leaving the organization or closing themselves. It must be reviewed against AWS's current default controls and existing Control Tower governance before attachment.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyLeavingOrganization",
      "Effect": "Deny",
      "Action": [
        "organizations:LeaveOrganization"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DenyClosingAccount",
      "Effect": "Deny",
      "Action": [
        "account:CloseAccount"
      ],
      "Resource": "*"
    }
  ]
}
```

This is not a complete SCP baseline. It does not secure the management account, and it does not replace Control Tower controls, IAM or monitoring. AWS documentation notes that organizations created through the console after July 10, 2026 automatically receive an SCP for these actions; verify whether it exists before adding a duplicate.

### 7.4 Proposed OU control matrix

| Control | Root | Security | Infrastructure | NonProd | Prod | Data | Sandbox | Suspended |
|---|---|---|---|---|---|---|---|---|
| Central CloudTrail/logging | Enforce | Enforce | Enforce | Enforce | Enforce | Enforce | Enforce | Retain |
| Config recording/compliance | Enforce | Enforce | Enforce | Enforce | Enforce | Enforce | Enforce | Retain |
| GuardDuty/Security Hub enrollment | Enforce | Admin | Enforce | Enforce | Enforce | Enforce | Enforce | Retain |
| Deny leave/close organization | Enforce | Inherit | Inherit | Inherit | Inherit | Inherit | Inherit | Inherit |
| Restrict unapproved Regions | Baseline | Baseline | Baseline | Enforce | Strict | Strict | Enforce | Strict |
| Restrict public exposure | Baseline | Strict | Strict | Enforce | Strict | Strict | Enforce | Strict |
| Mandatory cost tags/budgets | Baseline | Apply | Apply | Apply | Apply | Apply | Strict | N/A |
| Deny workload creation | No | No | Account-specific | No | No | No | No | Enforce |
| Payment-specific network controls | No | No | Operate hub | No | `prod-payments` | No | No | N/A |

“Enforce” means the control is required by policy; the actual Control Tower control identifier and implementation must be selected from the live catalog. The matrix is a design target, not a claim that every control is already enabled.

## 8. Account baseline

Every member account should receive a consistent baseline through Control Tower and AFT customizations.

### 8.1 Minimum account baseline

| Area | Baseline requirement |
|---|---|
| Organization governance | Account belongs to approved OU; Control Tower baseline enabled |
| Audit | Organization CloudTrail coverage and centralized delivery to log archive |
| Configuration | AWS Config recording and central aggregation as designed |
| Security | GuardDuty and Security Hub delegated administration/enrollment; Inspector where applicable |
| Access | IAM Identity Center federation and approved permission sets (detailed in Phase 2) |
| Root user | Protected email, MFA, recovery and root-use alerting |
| Regions | Approved Region configuration and Region restrictions |
| Network | No default assumption of trusted connectivity; network architecture follows Phase 3 |
| Encryption | Approved encryption defaults and key ownership (detailed in Phase 2/6) |
| Backup | Account/workload mapped to central backup policies and isolated copy where required |
| Cost | Account tags, budgets, cost allocation and owner metadata |
| Operations | Contact details, escalation owner, runbook and account inventory entry |
| Compliance | Required controls enabled; exceptions tracked with expiry |

### 8.2 Standard tags

Use lowercase keys consistently. Tags are metadata and cost-allocation aids, not security boundaries.

| Key | Example | Required |
|---|---|---|
| `environment` | `prod`, `staging`, `dev`, `sandbox` | Yes |
| `owner` | `platform`, `payments`, `catalogue` | Yes |
| `cost-center` | `cc-1001` | Yes |
| `data-class` | `internal`, `confidential`, `restricted` | Yes |
| `application` | `meridian-commerce` | Workload accounts |
| `managed-by` | `terraform`, `aft`, `control-tower` | Yes |
| `repository` | `platform-live` | Where applicable |
| `criticality` | `tier-0` through `tier-3` | Workload resources |
| `lifecycle` | `permanent`, `ephemeral` | Sandbox/temporary |
| `created-by` | `account-factory` | Account resources |

Account tags do not automatically propagate to every resource. Enforce resource tagging in Terraform modules, policy checks and service-specific controls.

## 9. Account vending with AFT

### 9.1 Workflow

```text
Engineer / platform operator
       |
       v
Create account-request Terraform file
       |
       v
Pull request + CODEOWNERS review
       |
       +--> policy checks / format / validation
       |
       v
Merge to protected main branch
       |
       v
AFT account provisioning pipeline
       |
       v
Control Tower Account Factory
       |
       v
Account created in target OU
       |
       v
AFT account customizations
       |
       +--> baseline configuration
       +--> account-specific customizations
       +--> tags, budgets, security enrollment
       |
       v
Automated validation and inventory update
       |
       v
Account handed to owning team
```

No account should be created through an undocumented manual process once AFT is operational, except for approved break-glass or bootstrap operations. All manual exceptions must be reconciled back into code.

### 9.2 Repository structure

```text
aws-organization/
├── README.md
├── docs/
│   ├── account-model.md
│   ├── ou-policy-matrix.md
│   └── account-lifecycle.md
├── organization/
│   ├── control-tower/
│   ├── policies/
│   │   ├── scp/
│   │   └── tag-policies/
│   └── delegated-admins/
├── aft/
│   ├── account-request/
│   │   ├── dev.tf
│   │   ├── staging.tf
│   │   ├── prod-apps.tf
│   │   ├── prod-payments.tf
│   │   └── sandbox-squad-example.tf
│   └── account-customizations/
│       ├── global/
│       ├── security/
│       ├── nonprod/
│       ├── prod/
│       └── sandbox/
├── tests/
│   ├── policy/
│   └── account-inventory/
└── CODEOWNERS
```

This is a recommended source-control layout. The exact AFT repository names, workflow implementation and supported input variables must match the current AFT release and module interface.

### 9.3 Example AFT account request

The following is a representative shape based on the blueprint's AFT pattern. Confirm module source, variable names, provider configuration and current AFT version before use.

```hcl
module "prod_apps_account" {
  source = "./modules/aft-account-request"

  control_tower_parameters = {
    AccountEmail              = "aws-prod-apps@example.com"
    AccountName               = "meridian-prod-apps"
    ManagedOrganizationalUnit = "Workloads-Prod"
    SSOUserEmail              = "aws-platform-admin@example.com"
    SSOUserFirstName          = "Platform"
    SSOUserLastName           = "Team"
  }

  account_tags = {
    environment = "prod"
    owner       = "platform"
    cost-center = "cc-1001"
    data-class  = "confidential"
    managed-by  = "aft"
  }

  account_customizations_name = "prod"
}
```

**What it does**
- Declares a requested member account and target OU.
- Provides the account's root email alias and account metadata.
- Selects the customization set to apply after account provisioning.
- Makes account creation reviewable and reproducible as code.

**Important:** Do not copy the example email addresses into a real deployment. Use unique, monitored aliases controlled by the company. The example module path is illustrative and is not a guarantee of the current AFT repository API.

### 9.4 Account request review gates

Before merge:
- Account name follows the approved naming standard.
- Email alias is unique, controlled and recoverable.
- Business owner and technical owner are recorded.
- Target OU is approved.
- Environment and data classification are correct.
- Regions and compliance requirements are documented.
- Cost center and budget owner are assigned.
- Required account customizations are selected.
- No production dependency is introduced into a sandbox or dev account.
- Security/platform reviewers approve the request.

After provisioning:
- Account appears in Organizations and Control Tower.
- OU and baseline status are correct.
- Organization CloudTrail events are delivered centrally.
- Config/security services are enrolled.
- IAM Identity Center access is available as designed.
- Tags, budgets and account contacts are verified.
- Account owner accepts handover.
- Inventory and CMDB/service catalogue are updated.

## 10. IAM Identity Center integration boundary

IAM Identity Center provides centralized workforce access to AWS accounts and supported applications. For Meridian:
- Use an organization instance integrated with AWS Organizations.
- Connect to the approved corporate identity source when selected.
- Assign access through groups and permission sets, not individual one-off account users.
- Use least privilege and separate administrator, operator, developer, read-only and auditor duties.
- Prefer delegated administration from an approved member account where supported.
- Keep management-account assignments exceptionally small.

**Phase boundary:** This chapter defines the organization-wide identity integration pattern. Detailed permission-set design, role policies, emergency access, cross-account trust, workload identity and access review procedures are Phase 2 deliverables.

## 11. Console implementation runbook

The exact console labels can evolve; use the current AWS console navigation and confirm the active home Region.

### 11.1 Create or inspect the Organization

1. Sign in to the intended management account using the approved administrator identity.
2. Open **AWS Organizations**.
3. Create an organization and select **Enable all features** if this is a new organization.
4. Confirm the account is displayed as the management account.
5. Review the organization root and available policy types.
6. Record the organization ID in the restricted infrastructure inventory, not in public documentation.

Do not create a second organization to work around an existing production organization without an explicit architecture and billing decision.

### 11.2 Set up Control Tower

1. Open **AWS Control Tower** in the selected home Region.
2. Review prerequisites, Region support, service-linked roles and required permissions.
3. Configure the landing zone home Region and governed Regions.
4. Configure the log archive and audit/security account email aliases.
5. Select the approved OU structure.
6. Review mandatory controls and the landing-zone configuration before launch.
7. Launch the landing zone and wait for completion.
8. Confirm the Control Tower dashboard shows the expected accounts and controls.
9. Record any drift or failed controls; do not proceed with account vending until the landing zone is healthy.

### 11.3 Create OUs

1. Open **AWS Organizations → Organize accounts**.
2. Select the organization root and create the approved OUs.
3. Use the names in Section 5.1.
4. Move accounts only through a controlled change.
5. Review inherited SCPs and Control Tower controls after every OU move.

### 11.4 Configure IAM Identity Center

1. Open **IAM Identity Center** from the organization management context.
2. Enable the organization instance if not already configured by Control Tower.
3. Select the approved identity source.
4. Create groups aligned to job functions.
5. Create permission sets only after Phase 2's access model is approved.
6. Assign groups to accounts and validate the access portal.
7. Enable audit and access review processes.

### 11.5 Configure AFT

1. Confirm the Control Tower landing zone is healthy.
2. Create a dedicated AFT OU (recommended) and AFT management account.
3. Confirm the VCS provider and protected repository model.
4. Deploy the AFT module using the current official instructions and supported Terraform version.
5. Configure account-request and account-customization repositories.
6. Create a test account request in a non-production OU.
7. Confirm provisioning, customizations, logs and account handover.
8. Only then permit production account requests.

## 12. AWS CLI inspection and validation

Use a recent AWS CLI v2 installation and an approved federated profile. These are inspection commands; do not run organization-mutating commands without an approved change.

### 12.1 Verify caller identity and organization

```bash
aws sts get-caller-identity

aws organizations describe-organization

aws organizations list-roots

aws organizations list-accounts \
  --query 'Accounts[].{Name:Name,Id:Id,Email:Email,Status:Status}' \
  --output table
```

- `get-caller-identity` confirms which account and principal the CLI is using.
- `describe-organization` confirms the organization and feature set.
- `list-roots` shows the organization root.
- `list-accounts` inventories accounts visible to the management account.

### 12.2 Inspect OUs and policies

```bash
ROOT_ID=$(aws organizations list-roots \
  --query 'Roots[0].Id' --output text)

aws organizations list-organizational-units-for-parent \
  --parent-id "$ROOT_ID" \
  --output table

aws organizations list-policies \
  --filter SERVICE_CONTROL_POLICY \
  --output table
```

For each OU, inspect attached policies:

```bash
aws organizations list-policies-for-target \
  --target-id ou-example-xxxxxxxx \
  --filter SERVICE_CONTROL_POLICY \
  --output table
```

Replace the placeholder OU ID with a real value obtained from the organization. Do not commit account IDs or OU IDs to a public example repository.

### 12.3 Inspect Control Tower governance

Use the Control Tower console dashboard as the primary human-readable status view. Where supported in the target Region and CLI version, use the AWS Control Tower APIs/CLI to inspect landing-zone and enabled-baseline/control status. Check the current CLI reference because Control Tower APIs and baseline models evolve.

### 12.4 Verify account vending outcome

After an AFT request completes:
- Confirm the new account appears in `list-accounts`.
- Confirm the account is in the expected OU.
- Confirm the account is enrolled/governed in Control Tower.
- Confirm the expected AFT pipeline execution completed.
- Verify baseline evidence in CloudTrail, Config and security service consoles.
- Verify the account owner can access only the approved accounts and permission sets.

## 13. Networking, connectivity and account boundaries

The detailed VPC design belongs to Phase 3, but account governance must establish the connectivity principles now.

- `network-hub` owns centralized Transit Gateway, Network Firewall and shared DNS infrastructure.
- `shared-services` hosts approved shared platform services, including CI runners and Argo CD hub components described by the blueprint.
- Production and non-production must not have implicit trust merely because they share an organization.
- `prod-apps` to `prod-payments` connectivity is explicitly allowed only for named service paths and required ports.
- Payment egress follows the blueprint's centralized inspection and domain allow-list model.
- Organization-wide logs and flow logs are sent to the central logging destination.
- Data lake workloads do not receive direct production database access; use controlled export/replication paths.
- Cross-account roles and resource policies must be explicit, least privilege and logged.

An AWS Organization is not a network. VPC connectivity, routing, DNS, firewall policy and private endpoints are separate controls.

## 14. High availability, disaster recovery and resilience

Account governance must not create a single point of operational failure:
- Keep log archive and backup administration separate from production workload administrators.
- Protect backup vault access and cross-account copy destinations.
- Ensure security administrators can investigate incidents without requiring production workload credentials.
- Document recovery of the management and AFT operating processes.
- Preserve access to audit evidence if a workload account is compromised or suspended.
- Test account-level recovery and restore processes in later phases.

The primary/DR Region pair remains `us-east-1` / `us-west-2`. Phase 12 will design and test the actual multi-Region replication, failover and RPO/RTO implementation.

## 15. Monitoring, audit and evidence

Central evidence sources:
- AWS CloudTrail organization trail and log archive.
- AWS Config recording/aggregation and compliance history.
- GuardDuty delegated administrator and member account findings.
- Security Hub delegated administrator and cross-account findings.
- Inspector findings where enabled.
- Control Tower dashboard and control status.
- AFT pipeline execution history and Git pull request approvals.
- AWS Budgets and cost allocation reports.
- Organization changes and CloudTrail alerts.

Alert on:
- New account or OU creation and account movement.
- SCP or Control Tower control changes.
- Management-account root use or privileged sign-in.
- Delegated administrator changes.
- CloudTrail/Config delivery failure or logging configuration changes.
- Security service disablement or coverage gaps.
- AFT pipeline failures or unreviewed account requests.
- Budget threshold breach and unexpected account spend.

The detailed log analytics and alerting stack is addressed in Phase 11.

## 16. Cost considerations

The account layer adds some fixed and variable cost:
- Control Tower itself has no separate landing-zone fee, but underlying AWS services and resources it configures can incur charges.
- CloudTrail data events, Config items/rules, GuardDuty, Security Hub, Inspector, Network Firewall, Transit Gateway, NAT, backup storage and log retention can be material costs.
- Each account adds operational overhead and can increase security-service and observability charges.
- Sandbox accounts must have a budget, automated cleanup and owner metadata.
- AFT pipeline infrastructure and shared services incur compute/storage/logging costs.
- Do not reduce account isolation solely to reduce account count; quantify the control and operational impact.

The Phase 0 USD 450,000/month estimate remains a planning envelope. Phase 13 will perform detailed FinOps optimization.

## 17. Security and governance pitfalls

1. Running production workloads in the management account.
2. Treating SCPs as permission grants rather than maximum-permission guardrails.
3. Assuming SCPs protect the management account.
4. Applying a broad deny policy to the root without testing.
5. Creating overlapping or confusing OUs based on team names.
6. Allowing production workloads to depend on dev or sandbox accounts.
7. Giving developers organization-wide administration to simplify access.
8. Storing audit logs in the same account that generates them without isolation.
9. Allowing production administrators to delete backup copies.
10. Treating account separation as proof of PCI compliance.
11. Creating accounts manually and failing to reconcile them into AFT.
12. Using account tags as the only cost or security enforcement mechanism.
13. Ignoring root-user email and account recovery ownership.
14. Forgetting that AFT itself needs a dedicated, secured operating account.
15. Provisioning sandbox accounts without budget and closure automation.
16. Moving accounts between OUs without reviewing inherited controls.
17. Enabling Region restrictions without accounting for global services and required AWS operations.
18. Assuming every Control Tower control applies to every OU and Region.

## 18. Troubleshooting guide

| Symptom | Likely cause | Investigation / response |
|---|---|---|
| Control Tower landing zone launch fails | Unsupported Region, missing prerequisites, existing Organizations drift or permissions issue | Review Control Tower setup errors and prerequisites; remediate before retry |
| Account does not appear as governed | Account not enrolled or target OU baseline not enabled | Inspect Control Tower account status and OU baseline; use supported enrollment/reset workflow |
| AFT request does not provision | Invalid request input, repository trigger failure, missing permissions or target OU not governed | Inspect AFT pipeline logs, request file and Control Tower account workflow |
| AFT customization fails | Invalid customization name, Terraform error or service/API prerequisite missing | Inspect customization pipeline output; fix code and rerun through reviewed change |
| Developer cannot access account | Group assignment, permission set provisioning or identity source issue | Inspect IAM Identity Center group/account assignment and permission set status |
| SCP blocks a legitimate operation | Inherited deny or missing exception | Identify policy path from root to account; test minimal scoped exception with approval |
| Account moved to OU becomes noncompliant | New OU has different controls or baseline configuration | Review inherited controls and account baseline status; remediate before workloads resume |
| CloudTrail logs missing centrally | Trail/organization integration, bucket policy, KMS or delivery issue | Inspect trail status, S3 bucket policy, KMS permissions and delivery errors |
| Unexpected account spend | Sandbox not shut down, orphaned resources, logs/NAT/network usage | Use Cost Explorer/CUR by linked account and service; remediate and adjust lifecycle automation |
| Management account access lost | Identity source, MFA or recovery channel failure | Invoke documented break-glass and AWS account recovery procedure; test recovery before production |

## 19. Change management and account lifecycle

### 19.1 Account lifecycle states

```text
REQUESTED
   |
   v
REVIEWED
   |
   v
PROVISIONING
   |
   v
GOVERNED
   |
   v
ACTIVE
   |
   +----> QUARANTINED (security/operational event)
   |
   v
DECOMMISSIONING
   |
   v
SUSPENDED OU
   |
   v
CLOSED (after evidence, retention and billing checks)
```

### 19.2 Account closure checklist

Before account closure:
- Obtain business owner and security approval.
- Identify data, backups, snapshots, logs, keys, DNS records and external integrations.
- Export or retain evidence according to the approved retention schedule.
- Revoke federation assignments and cross-account trust.
- Remove account from production routing and service dependencies.
- Confirm billing, marketplace subscriptions and support implications.
- Confirm legal hold and data deletion obligations.
- Move to the suspended/quarantine process if required.
- Close only through the approved organization process.
- Update AFT inventory, CMDB, cost allocation and account registry.

Do not use account closure as a substitute for secure data deletion or legal retention review.

## 20. Implementation sequencing and dependencies

| Order | Activity | Owner | Exit evidence |
|---:|---|---|---|
| 1 | Confirm management account owner, root recovery and billing | Cloud leadership / Finance | Approved ownership and recovery record |
| 2 | Confirm home/governed Regions and data residency | Architecture / Legal / Security | Approved Region decision |
| 3 | Establish Organizations with all features | Cloud platform | Organization inventory |
| 4 | Deploy Control Tower landing zone | Platform / Security | Healthy landing-zone dashboard |
| 5 | Create foundational OUs and controls | Platform / Security | OU/control matrix verified |
| 6 | Configure security, log archive and backup accounts | Security / Platform | Central log and security service evidence |
| 7 | Configure IAM Identity Center integration | Identity / Platform | Workforce access test |
| 8 | Provision dedicated AFT management account and AFT | Platform | AFT pipeline operational |
| 9 | Create initial accounts through AFT | Platform / account owners | Accounts governed and customized |
| 10 | Validate guardrails and account lifecycle | Security / Platform | Test results and approved exceptions |
| 11 | Handover account inventory and operating procedures | Platform | Signed operational handover |

Phase 3 network implementation depends on the account topology and network-hub account. Phase 4 Terraform Foundation depends on the organization and AFT boundary being understood. Detailed access policy implementation is Phase 2.

## 21. Decisions, assumptions and open validation items

### 21.1 Decisions

| ID | Decision | Status |
|---|---|---|
| ADR-007 | One AWS Organization with all features enabled | Accepted for Meridian reference |
| ADR-008 | AWS Control Tower is the landing-zone governance layer | Accepted |
| ADR-009 | AFT is the standard GitOps account-vending workflow | Accepted; verify current release compatibility before deployment |
| ADR-010 | Dedicated security, log archive, backup vault and network hub accounts | Accepted |
| ADR-011 | Separate prod-apps and prod-payments accounts; payments also has a dedicated EKS cluster | Accepted |
| ADR-012 | Separate dev, staging and perf accounts under Workloads-NonProd | Accepted |
| ADR-013 | Squad sandboxes are separate accounts with a USD 300/month planning cap and lifecycle automation | Accepted as reference policy |
| ADR-014 | Dedicated AFT management account in its own infrastructure OU | CTO recommendation; accepted for this chapter |
| ADR-015 | Interpret “about 14 accounts” as initial/core footprint, excluding the full set of squad sandboxes | Accepted clarification; validate final account count against actual organization needs |

### 21.2 Assumptions requiring validation

- Actual company identity provider and workforce directory.
- Legal entity, billing owner, root email aliases and recovery process.
- Control Tower home Region and all governed Regions.
- Availability of required Control Tower controls in selected Regions.
- AWS support plan and account quotas.
- Account count and whether all 14 squad sandboxes are needed.
- Whether AFT is the best fit for the adopter's Terraform/VCS operating model.
- Required security delegated administrator accounts and services.
- Backup vault architecture and cross-Region/cross-account copy policy.
- Actual PCI scope and payment processor integration.
- Region/data residency and cross-border transfer requirements.
- Budget for shared security/network/backup services.
- Named owners for management, security, audit, network and account automation.

## 22. Phase 1 acceptance criteria

| Acceptance criterion | Result | Evidence |
|---|---|---|
| AWS Organizations structure and concepts explained | PASS | Sections 4–5 |
| Meridian OU hierarchy defined | PASS | Section 5.1 |
| Account inventory and purpose documented | PASS | Section 5.2 |
| Account-count inconsistency identified and resolved transparently | PASS | Section 5.3 |
| Management account protection documented | PASS | Section 6.2 |
| Control Tower landing zone architecture documented | PASS | Sections 4.3 and 6 |
| SCP purpose, inheritance and limitations explained | PASS | Section 7 |
| Preventive/detective/proactive governance model documented | PASS | Section 7 |
| IAM Identity Center integration boundary documented | PASS | Section 10 |
| AFT account vending workflow and sample request documented | PASS | Section 9 |
| Account baseline and tagging model documented | PASS | Section 8 |
| Console navigation and CLI validation documented | PASS | Sections 11–12 |
| Connectivity, resilience, monitoring and cost considerations covered | PASS | Sections 13–16 |
| Troubleshooting, pitfalls and lifecycle documented | PASS | Sections 17–19 |
| Decisions, validation items and acceptance checklist recorded | PASS | Sections 21–22 |
| One standalone Phase 1 Markdown chapter produced | PASS | This document |

**Completion boundary:** Phase 1 is complete as an architecture and governance implementation blueprint. It does not mean an AWS Organization, Control Tower landing zone, AFT pipeline, accounts, SCPs or permission sets have been deployed. Actual implementation requires approved AWS access, account aliases, billing ownership, Region decisions and change authorization.

## 23. Completion checklist

- [x] Preserve the exact official Phase 1 name and sequence.
- [x] Use the Meridian account and payments isolation baseline.
- [x] Document the OU/account structure.
- [x] Explain Organizations, Control Tower, SCPs and AFT.
- [x] Resolve the account-count ambiguity explicitly.
- [x] Define account baselines, tags and lifecycle.
- [x] Include sample policy and account request.
- [x] Include console and CLI validation procedures.
- [x] Include security, networking, resilience, cost and operations considerations.
- [x] Record risks, ADRs and real-company validation gates.
- [x] Update the Master Progress Tracker separately.
- [ ] Deploy the landing zone and accounts in an authorized AWS environment (implementation activity, not a documentation completion requirement).

## 24. Knowledge-check questions

1. Why is an AWS account a stronger isolation boundary than a VPC or tag?
2. What is the difference between the organization root and the account root user?
3. Why should the management account host no application workloads?
4. Why do SCPs not grant permissions?
5. Why do SCPs not constrain the management account?
6. What responsibilities belong to Control Tower versus AFT?
7. Why is a separate AFT management account useful?
8. Why should OUs be organized around common controls rather than reporting lines?
9. Why is a separate payments account insufficient by itself to prove PCI compliance?
10. Why must an account be checked for inherited controls after an OU move?
11. What is the purpose of a log archive account?
12. Why should sandbox accounts have both budgets and lifecycle automation?

## 25. Practical exercises

1. Draw the Meridian organization hierarchy and explain each OU.
2. Create a mock account request for `staging` and identify every required reviewer.
3. Explain what would happen if a developer attempted `organizations:LeaveOrganization` in a member account with the example SCP attached.
4. Compare Control Tower Account Factory and AFT.
5. Create a control matrix for a new production OU.
6. Write a runbook for investigating missing organization CloudTrail logs.
7. Propose an account closure plan for a retired squad sandbox.
8. Review the account-count arithmetic and explain when the organization reaches 27 active accounts.
9. Identify which decisions belong to Phase 1 and which detailed access decisions belong to Phase 2.
10. Design a test proving that `dev` cannot access production resources without an explicitly approved cross-account path.

## 26. Official references

AWS documentation was checked for this chapter on 2026-12-18. Always re-check service behavior, APIs, Region support and release compatibility before deployment.

- AWS Organizations – Best practices for the management account: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_best-practices_mgmt-acct.html
- AWS Organizations – Best practices for multi-account environments: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_best-practices.html
- AWS Organizations – Best practices for OUs: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_ous_best_practices.html
- AWS Control Tower – What is AWS Control Tower?: https://docs.aws.amazon.com/controltower/latest/userguide/
- AWS Control Tower – Multi-account landing zone strategy: https://docs.aws.amazon.com/controltower/latest/userguide/aws-multi-account-landing-zone.html
- AWS Control Tower – Account Factory: https://docs.aws.amazon.com/controltower/latest/userguide/account-factory.html
- AWS Control Tower – Deploy AFT: https://docs.aws.amazon.com/controltower/latest/userguide/aft-getting-started.html
- AWS Control Tower – Provision accounts with AFT: https://docs.aws.amazon.com/controltower/latest/userguide/taf-account-provisioning.html
- IAM Identity Center – Integration with AWS Organizations: https://docs.aws.amazon.com/singlesignon/latest/userguide/identity-center-and-orgs.html
- IAM Identity Center – Delegated administration: https://docs.aws.amazon.com/singlesignon/latest/userguide/delegated-admin.html
- AWS Well-Architected – Account management and separation: https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/aws-account-management-and-separation.html

---

## 27. Phase 1 final status

**PHASE 1 – AWS ACCOUNT ARCHITECTURE AND GOVERNANCE: COMPLETED**

**Document:** `Phase-1-AWS-Account-Architecture-and-Governance.md`  
**Version:** 1.0  
**Completion date:** 2026-12-18  
**Next phase:** Phase 2 – IAM and Security Foundation

Phase 2 may begin only when explicitly directed. The Master Progress Tracker is maintained as a separate project artifact. No AWS infrastructure deployment is claimed.


## Account inventory reconciliation (authoritative clarification)

The account-count language in this chapter must be read as two different lifecycle states, not as a single fixed count:

- **Initial/core landing-zone footprint:** approximately 13 accounts in the recommended inventory (12 foundational/operational accounts plus a separate AFT management account).
- **Mature reference organisation:** up to approximately 27 active accounts when up to 14 squad sandbox accounts are also provisioned (13 core + 14 sandboxes).
- Suspended/retired accounts are tracked separately and are not included in the active count.

The phrase “about 14 accounts” is an approximate initial/core planning description, not the mature organisation total. The exact initial account count must be reconciled against the final account table before Control Tower/AFT deployment; do not silently omit a security, log-archive, backup, payments or workload boundary to force a target count.

Before account vending, publish a machine-readable account catalogue containing account logical name, OU, purpose, owner, email/alias convention, home Region, enabled Regions, delegated administrators, mandatory controls, network attachments, logging destinations, lifecycle state and recovery/closure procedure. Define and test account vending rollback and quarantine states.
