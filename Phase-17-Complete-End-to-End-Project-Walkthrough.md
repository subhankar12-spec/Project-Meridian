# Phase 17 – Complete End-to-End Project Walkthrough

**Project:** Meridian Commerce Platform  
**Roadmap:** Phase 17 of exactly 18 (Phase 0–Phase 17); final phase  
**Status:** Documentation completed; implementation and live validation remain outstanding  
**Primary Region:** `us-east-1`  
**DR Region:** `us-west-2`  
**Example service:** `wishlist` – Java/Spring Boot Tier 2 API, owned by the Engagement squad  
**Architecture baseline:** AWS multi-account landing zone; dedicated `prod-payments` account/cluster; three-AZ production EKS; Graviton/ARM64; Terraform/Terragrunt; GitHub Actions OIDC; ECR immutable digests; Syft SBOM and Cosign; Argo CD dual hubs; Argo Rollouts; AMP, Managed Grafana, CloudWatch, OpenSearch/S3, ADOT/OpenTelemetry and Tempo.

> **Purpose.** This final chapter joins the earlier architecture chapters into one traceable change: a developer changes the Wishlist API, infrastructure is reviewed and provisioned, CI builds and attests an immutable artifact, GitOps promotes that artifact, Argo CD deploys it, Argo Rollouts shifts traffic gradually, customer requests travel through the edge and private network to EKS and Aurora, telemetry verifies health, and the team rolls back safely if the release violates its guardrails.
>
> The commands, identifiers, hashes, account numbers, outputs and resource sizes below are illustrative. Replace them with approved Meridian account IDs, repository names, service contracts, environment values and deployed versions. This is an executable-style reference, not evidence that these operations have been run in AWS.

---

## 1. The scenario and the end state

The Engagement squad owns a new Tier 2 service named `wishlist`. A signed-in customer can save or remove a product. The service stores the current wishlist in its own Aurora PostgreSQL schema/database boundary and publishes a `wishlist.item-added.v1` event to Amazon MSK after a successful write. It does not process payment-card data and does not run in the dedicated payments account. Any payment interaction remains behind the separately owned payments service boundary.

The change for this walkthrough adds an optional `source` field to the item-added event and a corresponding API response field. The change must be backward compatible: existing consumers ignore the additional field, the database migration is additive, and the API contract continues to support the previous client version.

### 1.1 Target outcome

At the end of the walkthrough:

- A reviewed application commit is traceable to a GitHub Actions run.
- Required tests and security checks pass.
- A multi-platform/ARM64-compatible image is stored in ECR and referenced by digest, not a mutable tag.
- The image has a generated SBOM and a verifiable Cosign signature/attestation.
- Infrastructure changes are separately reviewed and applied through Terraform/Terragrunt.
- GitOps contains the desired environment configuration; Argo CD reconciles it.
- Argo Rollouts advances through controlled traffic percentages only when analysis passes.
- Customer traffic follows the private-origin edge design and reaches healthy pods.
- Metrics, logs and traces connect the customer request to its service and dependencies.
- A failed release can be aborted and the previous known-good digest restored without improvising changes in the Kubernetes API.

### 1.2 End-to-end system picture

```text
Developer workstation
   | git commit / pull request
   v
GitHub: meridian/wishlist
   | reusable platform-ci workflow
   | tests + SAST + SCA + secret scan + contract/migration checks
   v
Build and attest
   | ARM64 OCI image -> ECR immutable repository
   | image digest + Cosign signature + CycloneDX SBOM attestation
   v
Pull request to platform-gitops
   | digest and environment values reviewed
   v
Argo CD hub (argocd-nonprod / argocd-prod)
   | ApplicationSet -> cluster application
   v
Argo Rollouts + AWS Load Balancer Controller
   | 5% -> 25% -> 50% -> 100%, analysis at each gate
   v
Route 53 -> CloudFront + WAF + Shield
   | CloudFront VPC origin; no public application ALB
   v
Internal ALB (3 AZs) -> target group -> ready Wishlist pods on EKS
   |                                      |
   |                                      +-> Aurora PostgreSQL via RDS Proxy
   |                                      +-> MSK event topic
   v
Customer response                         Async consumers

Telemetry: OTel SDK / ADOT -> AMP, CloudWatch, OpenSearch/S3, Tempo -> Grafana/Alertmanager -> PagerDuty/Slack
```

The service path above is simplified: Route 53 resolves the public application hostname to CloudFront; CloudFront applies edge protections and uses the configured VPC origin to reach the internal ALB. The ALB targets pod IPs through the AWS Load Balancer Controller. Network policies, security groups, IAM Pod Identity and account boundaries constrain each hop.

---

## 2. Before touching code: identify ownership and contracts

The service catalogue entry is the operational index. It must identify the owner squad, service tier, repository, production cluster(s), dashboard, runbook, on-call service, SLO and dependencies. The catalogue record is not decorative metadata; incident responders use it to route pages and locate operational evidence.

Example `catalog-info.yaml`:

```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: wishlist
  annotations:
    grafana/dashboard-selector: service=wishlist
    backstage.io/techdocs-ref: dir:.
spec:
  type: service
  lifecycle: production
  owner: squad-engagement
  system: shopping
  tier: "2"
```

The actual PagerDuty/service catalogue integration identifier should be populated from the real service record rather than copied from an example. `CODEOWNERS` should require the Engagement squad for application changes and platform/security reviewers for protected configuration paths.

### 2.1 Contracts to freeze before implementation

| Contract | Example for Wishlist | Required review |
|---|---|---|
| API | `POST /api/v1/wishlist/items`, `DELETE /api/v1/wishlist/items/{productId}` | OpenAPI compatibility and authentication |
| Event | `wishlist.item-added.v1` | Schema compatibility, key, partitioning, retention, ownership |
| Database | Wishlist-owned tables and additive migration | Lock duration, backfill, rollback/forward-fix plan |
| Identity | Customer identity from trusted auth context | Never trust caller-supplied customer ID without authorization |
| Secrets | `prod/wishlist/db` in Secrets Manager | External Secrets mapping and least-privilege role |
| SLO | Tier-specific availability and latency objectives | Product/SRE approval and traffic volume assumptions |
| Data classification | Customer-linked commerce data | Retention, encryption, deletion and privacy review |

A production change must not invent an event schema, database topology or SLO threshold. The values in this chapter illustrate the workflow; authoritative contracts live in the service repository and approved ADRs.

### 2.2 Pre-flight checks

- Confirm the target environment/account/Region and the service owner.
- Confirm the change does not cross into the payment data boundary.
- Check open incidents, change freezes, SLO error-budget policy and dependency health.
- Check the current production digest and last known-good release.
- Confirm the migration is compatible with both old and new application versions.
- Confirm the runbook, dashboard and rollback owner are linked from the catalogue.

---

## 3. Step 1 – Developer changes the application

The developer branches from the protected default branch and makes a small, reviewable change.

```bash
git clone git@github.com:meridian/wishlist.git
cd wishlist
git switch -c feat/item-event-source
```

Illustrative application behaviour:

```java
public record AddWishlistItemRequest(String productId, String source) {}

public record WishlistItemAddedEvent(
    String eventId,
    String customerId,
    String productId,
    String source,
    Instant occurredAt,
    int schemaVersion
) {}
```

The service should obtain `customerId` from the validated authentication principal, validate the product identifier and permitted `source` values, persist the change transactionally, and publish an event using the agreed delivery pattern. If the database write and Kafka publish cannot share a transaction, use a transactional outbox or another explicitly approved reliability pattern; do not assume that two independent network calls are atomic.

### 3.1 Database migration discipline

Use expand-and-contract:

1. Add nullable column or compatible structure.
2. Deploy code that can read both old and new forms.
3. Backfill in bounded, observable batches if required.
4. Switch writes after compatibility is confirmed.
5. Remove old structure only in a later separately approved change.

A migration must have a bounded lock strategy, expected duration, query plan review, backup/PITR posture and a forward-fix plan. Avoid destructive DDL in the same release that first introduces a new field. For PostgreSQL, index creation on a busy table may require `CONCURRENTLY`; validate the exact migration framework and transaction behaviour before use.

### 3.2 Local checks

```bash
make test
make lint
make sca
make contract-test
make migration-lint
```

The commands represent the repository's standard Makefile targets. The actual implementation may use Maven/Gradle tasks. Tests should cover API validation, authorization, idempotency, event serialization, database access, retry behaviour and backwards compatibility.

Commit with a meaningful message:

```bash
git add src/ db/ api/
git commit -m "feat(wishlist): add source to item-added event"
git push -u origin feat/item-event-source
```

---

## 4. Step 2 – Pull request and continuous integration

Open a pull request against the protected default branch. The repository calls a centrally maintained reusable workflow so that squads do not fork security and build logic.

Illustrative `.github/workflows/ci.yml`:

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
  pull-requests: write
  id-token: write
jobs:
  service-ci:
    uses: meridian/platform-ci/.github/workflows/service-ci.yml@v4
    with:
      service: wishlist
      language: java
      tier: 2
    secrets: inherit
```

### 4.1 Required checks

| Check | What it proves | Failure handling |
|---|---|---|
| Unit tests | Core logic behaves as expected | Fix code; no bypass for normal merge |
| Integration tests | Database and dependency interactions | Reproduce in ephemeral/test environment |
| Contract tests | API/event compatibility | Version contract or coordinate consumer migration |
| Migration lint | Migration safety rules | Revise migration and obtain data-owner review |
| SAST / CodeQL | Source-level security findings | Fix or formally disposition according to policy |
| SCA | Vulnerable dependencies and licences | Upgrade, mitigate or approved exception |
| Secret scan | No credentials committed | Revoke exposed secret immediately; remove from history as policy requires |
| Container checks | Base image and package risk | Rebuild from approved patched base |
| Policy checks | Required labels, ownership and configuration | Correct metadata/policy violation |

The workflow should use least-privilege GitHub permissions and OIDC role assumption. Do not store long-lived AWS access keys in GitHub secrets. The OIDC trust policy must constrain the repository, workflow and permitted branch/environment claims. PR jobs should not receive production deployment permissions.

### 4.2 Review and merge gate

Require CODEOWNERS approval, successful checks, no unresolved blocking comments and a green dependency/contract check. A platform reviewer is required for shared platform interfaces; security approval is required for security-sensitive changes. Merge only after the pull request is an auditable change record.

After merge, the main-branch workflow creates the release artifact. It does not directly mutate production workloads.

---

## 5. Step 3 – Build, scan, sign and publish the immutable artifact

The build runs on an approved Linux ARM64 runner (or a controlled multi-architecture build process). Meridian's production compute is Graviton/ARM64, so the published image must include a compatible `linux/arm64` manifest. If a service must support other architectures, publish and test a multi-platform OCI index.

Illustrative build commands:

```bash
docker buildx build \
  --platform linux/arm64 \
  --tag "$ECR_REPOSITORY:$GITHUB_SHA" \
  --push .

IMAGE="$ECR_REPOSITORY@sha256:<resolved-digest>"
syft "$IMAGE" -o cyclonedx-json > sbom.cdx.json
cosign sign --yes "$IMAGE"
cosign attest --yes --type cyclonedx \
  --predicate sbom.cdx.json "$IMAGE"
```

The digest must be captured from the registry/build output, not guessed from the tag. The tag is useful for human navigation; the digest is the immutable deployment identity.

### 5.1 Artifact provenance record

Record at least:

- Source repository and commit SHA.
- GitHub Actions workflow and run URL/ID.
- Builder identity and build timestamp.
- ECR repository, Region and image digest.
- Base image digest and build parameters.
- Vulnerability scan result and exception references.
- SBOM location/digest and Cosign signature/attestation identity.
- Target architecture and release metadata.

The production admission policy should verify the expected trusted signer/identity and required attestations. A signature proves an identity signed an artifact; it does not prove that the code is safe or that every vulnerability is absent. Policy must evaluate provenance and scan results as separate controls.

### 5.2 Registry promotion

Use ECR immutable repositories and cross-account/Region replication as designed. Promote the same digest through dev, staging and production; do not rebuild independently for each environment. Verify that the digest exists in the target Region/account and that signatures/attestations are available to the verifier before deployment.

---

## 6. Step 4 – Provision or change infrastructure through Terraform

Application delivery and infrastructure delivery are separate reviewed flows. The service squad declares approved inputs in `infra-live`; reusable modules in `infra-modules` define the resources. Terragrunt orders dependent stacks and the remote state backend provides locking and encryption.

Example service stack location:

```text
infra-live/
  prod-apps/
    us-east-1/
      60-services/
        wishlist/
          terragrunt.hcl
```

Illustrative inputs (module interface is representative):

```hcl
inputs = {
  service      = "wishlist"
  squad        = "engagement"
  tier         = 2
  namespace    = "wishlist"
  cluster_name = "prod-apps-use1"

  database = {
    engine       = "aurora-postgresql"
    readers      = 1
    storage_class = "approved-default"
  }

  ecr_repository = true
  pod_identity = {
    kafka_produce = ["wishlist.item-added.v1"]
    secrets       = ["prod/wishlist/db"]
  }
}
```

This example intentionally omits engine versions, subnet IDs, instance sizes and numeric capacities: those must come from the approved module contract and capacity decision, not from a copied tutorial value.

### 6.1 Infrastructure PR pipeline

```text
Pull request
  -> terraform fmt / validate
  -> Terragrunt dependency and module source checks
  -> Checkov / tfsec or approved IaC scan
  -> Conftest / OPA policy checks
  -> Infracost estimate and budget threshold
  -> terraform plan (saved and attached to PR)
  -> platform/data/security review as applicable
  -> merge to protected branch
  -> environment-approved apply role
  -> post-apply outputs and drift evidence
```

The reviewer inspects every stateful resource and every replacement. A plan that destroys/recreates an Aurora cluster, KMS key, MSK cluster, production VPC, or other stateful/critical resource is a stop condition until a separately approved migration plan exists. Never treat `terraform apply -auto-approve` as an ordinary production shortcut.

### 6.2 What the stack owns

Depending on the service and shared module boundaries, the stack may create or configure:

- ECR repository settings and repository policy.
- Namespace/service account integration and EKS Pod Identity association.
- IAM role scoped to the exact secret and MSK topic operations.
- Secrets Manager metadata and KMS access policy (secret values managed through approved secret process).
- Aurora database/schema resources or references to shared database infrastructure.
- MSK topic configuration through the approved data-platform workflow.
- Security group rules and network policy inputs.
- Service catalogue metadata and cost allocation tags.

Shared EKS clusters, VPCs, central logging, Argo CD hubs and platform add-ons are not recreated by a service stack. The service team consumes the paved road; the platform team owns the shared substrate.

### 6.3 Post-apply verification

Verify Terraform state and AWS APIs show the expected resources, tags, encryption, access policies and network boundaries. Confirm the service role cannot read another squad's secret or produce to an unrelated topic. Confirm no payment account permissions were introduced. Keep the plan, approvals, apply logs and resulting resource identifiers as change evidence.

---

## 7. Step 5 – Configure GitOps desired state

The application repository owns code. The infrastructure repository owns cloud resources. The `platform-gitops` repository owns Kubernetes desired state. This separation makes the release auditable and prevents CI jobs from imperatively applying production manifests.

Illustrative layout:

```text
platform-gitops/
  apps/
    wishlist/
      base.yaml
      values-dev-use1.yaml
      values-stage-use1.yaml
      values-prod-use1.yaml
      values-prod-use2.yaml
```

Base configuration:

```yaml
service: wishlist
tier: 2
replicas:
  min: 3
  max: 20
resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    memory: 1Gi
ports:
  - name: http
    port: 8080
probes:
  readiness:
    path: /health/ready
  liveness:
    path: /health/live
autoscaling:
  cpuTarget: 60
rollout:
  strategy: canary
  steps: [5, 25, 50, 100]
```

Production values pin the immutable digest:

```yaml
image:
  repository: 123456789012.dkr.ecr.us-east-1.amazonaws.com/wishlist
  digest: sha256:<approved-image-digest>
env:
  KAFKA_TOPIC: wishlist.item-added.v1
```

The account ID and digest above are placeholders. The actual manifest schema must match the approved golden-path chart. Secrets are referenced, not committed. Do not put passwords, tokens or private keys in Git.

### 7.1 ApplicationSet and Argo CD reconciliation

The production Argo CD hub watches the approved GitOps repository. An ApplicationSet generates the application for eligible cluster labels and paths. The generated application is constrained by an AppProject: permitted source repositories, destination clusters/namespaces and resource kinds are explicit. The payments application boundary is separate and must not be reachable through the Wishlist AppProject.

Useful read-only checks:

```bash
argocd app list --selector service=wishlist
argocd app get prod-apps-use1-wishlist
argocd app diff prod-apps-use1-wishlist
kubectl -n argocd get applications
```

Expected state is that the application is generated for the intended cluster, points to the reviewed Git revision, and reports a meaningful sync/health state. If no application appears, inspect ApplicationSet selectors, repository path, cluster labels and repo-server cache before editing a live object.

### 7.2 Promotion policy

A release advances dev → staging → production only after the required test and approval gates. Production Region promotion is controlled and sequential according to the service's rollout/DR design. The same image digest is promoted; environment-specific configuration is the only intended difference. Production promotion requires service owner approval and any required platform/security/data approvals.

---

## 8. Step 6 – Argo CD deploys and Argo Rollouts controls exposure

Argo CD reconciles the Git desired state. Argo Rollouts controls progressive traffic exposure. The AWS Load Balancer Controller and ALB integration must be validated with the exact deployed controller and Rollouts versions; the blueprint's traffic-weighting example is an architectural pattern, not a guarantee of compatibility across arbitrary versions.

### 8.1 Deployment progression

1. Argo CD detects the GitOps commit.
2. It applies the workload, service, rollout and configuration resources in the defined sync-wave order.
3. Admission policy checks image provenance/signature and required security policy.
4. Pods are scheduled onto eligible ARM64 nodes, receive workload identity, retrieve secrets and pass readiness checks.
5. Rollouts sends a small percentage of traffic to the new ReplicaSet.
6. Analysis queries AMP/Prometheus for service-level indicators and minimum request volume.
7. If analysis succeeds, the controller advances; if it fails or is inconclusive, the rollout pauses/aborts according to policy.

Illustrative rollout concept:

```yaml
strategy:
  canary:
    steps:
      - setWeight: 5
      - pause: { duration: 5m }
      - analysis:
          templates:
            - templateName: wishlist-canary-health
      - setWeight: 25
      - pause: { duration: 10m }
      - analysis:
          templates:
            - templateName: wishlist-canary-health
      - setWeight: 50
      - pause: { duration: 10m }
      - analysis:
          templates:
            - templateName: wishlist-canary-health
      - setWeight: 100
```

Durations and percentages are starting examples only. Low-volume services need a minimum sample count or an alternate synthetic/contract signal. A missing metric must not be interpreted as zero errors and therefore a healthy canary.

### 8.2 Analysis signals

Evaluate at least:

- HTTP 5xx/error ratio by service, version and AZ.
- p95/p99 latency against the service SLO and agreed threshold.
- Request count/minimum sample volume.
- Pod restarts, OOM kills, readiness failures and CPU throttling.
- Database connection saturation, query latency and errors.
- Kafka producer failures and consumer lag where the change affects events.
- Business outcome: successful wishlist additions and unexpected rejection rate.
- Dependency health and synthetic request result.

Do not rely on CPU alone. A service can have low CPU and still be broken due to database locks, dependency timeouts, bad authorization or a malformed response.

### 8.3 Healthy deployment evidence

```bash
kubectl argo rollouts get rollout wishlist -n wishlist
kubectl get pods -n wishlist -o wide
kubectl get events -n wishlist --sort-by=.lastTimestamp
argocd app get prod-apps-use1-wishlist
```

The release is not complete merely because Argo CD says `Synced`. Confirm the Rollout is healthy, the desired ReplicaSet is available, target group health is correct, synthetic traffic passes and service SLOs remain within the approved guardrails.

---

## 9. Step 7 – Follow a customer request through the network

A browser sends a request to the public commerce hostname. The edge path is designed so the application load balancer is internal rather than directly internet-facing.

### 9.1 Request path, hop by hop

| Hop | Component | Responsibility and checks |
|---|---|---|
| 1 | Route 53 | Resolves the application hostname; health/failover records follow the approved regional design |
| 2 | CloudFront | TLS termination/edge delivery, caching policy, origin routing and access logging |
| 3 | AWS WAF | Managed protections, rate controls and sampled requests; false positives require scoped review |
| 4 | Shield Advanced | DDoS protection and response integration on protected edge resources |
| 5 | CloudFront VPC origin | Private connectivity to the internal application origin; no public application ALB |
| 6 | Internal ALB | TLS listener, target group health, access logs, deletion protection and approved security groups |
| 7 | AWS Load Balancer Controller | Maintains ALB target registration for pod IPs and readiness gates |
| 8 | Kubernetes Service / pod | Selects healthy Wishlist pods in the correct namespace and cluster |
| 9 | Application | Authenticates customer context, validates request, applies idempotency and business rules |
| 10 | Aurora / MSK | Database operation and event publication under least-privilege identity |

The production EKS API is private. Application traffic does not require exposing the Kubernetes API to the internet. East-west service calls are constrained by network policy, security groups and service identity controls.

### 9.2 Example request

```http
POST /api/v1/wishlist/items HTTP/1.1
Host: api.meridian.example
Authorization: Bearer <redacted>
Content-Type: application/json
X-Request-ID: <generated-id>
Idempotency-Key: <opaque-key>

{
  "productId": "SKU-12345",
  "source": "product-detail"
}
```

The token is validated by the approved authentication layer. The service derives the customer identity from trusted claims, not from a body field supplied by the browser. Logs must not include bearer tokens, session cookies, payment data or unnecessary personal information.

### 9.3 Pod-to-data path

The pod uses EKS Pod Identity to obtain temporary AWS credentials for the narrowly scoped role. External Secrets retrieves the approved secret reference. Network rules allow only the required database and MSK paths. Aurora is accessed through the approved endpoint/proxy strategy; Kafka produce permission is limited to the Wishlist topic. KMS encryption and CloudTrail/audit logging apply according to the data classification.

If the database write succeeds but event publication fails, the service must follow its documented outbox/retry policy and expose the failure through metrics and logs. It must not silently return success while losing an event unless the API contract explicitly permits asynchronous eventual publication and the outbox guarantees recovery.

### 9.4 Multi-AZ and regional context

The primary production deployment spans three Availability Zones in `us-east-1`. The DR environment in `us-west-2` is a warm-standby design with service-specific replication and controlled activation. Do not infer that all components are active-active or that all data stores have identical consistency semantics. Regional failover is a separate incident/change procedure with data-owner approval and explicit RTO/RPO checks.

---

## 10. Step 8 – Observe the request across metrics, logs and traces

The service is instrumented before it enters production. Observability is designed around customer impact and SLOs, not merely infrastructure utilization.

### 10.1 Telemetry path

```text
Spring Boot OTel SDK / Prometheus endpoint / structured stdout logs
                    |
                    v
        ADOT / OpenTelemetry Collector
          |           |             |
          v           v             v
         AMP       Log pipeline    Trace pipeline
      (PromQL)   CloudWatch ->      Tempo on S3
                 OpenSearch/S3
          \           |             /
           \          |            /
            v         v           v
              Amazon Managed Grafana
                       |
             Grafana alerting / Alertmanager
                       |
                PagerDuty + Slack
```

The approved design uses Amazon Managed Service for Prometheus (AMP) for metrics, Amazon Managed Grafana for dashboards, CloudWatch for AWS service logs/metrics, OpenSearch for searchable application logs with S3 retention tiers, and ADOT/OpenTelemetry with Tempo (or an approved alternative) for traces. Exact data retention and cross-account access must match the security/privacy decisions.

### 10.2 Essential service metrics

Use bounded labels. Never use customer IDs, request IDs, product IDs, raw URLs or other unbounded/high-cardinality values as Prometheus labels.

| Metric family | Example | Why it matters |
|---|---|---|
| RED | request rate, error ratio, duration histogram | Customer-facing health |
| Runtime | JVM heap, GC pause, thread pool | Application saturation |
| Kubernetes | desired/available replicas, restarts, throttling | Scheduling and runtime health |
| Aurora | connections, CPU, replica lag, query latency | Database bottleneck/failover |
| MSK | produce errors, request latency, consumer lag | Event pipeline health |
| Business | successful additions, duplicate/idempotent requests | User outcome |
| Rollout | stable/canary version, analysis result, weight | Release safety |

### 10.3 Trace and log correlation

Propagate W3C trace context across HTTP and Kafka where supported. Include service name, environment, version, trace ID and span ID in structured logs. Redact secrets and sensitive customer attributes. A responder should be able to open a slow request trace, identify whether the delay is in application code, Aurora, MSK or a downstream dependency, then pivot to the corresponding logs and metrics.

### 10.4 Dashboard layout

A production Wishlist dashboard should show:

1. Customer success/error ratio and request volume.
2. p50/p95/p99 latency and SLO/error-budget burn.
3. Canary vs stable comparison.
4. Pod availability, restarts, memory, CPU throttling and node/AZ distribution.
5. Aurora connections, CPU, query load, replica lag and proxy metrics.
6. MSK produce failures, partition health and consumer lag.
7. Dependency status and synthetic checks.
8. Deploy annotations and recent Git/Argo/Terraform changes.

### 10.5 Alerts

Page on actionable customer-impacting symptoms or fast SLO burn. Route service alerts to the Engagement on-call rotation; platform alerts to platform on-call; security events to security on-call. Every page links to the service dashboard, runbook, deployment history and owning team. Alert thresholds and multi-window burn-rate values must be derived from the approved service SLO, not copied blindly from another service.

---

## 11. Step 9 – Verify the release with a production smoke test

After the canary reaches 100%, hold the release under observation for the approved soak period. Use both synthetic and real-user signals. The smoke test must be safe, reversible and use a controlled test account/product; it must not create real customer side effects or payment activity.

Example checks (adapt endpoints and auth to the deployed API):

```bash
# Confirm the expected Argo CD revision and health
argocd app get prod-apps-use1-wishlist

# Confirm rollout completion
kubectl argo rollouts get rollout wishlist -n wishlist

# Confirm all pods are ready and on expected architecture
kubectl get pods -n wishlist -o wide

# Inspect recent events if health is unexpected
kubectl get events -n wishlist --sort-by=.lastTimestamp

# Inspect the configured ALB target health in AWS Console/CLI
aws elbv2 describe-target-health --target-group-arn "$TARGET_GROUP_ARN"
```

The smoke test verifies:

- Authenticated request succeeds for an approved test customer.
- Add and remove operations behave correctly and are idempotent.
- Database state is correct and no cross-customer access is possible.
- The event is published once according to the event contract and can be consumed.
- API response schema remains compatible.
- Logs/traces are correlated and redacted.
- SLO indicators, error rates and latency remain healthy.
- No unexpected increase in database connections, consumer lag, retries or cost occurs.

A successful command output alone is not sufficient. Store test results, trace IDs, dashboard snapshots/links, release digest and approver evidence in the change record.

---

## 12. Step 10 – What happens when the canary fails

Assume the new release introduces a connection-pool regression. At 5% traffic, the canary shows rising request latency, database connection saturation and a 5xx increase. The stable ReplicaSet remains healthy.

### 12.1 Detection and automatic stop

The analysis template detects that the canary violates the approved error/latency threshold or cannot collect the minimum request volume. Rollouts pauses or aborts. Traffic must not advance to 25% or 50%. The exact behaviour is tested in staging for the deployed Rollouts/controller versions.

### 12.2 Operator response

1. Declare/route the incident at the correct severity using Phase 14.
2. Identify customer impact and whether checkout/payments are affected. Wishlist is Tier 2, but shared dependencies can widen the incident.
3. Stop further promotion. Confirm the stable ReplicaSet remains healthy.
4. Abort the rollout if it has not already aborted.
5. Revert the GitOps digest to the previous known-good digest through a reviewed/approved emergency change path.
6. Let Argo CD reconcile the desired state and verify the stable version receives traffic.
7. Confirm database compatibility: do not reverse an additive migration if the stable code still depends on it. Prefer forward-compatible schema and application rollback.
8. Watch SLOs, DB connections, ALB target health and synthetic checks until recovery is confirmed.
9. Preserve workflow run, image digest, rollout analysis, traces, logs and change history.
10. Complete a blameless post-incident review and track corrective actions.

Illustrative commands (use only under the approved incident procedure):

```bash
# Inspect current rollout
kubectl argo rollouts get rollout wishlist -n wishlist

# Abort a bad rollout when required by the runbook
kubectl argo rollouts abort wishlist -n wishlist

# Inspect Argo CD desired/live state
argocd app diff prod-apps-use1-wishlist
argocd app history prod-apps-use1-wishlist
```

The durable rollback is a Git change that restores the previous known-good image digest and configuration. Do not rely on a manual `kubectl set image` or edit to a live Deployment: Argo CD will reconcile it back to Git, and it destroys the desired-state audit trail. If GitOps is unavailable during a severe incident, use the documented break-glass procedure, record the exact action and obtain retrospective review; reconcile Git immediately after service restoration.

### 12.3 Database and event rollback cautions

- An additive schema change should normally remain in place while the application version is rolled back.
- Do not delete data or reverse a migration without a verified backup/restore and data-owner decision.
- Do not rewind Kafka offsets or delete events as a casual rollback action.
- If an event schema was published, ensure consumers remain compatible and use a compensating event if the domain contract requires one.
- If data corruption is suspected, stop writes only through an approved mitigation plan and preserve evidence.

### 12.4 Recovery exit criteria

- Stable digest is serving expected traffic.
- Error ratio and latency return within SLO/incident thresholds.
- Database connection pool and query load return to safe levels.
- No unexpected event backlog or duplicate processing remains.
- Synthetic tests pass and customer support impact is understood.
- Incident commander agrees the service is mitigated; incident is not closed merely because the rollout controller is green.

---

## 13. Security boundaries throughout the walkthrough

Security is not a final pipeline stage; it is enforced at every transition.

| Boundary | Control | Evidence |
|---|---|---|
| Developer → GitHub | MFA/SSO, branch protection, CODEOWNERS | PR approvals and branch rules |
| GitHub → AWS | OIDC, constrained trust policy, short-lived role | CloudTrail AssumeRoleWithWebIdentity event |
| Build → ECR | Isolated runner, immutable repository, scan | Build run, digest, scan result |
| Artifact → cluster | Cosign verification and admission policy | Signature/attestation verification record |
| Pod → AWS API | EKS Pod Identity, least privilege | Role association and CloudTrail data |
| Pod → data services | Security groups, network policy, scoped credentials | Policy tests and access logs |
| App → customer | AuthN/AuthZ, WAF, rate limits, TLS | Access logs, WAF logs, security tests |
| Operations → production | SSO permission sets, JIT/break-glass, audit | CloudTrail and approval record |

The dedicated `prod-payments` account and cluster are a deliberate isolation boundary. Wishlist must not gain payment credentials, payment-topic access, cardholder-data routes or broad cross-account IAM permissions. Security exceptions require explicit owner, expiry, compensating controls and review.

---

## 14. Multi-region and disaster recovery view

The walkthrough's primary deployment is in `us-east-1`. The same immutable artifact can be made available in `us-west-2` through ECR replication, then deployed using the DR GitOps environment and approved standby capacity. This does not mean traffic should automatically shift on every regional alarm.

A regional event follows the Phase 12 DR runbook:

1. Declare the regional incident and appoint an incident commander.
2. Assess primary-region health, data replication lag and blast radius.
3. Confirm DR readiness, dependencies, secrets, KMS access, ECR image availability and network routes.
4. Validate service-specific RPO and data consistency with data owners.
5. Obtain the required human authorisation for regional failover.
6. Activate/scale the warm standby according to the runbook.
7. Change traffic through the approved Route 53/CloudFront regional mechanism.
8. Validate customer journeys, data integrity, telemetry and payment isolation.
9. Record actual RTO/RPO and keep the primary fenced until safe failback is authorised.

Failback is a separate planned operation. Never assume that switching DNS back is sufficient; replication direction, writes, queues, caches, secrets and application configuration must be reconciled first.

---

## 15. Ownership and hand-offs

| Activity | Accountable owner | Responsible/supporting teams |
|---|---|---|
| Application code and tests | Engagement squad | Developer, reviewer, QA |
| API/event contract | Engagement squad | Data platform and consumer squads |
| Reusable CI workflow and runners | Platform engineering | Security engineering |
| Image provenance and admission policy | Platform/security | Build engineering, service squad |
| Service-specific Terraform inputs | Engagement squad | Platform; data platform for stateful resources |
| Shared VPC/EKS/Argo platform | Platform engineering | Network/cloud operations |
| GitOps values and release intent | Engagement squad | Platform delivery reviewers |
| Progressive delivery policy | Engagement squad | SRE/platform |
| SLO and alert ownership | Engagement squad | SRE |
| Incident command | Designated incident commander | Service owner, platform, security, communications |
| DR decision and data recovery | Incident leadership/data owner | Platform, security, service squad |

The model is “you build it, you run it” with a paved road. Platform engineering owns the shared platform and self-service capabilities; it is not the permanent operator of every product service. SRE supports reliability engineering, load testing and incident practice without taking away squad service ownership.

---

## 16. End-to-end evidence checklist

Use this checklist as the release record. A checked box means evidence exists and has been reviewed, not merely that someone remembers performing the task.

### Source and CI
- [ ] PR URL, commit SHA and CODEOWNERS approvals recorded.
- [ ] Unit, integration, contract and migration checks passed.
- [ ] SAST, SCA, secret scan and policy checks passed or approved exceptions recorded.
- [ ] Main-branch workflow run is traceable.

### Artifact and supply chain
- [ ] ECR repository is immutable and target-region digest exists.
- [ ] ARM64/multi-platform compatibility verified.
- [ ] Image digest, SBOM, signature and attestation recorded.
- [ ] Admission policy verifies trusted provenance.

### Infrastructure and data
- [ ] Terraform plan reviewed; no unexpected destructive changes.
- [ ] Apply role and approvals are correct; apply evidence retained.
- [ ] IAM, Pod Identity, secrets, KMS and network access are least privilege.
- [ ] Database migration is backwards compatible and bounded.
- [ ] Kafka topic/schema/producer/consumer behaviour is validated.

### GitOps and rollout
- [ ] GitOps PR reviewed and pins digest.
- [ ] Argo CD app generated in intended cluster/project only.
- [ ] Rollout analysis has minimum sample volume and valid telemetry.
- [ ] Canary, abort and Git revert tested in staging.
- [ ] No manual drift remains in live cluster.

### Customer path and operations
- [ ] CloudFront/WAF/VPC origin/internal ALB path validated.
- [ ] ALB targets and pod readiness healthy across AZs.
- [ ] Synthetic and authenticated smoke tests pass.
- [ ] Dashboard, logs and traces are correlated and redacted.
- [ ] SLOs, alerts, runbook and on-call routing are active.
- [ ] Cost tags, budgets and service ownership are present.
- [ ] Rollback and DR runbooks have owners and have been exercised.

### Go-live decision
- [ ] Service owner accepts functional and operational readiness.
- [ ] Platform accepts shared infrastructure and delivery readiness.
- [ ] Security accepts relevant control evidence and exceptions.
- [ ] Data owner accepts data migration, retention and recovery posture.
- [ ] Incident/on-call owner confirms support coverage.
- [ ] Change approver authorises the production release window.

---

## 17. Common failure points in the full journey

| Where | Symptom | First place to look | Safe first response |
|---|---|---|---|
| PR | Required check never starts | Workflow permissions, reusable workflow ref, runner availability | Fix workflow contract; do not bypass branch protection |
| OIDC | `AssumeRoleWithWebIdentity` denied | Token claims vs IAM trust conditions; CloudTrail | Correct constrained trust policy through review |
| Build | Image not ARM64 compatible | OCI manifest/platform output and base image | Rebuild/test correct architecture |
| Signature | Admission denies image | Signer identity, digest, attestation and policy report | Verify provenance; do not disable enforcement globally |
| Terraform | Plan replaces database | Plan diff, module/provider change, state | Stop and design safe migration |
| Argo CD | App not generated | ApplicationSet path/labels/project | Correct Git metadata and selectors |
| Rollout | Analysis inconclusive | Query labels, metric presence, traffic volume | Hold rollout; fix telemetry/minimum sample logic |
| Pod | `ImagePullBackOff` | Events, ECR policy, node role, digest | Correct registry access/digest |
| Request path | ALB target unhealthy | Target health, readiness gate, security groups | Restore readiness/network path |
| Data | DB connection exhaustion | Pool size × pod count, RDS Proxy, DB metrics | Reduce pool/concurrency safely; assess rollback |
| Event | Consumer lag rises | Partition lag, consumer errors, poison messages | Apply consumer runbook; preserve ordering semantics |
| Observability | No trace or metric | SDK/exporter, ADOT collector, labels and IAM | Fix telemetry pipeline; never treat missing data as healthy |

For detailed commands and diagnostic procedures, use Phase 16. For incident severity, command roles, communications, change approval and postmortems, use Phase 14. For the formal implementation sequence and programme gates, use Phase 15.

---

## 18. Practical exercises before production

Run these in a non-production environment with disposable data and an approved test window.

1. **CI failure:** introduce a failing unit test and confirm merge is blocked.
2. **OIDC failure:** use a deliberately nonmatching test branch trust condition and identify the denial without granting broader permissions.
3. **Image verification:** deploy an unsigned test image to a policy-enforced staging namespace and confirm admission denies it.
4. **ARM64 validation:** verify image manifest and schedule a test workload on the intended Graviton node pool.
5. **Terraform safety:** create a harmless test plan with a forced replacement and confirm reviewers stop it.
6. **GitOps drift:** make a permitted test-only manual change and observe Argo CD detect/reconcile drift.
7. **Canary failure:** inject a controlled error into a staging canary and confirm analysis stops progression.
8. **Database failover:** execute the approved staging failover test and verify client reconnection.
9. **Event backlog:** pause a staging consumer and observe lag alerting and recovery.
10. **Telemetry outage:** block a test exporter and confirm missing telemetry produces an inconclusive/unsafe rollout result rather than false success.
11. **Rollback:** revert the GitOps digest and prove stable traffic returns without unsafe schema reversal.
12. **Incident simulation:** page the correct service/platform roles, issue updates and produce a blameless postmortem.

Record exercise owner, date, environment, expected result, actual result, evidence link, defects and retest date. Do not use production customer data for destructive exercises.

---

## 19. Final acceptance criteria for this walkthrough

The walkthrough is complete as documentation when a new engineer can explain and trace the complete flow without relying on undocumented tribal knowledge:

- Who owns the service and its production support?
- Which repository contains code, infrastructure and desired deployment state?
- How does a commit become a signed immutable image?
- Which IAM identity is allowed to publish and deploy it?
- How are infrastructure changes reviewed and applied?
- How does Argo CD discover the service and how does Rollouts shift traffic?
- How does a customer request traverse the edge, internal ALB and EKS pod?
- How does the service access Aurora and MSK without broad credentials?
- Where are metrics, logs and traces stored and how are they correlated?
- What conditions stop a canary and how is the prior digest restored?
- Who declares and commands an incident, and what evidence is retained?
- How is the service recovered in the DR Region under an authorised procedure?

**Implementation acceptance is a separate gate.** Before calling the real platform production-ready, teams must validate all code and commands against deployed versions, complete security/compliance assessments, test the actual traffic path, prove rollback and restore procedures, verify RTO/RPO, run load/chaos exercises, confirm operational staffing and obtain formal business/security/platform approvals.

---

## 20. Project completion and what it means

This chapter completes the planned documentation sequence: Phases 0 through 17, exactly 18 phases. The project now has a documented architecture, implementation roadmap, operational model, troubleshooting reference and an integrated service delivery walkthrough.

It does **not** certify that Meridian has been deployed or that its production objectives have been achieved. The next real-world activity is an implementation programme: resolve outstanding architecture decisions, map the blueprint to actual AWS accounts and contracts, provision a non-production landing zone, execute the staging exercises, complete formal security and operational gates, and then migrate production services in approved waves.

The final rule is simple: **a green pipeline is not a production acceptance.** Production acceptance requires a traceable artifact, controlled infrastructure, healthy customer traffic, verified telemetry, tested rollback, accountable on-call ownership and documented approval.

---

## References within the Meridian project

- Meridian Production AWS Platform Blueprint: Sections 2–14 for architecture, governance, networking, Terraform, EKS, data, security, CI, GitOps, observability, HA/DR, FinOps and operations.
- Blueprint Section 17: original Wishlist service walkthrough (developer scaffold through CI, GitOps and canary deployment).
- Phase 9: Application Deployment Architecture.
- Phase 10: CD and GitOps.
- Phase 11: Observability.
- Phase 12: High Availability and Disaster Recovery.
- Phase 14: Production Operations.
- Phase 15: End-to-End Implementation Roadmap.
- Phase 16: Production Troubleshooting Wiki.

**End of Phase 17 – final phase of the 18-phase roadmap.**


## Wishlist persistence and artifact-platform reconciliation

The wishlist walkthrough introduces a wishlist-owned Aurora PostgreSQL schema/database boundary. Phase 6's Aurora cluster inventory does not yet include wishlist. This walkthrough therefore demonstrates a proposed service/data contract, not approval for an additional production Aurora cluster. Before provisioning, resolve the cluster ownership and isolation choice through the Phase 6 service/database catalogue and ADR process.

The walkthrough describes a multi-platform/ARM64-compatible artifact. The example build command must actually produce the platforms claimed: a command that specifies only `--platform linux/arm64` produces an ARM64 target, not a multi-platform manifest. For a genuine multi-platform image, configure Buildx with the required target list (for example `linux/amd64,linux/arm64`), verify that the builder supports both targets, publish the manifest list, and test pulls/runs on each target architecture. If only ARM64 is intended, narrow the prose to say ARM64-only.

The release evidence must preserve one immutable image digest from CI through the GitOps change and Argo CD deployment. Record source commit, workflow run, build provenance/signature, image digest, chart/config revision, canary result and rollback evidence. A mutable tag alone is not sufficient release identity.


## Practical implementation boundary

This walkthrough should be implemented as **one service, not all 45 services**. Use the Wishlist example as the sample service only if its persistence decision is explicitly treated as a lab choice; it does not approve a sixth production Aurora cluster.

For a low-complexity first pass, prove this sequence in local tooling before adding AWS resources:

1. Run the service and its unit tests locally.
2. Build the container and verify it runs as a non-root user.
3. Run the CI checks and record the image digest.
4. Deploy the service to a local Kubernetes cluster.
5. Reconcile it with one Argo CD hub.
6. Change the image digest through a Git commit and verify rollout health.
7. Revert the Git change and verify the previous known-good digest returns.
8. Capture logs, metrics, a smoke-test result and the rollback result.

Only after this local slice works should the same steps be repeated on a small AWS sandbox. Keep all production-scale elements as documented target design until there is a tested reason and budget to implement them. A completed walkthrough is evidence of the sample path only; it is not evidence that all 45 services, all accounts or regional DR are implemented.
