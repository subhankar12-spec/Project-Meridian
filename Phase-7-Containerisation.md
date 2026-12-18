# Phase 7 – Containerisation

**Project:** AWS Corporate Project – Meridian Commerce Platform  
**Phase:** 7 of 18  
**Status:** Documentation complete; implementation and acceptance validation pending  
**Primary Region:** `us-east-1`  
**DR Region:** `us-west-2`  
**Architecture baseline:** Meridian Production AWS Platform Blueprint, especially Sections 4–6 and 9 (PDF pages 25–29, 37–38 and 57–61).  
**Predecessors:** Phases 0–6 (planning, governance, IAM, networking, Terraform, EKS, data infrastructure).

> **Scope boundary:** Phase 7 defines how application source becomes a secure, portable, immutable container image and how that image is stored in Amazon ECR. GitHub Actions pipeline orchestration, comprehensive automated test gates, SBOM generation/signing workflow implementation and artifact promotion policy belong primarily to Phase 8. Helm/Kubernetes application manifests and runtime rollout strategy belong primarily to Phases 9–10. These interfaces are described here so the phases fit together, but are not treated as completed implementation.

> **Example status:** All Dockerfiles, Terraform, CLI commands and policies below are instructional examples. They have not been applied to an AWS account or tested against Meridian's live repositories. Replace example account IDs, repository names, image tags, base-image digests, application paths and versions after validating them in the target environment.

---

## 1. Phase objectives

Phase 7 establishes a repeatable containerisation standard for Meridian's microservices. A container image is the deployable artifact: it packages the application runtime and its required dependencies in a predictable filesystem and process configuration. It does not package a production database, durable user data, AWS credentials or environment-specific secrets.

The objectives are to:

1. Explain containers, images, registries, layers, build contexts, runtimes and OCI compatibility.
2. Standardise Dockerfiles for Java 21/Spring Boot and define patterns for Go, Node.js and Python services.
3. Use multi-stage builds so compilers, package managers and source code are not unnecessarily shipped in runtime images.
4. Make images small, deterministic, reproducible, cache-efficient and compatible with Meridian's Graviton/ARM64 EKS nodes.
5. Establish a platform-owned, curated base-image catalogue.
6. Establish Amazon ECR repository layout, access boundaries, encryption, scanning, retention, replication and pull-through caching.
7. Define immutable tagging and digest-based deployment identity.
8. Apply container supply-chain security: least privilege, non-root execution, read-only root filesystem, no embedded secrets, vulnerability scanning, provenance and signature verification interfaces.
9. Provide local developer workflows, AWS Console guidance, Terraform examples, AWS CLI verification and troubleshooting.
10. Define measurable acceptance criteria and hand-off contracts for Phase 8.

### Expected outcomes

At the end of the documentation phase, an engineer should be able to take a Meridian service repository, build a minimal production image locally, inspect and test it, push it to the correct ECR repository using scoped short-lived credentials, and identify the exact artifact by digest. Production admission must be designed to reject unapproved image sources and unsigned/untrusted artifacts.

### Out of scope

- Building or deploying the EKS clusters (Phase 5).
- Designing application runtime Kubernetes objects, probes, resource requests/limits, Helm charts and rollout strategy in depth (Phase 9).
- Implementing the complete GitHub Actions CI workflow, SAST/SCA gates, SBOM generation and signing automation (Phase 8).
- Argo CD and Argo Rollouts promotion/rollback (Phase 10).
- Replacing the blueprint's EKS, Graviton, account, network or payment isolation decisions.

## 2. Prerequisites and dependencies

| Dependency | Required baseline | Why it matters |
|---|---|---|
| Phase 1 | AWS Organizations and account separation | ECR ownership and payment boundary must match governance. |
| Phase 2 | IAM roles, KMS and Secrets Manager | CI push and EKS pull access must be short-lived and least-privilege. |
| Phase 3 | VPC endpoints/private network and egress controls | Private builders/nodes need controlled access to ECR and upstream dependencies. |
| Phase 4 | `infra-modules`, `infra-live`, `infra-bootstrap`, `infra-policy`; Terragrunt and remote state | ECR infrastructure belongs in the existing IaC layering model. |
| Phase 5 | EKS cluster fleet and Graviton node capacity | Runtime architecture is primarily `linux/arm64`. |
| Phase 6 | Service data boundaries | Images remain stateless; persistent state stays in Aurora, DynamoDB, Valkey, MSK, OpenSearch and S3. |
| Application repos | Buildable source and lockfiles | Reproducible image creation requires known build inputs. |

The blueprint's network plan uses one `/16` VPC per account/Region, three AZs and private application/data subnets. In production, do not add public IPs to EKS nodes or build agents merely to make image pulls work. Use the existing private routing and appropriate ECR interface endpoints (and S3 gateway endpoint for image layers where required by the documented ECR network path). Confirm endpoint DNS, security groups and route tables against Phase 3 before troubleshooting credentials.

## 3. Meridian container platform architecture

### 3.1 Blueprint decisions to preserve

The blueprint specifies:

- EKS production workloads run on Graviton; the default build target is `linux/arm64`.
- If a particular service has a verified need for `amd64`, add it for that service only; do not create a fleet-wide multi-architecture matrix without a requirement.
- Platform-owned base images: `base-java21`, `base-node22`, `base-go`, and `base-python312`, rebuilt weekly from minimal or distroless foundations, scanned, signed and stored in ECR.
- Service images use only the approved platform base images; Kyverno enforces the approved-image policy at admission.
- Dockerfiles use multi-stage builds, non-root execution, read-only root filesystem and no shell in the final image where practical.
- ECR pull-through cache is used for Docker Hub, GHCR and the public Kubernetes registry to reduce public registry rate-limit and availability dependency.
- The GitOps repository records image digests, not mutable tags. The image tag is the source commit SHA; the digest identifies exact bytes.
- ECR is in the shared-services account. CI push roles are narrowly scoped to one repository. EKS nodes receive pull permissions through their node role (or appropriate Fargate execution role where applicable).
- The primary region is `us-east-1`; DR is `us-west-2`.

The blueprint gives an illustrative Java image pattern using `base-java21-build:2026-11` and `base-java21:2026-11`, copies only the built JAR, runs as UID `10001`, and starts Java with `-XX:MaxRAMPercentage=75`.

### 3.2 Conceptual architecture

```mermaid
flowchart LR
  DEV[Developer workstation] --> SRC[Service source repository]
  SRC --> BUILD[BuildKit multi-stage build]
  BASE[Platform base-image pipeline] --> ECRBASE[(ECR base-image repositories)]
  ECRBASE --> BUILD
  BUILD --> TEST[Local image tests and inspection]
  TEST --> CI[Phase 8 CI: scan, SBOM, sign]
  CI --> ECR[(Shared Services ECR)]
  ECR --> DIGEST[Immutable digest reference]
  DIGEST --> GITOPS[Phase 10 GitOps promotion]
  GITOPS --> EKS[EKS cluster in target account]
  EKS --> RUN[Container runtime on Graviton nodes]
  ECR -. image pull .-> EKS
  ECR --> REPLICA[(us-west-2 ECR replica)]
```

### 3.3 Container lifecycle

1. A developer commits source and dependency lockfiles.
2. The Docker build context is restricted by `.dockerignore`.
3. BuildKit resolves pinned/approved base images and builds intermediate stages.
4. The runtime stage receives only required artifacts and runtime files.
5. The image is run locally with a non-root UID and read-only filesystem where supported.
6. Phase 8 validates source, dependencies, image vulnerabilities, SBOM and signature.
7. The image is pushed to ECR under a commit-SHA tag; ECR returns a content digest.
8. The promotion workflow records `repository@sha256:digest` in GitOps.
9. EKS pulls the image using node-level ECR permissions and starts the container.
10. Admission policy verifies registry, signature/attestation and allowed image provenance before the pod is admitted.

## 4. Container fundamentals

### 4.1 Image, container and registry

An **image** is a read-only, content-addressed package composed of filesystem layers plus metadata such as entrypoint, command, environment defaults, user and working directory. A **container** is a runtime instance created from an image with its own process namespace, filesystem view, network configuration, resource controls and runtime security context. A **registry** stores and distributes images and their manifests/layers; Amazon ECR is Meridian's private registry.

A container is not a lightweight VM in the same sense as EC2. Containers share the host kernel, so the isolation boundary depends on Linux namespaces, cgroups, seccomp, capabilities, the container runtime and Kubernetes/node configuration. Never assume that an image boundary alone is a complete security boundary.

### 4.2 OCI formats

Prefer OCI-compatible images and manifests so Docker/BuildKit, containerd and Kubernetes can interoperate. EKS worker nodes use a container runtime compatible with the OCI image format. A Docker CLI is a client/build tool; Kubernetes does not require a Docker daemon on each node.

### 4.3 Layers and caching

Each Dockerfile instruction can create a filesystem layer. Layers are reused when their inputs and instruction cache keys remain unchanged. Put stable dependency metadata before frequently changing application source. Keep the build context small. A changed early layer invalidates later layers and increases build time and registry transfer. BuildKit cache mounts can speed dependency downloads without copying the cache into the final image.

### 4.4 Stateless container principle

Treat containers as replaceable. Do not persist orders, inventory reservations, sessions, payment tokens or uploaded media only inside a container filesystem. Use the data services established in Phase 6. A restart, reschedule or node replacement must not lose business state. Local writable storage is temporary unless a separately designed persistent volume is attached.

## 5. Repository and image naming conventions

### 5.1 Existing repository model

The blueprint uses polyrepos for 14 independently releasing squads. Relevant repositories include:

```text
meridian/
├── orders/
├── inventory/
├── catalogue/
├── identity/
├── payments/                 # controlled by prod-payments boundary
├── platform-ci/              # reusable CI workflows (Phase 8)
├── platform-charts/          # golden-path Helm charts (Phase 9)
├── platform-gitops/          # desired state consumed by Argo CD (Phase 10)
├── infra-modules/            # reusable Terraform modules
├── infra-live/               # account/region/stack composition
└── infra-policy/             # policy as code
```

A service repository should contain source, build wrapper/lockfiles, `Dockerfile`, `.dockerignore`, tests and concise build documentation. Do not duplicate organisation-wide base-image or security policy logic in every service.

### 5.2 ECR repository naming

Illustrative shared-services ECR repositories:

```text
base-java21-build
base-java21
base-node22-build
base-node22
base-go-build
base-go
base-python312-build
base-python312
orders
inventory
catalogue
identity
payments                 # only if the approved account design explicitly places it here
```

**Payment isolation caveat:** the blueprint states that payment infrastructure is isolated in the dedicated `prod-payments` account and has its own EKS cluster. The example ECR registry is in shared-services, but cross-account image distribution to payments must be explicitly approved, narrowly scoped and documented for the payment security boundary. If policy requires a payment-account-local registry, replicate or publish the approved image into that registry through a controlled promotion process. Do not weaken the boundary simply to share a repository. Never store PAN or raw card data in image layers, build logs, test fixtures or environment variables.

### 5.3 Naming and tags

Recommended naming pattern:

`<account-id>.dkr.ecr.<region>.amazonaws.com/<service>:<git-commit-sha>`

Examples of useful metadata labels include source repository URL, revision, build timestamp, build system identity and licence metadata. Use OCI image labels (for example `org.opencontainers.image.source`, `org.opencontainers.image.revision`, `org.opencontainers.image.created`, `org.opencontainers.image.version`). Labels are descriptive metadata, not a substitute for a signed provenance attestation.

Tags are human-friendly pointers; digests are immutable content identities. A production workload should reference:

`123456789012.dkr.ecr.us-east-1.amazonaws.com/orders@sha256:<64-hex-digest>`

Do not use `latest` for production deployment. A commit tag helps discovery, but deployment by digest prevents a tag being moved to different bytes after review.

## 6. Dockerfile engineering standards

### 6.1 Java 21 / Spring Boot – Meridian golden pattern

The following is an **illustrative template** aligned to the blueprint. The private base image names and tags must exist in ECR and be approved by the platform team. Pin base images by digest in release-controlled Dockerfiles once the platform publishes immutable digest references.

```dockerfile
# syntax=docker/dockerfile:1.7

ARG BUILD_IMAGE=123456789012.dkr.ecr.us-east-1.amazonaws.com/base-java21-build:2026-11
ARG RUNTIME_IMAGE=123456789012.dkr.ecr.us-east-1.amazonaws.com/base-java21:2026-11

FROM ${BUILD_IMAGE} AS build
WORKDIR /src

# Copy build metadata first to improve dependency-layer caching.
COPY gradlew settings.gradle* build.gradle* gradle.properties* ./
COPY gradle ./gradle
RUN chmod +x ./gradlew && ./gradlew --no-daemon dependencies

# Copy application source only after dependency resolution.
COPY src ./src
RUN ./gradlew --no-daemon clean bootJar \
    && test -s build/libs/app.jar

FROM ${RUNTIME_IMAGE} AS runtime
WORKDIR /app

# The approved runtime base should provide a compatible JRE and CA certificates.
COPY --from=build --chown=10001:10001 /src/build/libs/app.jar /app/app.jar
USER 10001:10001
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "/app/app.jar"]
```

**Adaptation notes:** The exact Gradle output filename may include a version or classifier. Configure the Gradle build to create a stable artifact name or use a deliberate copy pattern that cannot accidentally select multiple JARs. If the build uses Maven, replace the Gradle steps with Maven Wrapper commands and copy the expected artifact from `target/`. Do not add a shell-form entrypoint merely to expand environment variables; use exec-form `ENTRYPOINT` so Java receives signals directly as PID 1. If the application requires a writable temporary directory, define and mount that location deliberately rather than making the whole root filesystem writable.

### 6.2 Go service pattern

```dockerfile
# syntax=docker/dockerfile:1.7
ARG GO_BUILD_IMAGE=123456789012.dkr.ecr.us-east-1.amazonaws.com/base-go-build:2026-11
ARG GO_RUNTIME_IMAGE=123456789012.dkr.ecr.us-east-1.amazonaws.com/base-go:2026-11

FROM ${GO_BUILD_IMAGE} AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux GOARCH=arm64 \
    go build -trimpath -ldflags="-s -w" -o /out/service ./cmd/service

FROM ${GO_RUNTIME_IMAGE} AS runtime
COPY --from=build --chown=10001:10001 /out/service /service
USER 10001:10001
ENTRYPOINT ["/service"]
```

The static-binary assumption (`CGO_ENABLED=0`) is not valid for every Go dependency. If CGO is required, the runtime image must include compatible shared libraries and the build/runtime libc combination must be tested. Confirm that the final image contains CA certificates and timezone data if the service needs them.

### 6.3 Node.js service pattern

```dockerfile
# syntax=docker/dockerfile:1.7
ARG NODE_BUILD_IMAGE=123456789012.dkr.ecr.us-east-1.amazonaws.com/base-node22-build:2026-11
ARG NODE_RUNTIME_IMAGE=123456789012.dkr.ecr.us-east-1.amazonaws.com/base-node22:2026-11

FROM ${NODE_BUILD_IMAGE} AS build
WORKDIR /src
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

FROM ${NODE_RUNTIME_IMAGE} AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build --chown=10001:10001 /src/package.json ./package.json
COPY --from=build --chown=10001:10001 /src/node_modules ./node_modules
COPY --from=build --chown=10001:10001 /src/dist ./dist
USER 10001:10001
EXPOSE 8080
ENTRYPOINT ["node", "dist/server.js"]
```

This example assumes the runtime base contains the correct Node 22 runtime and that the build output is `dist/server.js`. Use the lockfile and `npm ci`; do not use an unconstrained `npm install` in a release build. For pnpm/yarn, use the repository's committed lockfile and frozen/immutable install mode.

### 6.4 Python service pattern

```dockerfile
# syntax=docker/dockerfile:1.7
ARG PYTHON_BUILD_IMAGE=123456789012.dkr.ecr.us-east-1.amazonaws.com/base-python312-build:2026-11
ARG PYTHON_RUNTIME_IMAGE=123456789012.dkr.ecr.us-east-1.amazonaws.com/base-python312:2026-11

FROM ${PYTHON_BUILD_IMAGE} AS build
WORKDIR /build
COPY requirements.txt ./
RUN python -m pip wheel --wheel-dir=/wheels -r requirements.txt

FROM ${PYTHON_RUNTIME_IMAGE} AS runtime
WORKDIR /app
COPY --from=build /wheels /wheels
COPY requirements.txt ./
RUN python -m pip install --no-index --find-links=/wheels -r requirements.txt \
    && rm -rf /wheels
COPY --chown=10001:10001 app ./app
USER 10001:10001
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
ENTRYPOINT ["python", "-m", "app"]
```

The illustrative `RUN pip install` is only appropriate if the approved runtime base includes a package manager and the required writable locations. For a strict distroless runtime, construct the virtual environment in a compatible build stage and copy it into a runtime image with matching Python ABI and system libraries. Test import paths and native wheels carefully.

### 6.5 `.dockerignore`

Every service should maintain a restrictive `.dockerignore`:

```gitignore
.git
.github
.idea
.vscode
**/.DS_Store
**/node_modules
**/.gradle
**/build
**/target
**/__pycache__
**/.pytest_cache
coverage
reports
*.log
.env
.env.*
!.env.example
.aws
.kube
*.pem
*.key
secrets/
terraform.tfstate*
```

Do not blindly copy this list without checking the build. A directory ignored by Docker cannot be copied into a build stage. Never include local credentials, kubeconfigs, Terraform state, production dumps, private keys or local `.env` files in the context. Add only safe example configuration files where useful.

### 6.6 Build secrets

Never pass credentials with Docker `ARG` or persist them with `ENV`. Build arguments can appear in build metadata/history and environment values persist in image configuration. If a private dependency repository is unavoidable, use BuildKit secret or SSH mounts and a short-lived token. Prefer public/internal package mirrors and ephemeral credentials. Secrets must not be copied into layers even if deleted in a later instruction.

Illustrative syntax:

```dockerfile
# syntax=docker/dockerfile:1.7
RUN --mount=type=secret,id=repo_token \
    ./fetch-private-dependencies.sh /run/secrets/repo_token
```

Build invocation:

```bash
docker buildx build --secret id=repo_token,src="$HOME/.config/meridian/token" .
```

The secret file path is a local example; do not commit it. Docker documents secret mounts as the correct mechanism rather than build args/environment variables.

## 7. Image optimisation and reproducibility

### 7.1 Reduce final image contents

- Use multi-stage builds; copy only runtime artifacts into the final stage.
- Use minimal, maintained platform base images; do not choose an image solely because its compressed size is smallest.
- Keep compiler, package manager, shell, debugging tools and test fixtures out of the runtime stage unless a documented operational requirement exists.
- Remove unused dependencies and duplicate files.
- Avoid installing packages at runtime; build the immutable artifact once.
- Use `.dockerignore` to reduce context transfer and accidental data leakage.
- Prefer one main application process per container; use a dedicated sidecar only for a separate concern with explicit lifecycle and security requirements.

### 7.2 Cache-efficient Dockerfile order

Copy lockfiles and dependency manifests before source code. Resolve dependencies in a layer that changes infrequently. Then copy source and compile. BuildKit cache mounts can persist package download caches across builds. Registry-backed cache can be shared by ephemeral CI builders, but cache repositories should not be confused with release artifacts or used as deployment references.

### 7.3 Reproducibility controls

- Commit dependency lockfiles and wrapper distributions/checksums.
- Pin approved base image references by digest, with a controlled process to adopt weekly refreshed base images.
- Pin build tool versions and use a known BuildKit/buildx version.
- Avoid `latest` and floating tags in production Dockerfiles.
- Record source revision, builder identity, build parameters and base-image digests in provenance.
- Avoid embedding build timestamps in files unless required; they can defeat reproducibility.
- Rebuild regularly to incorporate security updates, then retest and republish under a new immutable digest.

A pinned digest ensures the same base bytes are used, but does not mean the base image remains secure forever. A scheduled base-image refresh process is required.

### 7.4 Image size and startup performance

Smaller images generally reduce registry storage, network transfer, node disk pressure and cold-start time. Measure actual compressed and uncompressed sizes, pull latency and startup-to-readiness time. Do not impose arbitrary byte limits without service-specific baselines. A Java JRE image will naturally differ from a static Go image. Establish a baseline by service family and alert on unexpected growth.

### 7.5 Multi-architecture strategy

Meridian defaults to `linux/arm64` because production runs on Graviton. Build and test the same architecture that runs in production. A multi-platform OCI index is appropriate only when a workload truly runs on both `arm64` and `amd64`, such as mixed node pools or a developer distribution requirement. If introduced, test every architecture and confirm native dependencies, JNI libraries, browser binaries and compiled extensions are compatible. Do not assume an ARM image can run on x86 nodes or vice versa.

## 8. Container runtime security standard

### 8.1 Minimum image requirements

| Control | Meridian expectation |
|---|---|
| Base image | Approved, platform-owned, maintained and scanned. |
| Base reference | Version-controlled and preferably digest-pinned. |
| User | Non-root numeric UID/GID; example UID `10001`. |
| Filesystem | Read-only root filesystem at runtime; explicitly mount only required writable paths. |
| Entrypoint | Exec form; process handles SIGTERM and shuts down gracefully. |
| Capabilities | Drop all Linux capabilities unless a reviewed exception exists. |
| Privilege | `allowPrivilegeEscalation: false`; never privileged for ordinary services. |
| Secrets | No secrets in image layers, labels, build args, env defaults or logs. |
| Shell/tools | No shell/package manager/debugger in final image where practical. |
| Network | No unnecessary listening ports; expose/document application port. |
| Vulnerabilities | Scan on build and continuously in registry; define severity SLAs and exception process. |
| Provenance | Source revision and builder provenance; signed image/attestation before production admission. |
| License | Approved dependency and base-image licences. |

The Kubernetes runtime fields (readOnlyRootFilesystem, capabilities, seccomp, resource limits, probes) are configured in Phase 9. Phase 7 makes the image compatible with those controls and documents expected writable paths.

### 8.2 Distroless trade-off

Distroless images reduce the number of packages and remove interactive shells, which reduces attack surface. They also make ad-hoc debugging harder. Production debugging should use logs, metrics, traces, ephemeral debug containers with controlled RBAC, or a separately built and access-controlled debug image. Do not permanently add a shell and package manager to every production image merely for convenience.

### 8.3 Vulnerability management

Scanning is not a one-time release gate. Scan base images and application images continuously. Establish policy for critical/high findings, exploitability context, reachable code, vendor fixes, exception owner, expiry and compensating controls. A scanner may report vulnerabilities in packages not reachable at runtime, but suppressions must be evidence-based, time-bound and auditable. Do not equate “zero findings” with “secure”.

ECR basic scanning and enhanced scanning have different coverage and operating characteristics. Choose the mode and supported scan scope according to current ECR capabilities and security requirements; do not assume that enabling a scan automatically blocks deployment. Enforcement belongs to CI and admission policy.

### 8.4 Signature and attestation interface

The blueprint names Cosign for signing and attesting a CycloneDX SBOM. Phase 8 owns the actual automation. Phase 7 establishes the invariant: the digest that is scanned and signed is the same digest that is promoted and deployed. Admission policy must validate the expected signer identity/issuer, repository, source and build provenance, and attestation predicate. Do not validate a mutable tag and then deploy a different digest.

## 9. Amazon ECR architecture

### 9.1 Registry placement and boundaries

The blueprint locates the central ECR registry in `shared-services` and uses it for platform base images and service artifacts. This centralises governance, scanning, lifecycle and replication. The dedicated `prod-payments` account remains a distinct security boundary; the final payment-image publishing and pull path requires explicit cross-account approval and assessor review. A separate payment registry is a valid isolation option if the boundary requires it.

### 9.2 Repository controls

Configure each release repository with:

- Tag immutability for release repositories.
- Encryption at rest (KMS CMK if required by the data classification and account standard; otherwise the approved ECR encryption setting).
- Image scanning configuration.
- Lifecycle policy to expire unneeded untagged/old images while retaining production rollback versions.
- Repository policy limited to approved cross-account principals.
- CloudTrail audit coverage for registry API activity.
- Replication to `us-west-2` for required production artifacts.
- Resource tags: `environment`, `service`, `squad`, `cost-center`, `data-class`, `managed-by`.

For pull-through cache repositories, do not blindly enforce the same immutability settings as release repositories: upstream cached tags need refresh semantics. Use ECR repository creation templates and tag exclusions deliberately for cache namespaces.

### 9.3 ECR lifecycle policy example

Illustrative policy for an application release repository. Confirm retention requirements and the exact production rollback window before applying.

```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Expire untagged images after 14 days",
      "selection": {
        "tagStatus": "untagged",
        "countType": "sinceImagePushed",
        "countUnit": "days",
        "countNumber": 14
      },
      "action": { "type": "expire" }
    },
    {
      "rulePriority": 2,
      "description": "Keep the newest 100 commit-tagged images",
      "selection": {
        "tagStatus": "tagged",
        "tagPatternList": ["????????????????????????????????????????"],
        "countType": "imageCountMoreThan",
        "countNumber": 100
      },
      "action": { "type": "expire" }
    }
  ]
}
```

The tag pattern is an illustrative 40-character Git SHA filter. Validate matching semantics with ECR's lifecycle preview before enabling it. This policy must not expire digests still referenced by production, staging or DR workloads. Consider a separate retention policy for base images, which need a longer support/rollback window.

### 9.4 Cross-region replication

Replicate approved production images from `us-east-1` to `us-west-2` so the warm-standby EKS clusters do not depend on a primary-region registry during a regional incident. Configure registry replication in the source account/Region and verify destination repository creation settings, encryption, scanning, permissions and image digest parity. Replication is asynchronous; include a promotion gate that confirms the target digest exists in the DR Region before a release is considered DR-ready.

### 9.5 Pull-through cache

Use ECR pull-through cache for approved upstream registries such as Docker Hub, GHCR and the public Kubernetes registry. Benefits include reducing upstream rate-limit pressure and making upstream image consumption more centrally controlled. Apply allowlists, repository creation templates, scanning and provenance policy. A cache is not an endorsement: upstream content still needs validation, version pinning and vulnerability review.

### 9.6 Image retention strategy

Retain enough images to support rollback, incident investigation, compliance evidence and DR. Avoid both extremes: retaining every transient build forever creates cost and clutter; deleting every old image can make rollback impossible. Release retention must account for images referenced by any active GitOps environment and the recovery window. Use separate retention classes for base images, release images, temporary PR images and cache images.

## 10. Terraform implementation

### 10.1 Existing Terraform architecture

Follow the blueprint's Terraform split:

```text
infra-modules/                 # versioned reusable modules
  ecr/
infra-live/
  shared-services/
    us-east-1/
      00-baseline/
      10-network/
      20-eks/
      30-eks-addons/
      40-data/
      50-edge/
      60-apps/
  prod-payments/
    us-east-1/
      ...
infra-bootstrap/               # Control Tower/AFT/state/OIDC bootstrap
infra-policy/                  # OPA/Conftest and security policy
```

ECR is a platform/data foundation dependency and should be placed in the existing account/stack boundary selected by Phase 4. Do not invent a new layer or put ECR into one giant Terraform state. A likely location is a dedicated stack under `shared-services/us-east-1` with the ECR resources, registry replication and pull-through cache configuration. Confirm the exact directory naming from the live `infra-live` repository before implementation.

### 10.2 Terraform example – repositories and scanning

This is a simplified illustrative module. It omits organization-specific policies, KMS key creation, cross-account policy statements, replication registry configuration and policy-as-code checks. Pin the AWS provider through the root module's committed `.terraform.lock.hcl` and validate resource arguments against that provider version.

```hcl
variable "repositories" {
  type = set(string)
  default = ["orders", "inventory", "catalogue", "identity"]
}

resource "aws_ecr_repository" "service" {
  for_each             = var.repositories
  name                 = each.value
  image_tag_mutability = "IMMUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }

  encryption_configuration {
    encryption_type = "KMS"
    kms_key          = var.ecr_kms_key_arn
  }

  tags = {
    environment = "shared-services"
    service     = each.value
    squad       = "platform"
    cost-center = "cc-platform"
    data-class  = "internal"
    managed-by  = "terraform"
  }
}

resource "aws_ecr_lifecycle_policy" "service" {
  for_each   = aws_ecr_repository.service
  repository = each.value.name
  policy     = file("${path.module}/lifecycle-release.json")
}
```

If using `aws_ecr_registry_scanning_configuration`, configure it once per registry/Region in the appropriate stack; do not create duplicate registry-level configurations from multiple independent states. Enhanced scanning configuration and filters should be chosen according to the account's approved ECR scan mode. `scan_on_push` is shown as a simple repository setting; it is not a complete vulnerability governance program.

### 10.3 Terraform example – repository policy

Cross-account pulls should be granted only to the exact EKS node role(s) or approved account principals that require them. This example is schematic; replace the principal and actions with the exact policy for the runtime model. ECR image pull is normally node-level for EKS managed/self-managed EC2 nodes, not an application pod's service account role.

```hcl
resource "aws_ecr_repository_policy" "orders_pull" {
  repository = aws_ecr_repository.service["orders"].name
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Sid    = "AllowApprovedProductionNodeRolePull"
      Effect = "Allow"
      Principal = {
        AWS = var.prod_apps_eks_node_role_arn
      }
      Action = [
        "ecr:BatchCheckLayerAvailability",
        "ecr:BatchGetImage",
        "ecr:GetDownloadUrlForLayer"
      ]
    }]
  })
}
```

The node role also needs `ecr:GetAuthorizationToken` with `Resource: "*"` in its identity policy. Cross-account access requires both the repository resource policy and caller-side identity policy to allow the request. Prefer the AWS managed `AmazonEC2ContainerRegistryPullOnly` policy where it meets the standard, or a reviewed least-privilege equivalent. Fargate uses its pod execution role. Validate the actual EKS node provisioning model from Phase 5.

### 10.4 Terraform workflow

```bash
terraform fmt -check -recursive
terragrunt hclfmt
terragrunt validate
terragrunt plan
```

Run these in the correct stack directory using the Phase 4 remote state and OIDC plan role. A production apply is performed only through the approved GitHub Actions/Terragrunt pipeline from the protected main branch, with the plan reviewed and the apply role gated. Do not apply ECR changes from an engineer laptop to production. Do not manually edit remote state to fix repository drift.

## 11. AWS Console implementation guide

### 11.1 Create an ECR private repository

1. Sign in through IAM Identity Center and select the approved `shared-services` account.
2. Open **Amazon ECR → Private registry → Repositories**.
3. Select **Create repository**.
4. Choose **Private** and enter a lowercase name such as `orders`.
5. Set image tag mutability to **Immutable** for release repositories.
6. Configure the approved encryption setting and KMS key where required.
7. Configure image scanning according to the registry-level security design; verify whether basic or enhanced scanning is enabled and what it covers.
8. Add mandatory tags.
9. Create the repository and inspect its URI, encryption and mutability settings.
10. Add a repository policy only for approved cross-account pull roles; keep push permissions in the scoped CI role.

### 11.2 Configure replication

1. Open **Amazon ECR → Private registry → Replication** in `us-east-1`.
2. Configure a replication rule for approved release and base-image repository prefixes.
3. Select destination account and `us-west-2` Region.
4. Configure the destination registry permissions required for replication.
5. Confirm the destination account's repository creation template, encryption, scanning and lifecycle defaults.
6. Push a test image to a non-production test repository and verify the replica appears with the same digest.
7. Record the replication result and any delay in the DR readiness evidence.

### 11.3 Configure pull-through cache

1. Open ECR private registry settings and choose **Pull through cache**.
2. Configure the upstream registry and authentication secret if the upstream requires it.
3. Set a controlled namespace/prefix such as `docker-hub/` or `ghcr/`.
4. Create repository creation templates for encryption, tags, scanning and lifecycle defaults.
5. Restrict which upstream repositories developers may use through policy and review.
6. Test a cache miss, cache hit and upstream failure; record expected behaviour.

Console changes are for understanding and controlled break-glass only. Terraform remains the source of truth for persistent infrastructure. Any emergency console change must be ticketed and reconciled into IaC.

## 12. AWS CLI implementation and verification

### 12.1 Login and identity

```bash
aws sso login --profile meridian-shared-services
aws sts get-caller-identity --profile meridian-shared-services
aws configure get region --profile meridian-shared-services
```

Verify that the account and role are the approved shared-services identity before changing ECR.

### 12.2 Create a repository (illustrative)

```bash
aws ecr create-repository \
  --repository-name orders \
  --image-tag-mutability IMMUTABLE \
  --encryption-configuration encryptionType=KMS,kmsKey=<ECR_KMS_KEY_ARN> \
  --image-scanning-configuration scanOnPush=true \
  --region us-east-1 \
  --profile meridian-shared-services
```

The CLI request shape and scanning mode must be checked against the installed AWS CLI and current ECR API. Registry-level enhanced scanning may supersede or change the significance of repository `scanOnPush`; verify the effective scan configuration after creation.

### 12.3 Authenticate Docker to ECR

```bash
aws ecr get-login-password --region us-east-1 --profile meridian-shared-services \
  | docker login --username AWS --password-stdin \
    <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com
```

The ECR authorization token is temporary. Do not store it in source control or paste it into logs.

### 12.4 Build and inspect locally

```bash
docker buildx version
docker buildx build \
  --platform linux/arm64 \
  --tag orders:dev \
  --load \
  .

docker image inspect orders:dev
docker image ls orders:dev
docker history --no-trunc orders:dev
```

`--load` loads the result into the local Docker image store for local testing. For a multi-platform output, use a registry push or OCI output rather than assuming a local single-platform Docker store can load every manifest form.

### 12.5 Run with restrictive local settings

```bash
docker run --rm \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --cap-drop ALL \
  --security-opt no-new-privileges:true \
  --user 10001:10001 \
  -p 8080:8080 \
  orders:dev
```

Adapt the UID and writable directories to the actual image. This is a local hardening smoke test, not a substitute for the Kubernetes security context in Phase 9.

### 12.6 Tag and push

```bash
REGION=us-east-1
ACCOUNT_ID=<SHARED_SERVICES_ACCOUNT_ID>
SERVICE=orders
GIT_SHA=$(git rev-parse HEAD)
REGISTRY="${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com"

aws ecr describe-repositories --repository-names "$SERVICE" --region "$REGION"
docker tag "${SERVICE}:dev" "${REGISTRY}/${SERVICE}:${GIT_SHA}"
docker push "${REGISTRY}/${SERVICE}:${GIT_SHA}"
```

For production, this push is performed by the Phase 8 CI workflow using a short-lived GitHub OIDC role, not by a developer's personal credentials. The developer commands illustrate the mechanics only.

### 12.7 Verify image and digest

```bash
aws ecr describe-images \
  --repository-name orders \
  --image-ids imageTag="$GIT_SHA" \
  --region us-east-1 \
  --query 'imageDetails[0].{digest:imageDigest,pushed:imagePushedAt,tags:imageTags}'
```

Record the returned digest. Then verify the digest can be pulled and inspect it. Never infer the digest from the tag string.

### 12.8 Verify scanning, lifecycle and replication

```bash
aws ecr describe-image-scan-findings \
  --repository-name orders \
  --image-id imageTag="$GIT_SHA" \
  --region us-east-1

aws ecr get-lifecycle-policy \
  --repository-name orders --region us-east-1

aws ecr describe-images \
  --repository-name orders \
  --image-ids imageTag="$GIT_SHA" \
  --region us-west-2
```

The scan-findings command can return no scan data or a status indicating that the image has not been scanned, depending on configured scanning mode and timing. Check the registry's effective scanning configuration and use the corresponding current ECR APIs for enhanced scanning findings. A missing replica immediately after push may be replication lag; verify again and inspect replication events/permissions rather than assuming success.

### 12.9 EKS pull verification

```bash
kubectl -n orders describe pod <POD_NAME>
kubectl -n orders get events --sort-by=.lastTimestamp
kubectl -n orders get pod <POD_NAME> -o jsonpath='{.status.containerStatuses[*].imageID}'
```

The `imageID` should resolve to the expected image digest (format varies by runtime). Check `ImagePullBackOff` events, node IAM role, repository policy, endpoint DNS/connectivity, Region and architecture. Do not add broad permissions to the application pod's IAM role to solve a node-level ECR pull failure.

## 13. IAM and network security

### 13.1 CI push identity

The blueprint uses GitHub OIDC rather than long-lived AWS access keys. Each service has a role constrained by repository and branch/environment claims. A role for `orders` can push only to the `orders` ECR repository; a workflow from another repository must not be able to assume it. PR workflows should receive no push permission or a separately scoped read-only role. Use short-lived STS credentials and protect workflow changes with CODEOWNERS and branch rules.

The exact OIDC `sub` claim strategy must be checked against current GitHub token subject formats and the organisation's immutable repository ID policy. Do not copy a sample trust policy without testing the actual claims emitted by the workflow.

### 13.2 EKS image pull identity

For EKS EC2 managed/self-managed nodes, kubelet pulls ECR images using the node IAM role. That role needs ECR pull permissions. Fargate uses the pod execution role. ECR image pull is distinct from application AWS API access: an application Pod Identity/IRSA role should not receive ECR push permissions.

### 13.3 Network path

For private EKS nodes and private build runners:

- Verify ECR API and Docker registry interface VPC endpoints where the network design requires PrivateLink.
- Verify S3 gateway endpoint routing for ECR layer downloads where applicable.
- Ensure endpoint security groups allow TCP 443 from node/build subnets.
- Verify private DNS is enabled and resolves to the intended endpoint addresses.
- Confirm Network Firewall, DNS Firewall, NACLs and security groups do not block required endpoints.
- Avoid broad internet egress from production nodes solely to pull images.

### 13.4 Encryption and secrets

ECR encrypts stored images at rest using the configured encryption setting. KMS key policies must allow ECR and the relevant principals as required. TLS protects registry API/data transfer. Do not store application secrets in images; retrieve runtime secrets through the Phase 2 Secrets Manager/External Secrets pattern. A container image is widely replicated and cached, so any secret accidentally embedded in it must be treated as compromised and rotated.

## 14. Payments isolation and compliance

The blueprint keeps payment workloads in `prod-payments` with a dedicated EKS cluster, restricted egress through Network Firewall and separate data encryption controls. It also explicitly states that the platform does not store PAN; processor tokens are used instead. Containerisation must preserve these boundaries:

- Payment service source, image build permissions, ECR repository, deployment permissions and runtime access are reviewed as part of the payment security boundary.
- Do not include card data, processor credentials, payment tokens, production data snapshots or secrets in build contexts or image layers.
- Use a separate scoped CI role and production approval path for payment images.
- Restrict image pull to the payment node roles and approved DR roles.
- Verify signing and provenance policy for payment images before admission.
- Keep build logs and SBOMs free of credentials and sensitive runtime data.
- Maintain a traceable link from source commit to image digest to deployed workload.

Whether payment images are stored in the central shared-services ECR with cross-account access or replicated into a payments-account registry is an explicit design decision to approve. Do not silently infer that central registry placement overrides account isolation.

## 15. High availability and disaster recovery

Container images are immutable artifacts that should be reproducible and available in both Regions. The blueprint's application DR design is active-primary/warm-standby: `us-east-1` is primary and `us-west-2` is warm standby. EKS in the DR Region runs the same approved manifests at reduced capacity. ECR replication supports the image availability part of that design; it does not itself provide application DR.

Required controls:

1. Replicate production release and approved base-image repositories to `us-west-2`.
2. Verify that the exact digest referenced by the DR GitOps configuration exists in the DR registry.
3. Preserve signing/attestation verification material and policies in the DR environment.
4. Test image pulls from DR EKS nodes without depending on the primary Region.
5. Ensure repository policies and KMS keys in the destination account/Region permit the intended pull path.
6. Keep enough prior images for rollback and incident response.
7. Rebuild from source if replication is unavailable, but only through the approved, repeatable build process; never rebuild an ad-hoc “equivalent” image during a production incident.

RPO/RTO for ECR artifact availability is not a standalone AWS service guarantee. Replication is asynchronous; verify actual replication latency and set an operational readiness threshold. The blueprint's Tier 0 application regional failover target is separate from the registry replication objective.

## 16. Observability and operations

### 16.1 Signals to collect

- Build duration and cache hit ratio.
- Build failures by service and stage.
- Image compressed/uncompressed size trend.
- ECR repository storage and image count.
- ECR push/pull failures and throttling.
- ECR scan findings by severity, age and owning squad.
- Base-image age and time since last rebuild.
- Image pull duration and `ImagePullBackOff` events in EKS.
- Replication status and time-to-replica in `us-west-2`.
- Signature/attestation verification failures.
- Percentage of production pods using digest-pinned images.

### 16.2 Operational ownership

| Activity | Primary owner | Evidence |
|---|---|---|
| Base image maintenance | Platform engineering | Weekly rebuild record, scan report, signature and release notes. |
| Service Dockerfile | Owning squad | Reviewed PR, tests, image metadata and owner tag. |
| ECR registry policy | Platform + Security | Terraform plan, policy review and audit events. |
| Vulnerability triage | Service owner + Security | Finding ticket, SLA, fix or time-bound exception. |
| Cross-region replication | Platform SRE | Replication check and DR pull test. |
| Payment image approval | Payments squad + Security | Payment-specific change approval and evidence. |

### 16.3 Logging

Build logs should include build identifier, source revision and result, but must redact tokens and secrets. ECR API activity is auditable through CloudTrail. EKS events and container stdout/stderr are handled by the observability design in Phase 11. Avoid logging environment variables or dumping full process environments when diagnosing a container.

## 17. Cost optimisation

Primary cost drivers include ECR storage, cross-region replication/storage, data transfer, build compute, registry cache storage and vulnerability scanning features. Optimise by:

- Keeping runtime images small and removing unused tags/layers.
- Using lifecycle rules with a rollback-aware retention policy.
- Reusing common approved base layers across service images.
- Using registry-backed BuildKit cache for ephemeral builders while expiring cache artifacts separately.
- Avoiding unnecessary multi-architecture builds.
- Removing abandoned PR images after a defined period.
- Replicating only required repositories, not every experimental image.
- Measuring pull-through cache value against storage and scan cost.
- Rebuilding base images on a predictable cadence rather than every application commit.

Do not delete images that are still referenced by active workloads or needed for rollback/DR. ECR storage is generally cheaper than losing the ability to reproduce a known-good release during an incident; retention should be based on service tier and recovery objectives.

## 18. Validation and testing plan

### 18.1 Developer workstation checks

```bash
docker buildx build --platform linux/arm64 --load -t orders:local .
docker image inspect orders:local
docker history --no-trunc orders:local
docker run --rm --read-only --cap-drop ALL --security-opt no-new-privileges:true \
  --user 10001:10001 -p 8080:8080 orders:local
```

Then execute service health/smoke tests, confirm graceful SIGTERM handling, verify non-root identity, and confirm the application starts with no network dependency on developer-local files.

### 18.2 Registry checks

- Repository is in the correct account and Region.
- Tag mutability is immutable for release images.
- Encryption, scanning and lifecycle policy match approved standard.
- CI role can push only to its intended repository.
- Another service's role cannot push to the repository.
- EKS node role can pull; application service role cannot push.
- Cross-region replica has the same digest.
- Lifecycle preview does not delete active/rollback images.
- Image digest and scan status are recorded.

### 18.3 Runtime checks

- Pod runs on intended ARM64 node.
- Container runs as non-root.
- Root filesystem can be read-only.
- No unexpected writable path is needed.
- Container handles SIGTERM within configured grace period.
- No secret exists in image config/history/layers.
- Admission policy rejects an unapproved registry or unsigned image.
- Application remains stateless across pod replacement.

### 18.4 Failure injection

In a non-production environment, test:

- Invalid image tag/digest.
- ECR access denied.
- ECR endpoint unavailable.
- Missing image in DR Region.
- Wrong CPU architecture.
- Expired/invalid build credentials.
- Base image with a critical vulnerability.
- Image signature/attestation mismatch.
- Runtime read-only filesystem failure.
- Graceful shutdown timeout.

Record the expected failure mode, alert, owner and recovery steps before production use.

## 19. Troubleshooting runbook

| Symptom | Likely causes | First checks | Corrective action |
|---|---|---|---|
| `no matching manifest for linux/arm64` | Image built only for amd64 or wrong manifest | Inspect image manifest and build platform | Rebuild/test for ARM64 or add a documented per-service architecture requirement. |
| `ImagePullBackOff` | Wrong URI/tag, missing repository policy, node role lacks pull permissions, endpoint/DNS/network issue | `kubectl describe pod`; node role; ECR repo URI; endpoint DNS and SG | Fix node-level ECR pull access or network path; do not grant broad pod permissions. |
| `AccessDeniedException` on push | OIDC trust claim mismatch or missing ECR push action | `aws sts get-caller-identity`; CloudTrail; IAM policy and OIDC `sub` | Correct repo/branch trust and repository-scoped push actions. |
| Tag already exists | Immutable tag collision | Check commit SHA and existing image metadata | Do not overwrite; investigate duplicate workflow or use a new source revision. |
| Image unexpectedly large | Build context includes artifacts, wrong final stage, dependency bloat | `docker history`; inspect layers and `.dockerignore` | Restrict context, multi-stage build, remove unused dependencies. |
| Secret detected in image | Secret copied into context/layer or passed as ARG/ENV | Scan image layers and build logs | Treat as exposed: revoke/rotate secret, remove artifact, fix build and audit usage. |
| Container exits immediately | Wrong entrypoint, missing runtime library, wrong artifact path, app config error | `kubectl logs`; local `docker run`; inspect image config | Correct runtime dependencies/entrypoint and add smoke tests. |
| Permission denied with non-root user | File copied as root, writable path absent | Inspect UID/GID and file permissions | Use `COPY --chown`, pre-create only required writable paths in base image. |
| Read-only filesystem error | App writes to root path or temp directory | Container logs and filesystem write location | Redirect writes to explicit tmpfs/volume; keep root read-only. |
| `exec format error` | Architecture mismatch | Node architecture and image platform | Build matching architecture; verify image index and native libraries. |
| ECR scan missing | Scan mode/config mismatch, scan not complete, unsupported artifact/state | Registry scan configuration and scan status | Confirm current ECR scanning configuration and query the appropriate findings API. |
| DR pull fails | Replica not present, KMS/policy/Region mismatch | `describe-images` in DR; repo policy; key policy | Repair replication/policy and make digest presence a release readiness gate. |

Useful commands:

```bash
# Image metadata and layers
docker image inspect <IMAGE>
docker history --no-trunc <IMAGE>

# EKS events and logs
kubectl -n <NAMESPACE> describe pod <POD>
kubectl -n <NAMESPACE> get events --sort-by=.lastTimestamp
kubectl -n <NAMESPACE> logs <POD> --all-containers=true --previous

# Registry repository and image metadata
aws ecr describe-repositories --repository-names <REPOSITORY> --region <REGION>
aws ecr describe-images --repository-name <REPOSITORY> --region <REGION>
aws ecr get-repository-policy --repository-name <REPOSITORY> --region <REGION>
```

## 20. Common mistakes to avoid

1. Shipping a full build toolchain in the production image.
2. Using `latest` or mutable release tags as production identity.
3. Building only `amd64` while production nodes are Graviton/ARM64.
4. Assuming a multi-stage Dockerfile automatically makes the final image secure.
5. Running as root or granting unnecessary Linux capabilities.
6. Making the entire container filesystem writable because one temp directory needs writes.
7. Embedding secrets in `ARG`, `ENV`, copied files or deleted layers.
8. Copying the entire repository, including `.git`, local credentials and Terraform state, into the build context.
9. Using unpinned base-image tags without a controlled update process.
10. Treating a scan result as a deployment block without enforcing a policy gate.
11. Treating a signed tag as proof that the deployed digest is the signed digest.
12. Granting ECR push permissions to all EKS workloads or pull permissions to an application role unnecessarily.
13. Forgetting cross-region image replication before declaring DR ready.
14. Allowing lifecycle rules to expire images still used by production or required for rollback.
15. Centralising payment images without explicitly validating the `prod-payments` account boundary.
16. Debugging distroless images by permanently adding shells and tools to production artifacts.
17. Storing application state in the container writable layer.
18. Claiming reproducibility without recording source, dependency locks, base digests and builder identity.

## 21. Phase 8 hand-off contract

Phase 8 CI must consume this Phase 7 standard and implement:

- Reusable service build workflow in `platform-ci`.
- Unit/integration tests and linting before image publication.
- SAST, dependency and secret scanning.
- Container image vulnerability scanning and policy thresholds.
- BuildKit with `linux/arm64` as default.
- ECR push using short-lived GitHub OIDC role scoped to one repository.
- Commit-SHA tag and digest output.
- SBOM generation (blueprint: CycloneDX via Syft).
- Image signing and attestation (blueprint: Cosign).
- GitOps promotion by digest, not tag.
- No cluster credentials in CI; Argo CD performs deployment in Phase 10.

Blueprint performance targets are planning goals: PR checks under 8 minutes at p90, merge-to-signed-image under 6 minutes, merge-to-dev under 15 minutes. These figures are not guaranteed and must be measured against real services and runners.

## 22. Acceptance criteria

Phase 7 documentation is ready for review when all of the following are true:

- [ ] Docker and OCI fundamentals are explained.
- [ ] Java 21 multi-stage Dockerfile follows the blueprint pattern.
- [ ] Go, Node.js and Python examples are included with adaptation caveats.
- [ ] `.dockerignore`, layer caching and BuildKit secret handling are covered.
- [ ] ARM64/Graviton default and per-service exception are explicit.
- [ ] ECR account/Region placement and payments isolation are documented.
- [ ] Tag immutability and digest-based deployment are explained.
- [ ] ECR scanning, lifecycle, replication and pull-through cache are covered.
- [ ] Terraform examples follow `infra-modules`/`infra-live` and stack separation.
- [ ] AWS Console steps and CLI verification commands are included.
- [ ] EKS node image-pull permissions are distinguished from application Pod IAM.
- [ ] Container security, supply-chain controls and admission policy interface are documented.
- [ ] DR image availability and failure testing are covered.
- [ ] Troubleshooting, operational ownership, cost and knowledge exercises are included.
- [ ] No sample is represented as deployed or production-validated.

## 23. Knowledge check

1. What is the difference between a container image and a running container?
2. Why does the final stage of a multi-stage build not need the compiler or package manager?
3. Why does the blueprint default to `linux/arm64`?
4. Why is an image digest stronger deployment identity than a tag?
5. Why should build secrets use BuildKit secret mounts instead of Docker `ARG` or `ENV`?
6. What permissions does an EKS EC2 node role need to pull a private ECR image?
7. Why should an application Pod Identity role not receive ECR push permissions?
8. What is the difference between an ECR release repository and a pull-through cache repository?
9. Why is immutable tag policy appropriate for release repositories but potentially inappropriate for upstream cache tags?
10. What is the operational consequence of not replicating the exact release digest to `us-west-2`?
11. Why is a signed image not sufficient unless admission policy verifies the signer and provenance?
12. How can a read-only root filesystem break an otherwise correctly built application?
13. Why is a container image not an appropriate place to store sessions, order state or payment secrets?
14. What additional approval is required before central ECR is used for payment images?
15. How do you prove that the digest running in EKS is the same digest that CI scanned and signed?

## 24. Practical exercises

### Exercise A – Containerise a Spring Boot service

Create a multi-stage Dockerfile for a sample `orders` service. Build for ARM64, run as UID 10001, and verify the final image contains only the runtime JRE and application artifact. Compare the image size with a single-stage development image and explain the difference.

### Exercise B – Prove secret hygiene

Create a harmless test secret marker and demonstrate how a bad Dockerfile using `ARG` or `COPY` can leak it into image metadata/layers. Remove the artifact, rotate/delete the test value, then rebuild using BuildKit secret mounts. Never use a real AWS credential.

### Exercise C – ECR least privilege

Create a non-production ECR repository. Configure an immutable release tag, push a test image, verify that reusing the same tag fails, and confirm a different repository's CI role cannot push to it.

### Exercise D – EKS pull and architecture

Deploy a test image by digest to a non-production ARM64 EKS node. Verify the image ID, node architecture, non-root user and pull events. Deliberately test an incompatible architecture and document the failure.

### Exercise E – DR replication

Push an image to `us-east-1`, wait for replication, and verify the same digest in `us-west-2`. Simulate the primary registry being unavailable in a test environment and confirm the DR cluster can pull the replicated digest.

### Exercise F – Admission policy

In a non-production cluster, create policy tests that reject a non-ECR image, a mutable tag and an image without the expected signature/attestation. Document policy exceptions and how emergency access is audited.

## 25. Completion checklist and project status

The Phase 7 documentation scope is written. The checklist below tracks implementation-specific decisions and evidence that remain outstanding; it does not imply that ECR repositories, Terraform stacks, Dockerfiles, scanners, signatures or EKS policies have been deployed or validated in a live AWS account.

**Implementation and acceptance evidence checklist:**

- [ ] Architecture reviewed against the Meridian blueprint.
- [ ] Exact base-image digests and service build paths confirmed by owning squads.
- [ ] ECR central-versus-payment-account image boundary approved.
- [ ] Terraform module and provider versions validated in `infra-live`.
- [ ] ECR scan mode and current API behaviour validated in the target account.
- [ ] Cross-region replication and lifecycle retention thresholds approved.
- [ ] Dockerfile templates tested against actual service repositories.
- [ ] Phase 8 hand-off accepted by CI/platform owners.

**Next roadmap phase:** Phase 8 – CI Pipeline. The official roadmap remains exactly 18 phases, numbered Phase 0 through Phase 17. Phase 17 remains the final phase; no Phase 18 is created.

---

## 26. References

### Meridian blueprint

- Section 4 – Network design, private subnets and VPC endpoints (PDF pages 25–29).
- Section 5 – Terraform repositories, stack layers and remote state (PDF pages 30–36).
- Section 6 – EKS cluster inventory and Graviton node architecture (PDF pages 37–38 onward).
- Section 8 – Security, PCI boundary, signed images and security testing (PDF pages 53–55).
- Section 9 – Repositories, GitHub OIDC, ECR, multi-stage images, ARM64, Cosign and digest promotion (PDF pages 57–61).
- Section 10 – GitOps image digest promotion (PDF pages 62–63).

### Current technical documentation

- Docker build best practices: https://docs.docker.com/build/building/best-practices/
- Docker multi-stage builds: https://docs.docker.com/build/building/multi-stage/
- Docker build secrets: https://docs.docker.com/build/building/secrets/
- Docker cache optimisation: https://docs.docker.com/build/cache/optimize/
- Amazon ECR tag mutability: https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html
- Creating ECR private repositories: https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-create.html
- Using ECR images with EKS: https://docs.aws.amazon.com/AmazonECR/latest/userguide/ECR_on_EKS.html
- ECR pull-through cache: https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache.html
- ECR repository creation templates: https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-creation-templates.html
- EKS node IAM role: https://docs.aws.amazon.com/eks/latest/userguide/create-node-role.html

Technical references should be rechecked at implementation time because Docker, ECR, AWS provider, EKS and Kubernetes features evolve.
