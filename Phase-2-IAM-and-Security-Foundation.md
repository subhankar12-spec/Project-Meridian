# Phase 2 – IAM and Security Foundation

**Project:** AWS Corporate Project – Meridian Commerce Platform  
**Phase:** 2 of 18  
**Status:** COMPLETED – Meridian reference architecture chapter accepted  
**Version:** 1.1  
**Date:** 2026-12-18  
**Depends on:** Phase 0 – Project Planning and Requirements; Phase 1 – AWS Account Architecture and Governance  
**Next phase:** Phase 3 – Network Architecture

> **Scope boundary:** This chapter defines workforce identity, IAM permission sets, roles and policies, machine/workload identity, cross-account access, KMS key management, Secrets Manager, and the security control integration points required by the Meridian blueprint. It does not create AWS resources. VPC endpoints, detailed network segmentation, EKS cluster creation, Terraform state architecture, CI implementation, container admission enforcement and full observability implementation are handled in later phases.

## 1. Executive architecture decision

**[CTO decision]** Meridian will use federated, short-lived identities for every human and machine access path. IAM Identity Center is the workforce access plane; IAM roles and AWS STS provide temporary credentials; EKS Pod Identity provides application-to-AWS identity; GitHub Actions uses OIDC federation; and separate Terraform plan/apply roles are scoped to the target account.

**[Blueprint]** The reference design uses:
- Corporate IdP (Okta or Microsoft Entra ID) federated to IAM Identity Center, with group provisioning through SCIM.
- No routine IAM users for employees and no stored IAM access keys for automation.
- Permission sets for read-only, developer, non-production power-user, production SRE, payments production, security audit and platform administration.
- Just-in-time (JIT) production access with approval, expiry and an auditable ticket/reason.
- Two sealed break-glass roles in the management account, protected by hardware MFA, with alarms and twice-yearly tests.
- GitHub Actions OIDC trust restricted to the intended repository and branch/environment.
- EKS Pod Identity, one IAM role per service account/workload identity.
- Separate plan/read and apply/write Terraform roles per account.
- Cross-account Argo CD access through assumed roles, not static kubeconfigs.
- Customer-managed KMS keys separated by data class and account.
- Secrets Manager for secrets, with rotation and controlled workload retrieval.
- IAM Access Analyzer review and removal of unused access.

**[Best practice]** Permissions are granted to roles, not embedded in application code. Policies are resource-scoped wherever the service supports resource-level authorization. Identity policies, resource policies, permission boundaries, SCPs, session policies and KMS key policies are evaluated as distinct layers; none should be treated as a substitute for the others.

**[Important limitation]** An SCP sets the maximum permissions available to principals in member accounts; it does not grant access. IAM Identity Center permission sets provision IAM roles in assigned accounts, but an assignment is not a guarantee that every API call will succeed: identity policies, resource policies, SCPs, permissions boundaries, session policies, KMS key policies and service-specific controls can still affect the result.

## 2. Objectives and expected outcomes

By completing this phase, an engineer should be able to:
1. Explain authentication versus authorization and how IAM policies are evaluated.
2. Design workforce access through IAM Identity Center and permission sets.
3. Build least-privilege IAM roles and trust policies.
4. Explain temporary credentials, role assumption and STS.
5. Design EKS Pod Identity for isolated microservices.
6. Design GitHub Actions OIDC trust without static AWS secrets.
7. Separate Terraform plan and apply permissions.
8. Design explicit cross-account access between Meridian accounts.
9. Explain KMS key policies, grants, encryption context, rotation and deletion safeguards.
10. Store and rotate application credentials with Secrets Manager.
11. Use IAM Access Analyzer and CloudTrail evidence to refine permissions.
12. Validate access paths with the AWS Console, CLI, policy simulator and controlled negative tests.

**Expected deliverables**
- Workforce identity and permission-set matrix.
- Human, workload and automation identity patterns.
- Cross-account trust model.
- IAM policy design standards and examples.
- KMS key catalogue and access model.
- Secrets Manager lifecycle and rotation model.
- Security validation and operational runbooks.
- ADRs, assumptions, acceptance criteria and practical exercises.

## 3. Prerequisites and Meridian context

Phase 1 established the organization and account topology:
- `meridian-management`
- `security-audit`
- `log-archive`
- `backup-vault`
- `network-hub`
- `shared-services`
- `aft-management`
- `dev`, `staging`, `perf`
- `prod-apps`, `prod-payments`
- `data-lake`
- up to 14 squad sandbox accounts

Primary Region: `us-east-1`. DR Region: `us-west-2`.

Meridian is a fictional commerce marketplace with 45 microservices, 120 engineers, a dedicated payments account and a dedicated payments EKS cluster. Phase 0 workload and compliance values remain planning assumptions, not measured facts or certification evidence.

Before implementing this design in a real company, validate:
- Corporate identity provider, MFA policy, lifecycle automation and SCIM group ownership.
- Actual employee, contractor, support and third-party access requirements.
- Named production approvers and emergency access custodians.
- Exact service-to-account ownership and data classification.
- Whether each AWS service supports the intended resource-level IAM conditions.
- Region, data residency, retention, privacy and payment requirements.
- KMS key ownership, recovery, deletion and legal-hold requirements.
- Secret rotation compatibility with each database/API consumer.
- Whether EKS Pod Identity is supported by the selected cluster version, platform add-ons and workload deployment pattern.

## 4. Identity and access fundamentals

### 4.1 Authentication and authorization

- **Authentication:** establishes who or what is making the request.
- **Authorization:** decides whether that identity may perform a specific action on a specific resource under specific conditions.
- **Principal:** the identity making an AWS request, such as an IAM role session, federated user session or AWS service principal.
- **Credential:** evidence used to authenticate a request. Prefer short-lived credentials.
- **Policy:** a JSON document describing allowed or denied actions and conditions.
- **Role:** an assumable identity with a trust policy and permissions.
- **Session:** temporary credentials issued after successful role assumption.

A successful console sign-in proves authentication, not universal authorization. An engineer may sign in successfully and still receive `AccessDenied` when a permission set, SCP, resource policy or KMS key policy does not allow the requested operation.

### 4.2 Temporary credentials and AWS STS

AWS Security Token Service (STS) issues temporary security credentials. They expire and are renewed by an authorized identity flow rather than being permanently embedded in source code.

Preferred Meridian patterns:

| Caller | Identity mechanism | Credential pattern |
|---|---|---|
| Employee | Corporate IdP → IAM Identity Center | Short-lived account role session |
| On-call SRE | Approved JIT assignment → IAM Identity Center | Short session, reason and ticket |
| GitHub Actions | GitHub OIDC → AWS role | Temporary STS credentials |
| Terraform pipeline | OIDC → account-specific plan/apply role | Temporary STS credentials |
| EKS microservice | EKS Pod Identity → IAM role | Automatically delivered temporary credentials |
| Argo CD hub | Assume a narrowly scoped role in target account | Temporary role session |
| AWS service | Service-linked/service role as appropriate | Service-managed role credentials |

Never:
- Put access keys in Git, container images, AMIs, Helm values or application configuration.
- Store a human's personal access key in GitHub Actions.
- Share a single role across unrelated microservices.
- Use a node instance profile as the application identity for every pod.
- Use a static kubeconfig as a cross-account authentication strategy.

### 4.3 IAM policy types

| Policy type | Attached to / evaluated for | Primary purpose |
|---|---|---|
| Identity-based policy | User, group or role | What the identity may do |
| Resource-based policy | Supported resource | Which principals may access that resource |
| Trust policy | IAM role | Who may assume the role |
| Permissions boundary | IAM user or role | Maximum permissions identity policies can grant |
| SCP | Organization root, OU or account | Maximum permissions for principals in member accounts |
| Session policy | Role/federated session | Further restricts a session |
| KMS key policy | KMS key | Primary authorization control for the key |
| VPC endpoint policy | VPC endpoint | Restricts requests traversing that endpoint |

A trust policy is not the role's permission policy. For example, a role may trust `pods.eks.amazonaws.com`, but it still needs a separate identity policy granting narrowly scoped SQS, Secrets Manager or KMS actions.

### 4.4 Policy evaluation: practical mental model

For an ordinary same-account request, the effective result depends on the applicable identity policy, resource policy, permissions boundary and session policy, explicit denies, and service-specific authorization. Organization SCPs add an outer maximum-permission boundary for member accounts.

Rules:
1. An explicit `Deny` overrides an `Allow`.
2. An `Allow` must exist in the applicable authorization path.
3. An SCP does not grant permissions.
4. A permissions boundary does not grant permissions.
5. A role trust policy controls assumption; it does not grant access to downstream resources.
6. KMS authorization also requires a valid KMS key policy path (and, where relevant, grants and IAM policies).
7. Cross-account access generally requires authorization on both sides: the resource/key owner must trust or permit the external principal, and the caller's account must authorize the caller.

Use the IAM policy simulator as an aid, not as a substitute for a real integration test. It does not reproduce every service-specific authorization path or every resource-policy condition.

## 5. Workforce identity: IAM Identity Center

### 5.1 Target architecture

```text
Corporate workforce directory / IdP
              |
          SAML / OIDC
              |
       IAM Identity Center
              |
        SCIM group sync
              |
       Permission sets
              |
     AWS Organizations accounts
              |
 IAM Identity Center-created roles
              |
       Temporary STS sessions
```

**[Blueprint]** The IdP is Okta or Entra ID; the exact provider is not fixed. SCIM provisions groups. Workforce users should not be created as IAM users for routine access.

**[CTO decision]** Treat the IdP as the authoritative lifecycle source for employees and contractors. Joiner/mover/leaver events must update group membership quickly. AWS account assignments should be group-based wherever possible, not manually attached to individual users.

### 5.2 Permission-set catalogue

The following preserves the blueprint's initial access intent. Permission sets should be implemented with AWS managed policies only as a starting point; production permissions should be refined to custom least-privilege policies and resource scopes.

| Permission set | Intended group | Account scope | Session target | Control |
|---|---|---|---|---|
| `ReadOnly` | Engineering | All except `prod-payments` | 8h | Read-only baseline; sensitive data access separately constrained |
| `Developer` | Squad members | `dev` and assigned `sandbox-*` | 8h | Service/squad scoped where possible |
| `PowerUser-NonProd` | Senior engineers, SRE | `dev`, `staging`, `perf` | 4h | No IAM administration or privilege escalation |
| `SRE-Prod` | On-call SREs | `prod-apps` | 1h | JIT approval, incident/ticket and expiry |
| `Payments-Prod` | Named payments engineers | `prod-payments` | 1h | Two-person approval and strict payment boundary |
| `SecurityAudit` | Security team | All accounts | 8h | Read-only audit/security inspection |
| `PlatformAdmin` | Platform leads | Infrastructure accounts and non-prod | 4h | Elevated but not organization-wide super-admin |

**Session-duration note:** IAM Identity Center supports permission-set session durations from 1 to 12 hours; the service default is 1 hour. Meridian's 8h/4h/1h values are design targets, not AWS defaults. Use the shortest duration that supports the work. Production JIT expiry is a separate access-governance workflow; a permission-set session duration alone does not implement approval.

### 5.3 JIT production access

Production access workflow:

```text
On-call engineer identifies operational need
                  |
                  v
Create access request with incident/ticket + reason
                  |
                  v
Peer / manager / designated approver reviews
                  |
                  v
JIT workflow assigns production permission set
                  |
                  v
Engineer assumes short-lived role session
                  |
                  v
Assignment expires; session expires
                  |
                  v
CloudTrail + ticket + approval retained as evidence
```

Controls:
- No standing `SRE-Prod` assignment for the general SRE group.
- Payments access requires named eligibility and two-person approval.
- Approval must be attributable to a real person and retained with the ticket.
- Access expires automatically; manual cleanup is not the primary control.
- Alert on assignment changes, permission-set policy changes and privileged role usage.
- Emergency access is a separate break-glass path, not a shortcut around normal JIT.
- Keep the permission-set session duration short (one hour for the production sets in this design).
- Treat assignment expiry and credential/session expiry as separate controls.

IAM Identity Center does not by itself supply a full business approval workflow for every JIT pattern. Select and validate an access-request product or internal workflow. Confirm that it can create time-bound assignments, capture approvals, revoke assignments and preserve evidence.

**Session revocation is not instantaneous for already-issued AWS role credentials.** Ending an IAM Identity Center user session or removing an assignment prevents future sessions, but an existing AWS account role session can remain usable until its configured expiry (up to 12 hours). For a suspected compromised identity, use the documented emergency revocation runbook: apply the approved temporary explicit-deny SCP for the affected Identity Center user, remove all direct and group-derived assignments, end the user's active Identity Center sessions, disable the user's access, and retain the deny for at least the maximum outstanding role-session duration. Automate the sequence where possible, test it, and remove the temporary deny only after the incident owner confirms containment. Do not rely on simply deleting a group assignment to terminate active AWS role sessions.

### 5.4 Break-glass access

**[Blueprint]** Two break-glass IAM roles in the management account, protected by hardware MFA, stored sealed, monitored with CloudWatch alarms and paged on every use. Test twice per year.

**Implementation clarification:** An IAM role does not have an MFA device attached to it. Hardware MFA must be enforced on the trusted emergency caller/identity that assumes the role, using a trust policy condition such as `aws:MultiFactorAuthPresent` where that caller flow supports AWS STS MFA. The emergency identity path must be independent of the normal corporate IdP outage scenario. The exact source principal, MFA device custody, credential recovery and role trust design are mandatory pre-production decisions. Do not silently create routine IAM users to implement this; if a dedicated emergency IAM user is selected, record it as a tightly controlled exception to the no-routine-IAM-user rule, with hardware MFA, no console/API use except emergency role assumption, alarms and periodic rotation/review.

**[CTO implementation guardrails]**
- Keep the number of custodians small and documented.
- Store recovery material in an approved physical/digital vault with dual-control access.
- Separate role trust and permission administration.
- Do not use break-glass credentials for normal operations or CI.
- Alert on assumption, console sign-in, policy changes and credential recovery events.
- Require incident record and post-use review.
- Test recovery twice per year and after material identity changes.
- Validate the exact root-user and role recovery process with AWS support before relying on it.
- Test the path when the IdP, IAM Identity Center, normal network path and ordinary ticketing system are unavailable.
- Confirm the trusted principal can actually satisfy the role's MFA condition; attaching a hardware token to a person or to the role is not, by itself, proof that the STS request carries MFA context.

The break-glass mechanism must remain available if the corporate IdP, Identity Center integration or ordinary approval workflow is unavailable. Avoid an exception that silently becomes a permanent administrator account.

## 6. IAM roles and least-privilege policies

### 6.1 Role anatomy

An IAM role contains:
1. A trust policy defining who may assume it.
2. Permission policies defining what the role session may do.
3. Optional permissions boundary, session policy, tags and conditions.

A role should have one clear purpose and a narrow trust relationship. Prefer separate roles for deployment, read-only inspection, application runtime, incident response and security administration.

### 6.2 Policy authoring standards

- Use `Effect: Allow` only for the required actions.
- Use exact resource ARNs whenever supported.
- Split statements by resource and action family.
- Add conditions for account, Region, principal tags, source identity, encryption context or organization where applicable.
- Avoid `Action: "*"` and `Resource: "*"` for data-plane access.
- Avoid broad `iam:*`, `kms:*`, `secretsmanager:*` and `s3:*`.
- Restrict who can pass roles with `iam:PassRole`, and scope it to named role ARNs and service conditions where supported.
- Protect `iam:CreatePolicyVersion`, `iam:SetDefaultPolicyVersion`, `iam:AttachRolePolicy`, `iam:PutRolePolicy`, `iam:UpdateAssumeRolePolicy` and similar privilege-changing actions.
- Validate policy JSON and run Access Analyzer policy checks before merge.
- Review the role's policy in the same pull request as the service code or infrastructure change.
- Revisit unused access regularly; do not remove permissions solely because a role was quiet during an unusual period without service-owner review.

### 6.3 Example: narrowly scoped application policy

Illustrative policy for an `orders` service role. The ARNs are placeholders and must be replaced with real resource ARNs from the target account. Confirm each action/resource pairing against the current service authorization reference.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishOrderEvents",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:us-east-1:111122223333:orders-events"
    },
    {
      "Sid": "ReadOrdersDatabaseSecret",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:us-east-1:111122223333:secret:orders/prod/database-EXAMPLE"
    },
    {
      "Sid": "DecryptOrdersDataKey",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:us-east-1:111122223333:key/EXAMPLE-KEY-ID"
    }
  ]
}
```

This example deliberately does not grant secret creation, secret deletion, KMS key administration, IAM administration or access to payments resources. If the service uses a customer-managed KMS key through Secrets Manager, verify the complete authorization chain and encryption context. The `aws:SourceOrgId` and request-tag conditions in the trust policy are defense-in-depth examples; validate that the organization ID and Pod Identity session tags are present for the target integration before deployment. AWS documents the Pod Identity trust principal and supports restricting eligible namespace/service-account identities with request-tag conditions.

### 6.4 Role naming and tagging

Recommended role names:
- `orders-prod-use1`
- `catalogue-prod-use1`
- `github-actions-infra-plan-dev`
- `github-actions-infra-apply-dev`
- `argocd-spoke-prod-apps`
- `security-audit-readonly`

Recommended tags:
- `environment`
- `service`
- `owner`
- `data-classification`
- `managed-by`
- `cost-center`
- `criticality`

Use consistent tags for inventory and audit, but do not treat tags as the sole security boundary. Principal tags and resource tags may be used in ABAC conditions only after tag mutation rights and tag provenance are tightly controlled.

## 7. Machine identity and federation

### 7.1 GitHub Actions → AWS using OIDC

**[Blueprint]** GitHub Actions obtains an OIDC token and assumes a role whose trust policy restricts the repository and branch. No AWS access keys are stored as GitHub secrets.

Trust policy pattern (illustrative; use the exact provider ARN and subject for the real GitHub organization/repository/ref):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "GitHubActionsFromApprovedRepository",
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:meridian-commerce/infra-live:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

Implementation notes:
- Register the GitHub OIDC provider in each account where required, or use a governed shared identity pattern validated for the chosen account topology.
- Restrict `sub` to the exact repository and branch or protected GitHub Environment subject. Avoid wildcard subjects such as `repo:*`.
- Require protected branches, pull-request review, environment protection and restricted workflow permissions.
- Set workflow `permissions: id-token: write` only where the job needs to request an OIDC token.
- Pin third-party GitHub Actions to immutable commit SHAs under the organization's supply-chain policy.
- Separate plan and apply roles. Apply only after protected approval.
- Use session tags/source identity where supported and preserve the workflow run URL/commit as audit context.
- Never place AWS access keys in GitHub repository or organization secrets.

Example workflow fragment:

```yaml
name: Terraform plan
on:
  pull_request:
    branches: [main]

permissions:
  contents: read
  id-token: write

jobs:
  plan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<PINNED_COMMIT_SHA>
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@<PINNED_COMMIT_SHA>
        with:
          role-to-assume: arn:aws:iam::111122223333:role/github-actions-infra-plan-dev
          aws-region: us-east-1
          role-session-name: gha-${{ github.run_id }}
      - name: Verify caller
        run: aws sts get-caller-identity
```

This is a pattern, not a complete CI pipeline. Phase 4/8 will define the full Terraform workflow, environment protection, plan artifact handling and apply gate.

### 7.2 EKS Pod Identity

**[Blueprint]** Every Meridian pod that calls AWS uses EKS Pod Identity with one IAM role per service identity. The orders role is associated with Kubernetes namespace `orders` and service account `orders` in cluster `prod-apps-use1`.

Flow:

```text
Pod (namespace + service account)
            |
            v
EKS Pod Identity association
            |
            v
EKS Pod Identity Agent on node
            |
            v
EKS Auth / STS credential delivery
            |
            v
Temporary credentials for service IAM role
            |
            v
AWS API authorized by least-privilege role policy
```

Illustrative trust policy for an EKS Pod Identity role:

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
          "aws:SourceOrgId": "o-exampleorg",
          "aws:RequestTag/kubernetes-namespace": "orders",
          "aws:RequestTag/kubernetes-service-account": "orders"
        }
      }
    }
  ]
}
```

Illustrative Terraform association (provider schema/version must be checked when implementing):

```hcl
resource "aws_eks_pod_identity_association" "orders" {
  cluster_name    = "prod-apps-use1"
  namespace       = "orders"
  service_account = "orders"
  role_arn        = aws_iam_role.orders.arn
}
```

Key points:
- Install and manage the EKS Pod Identity Agent add-on on the cluster. EKS Auto Mode includes this capability; do not install a duplicate agent there.
- The node role must allow the agent to call `eks-auth:AssumeRoleForPodIdentity`. Keep this permission scoped with supported conditions/tags where feasible; it is an agent prerequisite, not application data permission.
- Nodes in private subnets must be able to reach the EKS Auth API; Phase 3 must include the EKS Auth interface VPC endpoint/private connectivity decision.
- Confirm the cluster/platform version and workload placement are supported. Current documented restrictions include Linux EC2 worker nodes; EKS Fargate pods and Windows pods are not supported by Pod Identity.
- Use supported AWS SDK versions and ensure no earlier credential source (for example, environment credentials baked into the image) overrides the Pod Identity credential provider.
- Create a Kubernetes service account for each workload identity.
- Create a dedicated IAM role and attach only the workload's required permissions.
- Create an EKS Pod Identity association between cluster, namespace, service account and role.
- Ensure the role trust policy is correct and the creating principal has narrowly scoped `iam:PassRole`.
- Avoid reusing a service account across workloads with different privilege needs.
- Do not grant the node instance profile the application data permissions. The node role still needs only the infrastructure/agent permissions required for node operation, image pulls and the Pod Identity agent.
- Test from a real pod that the expected role is returned and that forbidden resource access fails.
- Keep the `prod-payments` cluster/account separate from `prod-apps`.

EKS Pod Identity is not the same as IRSA. Pod Identity uses the EKS Pod Identity Agent and association model; IRSA uses the cluster's OIDC provider and service-account token trust. The Meridian blueprint selects Pod Identity. Confirm compatibility, regional availability, add-on version and operational requirements for the actual EKS version before deployment.

### 7.3 Terraform plan/apply roles

Use a separate role per account and environment:
- Plan role: read-only access to inspect infrastructure and calculate a plan; no resource mutation.
- Apply role: only the resource changes approved for that stack; assume only from the protected deployment workflow.
- Bootstrap role: very restricted, used for rare account/landing-zone bootstrap activities.
- Avoid one organization-wide administrator role for every pipeline.

A plan role is not necessarily perfectly read-only in every Terraform provider workflow: data sources, state access, lock management and service APIs may require additional permissions. Build and test the plan policy against the actual module set. The apply role should not be assumed by an arbitrary developer laptop.

### 7.4 Argo CD cross-account access

**[Blueprint]** The Argo CD hub assumes a role in each spoke account to access the intended EKS cluster. Do not distribute static kubeconfigs or long-lived user credentials.

Design:
- A dedicated role in each target account.
- Trust only the approved Argo CD hub identity.
- Scope EKS discovery/describe and authentication permissions to the required clusters.
- Use EKS access entries / Kubernetes RBAC to authorize the resulting principal.
- Keep app deployment permissions separate from AWS account administration.
- Record cluster registration changes in Git and CloudTrail.
- Revoke the target role trust when a cluster is retired.

The exact EKS access-entry and Kubernetes RBAC configuration is completed in Phase 5/10, not implemented here.

## 8. Cross-account access model

Cross-account trust is explicit, narrow and owned by the resource account. A shared organization does not automatically mean every account can access every other account.

| Source | Target | Purpose | Required boundary |
|---|---|---|---|
| `security-audit` | Organization member accounts | Security investigation and read-only audit | Delegated service admin / scoped audit roles |
| `log-archive` | Member accounts | Receive organization logs | Destination bucket policy permits only approved delivery principals |
| `backup-vault` | Production accounts | Receive protected backup copies | Backup service roles, vault policy, separation of duties |
| GitHub Actions | Target account | CI/IaC deployment | OIDC trust and account-specific plan/apply role |
| Argo CD hub | `prod-apps` / `prod-payments` | Register and deploy to clusters | Per-account role and cluster-scoped authorization |
| `prod-apps` | `prod-payments` | Only explicitly approved payment integration | Named service identity, explicit network and API path; no general account trust |
| `data-lake` | Data producers | Controlled data ingestion | Narrow export/replication role; no direct broad production database access |

Cross-account role trust example (illustrative):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TrustApprovedPlatformRole",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::444455556666:role/argocd-hub-runtime"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalOrgID": "o-exampleorg"
        }
      }
    }
  ]
}
```

This is only a trust-policy illustration. The explicit principal is the key restriction; the organization condition is an additional guardrail, not a replacement for it. Add an external ID only for supported third-party confused-deputy scenarios where appropriate; do not add arbitrary conditions without verifying the caller context. The target role still needs its own narrow permissions policy.

## 9. AWS KMS encryption and key management

### 9.1 KMS concepts

AWS Key Management Service (KMS) manages cryptographic keys and authorizes cryptographic operations. Most Meridian services use envelope encryption: a data key encrypts application data; KMS protects the data key. The application or AWS service does not need to expose the KMS key material.

Important concepts:
- **Customer-managed key (CMK):** a key the customer controls through key policy, IAM, rotation and lifecycle settings.
- **Key policy:** mandatory resource policy that is the primary authorization mechanism for a KMS key.
- **IAM policy:** can delegate KMS permissions when the key policy enables IAM authorization.
- **Grant:** a delegated set of key operations for a principal/service, often used by integrated AWS services.
- **Encryption context:** non-secret authenticated additional context bound to supported encryption operations; useful for constraining use to intended data context.
- **Key alias:** friendly name pointing to a key; not a security boundary.
- **Rotation:** changes key material for supported symmetric keys while preserving access to previously encrypted data.
- **Deletion:** destructive and subject to a waiting period; never use as routine rotation.

### 9.2 Meridian key catalogue

**[Blueprint]** Customer-managed KMS keys are separated by data class and account so a single key-policy mistake does not expose all data.

| Alias | Protects | Intended decrypt/use principals |
|---|---|---|
| `alias/eks-secrets` | EKS Kubernetes Secrets envelope encryption | EKS cluster/control-plane integration as designed |
| `alias/orders-data` | Orders Aurora, backups and snapshots | Orders workload/DB service/approved backup role |
| `alias/payments-data` | Payments Aurora and payment tokens | `prod-payments` roles only; not `prod-apps` administrators |
| `alias/pii-identity` | Identity database and PII columns in data lake | Identity service and approved privacy tooling |
| `alias/logs` | CloudTrail, flow logs and application logs | Security team read access and approved log delivery services |
| `alias/tfstate` | Terraform state | The narrowly scoped Terraform plan/apply roles |

**[CTO decision]** Keep keys in the same account as the protected resources by default. This decentralized model reduces cross-account key-policy coupling and allows data owners to govern local access. Cross-account key use is an exception that requires explicit owner approval, both-side IAM authorization and documented recovery consequences.

### 9.3 Key policy and IAM interaction

A KMS key always has a key policy. A principal's IAM policy alone does not automatically authorize key use unless the key policy enables the account to use IAM policies or explicitly authorizes the principal.

Cross-account KMS access requires:
1. The key policy in the key-owning account to permit the external account/principal.
2. An IAM policy in the caller's account to permit the required KMS operation.
3. Any relevant grants and service integration permissions to be valid.
4. The caller to satisfy conditions and not be blocked by an explicit deny or SCP.

Protect administrative actions such as:
- `kms:PutKeyPolicy`
- `kms:ScheduleKeyDeletion`
- `kms:DisableKey`
- `kms:CreateGrant`
- `kms:EnableKeyRotation`
- `kms:CancelKeyDeletion`

Separate key administrators from key users where practical. Key administrators should not automatically be able to decrypt application data. Data owners and security should approve changes to payment and PII key policies.

### 9.4 Terraform example: customer-managed KMS key

Illustrative Terraform; verify AWS provider version and resource arguments before use.

```hcl
resource "aws_kms_key" "orders_data" {
  description             = "Meridian orders data encryption"
  enable_key_rotation     = true
  deletion_window_in_days = 30

  tags = {
    environment = "prod"
    service     = "orders"
    data_class  = "confidential"
    managed_by  = "terraform"
  }
}

resource "aws_kms_alias" "orders_data" {
  name          = "alias/orders-data"
  target_key_id = aws_kms_key.orders_data.key_id
}
```

The example does not define a production key policy. Do not deploy a default key policy without reviewing the administrative recovery model and intended principals. Use a reviewed key policy that preserves a controlled recovery path, separates administrators from users, and explicitly grants the AWS service integration required by the protected resource.

### 9.5 Key lifecycle

1. Classify the data and identify the owning account.
2. Select key type and Region; confirm whether multi-Region keys are actually required.
3. Define key administrators, key users and service grants.
4. Define encryption context and resource integration.
5. Enable rotation where supported and appropriate.
6. Monitor key policy changes, disablement and deletion scheduling.
7. Test restore and decrypt access using backup/recovery roles.
8. Retain keys for as long as encrypted backups, snapshots or records must remain recoverable.
9. Schedule deletion only after data owners, security, legal and backup owners confirm no retained ciphertext depends on the key.

A KMS key deletion can make retained backups or encrypted objects unrecoverable. Key lifecycle must be aligned with data retention and disaster recovery, not only application lifecycle.

## 10. AWS Secrets Manager

### 10.1 Why Secrets Manager

Secrets Manager stores and controls access to secrets such as database credentials, API tokens and third-party integration credentials. It integrates with KMS encryption, IAM authorization, resource policies, audit events and rotation workflows.

Use it for:
- Aurora database credentials where password authentication is required.
- Third-party API credentials.
- Service-to-service credentials that cannot use federation.
- Operational credentials that require controlled retrieval and rotation.

Do not use it as a substitute for IAM roles when a service can authenticate using workload identity. Prefer IAM database authentication or another short-lived identity mechanism when supported and operationally appropriate.

### 10.2 Secret naming and classification

Examples:
- `prod/orders/database`
- `prod/payments/provider-api`
- `staging/catalogue/search-credential`

Naming should identify environment, service and purpose without putting a secret value or sensitive personal data in the name.

Tag secrets with owner, service, environment, data classification and rotation owner. Restrict `secretsmanager:PutSecretValue`, `UpdateSecret`, `DeleteSecret`, `RestoreSecret`, `RotateSecret` and resource-policy changes to dedicated operational roles.

### 10.3 Retrieval flow

```text
EKS workload with Pod Identity role
             |
             v
IAM allows GetSecretValue on one secret ARN
             |
             v
Secrets Manager checks identity/resource policy
             |
             v
KMS authorizes decrypt for secret encryption key
             |
             v
Secret value returned over TLS
             |
             v
Application uses value in memory
```

Controls:
- Retrieve only the secret required by the service.
- Do not log secret values, environment dumps or SDK response objects.
- Avoid writing secrets to persistent volumes or image layers.
- Cache only as long as operationally appropriate and refresh safely after rotation.
- Use a dedicated KMS key or approved key class consistent with the data classification.
- Use resource policy validation and `BlockPublicPolicy` where resource policies are applied.
- Monitor secret reads, policy changes, rotation failures and unexpected access patterns.
- Restrict network paths in Phase 3 with appropriate private connectivity where required.

### 10.4 Rotation strategy

Rotation is a coordinated application change, not merely a Secrets Manager checkbox.

1. Confirm the database/API supports rotation without service interruption.
2. Define the rotation Lambda or managed rotation strategy and its execution role.
3. Test rotation in dev and staging.
4. Ensure the consumer refreshes credentials and handles authentication failures.
5. Configure rotation interval based on risk, provider capability and operational impact.
6. Alert on rotation failures and stale versions.
7. Run a controlled rollback/recovery exercise.

For Aurora, evaluate supported managed rotation and application connection-pool behavior. For third-party APIs, rotation may require provider-side API calls or human coordination. Do not promise automatic rotation where the external provider does not support it.

### 10.5 Terraform example

```hcl
resource "aws_secretsmanager_secret" "orders_db" {
  name                    = "prod/orders/database"
  description             = "Orders service database credential"
  kms_key_id              = aws_kms_key.orders_data.arn
  recovery_window_in_days = 30

  tags = {
    environment = "prod"
    service     = "orders"
    owner       = "orders-team"
  }
}
```

Do not put the secret value in Terraform configuration, `terraform.tfvars`, command-line arguments, CI logs or state unless the state backend and access model are explicitly designed to protect it. Terraform state can contain sensitive values even when CLI output marks them sensitive. Prefer a separate, tightly controlled secret bootstrap/rotation process. If Terraform must manage secret values, treat state as a secret store and apply equivalent access, encryption, audit and retention controls.

## 11. Security services and detection integration

Phase 1 established centralized security and logging accounts. Phase 2 defines the identity/security signals those services must observe.

| Service/control | Role in Meridian | Identity/security concern |
|---|---|---|
| AWS CloudTrail | Records management and supported data events | Alert on role/policy/key/secret changes and privileged access |
| AWS Config | Records resource configuration and compliance state | Detect insecure identity, encryption and public-access drift |
| GuardDuty | Threat detection | Investigate suspicious credential use and anomalous API activity |
| Security Hub | Aggregates security posture/findings | Centralize findings into `security-audit` |
| IAM Access Analyzer | External/internal/unused access analysis and policy validation/generation | Find public/cross-account exposure and refine least privilege |
| Amazon Inspector | Vulnerability findings for supported workloads | Coordinate with image/host remediation |
| Amazon Macie | Sensitive data discovery in S3 | Enable for applicable data accounts and datasets |
| EventBridge | Routes security events | Trigger alerting and response workflows |
| CloudWatch alarms | Operational alarm path | Page on break-glass use, logging gaps and high-risk changes |

Do not assume enabling a service automatically provides complete detection coverage. Confirm delegated administrator setup, member-account enrollment, Region coverage, event routing, retention, alert ownership and response runbooks.

**Meridian logging baseline:** the blueprint calls for a centralized, multi-Region organization CloudTrail trail delivering to `log-archive`, with log-file validation and protected retention. It describes one year of hot retention and seven years in cold storage with S3 Object Lock as its planning baseline; validate legal retention, immutability mode, cost and retrieval needs before adopting those exact periods. Ensure management events are captured, and explicitly decide which high-value data events (for example, S3 object access, Lambda data-plane activity or other sensitive data stores) are required because data events can create additional cost. The security account should own detection and response, while the log archive account owns immutable evidence storage.

## 12. AWS Console implementation guide

Console navigation can change. Confirm the current console layout before an implementation session.

### 12.1 IAM Identity Center

1. Sign in to the AWS management/delegated administration console using the approved administrator identity.
2. Open **IAM Identity Center**.
3. Review the identity source and confirm the intended IdP integration.
4. Review users and groups; verify SCIM provisioning and group lifecycle.
5. Open **Multi-account permissions → Permission sets**.
6. Create permission sets matching the approved catalogue.
7. Configure session duration and managed/custom policies.
8. Open **AWS accounts**, select target accounts and assign groups to permission sets.
9. Wait for provisioning to complete and inspect any errors.
10. Test using a non-production account and a test identity.
11. Verify that production/payment accounts are not visible to unauthorized groups.

Do not begin by assigning `AdministratorAccess` broadly. Build a test matrix and validate both allowed and denied operations.

### 12.2 IAM roles and policies

1. Open **IAM → Roles** in the target account.
2. Create the role with the intended trusted entity.
3. Review the trust policy before saving.
4. Attach the narrow permission policy.
5. Add tags and a permissions boundary if the delegation model requires one.
6. Review the role's access advisor and last-used data.
7. Run IAM Access Analyzer policy validation.
8. Test role assumption and intended resource actions.
9. Test that unrelated resources and privilege-changing operations are denied.

### 12.3 KMS

1. Open **Key Management Service → Customer managed keys**.
2. Choose the correct Region and account.
3. Create a symmetric encryption key unless a documented requirement calls for another type.
4. Define key administrators separately from key users.
5. Configure key policy and rotation.
6. Create the alias from the approved catalogue.
7. Verify key state, policy and CloudTrail events.
8. Test encrypt/decrypt with an approved test principal and confirm unauthorized principals are denied.

### 12.4 Secrets Manager

1. Open **Secrets Manager → Store a new secret**.
2. Select the appropriate secret type and encryption key.
3. Enter a test secret only in a controlled environment.
4. Set the secret name, description and ownership tags.
5. Configure resource permissions only when required.
6. Configure rotation after validating the rotation workflow and consumer behavior.
7. Test retrieval using the intended workload role.
8. Confirm an unrelated role cannot retrieve the secret.
9. Confirm secret values do not appear in logs or deployment output.

## 13. AWS CLI validation runbook

Use an authorized short-lived IAM Identity Center profile. Never paste credentials into shell history.

### 13.1 Confirm current identity

```bash
aws sts get-caller-identity
```

Expected: account ID and ARN identify the expected account and role session. If the account or assumed role is unexpected, stop before making changes.

### 13.2 Inspect IAM Identity Center permission sets

```bash
aws sso-admin list-permission-sets \
  --instance-arn "$IDENTITY_CENTER_INSTANCE_ARN"

aws sso-admin list-account-assignments \
  --instance-arn "$IDENTITY_CENTER_INSTANCE_ARN" \
  --account-id "$TARGET_ACCOUNT_ID" \
  --permission-set-arn "$PERMISSION_SET_ARN"
```

Use actual ARNs returned by the service. Verify assignments against the approved access matrix.

### 13.3 Inspect roles and policies

```bash
aws iam get-role --role-name orders-prod-use1

aws iam list-attached-role-policies \
  --role-name orders-prod-use1

aws iam list-role-policies \
  --role-name orders-prod-use1
```

Review both trust and permission policies. An attached managed policy may change over time; record the policy version and review updates.

### 13.4 Validate caller permissions

```bash
aws iam simulate-principal-policy \
  --policy-source-arn "$ROLE_ARN" \
  --action-names sqs:SendMessage \
  --resource-arns "$ORDERS_QUEUE_ARN"
```

The simulator is a useful policy check but not definitive proof of service behavior. Follow with a controlled integration test using the actual role and resource.

### 13.5 Inspect KMS key configuration

```bash
aws kms describe-key --key-id alias/orders-data

aws kms get-key-policy \
  --key-id alias/orders-data \
  --policy-name default

aws kms get-key-rotation-status --key-id alias/orders-data
```

Check key state, key ARN, key policy and rotation status. Do not expose full policy documents containing internal account/role details in public logs.

### 13.6 Inspect secret metadata (not value)

```bash
aws secretsmanager describe-secret \
  --secret-id prod/orders/database
```

Inspect rotation status, KMS key ID, tags and version metadata. Avoid `get-secret-value` in a shared terminal or recorded session. Use a controlled test workload to validate retrieval.

### 13.7 Inspect Access Analyzer

```bash
aws accessanalyzer list-analyzers

aws accessanalyzer list-findings \
  --analyzer-arn "$ANALYZER_ARN" \
  --filter '{"status":{"eq":["ACTIVE"]}}'
```

The exact analyzer type and supported filters depend on the deployed analyzer. Review external access, unused access and policy validation findings according to the enabled feature set.

## 14. Terraform and repository implementation pattern

Terraform examples in this chapter are illustrative. Pin a tested AWS provider version in the actual repository and validate every resource argument against that version's documentation.

Suggested repository separation (consistent with Phase 1):
```text
infra-live/
  prod-apps/
    us-east-1/
      00-baseline/
        iam/
        kms/
      20-eks/
        pod-identity/
      60-services/
        orders/
          iam.tf
          secrets.tf
          terragrunt.hcl
  prod-payments/
    us-east-1/
      00-baseline/
        iam/
        kms/
      20-eks/
        pod-identity/
  dev/
    us-east-1/
      00-baseline/

infra-modules/
  iam-workload-role/
  iam-github-oidc-role/
  kms-key/
  secrets-manager-secret/
  eks-pod-identity-association/

infra-policy/
  iam/
  kms/
  scp/
  tests/
```

Recommended module inputs:
- Role name and trust policy.
- Inline/managed policy attachments.
- Permissions boundary ARN if required.
- Tags.
- Account/Region/environment identifiers.
- Explicit resource ARNs.
- Optional conditions and source identity controls.

Do not create one universal module that automatically grants broad permissions. A module should make secure patterns easy, but service-specific policy content must remain reviewable.

Terraform security requirements:
- OIDC for CI authentication.
- Separate plan and apply roles.
- Protected state backend; state may contain sensitive metadata and secret values.
- Policy scanning and code review.
- No credentials in variables or tfvars.
- Avoid passing secret values as Terraform inputs.
- Review destructive KMS key lifecycle changes.
- Use staged rollout: dev → staging → perf → production.
- Detect drift and reconcile through reviewed code, not console-only edits.

Phase 4 defines remote state, locking, provider pinning and pipeline implementation. Phase 8 defines full CI security scanning and supply-chain controls.

## 15. Networking, availability, recovery and cost

### 15.1 Networking dependencies

This phase does not design VPCs, but identity security depends on network controls:
- Private workloads should reach Secrets Manager and KMS through approved network paths; Phase 3 will evaluate interface VPC endpoints and endpoint policies.
- EKS Pod Identity Agent and required AWS APIs need supported connectivity.
- Restrict access to metadata and credential endpoints according to the EKS/node security model.
- TLS is required for service-to-service and AWS API communication.
- Do not treat a VPC endpoint policy as a replacement for IAM/resource policies.

### 15.2 Availability and recovery

- IAM Identity Center/IdP outage procedures must be documented.
- Break-glass access must remain usable and tested.
- KMS key policies must preserve a controlled recovery path.
- KMS keys must not be deleted while backups/snapshots still depend on them.
- Secret rotation must support rollback and consumer refresh.
- Cross-Region recovery in `us-west-2` must include key availability, secret replication/recreation and access-role readiness.
- Phase 12 will define and test regional failover and RPO/RTO.

### 15.3 Cost considerations

Potential cost drivers include KMS requests and customer-managed key charges, Secrets Manager secret storage/API calls/rotation Lambda, GuardDuty, Security Hub, Inspector, Macie, CloudTrail data events, Config recording and external JIT tooling.

Cost controls:
- Avoid creating duplicate keys/secrets without a data-class or isolation reason.
- Use a documented key/secret ownership catalogue.
- Remove stale secrets only after consumer and retention checks.
- Monitor unused roles and permissions.
- Set retention and rotation intervals based on risk and actual service capability.
- Include security-service costs in the Phase 0 USD 450k/month planning estimate, then refine through FinOps.

## 16. Monitoring, audit and evidence

Collect and retain:
- CloudTrail role assumption and API activity.
- IAM/permission-set/group assignment changes.
- Role trust and permission policy changes.
- KMS key policy, grant, disablement and deletion-scheduling events.
- Secrets Manager reads, updates, policy changes and rotation outcomes.
- EKS Pod Identity association changes.
- GitHub OIDC role sessions and workflow run identifiers.
- Access Analyzer findings and remediation decisions.
- JIT request, approver, ticket, grant and expiry records.
- Break-glass use, pager acknowledgement and post-use review.

Alert on:
- Management account root use.
- Root console sign-in without MFA (where applicable to the root credential model).
- Break-glass role assumption.
- New IAM users/access keys (where prohibited).
- Broad policy attachment or trust-policy changes.
- Unexpected cross-account role assumption.
- Payment key or payment secret access by a non-payment principal.
- KMS key disablement or deletion scheduling.
- Secrets Manager rotation failure.
- New public/external resource access finding.
- Unusual access to sensitive data or secrets.

Phase 11 will implement the full metrics, log, trace and alerting architecture. Phase 14 will define incident ownership and response procedures. The blueprint's security-event response target is acknowledgement within 15 minutes for high-severity alerts; adopt this as a design target only after confirming the staffed on-call rota and escalation coverage.

## 17. Security testing and validation plan

Perform tests in a non-production account before production rollout.

| Test | Expected result |
|---|---|
| Engineer outside `Developer` group attempts to access squad sandbox | Access denied |
| Developer attempts to access `prod-payments` | No account assignment; access denied |
| Non-on-call SRE attempts to obtain `SRE-Prod` | No standing assignment; request/approval required |
| Unapproved GitHub repository requests OIDC role | Trust policy rejects token |
| Approved GitHub workflow assumes plan role | Temporary session; read/plan permissions only |
| Plan role attempts resource mutation | Denied |
| Orders pod requests orders secret | Allowed only for intended secret |
| Orders pod attempts payment secret | Denied |
| Catalogue pod attempts orders queue access | Denied |
| `prod-apps` role attempts decrypt with payments key | Denied |
| Approved orders role decrypts orders data key | Allowed |
| Unauthorized principal modifies KMS key policy | Denied |
| Secret rotation executes in staging | Consumer refreshes and service remains healthy |
| Break-glass role is assumed in test | Pager/CloudWatch alert and audit record generated |
| Emergency role is assumed without MFA context | Trust policy denies the request |
| Identity Center user is disabled during a simulated compromise | New sessions are blocked; existing role sessions are contained using the documented deny/revocation sequence |
| Pod Identity agent runs in private worker subnets | EKS Auth API connectivity and agent credential retrieval succeed without broad application permissions on the node role |
| Access Analyzer identifies a public/cross-account finding | Finding is triaged and remediated or formally accepted |

Negative tests are as important as positive tests. A policy is not accepted merely because the intended action succeeds; it must also deny the most plausible unintended actions.

## 18. Troubleshooting

| Symptom | Likely cause | Investigation |
|---|---|---|
| `AccessDenied` after SSO sign-in | Permission set missing action, SCP deny, resource policy or boundary | Confirm caller ARN, account, policy assignment and explicit denies |
| Permission set assignment exists but role not usable | Provisioning failure or stale account assignment | Inspect IAM Identity Center provisioning status and reprovision |
| `AssumeRole` denied | Trust principal/condition mismatch or caller lacks `sts:AssumeRole` | Inspect both caller identity policy and target trust policy |
| GitHub OIDC fails | Incorrect provider, `aud`, `sub`, branch or environment subject | Inspect workflow claims and trust conditions; do not widen wildcard as a quick fix |
| Pod cannot obtain AWS credentials | Missing Pod Identity Agent/association, wrong service account or trust policy | Inspect EKS add-on, association, service account and role trust |
| Pod has credentials but API is denied | Role permission missing, wrong resource ARN, KMS/resource policy deny | Confirm `get-caller-identity` from workload and inspect CloudTrail |
| KMS decrypt denied | Key policy, IAM policy, grant, encryption context or Region mismatch | Inspect key policy and caller policy in both accounts if cross-account |
| Secrets Manager read denied | Secret ARN mismatch, role policy or KMS decrypt denial | Inspect secret resource policy, IAM policy and KMS key policy |
| Secret rotation fails | Rotation function role/network/provider/database state issue | Inspect rotation status, Lambda logs and database credentials; do not manually overwrite without recovery plan |
| Unexpected role access | Overly broad trust, stale assignment or resource policy | Review CloudTrail, Access Analyzer, IdP group sync and trust conditions |
| Break-glass alarm missing | Event routing, CloudTrail, EventBridge or CloudWatch configuration gap | Treat as a security incident; restore detection and retest before production |

## 19. Common mistakes

1. Treating a permission set as an unconditional grant.
2. Assuming SCPs grant access or affect the management account.
3. Using `AdministratorAccess` for developers or CI because it is convenient.
4. Using one IAM role for every microservice.
5. Granting `Resource: "*"` for sensitive data actions without a documented service limitation and compensating controls.
6. Confusing role trust policy with role permissions.
7. Trusting an entire GitHub organization/repository wildcard.
8. Storing AWS access keys in GitHub secrets.
9. Giving pods broad node instance-profile permissions.
10. Forgetting `iam:PassRole` scope when creating workload associations.
11. Assuming EKS Pod Identity removes the need for Kubernetes RBAC and network controls.
12. Treating KMS alias names as security boundaries.
13. Believing an IAM policy alone always grants KMS access.
14. Deleting KMS keys before retained backups and snapshots expire.
15. Storing secret values in Terraform state or CI logs.
16. Enabling rotation without validating application connection refresh.
17. Giving production access permanently instead of JIT.
18. Failing to test break-glass when the IdP is unavailable.
19. Treating Access Analyzer findings as automatically correct without owner triage.
20. Confusing a security tool being enabled with security response being operational.

## 20. Decisions, assumptions and validation register

### 20.1 Architecture decisions

| ID | Decision | Status |
|---|---|---|
| ADR-016 | IAM Identity Center federates workforce access from corporate IdP; SCIM provisions groups | Accepted for Meridian reference |
| ADR-017 | No routine IAM users or long-lived access keys for humans and automation | Accepted |
| ADR-018 | Use short-lived role sessions and least-privilege policies | Accepted |
| ADR-019 | Production access is JIT with approval, ticket/reason and expiry | Accepted |
| ADR-020 | Two hardware-MFA-protected break-glass roles in management account; alarm and twice-yearly test | Blueprint-aligned; operational design to validate |
| ADR-021 | GitHub Actions uses OIDC with repository/ref-restricted trust | Accepted |
| ADR-022 | EKS workloads use EKS Pod Identity, one role per service identity | Accepted for blueprint; validate cluster/add-on compatibility |
| ADR-023 | Terraform plan and apply roles are separate and account-specific | Accepted |
| ADR-024 | Argo CD uses cross-account role assumption, not static kubeconfigs | Accepted |
| ADR-025 | Customer-managed KMS keys are separated by data class and account | Accepted |
| ADR-026 | Secrets Manager stores application secrets; workload retrieval is IAM-scoped and rotation is tested | Accepted |
| ADR-027 | IAM Access Analyzer is used for external access, policy validation and unused-access review | Accepted |
| ADR-028 | Emergency access must use an independent identity path; hardware MFA is enforced on the trusted caller, not attached to the IAM role | Accepted; exact source identity to validate |
| ADR-029 | Identity Center incident revocation includes a temporary deny control because active AWS role sessions can outlive portal/session revocation | Accepted |

### 20.2 Assumptions requiring validation

- Actual workforce IdP and MFA methods.
- JIT access-request tool and approval integration.
- Break-glass custody, hardware key inventory, the exact MFA-authenticated source principal and account recovery.
- Permission set custom policy details and group membership.
- Account IDs, role ARNs, repository names and GitHub OIDC subject strings.
- Whether the selected EKS version/add-on supports Pod Identity in the chosen Regions; node-role `eks-auth:AssumeRoleForPodIdentity` permission; private EKS Auth endpoint; Linux EC2 workload placement; and SDK credential-chain behavior.
- EKS cluster names and namespace/service-account inventory.
- Exact AWS service action/resource support for every policy statement.
- KMS key policy templates, encryption context and recovery roles.
- Secret rotation support and consumer refresh behavior.
- Secret and key replication strategy for DR.
- PCI DSS scope, SOC 2 evidence expectations and privacy obligations. An independent PCI assessor/QSA review of the payments design is a Phase 2 pre-production gate, not an end-of-project activity.
- Actual security-service delegated administration and alert response ownership.

## 21. Implementation sequence

| Order | Activity | Owner | Exit evidence |
|---:|---|---|---|
| 1 | Confirm workforce IdP, MFA and group lifecycle | Identity / Security | Approved identity integration design |
| 2 | Create permission-set catalogue and account assignments | Platform / Security | Access matrix and test evidence |
| 3 | Define JIT workflow and production approval model | SRE / Security | Time-bound access test and audit record |
| 4 | Establish break-glass controls | Cloud leadership / Security | Successful twice-yearly test plan and alarm |
| 5 | Define IAM policy standards and role naming | Platform / Security | Reviewed policy templates |
| 6 | Establish GitHub OIDC and Terraform role pattern | Platform | OIDC trust test; plan/apply separation |
| 7 | Establish EKS Pod Identity role/association pattern | Platform / Service owners | Workload identity integration test |
| 8 | Define cross-account role catalogue | Platform / Security | Trust matrix and negative tests |
| 9 | Create KMS key catalogue and key-policy patterns | Security / Data owners | Key ownership and recovery review |
| 10 | Define Secrets Manager naming, access and rotation | Platform / Service owners | Rotation test in staging |
| 11 | Enable Access Analyzer and security event routing | Security | Findings and alert test |
| 12 | Run positive and negative security tests | Security / SRE / squads | Evidence pack and remediation register |

## 22. Phase 2 acceptance criteria

| Acceptance criterion | Result |
|---|---|
| Authentication, authorization, STS and IAM policy concepts explained | PASS |
| Workforce federation and permission-set matrix defined | PASS |
| JIT and break-glass patterns documented | PASS |
| Least-privilege policy standards and example documented | PASS |
| GitHub OIDC pattern and trust restrictions documented | PASS |
| EKS Pod Identity pattern and role separation documented | PASS |
| Terraform plan/apply identity separation documented | PASS |
| Cross-account access model documented | PASS |
| KMS key catalogue and policy model documented | PASS |
| Secrets Manager retrieval and rotation model documented | PASS |
| Console and CLI validation guidance included | PASS |
| Terraform patterns and repository structure included | PASS |
| Monitoring, testing, troubleshooting, cost and recovery considerations included | PASS |
| Decisions and validation register included | PASS |
| Standalone Phase 2 Markdown chapter produced | PASS |

**Completion boundary:** The documentation scope has been reviewed as a standalone artifact, technical references checked against current official AWS guidance, and the acceptance record finalized. Phase 2 is COMPLETED for the Meridian reference-design documentation. No AWS resources, permission sets, roles, KMS keys, secrets or EKS associations have been deployed. Real-company adoption still requires identity, security, legal/compliance and service-owner validation.

## 23. Completion checklist

- [x] Preserve the exact Phase 2 name and sequence.
- [x] Use Meridian's account topology and `us-east-1` / `us-west-2` Region pair.
- [x] Preserve the blueprint's human permission-set intent.
- [x] Document JIT production and break-glass access.
- [x] Document OIDC, EKS Pod Identity and cross-account role patterns.
- [x] Define the KMS key catalogue and Secrets Manager workflow.
- [x] Include console, CLI, Terraform and repository examples.
- [x] Include monitoring, testing, troubleshooting, cost and recovery.
- [x] Record ADRs and validation gates.
- [x] Final technical review and acceptance sign-off for the Meridian reference chapter.
- [x] Update Master Progress Tracker to COMPLETED.
- [ ] Deploy controls in an authorized AWS environment (separate implementation activity; not required to complete this documentation phase).

## 24. Knowledge-check questions

1. What is the difference between authentication and authorization?
2. Why are temporary STS credentials preferred over IAM user access keys?
3. What is the difference between a role trust policy and a permission policy?
4. Why does an SCP not grant permission?
5. Why does a permission set assignment not guarantee an API call will succeed?
6. What is the purpose of SCIM in the workforce identity flow?
7. Why is JIT production access preferable to permanent SRE administrator access?
8. How should break-glass access differ from normal access?
9. Why must GitHub OIDC trust restrict the `sub` claim?
10. How does EKS Pod Identity isolate one microservice from another?
11. Why should Terraform plan and apply use separate roles?
12. What is required for cross-account KMS access?
13. What is the role of a KMS key policy?
14. Why can deleting a KMS key make backups unrecoverable?
15. Why is secret rotation an application integration concern?
16. What can IAM Access Analyzer help identify?
17. Why must negative authorization tests be part of acceptance?

## 25. Practical exercises

1. Draw the human identity flow from corporate IdP to an IAM Identity Center role session.
2. Design a permission set for a developer who owns only the catalogue service in `dev`.
3. Write a trust policy that allows one protected GitHub repository branch to assume a plan role.
4. Compare a broad shared pod role with one EKS Pod Identity role per microservice.
5. Build an access matrix for `orders`, `catalogue` and `payments`; mark every forbidden data path.
6. Explain why an orders role needs both an IAM policy and a valid KMS authorization path to decrypt its database secret.
7. Design a JIT access request and evidence record for a production incident.
8. Write a runbook for a failed Secrets Manager rotation.
9. Create a KMS key deletion pre-checklist that protects retained backups.
10. Design five negative tests proving that `prod-apps` cannot access `prod-payments` data.

## 26. Official references

AWS and GitHub documentation checked on 2026-12-18. Re-check service behavior, APIs, provider schemas, supported Regions and release compatibility before implementation.

- AWS IAM security best practices: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
- AWS IAM policy evaluation and least privilege: https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started-reduce-permissions.html
- Temporary security credentials: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html
- IAM Identity Center permission sets: https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html
- IAM Identity Center session duration: https://docs.aws.amazon.com/singlesignon/latest/userguide/howtosessionduration.html
- IAM Identity Center session behavior and revocation: https://docs.aws.amazon.com/singlesignon/latest/userguide/authconcept.html
- Revoke active permission-set sessions: https://docs.aws.amazon.com/singlesignon/latest/userguide/revoke-user-permissions.html
- EKS Pod Identity association: https://docs.aws.amazon.com/eks/latest/userguide/pod-id-association.html
- EKS Pod Identity role trust policy: https://docs.aws.amazon.com/eks/latest/userguide/pod-id-role.html
- EKS Pod Identity agent setup and EKS Auth connectivity: https://docs.aws.amazon.com/eks/latest/userguide/pod-id-agent-setup.html
- EKS Pod Identity restrictions and credential flow: https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html
- GitHub Actions OIDC with AWS: https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws
- AWS KMS key access and permissions: https://docs.aws.amazon.com/kms/latest/developerguide/control-access.html
- AWS KMS IAM policy best practices: https://docs.aws.amazon.com/kms/latest/developerguide/iam-policies-best-practices.html
- AWS KMS cross-account key access: https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html
- AWS Secrets Manager resource policies: https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access_resource-policies.html
- Secrets Manager encryption and KMS permissions: https://docs.aws.amazon.com/secretsmanager/latest/userguide/security-encryption.html
- CloudTrail organization trails: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-concepts.html
- IAM Access Analyzer best practices: https://aws.github.io/aws-security-services-best-practices/guides/access-analyzer/

---

## 27. Phase 2 status

**PHASE 2 – IAM AND SECURITY FOUNDATION: COMPLETED**

**Document:** `Phase-2-IAM-and-Security-Foundation.md`  
**Version:** 1.1  
**Date:** 2026-12-18  
**Next phase:** Phase 3 – Network Architecture

The Phase 2 documentation acceptance criteria are satisfied for the Meridian reference architecture. This is completion of the documentation phase only. It is not proof of deployed controls, a PCI assessment, SOC 2 attestation or a real company's approved security policy. The real-company adoption gates remain open until validated by the appropriate identity, security, legal/compliance, service and business owners.
