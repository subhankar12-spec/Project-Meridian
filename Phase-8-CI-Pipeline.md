# Phase 8 – CI Pipeline

**Project:** Meridian Commerce Platform  
**Phase:** 8 of 18  
**Status:** Documentation chapter – complete; implementation validation pending  
**Primary source:** *Production AWS Platform Blueprint: Infra and DevOps for a 10M-User Commerce Company*, Section 9, “Repositories and CI” (PDF pages 56–61).  
**Related phases:** Phase 4 – Terraform Foundation; Phase 5 – Compute Platform (EKS); Phase 7 – Containerisation; Phase 9 – Application Deployment Architecture; Phase 10 – CD and GitOps.

> **Scope and evidence note**  
> This chapter documents the Phase 8 CI scope. It does not claim that GitHub Enterprise, Actions Runner Controller (ARC), IAM roles, ECR repositories, workflows, scanners, signatures or attestations have been deployed or tested. Account IDs, repository identifiers, role ARNs, runner labels, action versions, policy thresholds and service-specific commands are examples or implementation inputs until confirmed in the target organisation.
>
> The Meridian blueprint is the architectural source of truth. Additional implementation guidance is labelled as a recommendation or validation item rather than attributed to the blueprint. Current GitHub, AWS and Sigstore documentation should be rechecked before implementation because product features and action versions change.

---

## 1. Purpose and scope

Continuous Integration (CI) answers a question for every proposed source change: **is this change sufficiently tested and secure, and if it is, what exact signed artifact did the pipeline produce?** The pipeline provides repeatable evidence about source, dependencies, build inputs, tests, container image, SBOM and signature.

For Meridian, CI is deliberately separated from Continuous Delivery (CD):

1. A developer opens a pull request or merges a change.
2. CI checks source quality, tests, dependencies and security.
3. On an eligible merge to the protected default branch, CI builds the container image once.
4. CI pushes the image to the approved ECR repository, records its digest, generates an SBOM, signs the digest and attaches an SBOM attestation.
5. CI requests a change to the GitOps repository by opening a pull request that records the immutable image digest.
6. Argo CD later observes and reconciles the approved GitOps change. That deployment process belongs to Phase 10.

CI must not hold Kubernetes cluster credentials, execute `kubectl apply` against production, or independently decide that an image is deployed. It creates and attests the artifact and proposes a GitOps change. This separation makes the source-to-artifact and artifact-to-deployment audit trails independently reviewable.

### 1.1 In scope

- GitHub organisation and repository conventions relevant to CI.
- Branch protection, rulesets, CODEOWNERS and pull-request checks.
- Reusable GitHub Actions workflows in `platform-ci`.
- Build/test/lint/coverage and security gates.
- GitHub-to-AWS OIDC federation and least-privilege ECR roles.
- Ephemeral ARM64 self-hosted runners on EKS through ARC.
- Container build, registry cache, ECR push and digest capture.
- SBOM generation, image signing and attestations.
- Artifact retention, provenance, traceability and GitOps pull-request hand-off.
- Failure handling, monitoring, operational ownership, validation and exercises.

### 1.2 Out of scope

- Dockerfile and image construction standards already defined in Phase 7 (consumed here, not redesigned).
- Kubernetes manifests, Helm values and runtime resource configuration (Phase 9).
- Argo CD reconciliation, canary/blue-green rollout, production deployment and rollback orchestration (Phase 10).
- Full observability platform implementation (Phase 11), although CI emits logs and metrics that later observability work can collect.
- Terraform infrastructure provisioning in general (Phase 4); this chapter defines the CI workflow interfaces and required AWS permissions only.

## 2. Meridian CI architecture baseline

The blueprint specifies approximately 60 repositories in one GitHub Enterprise Cloud organisation named `meridian`:

| Repository group | Blueprint inventory | CI relevance |
|---|---|---|
| Services | Approximately 45 service repositories (for example `orders`, `catalogue`, `cart`, `identity`, `gateway`, `payments`) | Each service owns application code and a small workflow caller; CODEOWNERS assigns squad ownership. |
| Web and mobile | `storefront-web`, `ios-app`, `android-app`, `bff-web`, `bff-mobile` | Reuse common quality and security conventions; build platform-specific artifacts where applicable. |
| Infrastructure | `infra-modules`, `infra-live`, `infra-bootstrap`, `infra-policy` | Terraform CI follows Phase 4's plan/policy workflow and separate role model; it is not the service-image pipeline. |
| Platform | `platform-ci`, `platform-charts`, `platform-gitops`, `platform-addons` | `platform-ci` owns reusable workflows; `platform-gitops` is the deployment desired-state repository. |
| Documentation | `runbooks`, `adr` | Reviewed and versioned like code. |

The polyrepo model allows 14 squads to release independently. The cost of duplicated workflow code is reduced by the shared `platform-ci` repository. A service repository's workflow file should remain a small caller rather than containing a copy of the entire pipeline.

### 2.1 Logical flow

```mermaid
flowchart TD
    A[Developer commit / pull request] --> B[GitHub branch rules and CODEOWNERS]
    B --> C[Reusable platform-ci workflow]
    C --> D[Unit / integration tests, lint, coverage]
    C --> E[CodeQL, dependency scan, secret scan]
    D --> F{All required checks pass?}
    E --> F
    F -- No --> G[Fail checks; report findings]
    F -- Yes, PR --> H[Required status checks; reviewer merges]
    F -- Yes, protected main --> I[OIDC assume service-specific ECR role]
    I --> J[Build ARM64 image once]
    J --> K[Push immutable commit-SHA tag to ECR]
    K --> L[Capture ECR image digest]
    L --> M[Generate CycloneDX SBOM]
    M --> N[Cosign sign digest and attest SBOM]
    N --> O[Publish build metadata / artifacts]
    O --> P[Open PR to platform-gitops with digest]
    P --> Q[Phase 10: Argo CD reconciliation after approval]
```

The diagram intentionally stops at the GitOps pull request. A successful CI run is not equivalent to a successful deployment.

### 2.2 One build, one artifact identity

The blueprint states that the image is built once and the same digest is promoted through environments and both Regions. The Git commit SHA is useful as a human-readable traceability tag; the OCI digest is the authoritative content identity.

- **Commit SHA tag:** links a registry reference to a source revision, e.g. `orders:4a1c...`.
- **Image digest:** identifies the exact OCI manifest/content, e.g. `orders@sha256:...`.
- **Promotion:** changes the GitOps desired-state reference to the same digest; it must not rebuild the image for staging, production or DR.
- **Mutable cache tag:** a separate BuildKit cache reference may be updated by subsequent builds; it is not a release identity and must not be deployed.

A tag is a name, not a cryptographic guarantee that the bytes will never change. ECR release repositories should use immutable tags and deployments should record digests, consistent with Phase 7.

## 3. Repository governance and branch protection

The blueprint's main-branch controls are:

- Pull request required.
- One approval for ordinary repositories; two approvals for `prod-payments` code and `infra-live`.
- CODEOWNERS review.
- Required status checks.
- Linear history.
- Signed commits.
- No force pushes.
- No administrator bypass.
- Organisation rulesets applied consistently so newly created repositories inherit the baseline.

### 3.1 Example CODEOWNERS

The exact team slugs must be confirmed in the Meridian GitHub organisation.

```text
# Example: .github/CODEOWNERS
*                         @meridian/platform-reviewers
/.github/                 @meridian/platform-engineering
/Dockerfile                @meridian/platform-engineering
/infra/                   @meridian/cloud-foundation
/src/payments/             @meridian/payments-squad @meridian-security
```

CODEOWNERS is a review-routing mechanism, not a replacement for branch protection. Configure the ruleset to require code-owner approval where appropriate. Confirm that the CODEOWNERS file itself is protected against unauthorised modification.

### 3.2 Required status checks

Use stable, descriptive job names that do not change on every reusable-workflow refactor. Example required checks:

- `ci / test` – unit tests and required integration tests.
- `ci / lint` – formatter, linter and static quality checks.
- `ci / codeql` – supported-language static analysis.
- `ci / dependency-scan` – dependency vulnerability and policy evaluation.
- `ci / secret-scan` – secret detection.
- `ci / build-policy` – Dockerfile and image policy checks where configured.

Do not make an optional or skipped job a required check without understanding GitHub's status semantics. Confirm check names and workflow behaviour in a pilot repository before rolling out an organisation-wide ruleset.

### 3.3 Pull request event safety

Treat source code in a pull request as untrusted until reviewed. Do not grant pull-request workflows AWS push roles, production secrets or privileged runner access. Avoid using `pull_request_target` to check out and execute untrusted PR code in a privileged context. Fork PRs should run only the restricted validation workload, without write tokens or AWS credentials.

## 4. Reusable workflow design

`platform-ci` is the central implementation of the service CI standard. A service repository contains a small caller and passes only controlled inputs such as service name, language and service tier.

### 4.1 Service repository caller

Illustrative caller for `orders`:

```yaml
# orders/.github/workflows/ci.yml
name: ci

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  service-ci:
    uses: meridian/platform-ci/.github/workflows/service-ci.yml@v4
    with:
      service: orders
      language: java
      tier: 0
```

The blueprint's example grants `id-token: write` and `pull-requests: write` at the caller. A least-privilege implementation should grant permissions at the narrowest job that needs them. The test and security jobs do not need AWS OIDC. Only the protected-branch build/sign job needs `id-token: write` for AWS role assumption and, separately, the identity token required for keyless signing. The GitOps PR job receives only the narrowly scoped GitHub permission it needs.

The `@v4` reference mirrors the blueprint's versioned reusable-workflow interface. For production, pin third-party actions and reusable workflows to reviewed full commit SHAs where feasible, and use automation to propose controlled updates. If an organisation elects to use a signed immutable release tag, document the trust and update process; a movable tag alone is not an immutable supply-chain boundary.

### 4.2 Reusable workflow contract

Example input contract:

```yaml
# platform-ci/.github/workflows/service-ci.yml
name: service-ci

on:
  workflow_call:
    inputs:
      service:
        type: string
        required: true
      language:
        type: string
        required: true
      tier:
        type: number
        required: true
```

Validate inputs before using them in shell commands, registry paths or role names. Prefer an explicit allow-list for `language` and a repository-to-service mapping over accepting arbitrary strings. Do not interpolate untrusted pull-request content directly into shell scripts. Use environment variables and quoted arguments where shell execution is required.

### 4.3 Workflow versioning

- Publish reusable-workflow changes through reviewed pull requests in `platform-ci`.
- Maintain a changelog and compatibility notes.
- Use a stable release reference for consumers.
- Test a new workflow version against representative Java, Go, Node.js and Python services before broad adoption.
- Roll out breaking changes through a new major version (for example `v5`) rather than silently changing the contract.
- Keep a documented rollback to the last known-good workflow reference.

## 5. CI job model and quality gates

The blueprint shows three main jobs: `test`, `security`, and `build-and-sign`, followed by a GitOps promotion job. Jobs should be independent where possible, but artifact publication must wait for all required validation gates.

### 5.1 Test job

The test job should run deterministic checks appropriate to the service:

1. Checkout the exact commit.
2. Set up the approved language toolchain using a centrally maintained action.
3. Restore dependencies using lockfiles and trusted caches.
4. Run unit tests.
5. Run required component or integration tests against disposable dependencies or controlled test services.
6. Enforce coverage and quality thresholds approved by the owning team.
7. Upload test reports and coverage summaries for the retention period defined by policy.

Example service-level commands from the blueprint are `make test` (unit tests plus coverage gate) and `make lint`. These commands are conventions; each repository must implement and document them. A green test job means the configured checks passed; it does not prove the absence of defects.

### 5.2 Lint and static quality

Typical checks include:

- Language formatter in check-only mode.
- Language-specific linter and compiler warnings policy.
- Unit-test and coverage gate.
- YAML and workflow linting.
- Dockerfile linting and policy checks.
- Terraform formatting/validation in infrastructure repositories (Phase 4 pipeline boundary).
- Dependency lockfile consistency.

Keep formatting and quality checks reproducible. CI should not silently modify source and commit changes back to the developer's branch.

### 5.3 CodeQL / SAST

The blueprint uses GitHub CodeQL for static application security testing. CodeQL analyses supported languages and publishes code-scanning alerts. Configure language coverage and query suites to match the repository; a single generic configuration may not detect every framework-specific issue.

Recommended process:

- Enable CodeQL for each supported service language.
- Use pull-request analysis for timely feedback and default-branch analysis for ongoing coverage.
- Treat severity thresholds and accepted-risk exceptions as security policy decisions.
- Assign an owner and expiry date to accepted findings.
- Keep security findings visible in GitHub code scanning and the organisation's security reporting process.

CodeQL product availability and licensing depend on the GitHub plan and enabled security products. Verify the Meridian Enterprise Cloud entitlement before rollout.

### 5.4 Software composition analysis (SCA)

SCA evaluates direct and transitive dependencies for known vulnerabilities, licensing constraints and policy violations. The blueprint specifies `make sca`; it does not prescribe a particular SCA vendor or complete policy configuration.

The platform team and security team must select and approve:

- Supported package ecosystems and lockfile formats.
- Vulnerability intelligence source and refresh frequency.
- Severity and exploitability thresholds.
- Whether reachability or runtime context affects prioritisation.
- License allow/deny policy and exception process.
- Treatment of development-only dependencies.
- Suppression ownership, evidence and expiry.

A scanner finding should be evaluated against the exact dependency version and the service's usage. Do not convert all scanner output into an unconditional block without a defined severity policy; equally, do not permit indefinite unowned suppressions.

### 5.5 Secret detection

The blueprint uses Gitleaks for secrets in source. Run secret detection on pull requests and default-branch changes, and enable repository or organisation-level secret scanning/push protection where licensed and configured.

If a real credential is detected:

1. Treat it as compromised, even if the commit is reverted.
2. Revoke or rotate the credential at the source system.
3. Determine whether it was used and investigate audit logs.
4. Remove it from current source and follow the approved history-cleanup procedure if required.
5. Record the incident and add regression coverage to prevent recurrence.

Do not store AWS access keys, database passwords, API tokens, signing private keys or production secrets in GitHub repository variables, workflow files, Docker build arguments or container images. Use GitHub OIDC for AWS and Secrets Manager for application secrets at runtime.

### 5.6 Build gate policy

The build-and-sign job runs only for a protected merge to `main` after `test` and `security` have succeeded. The following must be true before publication:

- Source commit is the expected protected-branch commit.
- Required tests, lint and security checks succeeded.
- Dockerfile and base-image policy checks passed.
- Build inputs are controlled and reproducible to the extent supported by the toolchain.
- The job is running on an approved trusted runner pool.
- AWS role assumption is scoped to the expected repository and branch/environment.
- Only the approved ECR repository can be written by the role.

A failed gate must prevent image publication and GitOps promotion. Emergency exceptions require an explicit, time-bounded approval and audit record; they must not be implemented as hidden `continue-on-error` settings.

## 6. AWS authentication using GitHub OIDC

The blueprint explicitly prohibits long-lived AWS access keys in CI. Each eligible GitHub Actions job requests a GitHub OIDC token and exchanges it for short-lived AWS credentials by assuming an IAM role through STS.

### 6.1 Trust boundary

The OIDC trust relationship must constrain at least:

- Issuer: `https://token.actions.githubusercontent.com`.
- Audience: `sts.amazonaws.com`.
- Subject (`sub`): the exact repository and permitted branch or GitHub Environment.
- Role: a service-specific role, not a shared administrator role.

The blueprint example binds `repo:meridian/orders:ref:refs/heads/main` and stores the role in the shared-services account where ECR is located. A branch-specific subject is appropriate when the workflow runs directly from `main`; if a GitHub Environment is used, the subject format changes and the trust policy must match the actual token claims. Test the claim values before applying the trust policy broadly.

Illustrative Terraform trust policy (replace account-specific details):

```hcl
resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
}

resource "aws_iam_role" "ci_orders_ecr_push" {
  name = "ci-orders-ecr-push"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Federated = aws_iam_openid_connect_provider.github.arn
      }
      Action = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com"
          "token.actions.githubusercontent.com:sub" = "repo:meridian/orders:ref:refs/heads/main"
        }
      }
    }]
  })
}
```

The OIDC provider is account-scoped. Reuse or create it according to the account bootstrap standard; do not create duplicate providers in an ad hoc manner. The role trust policy, not merely the existence of the provider, is the critical repository/branch restriction.

### 6.2 ECR push policy

The blueprint grants the service role ECR authorization-token access and upload/push actions on one named repository. The exact permissions must be validated against the current ECR API operations and the selected build/push action. A representative policy is:

```hcl
resource "aws_iam_role_policy" "ci_orders_ecr_push" {
  name = "orders-ecr-push"
  role = aws_iam_role.ci_orders_ecr_push.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["ecr:GetAuthorizationToken"]
        Resource = "*"
      },
      {
        Effect = "Allow"
        Action = [
          "ecr:BatchCheckLayerAvailability",
          "ecr:InitiateLayerUpload",
          "ecr:UploadLayerPart",
          "ecr:CompleteLayerUpload",
          "ecr:PutImage",
          "ecr:BatchGetImage"
        ]
        Resource = "arn:aws:ecr:us-east-1:123456789012:repository/orders"
      }
    ]
  })
}
```

This is a starting policy, not a guarantee that every selected build, cache, signing or attestation operation is covered. Test the actual workflow and add only required actions. Separate cache-repository permissions if cache storage is a distinct repository. Do not grant `ecr:*`, repository deletion, IAM administration or broad account access to a service build role.

### 6.3 Pull-request roles

The blueprint says pull requests from branches receive a different read-only role. Keep PR validation separated from the main-branch publisher:

- PR test jobs do not need AWS credentials in the normal case.
- If a PR genuinely needs private dependency or registry access, use a separate read-only role with tightly controlled trust and no push actions.
- Do not issue the publisher role to arbitrary PR branches.
- Never expose secrets to untrusted fork workflows.

### 6.4 Workflow credential exchange

Illustrative job fragment:

```yaml
permissions:
  contents: read
  id-token: write

steps:
  - name: Configure AWS credentials
    uses: aws-actions/configure-aws-credentials@v4 # pin reviewed SHA in production
    with:
      role-to-assume: arn:aws:iam::123456789012:role/ci-orders-ecr-push
      aws-region: us-east-1
      role-session-name: gha-orders-${{ github.run_id }}

  - name: Verify assumed identity
    run: aws sts get-caller-identity
```

`id-token: write` allows the job to request an OIDC token; it does not itself grant AWS permissions. AWS authorisation comes from the assumed role's trust and permission policies. Keep `permissions` minimal and avoid workflow-wide write permissions when a single job needs them.

## 7. Runner architecture: ephemeral Graviton runners on EKS

The blueprint chooses self-hosted Linux ARM64 runners using Actions Runner Controller (ARC) on EKS, backed by Graviton Spot nodes in the shared-services account. It estimates roughly 400 pipeline runs per day and states that self-hosted runners are selected for cost and private-resource reachability. Those figures are blueprint planning assumptions, not measured usage or proven cost savings.

### 7.1 Runner lifecycle

- Use ephemeral runners: one runner instance/pod accepts one job and is destroyed afterwards.
- Provision runners on demand through the approved ARC design.
- Use ARM64 nodes to match the production Graviton build target.
- Separate runner pools by trust level and workload class.
- Do not execute untrusted fork code on privileged self-hosted runners.
- Forward runner application and controller logs to durable external storage before relying on ephemeral cleanup.
- Keep runner images minimal, patched and version-controlled.

GitHub documents that ephemeral runners receive one job and are then deregistered; the operator must still remove the underlying runner environment and preserve logs externally. Ephemeral lifecycle reduces cross-job persistence but does not make untrusted code safe. Isolation, IAM and network boundaries remain necessary.

### 7.2 Security controls

1. Dedicated runner node groups or capacity pools in the shared-services EKS environment.
2. No host-level access to production worker nodes or payment workloads.
3. Pod-level resource requests/limits and restrictive security context.
4. Network egress allow-listing for GitHub, package registries, ECR, STS and approved build dependencies.
5. No inbound access from application workloads to runner pods.
6. No shared writable Docker socket between unrelated jobs; use an approved isolated BuildKit/build service pattern.
7. Short-lived AWS credentials only in the job that publishes the image.
8. Runner teardown after every job; periodic reconciliation for orphaned runner pods and registrations.
9. Separate untrusted PR validation from trusted main-branch publishing.
10. Audit ARC controller changes, runner image changes and runner scale events.

### 7.3 Spot capacity and fallback

Spot interruption can terminate a runner during a job. The pipeline should tolerate retry and requeue:

- Do not store the only copy of build outputs on runner-local storage.
- Persist test reports and build metadata as workflow artifacts.
- Make jobs idempotent where possible.
- Configure runner scale and queue alerts.
- Decide whether a controlled on-demand fallback pool is permitted; this is an implementation decision not specified by the blueprint.
- Avoid silently switching to a different architecture or toolchain on fallback.

### 7.4 Runner sizing and capacity

Do not size the fleet from the blueprint's approximate 400 daily runs alone. Measure concurrent jobs, duration distribution, memory/CPU use, build cache hit rate, queue wait time, Spot interruption rate and integration-test needs. Establish separate capacity for tests and image builds if they have materially different resource profiles.

## 8. Build and publish the container image

Phase 7 defines the Dockerfiles, approved base images, non-root runtime, BuildKit secrets, ARM64 target and ECR repositories. Phase 8 orchestrates those build definitions.

### 8.1 Build once on ARM64

The blueprint defaults to `linux/arm64` because Meridian production runs on Graviton. Do not maintain a multi-architecture matrix without a concrete service requirement. If a service needs `amd64`, record and approve the exception and test its runtime placement separately.

Use the service's approved Dockerfile and build context. Build from the exact checked-out commit. Avoid injecting secrets as Docker `ARG` or `ENV`; use BuildKit secret mounts as defined in Phase 7.

### 8.2 ECR login and Buildx

Illustrative build-and-push step:

```yaml
- uses: aws-actions/amazon-ecr-login@v2 # pin reviewed SHA in production

- uses: docker/setup-buildx-action@v3 # pin reviewed SHA in production

- id: push
  uses: docker/build-push-action@v6 # pin reviewed SHA in production
  with:
    context: .
    file: ./Dockerfile
    push: true
    platforms: linux/arm64
    tags: 123456789012.dkr.ecr.us-east-1.amazonaws.com/orders:${{ github.sha }}
    cache-from: type=registry,ref=123456789012.dkr.ecr.us-east-1.amazonaws.com/orders:cache
    cache-to: type=registry,ref=123456789012.dkr.ecr.us-east-1.amazonaws.com/orders:cache,mode=max
    provenance: true
```

This example is illustrative. The Phase 7 registry design may use a dedicated cache repository or a separate cache tag. Confirm repository mutability and cache write permissions before use. A mutable cache reference must not be confused with an immutable release tag.

The blueprint's sample sets `sbom: false` in Buildx and generates the CycloneDX SBOM separately with Syft. This chapter retains that explicit Syft/CycloneDX path to match the blueprint. Buildx provenance output is shown as an optional build metadata enhancement; confirm compatibility and policy before enabling it in the target pipeline.

### 8.3 Capture and validate the digest

The build action exposes the pushed digest as a job output. Treat it as required data:

```yaml
outputs:
  digest: ${{ steps.push.outputs.digest }}
```

Construct the immutable image reference from the fixed repository and returned digest:

```bash
IMAGE_URI="123456789012.dkr.ecr.us-east-1.amazonaws.com/orders@${IMAGE_DIGEST}"
printf 'image=%s\n' "$IMAGE_URI" >> "$GITHUB_OUTPUT"
```

Before signing or handing off the image, validate that:

- The digest is present and has the expected `sha256:` form.
- The repository is the expected service repository.
- The tag maps to the intended source revision.
- ECR can resolve the digest.
- The image platform is `linux/arm64`, unless an approved exception exists.

Do not accept a digest string from an untrusted PR input. It must originate from the trusted build/push result.

### 8.4 Build cache

Registry-backed BuildKit cache reduces repeated dependency and compilation work. The blueprint estimates a typical Java build around three minutes and Go under two minutes; treat these as illustrative targets, not SLAs. Actual duration depends on dependency downloads, cache hit rate, test suite, runner capacity, image layers and network performance.

Cache controls:

- Separate cache references by service and architecture.
- Restrict cache write access to trusted build jobs.
- Do not allow untrusted PR builds to poison a trusted release cache.
- Expire cache data under a documented retention policy.
- Monitor cache hit/miss and build duration.
- Ensure cache contents never become the deployment identity; only the image digest does.

## 9. SBOM generation and image signing

The blueprint specifies Syft to generate a CycloneDX JSON SBOM and Cosign to sign the image digest and attach the SBOM as an attestation. The objective is to bind the image artifact to evidence of its contents and the CI identity that produced it.

### 9.1 SBOM basics

A Software Bill of Materials (SBOM) is a machine-readable inventory of software components included in an artifact. It can include package names, versions, package identifiers and dependency relationships depending on ecosystem and scanner support.

Meridian's blueprint selects CycloneDX for the image SBOM. The CI job should:

1. Pull or inspect the exact pushed image by digest.
2. Run Syft against that digest.
3. Emit CycloneDX JSON.
4. Validate that the file is non-empty and parseable.
5. Retain a copy as a CI artifact according to policy.
6. Attach the SBOM as an OCI registry attestation associated with the same image digest.

Example:

```bash
IMAGE_URI="123456789012.dkr.ecr.us-east-1.amazonaws.com/orders@${IMAGE_DIGEST}"
syft "$IMAGE_URI" -o cyclonedx-json > sbom.cdx.json

# Basic integrity checks; use an approved JSON/schema validator in production.
test -s sbom.cdx.json
jq -e '.bomFormat == "CycloneDX"' sbom.cdx.json >/dev/null
```

SBOM completeness depends on the scanner, package ecosystem, image contents and metadata available. An SBOM is not proof that the image is vulnerability-free.

### 9.2 Keyless Cosign signing

The blueprint uses Cosign keyless signing with the GitHub Actions OIDC identity. In keyless signing, the workflow obtains a short-lived certificate tied to an OIDC identity; Sigstore transparency infrastructure records the signing event. The image is signed by digest, not merely by a mutable tag.

Illustrative commands (tool versions and registry support must be validated):

```bash
IMAGE_URI="123456789012.dkr.ecr.us-east-1.amazonaws.com/orders@${IMAGE_DIGEST}"

cosign sign --yes "$IMAGE_URI"
cosign attest --yes \
  --type cyclonedx \
  --predicate sbom.cdx.json \
  "$IMAGE_URI"
```

The signing step needs the OIDC identity token. Keep `id-token: write` limited to the signing job. Do not create a long-lived Cosign private key and store it as a repository secret when using the blueprint's keyless approach.

### 9.3 Signature verification

A signature's existence is not enough. A verifier must validate:

- The image digest being verified is exactly the digest being deployed.
- The certificate identity matches the expected repository and workflow identity.
- The OIDC issuer is the expected GitHub issuer.
- The signing workflow is an approved version and protected ref/environment.
- The signature/attestation verifies against the configured trust roots and transparency evidence.
- The SBOM attestation subject matches the same image digest.

Illustrative verification command; replace identity with the exact expected certificate identity for the production workflow:

```bash
cosign verify "$IMAGE_URI" \
  --certificate-identity-regexp='^https://github.com/meridian/platform-ci/.*$' \
  --certificate-oidc-issuer='https://token.actions.githubusercontent.com'
```

Use a precise identity expression based on the actual certificate identity, not a broad wildcard that trusts every workflow in the organisation. The exact identity depends on whether the signing workflow executes in the service repository or a reusable workflow context; inspect a real certificate from a pilot run before finalising policy.

For attestation verification, configure the expected predicate type and signer identity, then validate the statement subject digest. The command-line syntax and predicate-type options should be checked against the deployed Cosign version.

### 9.4 ECR vulnerability scanning

The blueprint describes ECR scan-on-push with enhanced scanning through Amazon Inspector and continuous findings. Current ECR enhanced scanning can scan operating-system and programming-language package vulnerabilities and can be configured for continuous or scan-on-push coverage using repository filters.

CI should not assume that a successful push means a scan has completed. Define the scan integration and gating model:

- Whether CI waits for an initial scan result or relies on asynchronous Inspector findings.
- Which severities block publication or GitOps promotion.
- Whether exploitability, reachability or exception metadata changes the decision.
- How newly disclosed CVEs in already-published images trigger re-evaluation.
- Who owns remediation and exception expiry.

ECR/Inspector scanning complements SCA and SBOM generation; it does not replace source scanning, dependency policy or signature verification.

## 10. Artifact management and traceability

The image is the primary release artifact. CI must preserve enough metadata to reconstruct the path from source commit to image digest and GitOps pull request.

### 10.1 Required metadata

For every release build, record at least:

| Field | Purpose |
|---|---|
| GitHub organisation/repository | Identifies source owner. |
| Commit SHA | Exact source revision. |
| Workflow name and reusable-workflow version/ref | Identifies pipeline logic. |
| Workflow run ID and URL | Audit and troubleshooting reference. |
| Service name and release tier | Service ownership and criticality. |
| Build timestamp | Event correlation; not artifact identity. |
| Builder/runner architecture | Confirms ARM64 or approved exception. |
| Base-image digest(s) | Links build to approved Phase 7 base images. |
| ECR repository and image digest | Immutable artifact identity. |
| SBOM location/checksum | Identifies generated component inventory. |
| Signature/attestation identity | Proves which workflow identity signed/attested. |
| Scan result and policy decision | Evidence of release gates. |
| GitOps pull-request URL and target environment | Handoff to CD. |

Avoid putting secrets or sensitive environment configuration in build metadata.

### 10.2 Retention and lifecycle

Set retention separately for:

- ECR release images and their signatures/attestations.
- Build cache images.
- SBOM and provenance artifacts.
- Test reports and coverage outputs.
- Runner logs and workflow logs.
- GitHub Actions workflow artifacts.

Retention must preserve every image digest currently referenced by GitOps, plus the approved rollback window and DR requirements. Do not expire an image merely because its commit tag is old. Phase 7 defines ECR lifecycle and replication concerns; CI must provide the release metadata and references needed to protect in-use images.

### 10.3 Artifact promotion contract

The CI output contract to later phases is:

```yaml
service: orders
source_commit: 4a1c...example
image_repository: 123456789012.dkr.ecr.us-east-1.amazonaws.com/orders
image_digest: sha256:... 
platform: linux/arm64
sbom_format: cyclonedx-json
signature: cosign-keyless
attestation: cyclonedx
scan_policy: passed
```

Values above are examples. The GitOps repository should record the repository and digest separately; a deployment must not use the `cache` tag or a mutable `latest` tag.

## 11. GitOps hand-off boundary

The blueprint's CI process ends by opening a pull request in `platform-gitops`. This PR updates the service image digest for the target environment. The CI workflow does not directly modify a live cluster.

Illustrative desired-state file:

```yaml
# platform-gitops/apps/orders/values-dev.yaml
image:
  repository: 123456789012.dkr.ecr.us-east-1.amazonaws.com/orders
  digest: sha256:9f2c...e41a
```

The blueprint says development is bumped automatically and can auto-merge after policy checks; staging is bumped after development has remained healthy for 15 minutes and smoke tests pass. These are blueprint CD/promotion behaviours. Their implementation belongs in Phase 10, not in the CI chapter. Phase 8 documents only the CI-produced digest and pull-request interface.

### 11.1 GitOps PR permissions

The GitOps PR mechanism should use a narrowly scoped GitHub App or token with access only to the required repository and branch operations. Do not reuse AWS ECR credentials as GitHub credentials. Avoid a broad personal access token. Protect the GitOps repository with its own ruleset, CODEOWNERS and required checks.

### 11.2 No cluster credentials in CI

The blueprint's separation is explicit: CI never holds cluster credentials. Do not add EKS kubeconfig retrieval, `kubectl apply`, Helm deployment or Argo CD administrative credentials to the service CI workflow. The GitOps repository change is the hand-off; Argo CD performs reconciliation later.

## 12. Example end-to-end reusable workflow (illustrative)

The following is a teaching skeleton showing the job dependencies and artifact identity. It is not a drop-in production workflow. Pin all third-party actions to reviewed immutable commit SHAs, validate current action inputs, split permissions per job, and fill in service-specific test commands and organisation policy before use.

```yaml
name: service-ci

on:
  workflow_call:
    inputs:
      service:
        type: string
        required: true
      language:
        type: string
        required: true

permissions:
  contents: read

jobs:
  test:
    runs-on: [self-hosted, linux, arm64, ephemeral]
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - name: Set up approved toolchain
        uses: meridian/platform-ci/.github/actions/setup-language@v4
        with:
          language: ${{ inputs.language }}
      - name: Unit and integration tests
        run: make test
      - name: Lint
        run: make lint

  security:
    runs-on: [self-hosted, linux, arm64, ephemeral]
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - name: Initialise CodeQL
        uses: github/codeql-action/init@v3
      - name: Analyse with CodeQL
        uses: github/codeql-action/analyze@v3
      - name: Dependency scan
        run: make sca
      - name: Secret scan
        uses: gitleaks/gitleaks-action@v2

  build-and-sign:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: [test, security]
    runs-on: [self-hosted, linux, arm64, ephemeral]
    permissions:
      contents: read
      id-token: write
    outputs:
      digest: ${{ steps.push.outputs.digest }}
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/ci-orders-ecr-push
          aws-region: us-east-1
      - uses: aws-actions/amazon-ecr-login@v2
      - uses: docker/setup-buildx-action@v3
      - id: push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          platforms: linux/arm64
          tags: 123456789012.dkr.ecr.us-east-1.amazonaws.com/orders:${{ github.sha }}
          cache-from: type=registry,ref=123456789012.dkr.ecr.us-east-1.amazonaws.com/orders:cache
          cache-to: type=registry,ref=123456789012.dkr.ecr.us-east-1.amazonaws.com/orders:cache,mode=max
      - name: Install approved Syft and Cosign versions
        run: |
          echo "Install from the organisation's pinned tool distribution."
          echo "Do not curl an unverified latest binary in production."
      - name: Generate SBOM and sign digest
        env:
          IMAGE_DIGEST: ${{ steps.push.outputs.digest }}
        run: |
          set -euo pipefail
          IMAGE_URI="123456789012.dkr.ecr.us-east-1.amazonaws.com/orders@${IMAGE_DIGEST}"
          syft "$IMAGE_URI" -o cyclonedx-json > sbom.cdx.json
          test -s sbom.cdx.json
          cosign sign --yes "$IMAGE_URI"
          cosign attest --yes --type cyclonedx --predicate sbom.cdx.json "$IMAGE_URI"
      - name: Upload SBOM artifact
        uses: actions/upload-artifact@v4
        with:
          name: orders-sbom-${{ github.sha }}
          path: sbom.cdx.json
          if-no-files-found: error

  gitops-pr:
    needs: build-and-sign
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - name: Open GitOps pull request with immutable digest
        env:
          IMAGE_DIGEST: ${{ needs.build-and-sign.outputs.digest }}
        run: |
          echo "Call the approved GitOps PR automation with service and digest."
          echo "Use a narrowly scoped GitHub App identity; no cluster credentials."
```

**Important limitations of this skeleton:** it demonstrates the dependency graph, not a fully hardened workflow. In a real implementation, split CodeQL init/build/analyze correctly for the selected languages; ensure the CodeQL action has the necessary permissions; validate reusable-workflow permission inheritance; use a restricted PR runner pool; use a separate GitOps App token; install tools from verified pinned sources; capture and upload all required evidence; and ensure the image repository is derived from a validated service mapping rather than arbitrary caller input. The example's static `orders` role/repository must become a reviewed per-service mapping or controlled reusable-workflow input.

## 13. CI security model and threat scenarios

CI is a privileged software supply-chain system. A compromised workflow can publish malicious images under a trusted repository identity. Protect the pipeline as production infrastructure.

| Threat | Example | Primary controls |
|---|---|---|
| Malicious pull request | PR modifies workflow to exfiltrate secrets | No secrets or AWS push role in PR jobs; restricted runner pool; branch protection; avoid privileged `pull_request_target`. |
| OIDC trust overreach | Any branch or repository can assume publisher role | Exact `aud` and `sub` conditions; one role per service; trust-policy tests; CloudTrail review. |
| Compromised third-party action | Action update executes attacker code | Pin action SHA; review updates; minimise permissions; use trusted actions and organisation allow-list. |
| Runner persistence | Job leaves credential or malware for next job | Ephemeral one-job runners; teardown; clean images; no shared workspace; log forwarding. |
| Cache poisoning | Untrusted build writes cache used by release | Separate trust domains and cache write roles; immutable release image; verify final digest. |
| Dependency compromise | Malicious upstream package | Lockfiles; SCA; trusted package sources; review updates; SBOM; rebuild and revoke affected artifacts. |
| Artifact substitution | Tag points to different image later | Immutable release tags; capture digest; sign by digest; deploy by digest. |
| Signing identity misuse | Unexpected workflow signs image | Keyless identity verification; precise certificate identity and issuer; protect workflow file and ref. |
| Over-privileged GitOps bot | Token can alter unrelated repositories | GitHub App scoped to `platform-gitops`; limited permissions; audit events. |
| Payment boundary violation | Payments workflow pushes to shared repository without approval | Dedicated account/role/repository decision; payment-specific approvals; no cross-account trust until approved. |

### 13.1 Payment workload boundary

The blueprint has a dedicated `prod-payments` account and EKS cluster. Phase 7 records that the final ECR boundary for payment images needs explicit approval (central shared-services ECR versus a payments-account registry). CI must not silently resolve this ambiguity.

Before enabling payment image publication, obtain an architecture/security decision covering:

- Registry account and Region ownership.
- Cross-account push/pull trust, if any.
- KMS key ownership and access.
- ECR replication and DR requirements.
- Payment-specific reviewer count and approval rules.
- Whether payment build runners require a separate trust/capacity pool.
- Audit and evidence retention requirements.

Until approved, treat payment publication as blocked or governed by a separately approved interim design. Do not infer that the central `orders` role pattern is automatically valid for payments.

## 14. Operational design and support

### 14.1 Pipeline ownership

| Component | Primary owner | Responsibilities |
|---|---|---|
| Service workflow caller and `Makefile` contract | Service squad | Tests, lint, service-specific checks, ownership and remediation. |
| `platform-ci` reusable workflows | Platform engineering | Shared pipeline logic, action pinning, release versions, compatibility and support. |
| GitHub rulesets / organisation controls | GitHub organisation administrators and security | Repository baseline, permissions, branch controls and audit. |
| ARC and runner infrastructure | Platform engineering | Runner lifecycle, capacity, patching, isolation, logs and cost. |
| OIDC provider and IAM roles | Cloud foundation / security | Trust conditions, least privilege, role review and CloudTrail monitoring. |
| ECR and image scanning | Platform / cloud security | Repository policy, scan configuration, retention, replication and findings. |
| SBOM/signature policy | Product security / platform | Tool versions, trusted identity, verification requirements and exceptions. |
| GitOps PR automation | Platform delivery team | Digest update PR, GitHub App permissions and hand-off contract. |

### 14.2 Metrics

At minimum, collect:

- Workflow success/failure rate by repository and job.
- Queue wait time and job duration percentiles.
- Build duration and cache hit ratio.
- Runner utilisation, pending jobs, scale events and Spot interruption rate.
- Test failure and flaky-test rate.
- SAST/SCA/secret findings by severity and age.
- ECR push failures and image scan latency.
- SBOM generation and signature/attestation failure rate.
- GitOps PR creation latency and failure rate.
- Cost per successful build and cost by runner pool.

These are CI operational metrics. The platform-wide dashboards and alerting system are covered in Phase 11.

### 14.3 Alerts and runbooks

Create runbooks for:

- No eligible runner capacity / jobs stuck in queue.
- ARC controller unavailable or runner pods failing to register.
- OIDC `AssumeRoleWithWebIdentity` failure.
- ECR login, upload or repository-policy failure.
- Image digest missing or malformed.
- ECR scan delayed or policy-blocking finding.
- Syft SBOM generation failure.
- Cosign certificate, signature or attestation failure.
- GitOps PR creation failure or conflicting change.
- Compromised action, runner or signing identity.

A signature or security-gate failure should fail closed for release publication. A GitOps PR automation outage may leave a valid signed artifact in ECR, but it must not trigger a direct deployment workaround.

## 15. Failure handling and troubleshooting

| Symptom | Likely cause | Investigation | Safe response |
|---|---|---|---|
| Workflow cannot assume AWS role | Wrong OIDC audience/subject, wrong account provider, branch/environment mismatch | Inspect job event/ref, token claims in a safe diagnostic path, IAM trust policy and CloudTrail STS event | Correct the exact trust condition; do not broaden to `repo:meridian/*`. |
| `AccessDenied` on ECR push | Missing ECR upload action, wrong repository ARN, resource policy denial | Inspect assumed role, IAM evaluation, repository policy and CloudTrail | Add only the missing action on the intended repository. |
| ECR login succeeds but push fails | Repository missing, wrong Region, immutable tag collision, network issue | Check account/Region/repository, tag and ECR events | Use a new commit tag or correct target; never overwrite a release tag. |
| Build runs on amd64 | Runner architecture or Buildx platform configuration incorrect | Inspect `uname -m`, Buildx builder and pushed manifest | Correct runner/build platform; rebuild and produce a new digest. |
| Cache unavailable | Cache tag/repository missing, policy or network problem | Inspect cache reference, ECR permissions and BuildKit logs | Allow safe cold build; repair cache separately. Do not publish unvalidated output. |
| Tests pass locally but fail in CI | Toolchain drift, missing dependency, environment/time assumption | Compare lockfiles, runtime versions, environment and test logs | Make dependencies explicit and tests deterministic. |
| CodeQL job fails | Unsupported language/build mode, workflow configuration or permissions | Inspect CodeQL logs and language setup | Fix language-specific setup; do not suppress analysis silently. |
| SCA blocks build | Vulnerable or disallowed dependency | Identify package/version, reachability, severity and fix availability | Upgrade or use a time-limited documented exception. |
| Gitleaks detects a token | Secret committed to source or generated output | Identify secret type and exposure scope | Revoke/rotate first; then clean source/history under incident procedure. |
| Syft cannot inspect image | Wrong image reference, auth or unsupported image format | Confirm digest, registry login and tool version | Fix access or build; do not substitute an SBOM from a different tag. |
| Cosign signing fails | Missing OIDC permission, unsupported identity flow, network or registry write issue | Inspect token permission, certificate issuance, registry and transparency-log connectivity | Retry only after diagnosing; never disable signing to ship. |
| Signature verification fails | Wrong digest, identity mismatch, issuer mismatch or missing signature | Verify exact digest and certificate identity/issuer | Block promotion; investigate provenance and identity. |
| GitOps PR not created | Bot permission, branch protection or API failure | Inspect GitHub App installation, repo permission and workflow logs | Repair narrowly scoped permission; keep deployment unchanged until PR is reviewed. |
| Runner pod remains after job | ARC lifecycle or cleanup failure | Inspect ARC resources and GitHub runner registration | Quarantine and remove orphan safely; investigate why teardown failed. |

## 16. Cost and efficiency

The blueprint chooses Graviton Spot-backed self-hosted runners because of its estimated CI volume and private-resource reachability. The actual economics must be measured. Include:

- EKS control-plane and runner-node costs attributable to CI.
- Spot interruption and retry waste.
- ECR image storage, cache storage, transfer and replication.
- Build/test duration and concurrency.
- GitHub Enterprise and Actions usage charges under the applicable contract.
- Artifact and log retention storage.
- Security scanning and related service costs.

Optimise by using reusable workflows, dependency caching, BuildKit registry cache, right-sized runner pools, parallel independent checks and avoiding unnecessary full builds. Do not weaken tests, security gates, signature verification or provenance to reduce build time. Revisit the hosted-versus-self-hosted choice with measured utilisation and cost data.

## 17. Implementation sequence

The following sequence is a proposed implementation order consistent with the blueprint; it is not evidence that the work has been performed.

1. Confirm GitHub Enterprise organisation, repository inventory, teams and service ownership.
2. Approve branch rulesets, CODEOWNERS patterns and required status checks.
3. Create/validate `platform-ci` and define workflow input/output contracts.
4. Pilot one non-payment service (`orders`) using GitHub-hosted or isolated non-privileged validation runners.
5. Implement test, lint, CodeQL, SCA and secret-scan jobs and verify required checks.
6. Provision ARC/ephemeral ARM64 runner capacity in the shared-services EKS account; validate isolation and logging.
7. Configure GitHub OIDC provider and a service-specific ECR role through Terraform.
8. Test PR read-only boundaries and main-branch push-role restrictions.
9. Build the Phase 7 Dockerfile for `linux/arm64`; push an immutable commit-SHA tag to ECR.
10. Capture and validate the digest; confirm ECR scan behaviour.
11. Generate CycloneDX SBOM with Syft; sign image digest and attest SBOM with Cosign.
12. Independently verify signature identity, issuer, image digest and SBOM subject.
13. Configure release metadata retention and ECR lifecycle/replication protections.
14. Implement the GitOps PR hand-off using a narrowly scoped GitHub App.
15. Test failure paths, runner interruption, compromised dependency response and rollback to a previously retained digest.
16. Obtain security/platform sign-off and onboard remaining services in controlled waves.
17. Resolve the payment registry and runner boundary before enabling payment image publication.

## 18. Validation and acceptance criteria

### 18.1 Functional acceptance

- [ ] Service workflow caller is small and uses the approved reusable workflow.
- [ ] Supported language setup and `make test` / `make lint` contracts work for pilot services.
- [ ] Required checks appear on pull requests and branch protection blocks unapproved merges.
- [ ] CodeQL, SCA and secret scanning run and publish actionable results.
- [ ] A failed required check prevents image publication.
- [ ] Only protected-branch builds can assume the ECR publisher role.
- [ ] Build produces an ARM64 image from the approved Phase 7 Dockerfile.
- [ ] Image is pushed to the correct ECR repository with immutable commit-SHA tag.
- [ ] Workflow captures and validates the image digest.
- [ ] Syft produces a valid CycloneDX SBOM for that exact digest.
- [ ] Cosign signs that digest and attaches the SBOM attestation.
- [ ] Independent verification confirms expected signer identity and OIDC issuer.
- [ ] GitOps PR records the exact digest and no CI job accesses Kubernetes credentials.
- [ ] Existing referenced and rollback images survive lifecycle policy evaluation.

### 18.2 Security acceptance

- [ ] No long-lived AWS credentials exist in GitHub secrets or workflow files.
- [ ] OIDC trust pins exact repository and branch/environment subject.
- [ ] ECR publisher role can write only to its approved service repository (and separately approved cache location).
- [ ] PR validation cannot assume the publisher role.
- [ ] Third-party actions and reusable workflows have a controlled pin/update process.
- [ ] Untrusted PR code cannot execute on the trusted publishing runner pool.
- [ ] Runners are ephemeral and runner logs are preserved externally.
- [ ] Secrets are never placed in Docker build arguments, image layers or build logs.
- [ ] Signatures and attestations are verified by exact digest and expected identity.
- [ ] Payment-specific registry and runner boundary is approved before payment release workflows are enabled.

### 18.3 Operational acceptance

- [ ] Runner queue, capacity, job duration and failure metrics are available.
- [ ] Runbooks exist for OIDC, ECR, runner, scan, SBOM, signing and GitOps failures.
- [ ] Artifact, SBOM, workflow-log and image retention policies are approved.
- [ ] ECR scan configuration and finding response are tested.
- [ ] Build cache is isolated from untrusted PR jobs.
- [ ] Pilot service owners and platform support owners are documented.
- [ ] No live deployment or production validation is claimed without evidence.

## 19. Practical exercises

### Exercise A – Reusable workflow caller

Create a sample `orders` workflow caller and a reusable `service-ci.yml` workflow. Run tests and lint on a pull request. Change the reusable workflow version and document how the service adopts or rolls back the change.

### Exercise B – OIDC trust restriction

In a non-production AWS account, configure a GitHub OIDC provider and a read-only test role. Prove that the intended repository/ref can assume it and an unrelated repository or branch cannot. Inspect CloudTrail STS events. Do not use production credentials.

### Exercise C – ECR least privilege

Create a test ECR repository and a service-specific publisher role. Push a test ARM64 image from the protected branch. Demonstrate that the role cannot push to another repository or delete the repository.

### Exercise D – Runner lifecycle

Run a job on an ephemeral ARM64 runner. Confirm that the runner deregisters and its pod is removed after one job. Verify that logs remain available externally. Test the restricted path for untrusted pull requests.

### Exercise E – Digest and SBOM integrity

Build an image, record its digest, generate CycloneDX with Syft, and verify that the SBOM subject corresponds to the exact image. Change a tag and explain why the digest remains the deployment identity.

### Exercise F – Cosign signing and verification

Sign the image digest using keyless signing in a test workflow. Verify with the expected certificate identity and OIDC issuer. Deliberately test a wrong identity and a different digest; both must fail verification.

### Exercise G – GitOps hand-off

Use a test GitOps repository and a narrowly scoped GitHub App to open a pull request that updates only the service image digest. Confirm that the CI workflow does not access an EKS API or deploy a workload.

### Exercise H – Failure injection

In a non-production environment, deliberately remove one ECR permission, interrupt a runner, introduce a vulnerable test dependency and cause a signature verification mismatch. Capture the failure evidence and document the safe recovery path.

## 20. Knowledge check

1. Why does Meridian keep CI and CD separate, and where does CI stop?
2. Why is `platform-ci` preferable to copying a complete workflow into every service repository?
3. What does `id-token: write` permit, and what does it not permit by itself?
4. Why must the AWS OIDC trust policy constrain both audience and subject?
5. Why should a pull-request workflow not receive the ECR publisher role?
6. Why are ephemeral runners useful, and what security risk remains even when a runner is ephemeral?
7. Why is `linux/arm64` the default build platform?
8. What is the difference between a commit-SHA image tag and an image digest?
9. Why must the same digest be promoted instead of rebuilding for each environment?
10. What does an SBOM tell an operator, and what does it not prove?
11. Why does a valid Cosign signature still require identity and issuer verification?
12. Why are ECR vulnerability scanning, SCA and CodeQL complementary rather than interchangeable?
13. Why must a mutable BuildKit cache reference never be used as a deployment image reference?
14. Why does CI open a GitOps PR instead of using `kubectl` to deploy?
15. What unresolved decision must be approved before enabling the payment image pipeline?

## 21. Phase 8 completion summary and hand-off

Phase 8 documents the Meridian CI pipeline from source commit through test/security gates, container build, ECR push, digest capture, SBOM generation, signing/attestation and GitOps pull-request hand-off.

**Phase 8 documentation completion does not mean** that GitHub organisation settings, reusable workflows, ARC runners, IAM roles, ECR policies, scanners, SBOMs, signatures or GitOps automation have been deployed, tested or production-approved. Those remain implementation and acceptance activities.

### Handoff to Phase 9

Phase 9 – Application Deployment Architecture consumes the CI artifact contract:

- ECR repository URI.
- Immutable image digest.
- Target platform (`linux/arm64` by default).
- Signature and SBOM attestation evidence.
- Source commit and build metadata.
- Runtime configuration and secret references (defined in later application/runtime architecture, not embedded in the image).

Phase 9 will define Helm/Kubernetes manifests, namespaces, resource limits, ConfigMaps, Secrets and deployment strategies. Phase 10 will own Argo CD/GitOps reconciliation and progressive delivery. CI remains the producer of a verified artifact and GitOps change request.

**Next roadmap phase:** Phase 9 – Application Deployment Architecture.

---

## 22. References

### Meridian primary source

- *Production AWS Platform Blueprint: Infra and DevOps for a 10M-User Commerce Company*, Section 9 – “Repositories and CI”, PDF pages 56–61: repository layout, branch protection, GitHub OIDC, reusable workflows, ARC/Graviton runners, ECR build, Syft, Cosign, digest promotion and GitOps PR hand-off.
- Blueprint Section 8.5 – Supply-chain security, PDF page 53: ECR scanning, Cosign signatures, SBOM attestation and admission verification context.
- Blueprint Section 5 – Terraform at scale, PDF pages 30–36: repository and CI infrastructure conventions; Phase 4 remains the infrastructure-pipeline reference.
- `README.md`: repository navigation, scope and documentation roadmap.
- `Phase-15-End-to-End-Implementation-Roadmap.md`: the 18-phase sequence and end-to-end delivery gates.
- `Phase-7-Containerisation.md`: approved image/Dockerfile/ECR hand-off and unresolved payment registry boundary.

### Current external technical references

- GitHub – Configuring OpenID Connect in AWS: https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws
- GitHub – Secure use reference for GitHub Actions: https://docs.github.com/en/actions/reference/security/secure-use
- GitHub – Self-hosted runners: https://docs.github.com/en/actions/reference/runners/self-hosted-runners
- GitHub – CodeQL code scanning: https://docs.github.com/en/code-security/concepts/code-scanning/codeql/codeql-code-scanning
- AWS – Amazon ECR enhanced image scanning: https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning-enhanced.html
- AWS – Amazon ECR image scanning: https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html
- AWS – Configure AWS Credentials GitHub Action: https://github.com/aws-actions/configure-aws-credentials
- Sigstore – Cosign: https://github.com/sigstore/cosign
- Sigstore – CI quickstart: https://docs.sigstore.dev/quickstart/quickstart-ci/
- GitHub – Artifact attestations action: https://github.com/actions/attest
- Anchore – Syft: https://github.com/anchore/syft

Revalidate all action versions, GitHub Enterprise entitlements, ARC compatibility, AWS IAM permissions, ECR scan behaviour, Cosign/Syft versions and attestation verification commands before implementation.
