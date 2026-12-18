# Phase 9 – Application Deployment Architecture

> **Project:** Meridian Commerce Platform  
> **Phase:** 9 of 18  
> **Status:** Documentation chapter – complete; implementation validation remains open  
> **Primary Region:** `us-east-1`  
> **Warm-standby DR Region:** `us-west-2`  
> **Primary runtime:** Amazon EKS, Graviton/ARM64 by default, Bottlerocket nodes  
> **Deployment package:** Meridian platform-owned golden-path Helm chart  
> **Configuration source of truth:** `platform-gitops` repository  
> **Next phase:** Phase 10 – CD and GitOps

> **Scope and accuracy note:** This chapter documents the Kubernetes application runtime objects and the Helm configuration contract that sit between a signed CI artifact and a running workload. It does not claim that a cluster, chart, namespace, secret, policy or workload has been deployed or tested. Code is illustrative and must be validated against the actual EKS/Kubernetes, Helm, chart, admission-policy and add-on versions selected for Meridian.

## 1. Purpose and objectives

Phase 9 defines how Meridian services are represented and configured as Kubernetes workloads. Phase 7 standardised the container image. Phase 8 standardised how source becomes a tested, scanned, signed image digest and a GitOps pull request. Phase 9 defines the runtime contract: where the workload runs, how many replicas it needs, what resources it requests, how it receives configuration and secrets, how it is exposed inside the cluster, and how Kubernetes replaces unhealthy instances.

The goal is not to make every squad write arbitrary Kubernetes YAML. The blueprint explicitly selects a **golden-path Helm chart**: platform engineers own the chart and its safe defaults; service teams maintain a small set of values files in `platform-gitops`. This gives the platform team a consistent way to enforce security, tenancy, resource controls and operational conventions across approximately 45 microservices.

### 1.1 Outcomes

By the end of this phase, the reader should be able to:

1. Explain the relationship between a container image, Pod, Deployment, ReplicaSet, Service, Ingress and Helm release.
2. Explain Meridian's namespace-per-microservice tenancy model and how it is provisioned.
3. Structure a shared Helm chart and environment-specific values without copying full manifests into each service repository.
4. Pin an application to the exact image digest produced by Phase 8.
5. Configure CPU/memory requests and limits, replicas, autoscaling inputs, health probes and graceful shutdown.
6. Configure ConfigMaps for non-sensitive settings and External Secrets Operator resources for references to AWS Secrets Manager.
7. Apply namespace quotas, default-deny network policies, Pod Security Admission and least-privilege service accounts.
8. Understand native Kubernetes rolling updates and distinguish them from Argo Rollouts progressive delivery in Phase 10.
9. Render, lint, validate and review deployment configuration before it is reconciled to a cluster.
10. Troubleshoot scheduling, image pull, configuration, readiness, secret sync and rollout failures.

### 1.2 In scope

- Kubernetes workload objects and application runtime model.
- Namespace-per-service conventions and environment/cluster mapping.
- Golden-path Helm chart structure, values, templates and schema.
- Deployment, Service, Ingress integration and service account.
- Resource requests/limits, quotas, LimitRanges, HPA inputs and PodDisruptionBudgets.
- Startup, readiness and liveness probes; graceful termination.
- ConfigMaps, Secrets references, ExternalSecret and AWS Secrets Manager.
- Pod Identity association contract and runtime IAM separation.
- Pod security context, Pod Security Admission, NetworkPolicy and scheduling controls.
- Native rolling update configuration, validation and rollback concepts.
- AWS Console, kubectl, Helm and validation commands.

### 1.3 Out of scope

- Building images and publishing to ECR (Phase 7).
- Source tests, security scanning, SBOM, signing and artifact production (Phase 8).
- Argo CD Applications, ApplicationSets, AppProjects, automated sync and GitOps controller operations (Phase 10).
- Argo Rollouts canary and blue/green analysis, traffic shifting and automated abort (Phase 10).
- Full monitoring platform, SLO dashboards and alert design (Phase 11).
- Full DR/failover procedures (Phase 12).

This chapter defines interfaces to those phases, not their full implementation.

## 2. Meridian deployment architecture baseline

The blueprint's runtime design is built around a small number of production clusters rather than one cluster per service. It describes four production workload clusters plus a management cluster, with payments isolated in its own AWS account and EKS cluster. This chapter uses the `prod-apps-use1` application cluster as its main example and preserves the separate `prod-payments` boundary. The DR Region is `us-west-2`.

Each microservice receives its own namespace. Namespaces are the unit for application tenancy, resource governance, network policy and application ownership; they are not treated as a hard security boundary by themselves. Cluster-wide and AWS account boundaries still matter, particularly for payments.

### 2.1 Runtime request flow

```text
Client
  |
  v
CloudFront + WAF
  |
  v
Internal ALB / AWS Load Balancer Controller
  |
  v
Kubernetes Ingress / Service
  |
  v
Ready application Pods in the service namespace
  |
  +--> Aurora / DynamoDB / Valkey / MSK / OpenSearch / S3
  |       (private networking, TLS, service-specific IAM)
  |
  +--> AWS Secrets Manager through External Secrets Operator
```

The edge and VPC routing design is covered in Phase 3. The data stores and their access patterns are covered in Phase 6. The application deployment configuration must reference these existing services; it must not create a second competing network or data architecture.

### 2.2 CI-to-runtime artifact contract

The deployment configuration consumes the Phase 8 output. The immutable image identity is the ECR repository plus digest, not a mutable tag.

```yaml
image:
  repository: 123456789012.dkr.ecr.us-east-1.amazonaws.com/orders
  digest: sha256:REPLACE_WITH_PHASE_8_DIGEST
```

The account number and digest above are placeholders. Do not copy them into a live repository. A commit tag is useful for humans and traceability; the digest is the deployment identity. The chart should render the image as `repository@digest` when a digest is supplied. A tag-only production deployment should be rejected by chart validation or policy.

The Phase 8 metadata remains associated with the artifact: source revision, workflow identity, SBOM, signature and attestation. Phase 10 and the admission policy layer must verify the required trust evidence before an image is allowed to run. Phase 9 should not attempt to reproduce CI signing inside Helm.

### 2.3 Responsibilities by layer

| Layer | Responsibility | Owner / source of truth |
|---|---|---|
| Image | Application binary, runtime and dependencies | Service source + Phase 7 Dockerfile |
| Artifact evidence | Tests, scans, digest, SBOM, signature, provenance | Phase 8 CI |
| Cluster baseline | EKS, node groups, add-ons, Pod Identity, network | Terraform and Phase 5 |
| Namespace baseline | Namespace, labels, quotas, LimitRange, default policies | Platform infrastructure workflow / Terraform convention |
| Service deployment | Replicas, resources, ports, probes, env, image digest | `platform-gitops` values |
| Shared runtime templates | Deployment/Service/Ingress or Rollout templates | `platform-charts` golden-path chart |
| Reconciliation and rollout | Sync, drift correction, progressive delivery | Argo CD / Argo Rollouts in Phase 10 |

The blueprint says a namespace is created by a template when the service's Terraform folder and Argo entry are added. It also states that the shared chart is platform-owned and service folders hold values rather than copied manifests. Preserve this separation: namespace bootstrap and cluster-level guardrails are not delegated to arbitrary application teams.

## 3. Kubernetes workload fundamentals

### 3.1 Pod

A Pod is the smallest deployable Kubernetes unit. It contains one or more tightly coupled containers that share a network namespace and can share volumes. The normal Meridian pattern is one application container per Pod. A sidecar is justified only when a tightly coupled helper genuinely needs to share the Pod lifecycle or filesystem/network namespace.

Pods are replaceable, not durable identities. A Pod IP can change after rescheduling. Applications must use Kubernetes Services or stable external endpoints rather than hard-coding Pod IPs. Durable business state belongs in the Phase 6 data services, not in a container's writable layer or an ephemeral Pod filesystem.

### 3.2 Deployment and ReplicaSet

A Deployment is the standard controller for stateless interchangeable application replicas. The Deployment controller creates and updates ReplicaSets; the ReplicaSet creates Pods to satisfy the desired replica count. Engineers should update the Deployment template, not manually edit the ReplicaSet or individual Pods.

A Deployment is appropriate for stateless API services such as catalogue, search API, wishlist and order API components where any healthy replica can serve a request. A StatefulSet is reserved for workloads that genuinely require stable identities and persistent volume association; it is not a default choice for application microservices whose state belongs in managed AWS services.

### 3.3 Service

A Kubernetes Service gives a stable virtual endpoint to a changing set of Pods. A ClusterIP Service is the normal internal service abstraction. The AWS Load Balancer Controller integrates an Ingress with an ALB according to the platform's ingress conventions. A Service selector must match the Pod labels emitted by the chart; selector drift is a frequent cause of an empty EndpointSlice and failed traffic routing.

### 3.4 Ingress

Ingress describes HTTP(S) routing into cluster Services. In Meridian, the AWS Load Balancer Controller provisions/configures ALB integration. The chart should expose only the fields squads need, such as host/path and service port. It should not permit arbitrary annotations that bypass central TLS, WAF, authentication, target type or network controls. The exact annotation allow-list belongs to the platform chart contract and must be tested against the installed controller version.

## 4. Namespace tenancy and cluster placement

### 4.1 Namespace-per-microservice

The blueprint's rule is one namespace per microservice. Example namespaces include `orders`, `wishlist`, `catalogue`, `inventory` and `identity`. Names should be stable, lowercase DNS labels, and consistent across environments where practical. A namespace is a management and policy scope, not an AWS account boundary and not a substitute for a separate payments cluster.

Recommended namespace labels:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: orders
  labels:
    app.kubernetes.io/part-of: meridian
    app.kubernetes.io/name: orders
    meridian.io/squad: checkout
    meridian.io/tier: "0"
    meridian.io/environment: production
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

This is an illustrative namespace manifest. In the Meridian operating model, namespace creation is managed by the platform/Terraform bootstrap path, not created ad hoc by each application Helm release. Pod Security Admission labels must be checked against the cluster Kubernetes version and the chosen policy standard before rollout.

### 4.2 Environment and cluster mapping

A service's values are separated by environment and target cluster. The blueprint's GitOps repository layout includes base service values and production Region-specific overlays, for example `values-prod-use1.yaml` and `values-prod-usw2.yaml`. Dev and staging have their own overlays and smaller capacity values. Do not encode account IDs, credentials or secrets in these files.

A conceptual layout:

```text
platform-gitops/
├── apps/
│   ├── orders/
│   │   ├── base.yaml
│   │   ├── values-dev.yaml
│   │   ├── values-staging.yaml
│   │   ├── values-prod-use1.yaml
│   │   └── values-prod-usw2.yaml
│   └── wishlist/
│       ├── base.yaml
│       ├── values-dev.yaml
│       ├── values-staging.yaml
│       ├── values-prod-use1.yaml
│       └── values-prod-usw2.yaml
├── applicationsets/       # Phase 10 owns Argo CD definitions
└── projects/              # Phase 10 owns AppProjects
```

The `platform-charts` repository owns the reusable chart:

```text
platform-charts/
└── charts/
    └── service/
        ├── Chart.yaml
        ├── values.yaml
        ├── values.schema.json
        └── templates/
            ├── _helpers.tpl
            ├── deployment.yaml
            ├── service.yaml
            ├── ingress.yaml
            ├── configmap.yaml
            ├── serviceaccount.yaml
            ├── hpa.yaml
            ├── pdb.yaml
            ├── externalsecret.yaml
            └── networkpolicy.yaml
```

The list is a suggested chart composition, not a claim that every service needs every object. Optional resources should be gated by explicit values and schema validation. Do not put Argo CD ApplicationSets or Argo Rollouts analysis templates into this phase's application chart unless the platform team has explicitly standardised them; progressive delivery is designed in Phase 10.

### 4.3 Namespace guardrails

Meridian's blueprint identifies the following controls:

- ResourceQuota per namespace to cap aggregate consumption.
- LimitRange to define default requests and limits for containers that omit them.
- Pod Security Admission in `restricted` mode.
- Default-deny ingress and egress NetworkPolicy with explicit allows for ingress, DNS and approved upstreams.
- A dedicated IAM role for each service account using EKS Pod Identity.
- Production human access is view-only by default; Argo CD is the deployment actor.
- PriorityClass by service tier, so critical workloads receive appropriate scheduling/eviction treatment.

A namespace alone does not prevent a user with broad cluster-admin privileges from crossing boundaries. RBAC, admission controls, network policies, node isolation and AWS account boundaries must work together.

## 5. Golden-path Helm chart

### 5.1 Why Helm

Helm packages Kubernetes resources into a versioned chart. Templates generate Kubernetes manifests from default chart values plus environment/service-specific overrides. This lets Meridian maintain one secure deployment pattern and apply consistent changes across many services.

Helm is not the GitOps controller. It renders and packages resources; Argo CD will later reconcile the rendered desired state from Git. The distinction is important: a local `helm upgrade` is not the normal production deployment path in Meridian.

### 5.2 Chart metadata

Illustrative `Chart.yaml`:

```yaml
apiVersion: v2
name: service
description: Meridian golden-path chart for stateless microservices
type: application
version: 2.7.0
appVersion: "1.0.0"
```

`version` identifies the chart package. `appVersion` is informational application metadata and is not a substitute for the ECR digest. The blueprint names a golden-path chart release `v2.7.0` in its Argo CD example; actual chart versioning and release process must be aligned with that convention.

### 5.3 Values design

A chart should expose a deliberate, documented interface rather than every Kubernetes API field. A service team should not need to write raw Pod specs. The chart owns security contexts, standard labels, probes, termination behaviour and common policy defaults. Teams provide service-specific inputs such as port, tier, replica range, resources, environment variables and secret references.

Illustrative `values.yaml` defaults:

```yaml
service:
  name: ""
  tier: 2
  squad: ""

image:
  repository: ""
  digest: ""

replicas:
  min: 3
  max: 20

container:
  port: 8080
  command: []
  args: []

env: {}
config: {}

resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    memory: 1Gi

autoscaling:
  enabled: true
  cpuTarget: 60

probes:
  startup:
    path: /health/startup
  readiness:
    path: /health/ready
  liveness:
    path: /health/live

externalSecrets: []
ingress:
  enabled: false
  host: ""
  path: /
```

The defaults are illustrative. The blueprint's worked example for `orders` uses Tier 0, 12–60 replicas, CPU request 1 core, memory request/limit 2 GiB and a JVM memory setting. Other services need measured profiles. Do not copy a single resource profile across all services.

### 5.4 Values schema

A `values.schema.json` should reject missing required fields, invalid tiers, malformed digests, negative replica counts, invalid ports and unsafe combinations. A minimal conceptual excerpt:

```json
{
  "$schema": "https://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["service", "image", "replicas", "resources"],
  "properties": {
    "service": {
      "type": "object",
      "required": ["name", "tier"],
      "properties": {
        "name": { "type": "string", "minLength": 1 },
        "tier": { "type": "integer", "minimum": 0, "maximum": 3 }
      }
    },
    "image": {
      "type": "object",
      "required": ["repository", "digest"],
      "properties": {
        "repository": { "type": "string", "minLength": 1 },
        "digest": { "type": "string", "pattern": "^sha256:[a-f0-9]{64}$" }
      }
    }
  }
}
```

This fragment illustrates the contract and is not a complete schema for the example chart. Helm validates supplied values against the schema during commands such as `helm lint` and `helm template`.

### 5.5 Template design principles

- Use helper templates for names, labels and selectors; keep selectors stable across upgrades.
- Keep one Kubernetes resource per template file.
- Quote string values; be explicit about YAML types.
- Use `toYaml`/`nindent` carefully and render every environment overlay in CI.
- Avoid arbitrary user-supplied raw YAML blocks that can create privileged resources.
- Keep cluster-scoped objects, CRDs, namespace creation and platform add-ons out of the service chart.
- Include schema validation and chart tests; chart version changes require review and compatibility notes.
- Use labels consistently: `app.kubernetes.io/name`, `instance`, `component`, `part-of`, `managed-by`, plus Meridian service, squad, tier and environment labels.

### 5.6 Deployment template (illustrative)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "service.fullname" . }}
  labels:
    {{- include "service.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicas.min }}
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels:
      {{- include "service.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "service.selectorLabels" . | nindent 8 }}
    spec:
      serviceAccountName: {{ include "service.serviceAccountName" . }}
      terminationGracePeriodSeconds: 45
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: app
          image: "{{ .Values.image.repository }}@{{ .Values.image.digest }}"
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: {{ .Values.container.port }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          startupProbe:
            httpGet: { path: {{ .Values.probes.startup.path | quote }}, port: http }
            periodSeconds: 5
            failureThreshold: 36
          readinessProbe:
            httpGet: { path: {{ .Values.probes.readiness.path | quote }}, port: http }
            periodSeconds: 5
            failureThreshold: 3
          livenessProbe:
            httpGet: { path: {{ .Values.probes.liveness.path | quote }}, port: http }
            periodSeconds: 10
            failureThreshold: 3
```

Important: this template is a teaching example, not a drop-in chart. It omits helper definitions, volume mounts for explicitly writable paths, HPA integration, Pod topology spread, node selectors/tolerations, optional lifecycle hooks and the platform's ingress integration. It also assumes the application implements the three health endpoints. The chart must not set a static `replicas` field that fights an enabled HPA; the production template needs a well-defined HPA/replica ownership model.

## 6. Image identity and pull access

### 6.1 Use the Phase 8 digest

The release values should record:

- ECR repository URI for the service and environment/account.
- Exact `sha256` digest produced by CI.
- Source commit and build metadata, retained as review evidence.
- Platform architecture compatibility (`linux/arm64` by default for Graviton).

The chart should render the digest reference and never use `latest`. A digest cannot be retargeted to different image bytes. A tag can be moved unless the repository and policy prevent it.

### 6.2 ECR image pull permissions

The EKS node role needs the ECR pull permissions required by the container runtime to authenticate and download image layers. This is distinct from the CI push role documented in Phase 8. Application Pod Identity roles should not be given ECR pull permissions merely because the application runs in the Pod; image pulling is performed by the node/container runtime path.

Cross-account ECR access requires both repository policy and identity permissions to align. Validate the registry boundary for the payment workload before enabling its deployment. The unresolved Phase 7/8 decision remains: central shared-services ECR versus payments-account ECR. Do not silently choose one.

### 6.3 Architecture compatibility

Meridian defaults to Graviton/ARM64. Every production image must publish a compatible `linux/arm64` image or a multi-platform manifest containing ARM64. If an image is x86-only, scheduling must deliberately use an approved AMD64 node pool; do not let the workload land on an incompatible node and fail with an exec format error.

## 7. Resource management and scaling

### 7.1 Requests and limits

A request is the resource amount Kubernetes uses when scheduling a Pod. A limit is the enforced upper bound for a container. CPU requests influence placement and relative CPU shares; CPU limits can throttle a process. Memory limits are enforced through memory control and an over-limit process may be OOM-killed.

Meridian's blueprint example uses a CPU request and memory request/limit, and deliberately omits a CPU limit for a latency-sensitive Java service to avoid CPU throttling. This is a design choice, not a universal rule. Teams must load-test and monitor CPU throttling, memory working set, OOM kills and node pressure before finalising values.

Example values:

```yaml
resources:
  requests:
    cpu: "1"
    memory: 2Gi
  limits:
    memory: 2Gi
```

Set requests for every production container. Set memory limits based on observed peak working set plus safe headroom. Decide CPU limits through measured workload behaviour and namespace policy. Sidecars count toward the Pod's total resource footprint.

### 7.2 ResourceQuota and LimitRange

ResourceQuota caps aggregate namespace consumption, such as total requested CPU/memory, Pod count and object count. LimitRange can provide defaults and min/max constraints for individual containers or Pods. They protect the cluster from a runaway service or a team accidentally requesting unbounded capacity.

Illustrative ResourceQuota:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: orders-compute
  namespace: orders
spec:
  hard:
    requests.cpu: "80"
    requests.memory: 160Gi
    limits.memory: 200Gi
    pods: "200"
```

Illustrative LimitRange:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: container-defaults
  namespace: orders
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: 250m
        memory: 512Mi
      default:
        memory: 1Gi
      max:
        memory: 8Gi
```

These numbers are examples only. Quota sizing must account for HPA maximum replicas, rollout surge, sidecars, batch jobs and headroom. If quota equals the exact steady-state replica footprint, a rolling update can fail because the new ReplicaSet needs temporary extra capacity.

### 7.3 Horizontal Pod Autoscaler

HPA adjusts replica count based on metrics such as CPU utilisation relative to requests. It does not create nodes directly. If the cluster has insufficient capacity, Pods remain Pending until Karpenter provisions a node or capacity is otherwise made available. HPA and Karpenter therefore operate at different layers:

1. HPA decides how many Pods should exist.
2. The scheduler tries to place them using requests and constraints.
3. Karpenter reacts to unschedulable Pods and provisions suitable nodes.

Illustrative HPA:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: orders
  namespace: orders
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: orders
  minReplicas: 12
  maxReplicas: 60
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
```

The `minReplicas` and `maxReplicas` are aligned with the blueprint's worked Tier 0 `orders` example. Actual values must be based on capacity tests. If CPU utilisation is used, CPU requests must be set or the utilisation calculation cannot work as expected. Custom metrics such as request rate or queue depth may be more appropriate for some services; metric adapter and KEDA design are handled with the platform/observability work.

Do not let Helm and HPA fight over the replica count. When HPA is enabled, the chart should avoid continuously reapplying a fixed replica count after the HPA changes it; use a deliberate template pattern and validate it under the selected GitOps reconciliation settings.

### 7.4 PodDisruptionBudget and topology spread

A PodDisruptionBudget (PDB) limits voluntary disruptions, such as node drains, by requiring a minimum number or percentage of Pods to remain available. It does not prevent involuntary node failure, and it cannot make a single-replica service highly available.

Illustrative PDB:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: orders
  namespace: orders
spec:
  minAvailable: 80%
  selector:
    matchLabels:
      app.kubernetes.io/name: orders
```

Spread replicas across Availability Zones using topology spread constraints or anti-affinity where appropriate. Ensure enough replicas and capacity exist in each zone. PDB, topology spread and Karpenter disruption budgets complement each other; none is a substitute for the others. Confirm that PDB settings do not block node maintenance indefinitely.

## 8. Health checks and graceful lifecycle

### 8.1 Startup probe

A startup probe gives a slow-starting process time to initialise before liveness checks begin. This is useful for JVM services that perform class loading, dependency initialisation or cache warm-up. Configure the allowed startup window based on measured cold starts rather than guessing.

### 8.2 Readiness probe

Readiness answers: “Can this Pod safely receive new requests right now?” If it fails, the Pod is removed from ready Service endpoints while the process can continue running. It should represent ability to serve the service contract, not necessarily that every optional downstream dependency is healthy.

### 8.3 Liveness probe

Liveness answers: “Is this process irrecoverably stuck and should Kubernetes restart it?” A liveness check that depends on every downstream database or API can cause a cascading restart during a dependency outage. Keep liveness focused on local process health. Use readiness to stop new traffic when the application cannot serve safely.

### 8.4 Graceful termination

When a Pod is terminated, Kubernetes sends the configured stop signal and eventually force-kills the container after the grace period. The application should stop accepting new work, finish or safely abandon in-flight requests, close connections and exit before the grace period expires. Readiness should become false during shutdown. The `preStop` hook, application shutdown timeout, load balancer deregistration delay and `terminationGracePeriodSeconds` must be designed together.

For order/payment-related flows, graceful shutdown must not acknowledge a request before its durable business transaction is committed. Idempotency and retry handling are application design requirements, not solved by Kubernetes.

## 9. Configuration and secrets

### 9.1 Three configuration classes

| Class | Examples | Source of truth |
|---|---|---|
| Infrastructure | VPC, node size, database topology, subnet IDs | Terraform inputs in `infra-live` |
| Deployment | Image digest, replicas, resource requests, ports, non-secret env | Helm values in `platform-gitops` |
| Runtime behaviour | Feature flags, kill switches, experiments | Approved feature-flag/configuration service |

Secrets are separate: AWS Secrets Manager is authoritative. Never commit secret values to Git or embed them in Docker layers, Helm values or ConfigMaps.

### 9.2 ConfigMap

A ConfigMap stores non-confidential configuration. It can be consumed as environment variables or mounted files. Example:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: orders-runtime
  namespace: orders
data:
  LOG_LEVEL: "INFO"
  HTTP_PORT: "8080"
  KAFKA_TOPIC: "orders.events.v1"
```

ConfigMaps are not encrypted secret stores. Do not put passwords, API tokens, private keys, database credentials, payment processor secrets or personal data in them. Changes consumed as environment variables normally require a Pod restart to take effect; mounted files update asynchronously, but application reload behaviour must be designed and tested.

### 9.3 AWS Secrets Manager and External Secrets Operator

The blueprint states that secrets live in AWS Secrets Manager and are never stored in Git or plain Kubernetes manifests. External Secrets Operator (ESO) reads a secret through an appropriately scoped AWS identity and creates a native Kubernetes Secret in the target namespace. The application references that Secret using a volume mount or environment variable.

The blueprint's example uses a `ClusterSecretStore` named `aws-secrets` and an `ExternalSecret` in the `orders` namespace. The ESO controller's own Pod Identity is read-only and must be scoped to the approved secret paths. The service Pod should not receive broad permission to list or read every secret merely because ESO has synchronised one secret into its namespace.

Illustrative ExternalSecret (API version and schema must match the installed ESO release):

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: orders-db
  namespace: orders
spec:
  refreshInterval: 15m
  secretStoreRef:
    kind: ClusterSecretStore
    name: aws-secrets
  target:
    name: orders-db
    creationPolicy: Owner
  data:
    - secretKey: username
      remoteRef:
        key: prod/orders/db
        property: username
    - secretKey: password
      remoteRef:
        key: prod/orders/db
        property: password
```

This object contains references and property names, not secret values. The actual AWS secret name, Region, KMS key and role policy must match the Phase 2/6 design. The blueprint describes database credential rotation every 30 days through a Secrets Manager rotation Lambda and a refresh interval; verify the full rotation workflow and application connection-pool behaviour. A secret refresh alone does not guarantee an application has reloaded a changed environment variable.

### 9.4 Kubernetes Secret caution

Kubernetes Secret data is base64-encoded in YAML representation; base64 is not encryption. EKS control-plane secret encryption and access control must be enabled/configured according to Phase 2 and current EKS guidance. Anyone who can create a Pod in a namespace may potentially mount or reference Secrets in that namespace, so namespace write permissions must be tightly controlled.

Never run commands that print secret values into terminal history, CI logs, tickets or chat. Use metadata/status checks and redacted diagnostics. Never export a production Secret manifest for debugging.

### 9.5 Rotation without image rebuild

A credential rotation should not require a new application image. ESO refreshes the Kubernetes Secret. For environment-variable consumers, a controlled restart mechanism such as a rollout annotation controller may be needed to restart Pods after secret changes. The blueprint mentions Reloader as one approach. Confirm its security, ownership and restart semantics before adopting it. Prefer applications that can reload mounted secret files safely where supported.

## 10. Service account and AWS Pod Identity

Every service that calls AWS should use its own Kubernetes service account and dedicated EKS Pod Identity association. The role should grant only the actions and resource ARNs that service requires. The `orders` service may need a narrowly scoped SQS send permission, a particular Secrets Manager secret read and KMS decrypt on the relevant key; it should not receive `s3:*`, `iam:*` or wildcard data access.

Illustrative service account:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: orders
  namespace: orders
  annotations:
    # No AWS access key or static role credential is stored here.
    app.kubernetes.io/managed-by: platform
```

The EKS Pod Identity association itself is an AWS-side resource managed in the Phase 2/5 Terraform foundation, not a normal application chart object. The association binds cluster + namespace + service-account name to a role ARN. Keep the AWS IAM role definition and association with the infrastructure source of truth. The chart only selects the expected service account.

Do not confuse Kubernetes API access with AWS API access. If disabling automatic mounting of the default Kubernetes API token is part of the hardening baseline, validate that setting against the selected EKS Pod Identity token-projection and agent behaviour before enforcing it. Do not assume that disabling one token mount disables all identity mechanisms. The application should not be granted Kubernetes API permissions just to access AWS services.

## 11. Runtime security and network controls

### 11.1 Pod security context

The blueprint's restricted posture includes non-root execution, no privilege escalation, seccomp, read-only root filesystem and dropped Linux capabilities. The Phase 7 image must be compatible with these settings: it must run as a non-root UID and use explicit writable paths for temporary files or runtime state.

Illustrative security context:

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
```

Do not add `privileged: true`, host PID/network namespaces, hostPath mounts or broad capabilities to a business service chart. Exceptions require a documented security review and should generally be platform add-ons only.

### 11.2 Pod Security Admission

Apply the Kubernetes Pod Security Standards at the namespace level. Meridian's target is `restricted`. Use `enforce` to block non-compliant Pods after the service has been remediated; use `audit` and `warn` during a controlled migration period if needed. Pin the policy version label where appropriate and review it during Kubernetes upgrades. Do not treat a namespace label as the only security control; admission policy, RBAC and runtime monitoring complement it.

### 11.3 NetworkPolicy

The blueprint calls for default-deny ingress and egress, with explicit allows for the ingress controller, DNS and named upstreams. The VPC CNI network-policy capability is the selected EKS direction in the blueprint; confirm the installed add-on version and enforcement mode before assuming policies are effective.

Illustrative default deny:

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

A default-deny egress policy also blocks DNS unless DNS is explicitly allowed. Add specific egress rules for DNS and approved application dependencies. NetworkPolicies are additive: the effective allow set is the union of matching allow rules, and both source egress and destination ingress isolation can affect a connection. Test connectivity after every policy change.

Do not assume a Kubernetes NetworkPolicy alone controls traffic to every AWS service endpoint or external IP. Combine Pod network policy with VPC routing, security groups for Pods where used, security groups, NACLs, AWS Network Firewall and private endpoints according to the Phase 3 network design.

### 11.4 Payments isolation

Payments remains in its dedicated AWS account and EKS cluster. Do not deploy payment Pods into `prod-apps-use1` merely by creating a `payments` namespace. The separate account/cluster boundary is a core blueprint decision. Payment-specific ECR registry, runner and publication boundary remains an open decision from Phases 7–8. This chapter does not resolve it.

## 12. Deployment behaviour and release safety

### 12.1 Native rolling update

A Kubernetes Deployment supports rolling replacement of Pods by creating a new ReplicaSet and gradually scaling it up while scaling down the old ReplicaSet. `maxSurge` controls how many extra Pods may be created above the desired count; `maxUnavailable` controls how many may be unavailable during the rollout.

For a highly available stateless service, a conservative illustrative configuration is:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
minReadySeconds: 10
progressDeadlineSeconds: 600
revisionHistoryLimit: 5
```

This configuration is not universally correct. It requires spare quota/node capacity, meaningful readiness probes and enough replicas. `maxUnavailable: 0` can stall if the cluster cannot schedule a surge Pod or if readiness never succeeds. The HPA, quota and Karpenter capacity model must be considered together.

### 12.2 Rollback boundary

A Deployment keeps ReplicaSet history and supports `kubectl rollout undo` when a native Deployment is the active controller. In Meridian's production GitOps model, the durable rollback action should be a reviewed revert of the GitOps values change to a previously approved image digest. A direct `kubectl` edit creates drift and should not be the standard recovery method.

Database schema compatibility must be considered before reverting an application image. Use backward-compatible expand/contract migrations and avoid coupling a rollback to an irreversible schema change. Phase 6 owns the data migration design; Phase 10 owns GitOps rollout and rollback orchestration.

### 12.3 Canary and blue/green are Phase 10

The blueprint's golden-path chart creates an Argo Rollout for progressive delivery, with canary traffic routing and automated analysis. That is deliberately handed to Phase 10. Phase 9 explains the Kubernetes runtime inputs and service health requirements but does not implement Argo Rollouts analysis templates, traffic steps or automated abort logic.

## 13. Repository workflow and review process

### 13.1 Service values-only workflow

A service team changes a small values file in `platform-gitops`. The pull request includes the image digest from Phase 8, resource changes, configuration changes and environment overlay updates. Reviewers inspect the rendered Kubernetes diff, not just the source YAML.

A chart release is versioned and reviewed separately in `platform-charts`. Chart changes can affect many services; use staged rollout, compatibility tests and a clear upgrade note. Avoid making a breaking chart change and applying it to all production services in one unreviewed step.

### 13.2 Suggested PR checks

- YAML parse and formatting checks.
- `helm lint` against the chart and each service values file.
- `helm template` render for dev, staging, `prod-use1` and `prod-usw2` overlays.
- Kubernetes schema validation using a version-aware schema tool such as kubeconform.
- Policy tests for required security context, image digest, resource requests, probes and labels.
- Kyverno/Conftest policy tests where configured by the platform team.
- Secret scanning; values files must contain secret references only.
- Diff review for namespace, service account, network policy, ingress and resource changes.

These checks complement Phase 8 source and image checks. They do not replace cluster admission controls.

### 13.3 Example local validation commands

```bash
# Select the chart version/source approved by the platform team.
helm lint platform-charts/charts/service \
  -f platform-gitops/apps/orders/base.yaml \
  -f platform-gitops/apps/orders/values-staging.yaml

# Render without changing a cluster.
helm template orders platform-charts/charts/service \
  --namespace orders \
  -f platform-gitops/apps/orders/base.yaml \
  -f platform-gitops/apps/orders/values-staging.yaml \
  > /tmp/orders-staging-rendered.yaml

# Inspect the rendered objects.
yq 'select(.kind == "Deployment")' /tmp/orders-staging-rendered.yaml

# Validate against the target Kubernetes API schema using a pinned tool/version.
kubeconform -strict -summary /tmp/orders-staging-rendered.yaml
```

Use the exact chart source and values path used by the GitOps configuration. The commands are illustrative; pin tool versions in the repository and test against the EKS Kubernetes version. Rendering is not deployment.

## 14. AWS Console and CLI operational checks

Phase 9 is primarily Kubernetes/Helm configuration. AWS Console tasks are limited to verifying the supporting EKS and ECR configuration already established by earlier phases.

### 14.1 AWS Console checks

1. Open AWS Console and select the correct account and Region (`us-east-1` for primary; `us-west-2` for DR).
2. Open **Amazon EKS → Clusters → `prod-apps-use1` → Compute** and confirm the expected Graviton/ARM64 capacity and node readiness.
3. Open the cluster's **Add-ons** view and verify the required VPC CNI, AWS Load Balancer Controller, External Secrets Operator, Pod Identity Agent and other approved add-ons are installed at approved versions. Some components may be managed by Helm/Terraform rather than the EKS add-on catalog; use the owning repository as the source of truth.
4. Open **Amazon ECR → Private registry → Repositories → service repository** and verify that the exact digest exists and image scan results are available.
5. Open **IAM → Roles** and inspect the node role and service-specific Pod Identity roles. Do not edit production policies manually in the Console; changes belong in Terraform and a reviewed pull request.
6. Open **Secrets Manager** and verify secret metadata, rotation status and KMS key association. Do not reveal or copy secret values during validation.

Console labels may change. Always verify account, Region and cluster before taking action. These are inspection steps, not permission to create or mutate production resources manually.

### 14.2 kubectl context safety

```bash
aws sts get-caller-identity
aws eks update-kubeconfig --region us-east-1 --name prod-apps-use1 --alias prod-apps-use1
kubectl config current-context
kubectl cluster-info
kubectl get nodes -L kubernetes.io/arch,topology.kubernetes.io/zone
```

Confirm the caller identity, account and cluster context before every write. Use SSO roles defined in Phase 2. Developers should have read-only production access by default.

### 14.3 Namespace and workload inspection

```bash
kubectl get namespaces --show-labels
kubectl get resourcequota,limitrange -n orders
kubectl get deploy,rs,pod,svc,ingress -n orders
kubectl get hpa,pdb,networkpolicy -n orders
kubectl describe deployment orders -n orders
kubectl get events -n orders --sort-by=.lastTimestamp
```

### 14.4 Secret synchronization status (without exposing values)

```bash
kubectl get externalsecret -n orders
kubectl describe externalsecret orders-db -n orders
kubectl get secret orders-db -n orders
```

The last command displays Secret metadata, not its value. Do not use `kubectl get secret ... -o yaml` or base64 decode production Secret data for routine checks.

### 14.5 Helm checks

```bash
helm list -A
helm status orders -n orders
helm get values orders -n orders --all
helm get manifest orders -n orders
```

In Meridian production, Argo CD is expected to own reconciliation in Phase 10. These commands are for inspection and local/staging workflows; do not use `helm upgrade` directly in production unless the approved emergency procedure explicitly authorises it.

## 15. Scheduling, availability and tier-aware configuration

### 15.1 Service tiers

The blueprint identifies Tier 0 services such as checkout, order, inventory and authentication as critical. Tier 0 workloads should use appropriate on-demand capacity and conservative disruption settings. General stateless Tier 1–3 services can use Spot-first capacity with approved fallback, provided replicas are distributed and the service tolerates interruption.

Use node selectors, affinity, tolerations and PriorityClass only where the platform defines a clear workload class. Do not hard-code a specific node name or AZ into a service manifest. The chart should expose a narrow `tier` or `schedulingClass` abstraction rather than arbitrary scheduler configuration.

### 15.2 Availability across AZs

Use multiple replicas and topology spread constraints to avoid placing every replica in one AZ. Confirm the cluster has sufficient subnets/IP addresses and node capacity. The Phase 5 EKS and Phase 3 network designs are dependencies; a Deployment with three replicas does not guarantee three-AZ distribution by itself.

### 15.3 Background work

A service may need a CronJob or worker deployment. The blueprint says scheduled jobs should use `concurrencyPolicy: Forbid`, a deadline and an alert if a job misses its success window. Queue consumers should have appropriate termination and visibility-timeout handling. KEDA/queue-depth scaling belongs to the platform add-on/runtime design and Phase 11/12 integration; do not add an unbounded CronJob or worker to a generic API chart without a separate contract.

## 16. Monitoring and logging hooks

Phase 11 defines the central observability stack. Phase 9 must make applications observable by providing:

- Stable service, namespace, environment, tier and version labels.
- Structured logs to stdout/stderr; no secret or sensitive payment data in logs.
- Readiness/liveness/startup endpoints with documented semantics.
- Metrics endpoint or instrumentation contract where required.
- Trace context propagation across HTTP and messaging boundaries.
- Build/source revision metadata for correlation with the Phase 8 artifact.

Do not create a separate per-service logging backend. The platform's collectors and telemetry pipeline are centrally managed. Probe failures, restarts, OOM kills, pending Pods, HPA saturation and secret-sync errors should be observable and become actionable alerts in Phase 11.

## 17. Cost considerations

Application manifests influence cost directly:

- Overstated requests reduce bin-packing efficiency and cause unnecessary node scale-out.
- Understated requests create contention, throttling and unstable latency.
- Memory limits that are too low cause OOM restarts; limits that are unnecessarily high can hide leaks and distort capacity planning.
- High minimum replicas improve warm capacity but increase baseline spend.
- Excessive rollout surge consumes temporary compute and may exceed namespace quota.
- PDBs and topology spread can constrain consolidation and node drains.
- Spot is appropriate only for workloads designed to tolerate interruption; critical payment/checkout capacity follows the approved Tier 0 on-demand model.

Use load tests and production telemetry to right-size requests and HPA ranges. Phase 13 will define cost allocation, budgets and systematic optimisation; Phase 9 provides accurate service/tier labels and resource declarations that make those reports possible.

## 18. Troubleshooting guide

| Symptom | Likely causes | First checks | Corrective direction |
|---|---|---|---|
| Pod Pending | Requests too large; quota exhausted; no matching ARM64/AMD64 capacity; taint/toleration mismatch; subnet/IP pressure | `kubectl describe pod`; quota; node labels; events | Correct requests/constraints or capacity; do not blindly remove limits |
| `ImagePullBackOff` | Wrong repository/digest; ECR repository policy; node role pull permissions; Region/account mismatch; ARM image missing | Pod events; ECR digest; node role; image platform | Fix image reference or pull permissions through reviewed IaC |
| `exec format error` | x86 image scheduled on ARM64 node or wrong image manifest | Inspect image manifest platforms and node architecture | Rebuild/publish ARM64 or deliberately schedule on approved AMD64 nodes |
| `CrashLoopBackOff` | App exits; bad config; secret absent; startup too slow; filesystem read-only incompatibility | `kubectl logs --previous`; describe Pod; ExternalSecret status | Fix app/config/secret mount or probe timing; retain non-root/read-only controls |
| Pod Running but not Ready | Readiness endpoint wrong; dependency unavailable; port mismatch; policy blocks traffic | Pod conditions; events; app logs; endpoint status | Correct readiness contract and named network allow rules |
| Service has no endpoints | Selector/label mismatch; all Pods unready | `kubectl get endpointslice`; inspect Service selector and Pod labels | Fix chart helper labels/selectors; ensure readiness succeeds |
| `OOMKilled` | Memory request/limit too low; leak; unexpected load | `kubectl describe pod`; container restart reason; metrics | Profile heap/native memory and set evidence-based memory values |
| CPU throttling / latency | CPU limit too low; CPU request too small; contention | Container CPU throttling metrics and node pressure | Reassess requests/limits under load; avoid arbitrary changes |
| HPA shows unknown metrics | Metrics API/adapter unavailable; missing CPU requests; wrong target | `kubectl describe hpa`; metrics API status | Repair metrics pipeline and required requests |
| ExternalSecret not Ready | Wrong secret path/property; IAM denial; KMS denial; store config/Region mismatch | `kubectl describe externalsecret`; ESO logs; CloudTrail | Fix ESO role, secret reference or KMS policy without exposing secret data |
| DNS fails after policy change | Default-deny egress blocks CoreDNS/NodeLocal DNS path | NetworkPolicy; DNS service path; test lookup | Add explicit DNS egress rule for the actual cluster DNS architecture |
| Rollout stalls | Readiness fails; no surge capacity; quota; PDB; image pull error | `kubectl rollout status`; ReplicaSets; events; quota | Correct health/capacity/quota; do not bypass readiness blindly |
| Requests not routed | Ingress/ALB target health; Service port; readiness gate; security group | Ingress events; target group health; Service/Endpoints | Correct controller configuration, ports and network path |
| Secret changed but app uses old value | Env vars not refreshed in process; restart controller absent | Secret resource resourceVersion; Pod age; app reload support | Implement safe reload/restart process; never bake new secret into image |

Useful commands:

```bash
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --all-containers=true
kubectl logs <pod> -n <namespace> --all-containers=true --previous
kubectl get events -n <namespace> --sort-by=.lastTimestamp
kubectl get endpointslice -n <namespace>
kubectl rollout status deployment/<deployment> -n <namespace>
kubectl rollout history deployment/<deployment> -n <namespace>
```

Do not paste unredacted logs, environment dumps, Secret YAML or customer data into tickets or chat. Follow the Phase 14 incident and evidence procedures when operating production.

## 19. Common mistakes to avoid

1. Using `latest` or a mutable tag as the production image identity.
2. Putting credentials in ConfigMaps, values files, Dockerfiles or Git.
3. Treating base64 as encryption.
4. Giving every service the same broad IAM role.
5. Assuming a namespace alone is a hard security boundary.
6. Omitting CPU/memory requests and then wondering why scheduling/HPA behaviour is unstable.
7. Setting memory limits without understanding JVM heap plus native/off-heap overhead.
8. Using a liveness probe that fails whenever a database is temporarily unavailable.
9. Making readiness checks so shallow that broken Pods still receive traffic.
10. Applying default-deny egress without allowing DNS and required upstreams.
11. Assuming a NetworkPolicy is enforced without verifying CNI support/configuration.
12. Letting Helm fixed replicas fight the HPA.
13. Forgetting rollout surge when sizing ResourceQuota and node headroom.
14. Running production `helm upgrade` or `kubectl apply` outside the approved GitOps path.
15. Creating a `payments` namespace in the general cluster instead of preserving the dedicated account/cluster.
16. Putting Argo Rollouts and progressive delivery policy into a chart without aligning with Phase 10's standard.
17. Assuming a successful Helm render proves the workload can schedule, pull its image, access AWS or serve traffic.

## 20. Implementation sequence

1. Confirm service inventory, tier, owning squad, namespace, cluster and environment mapping.
2. Confirm the service's Phase 6 data dependencies, ports, protocols, IAM actions, secret paths and network flows.
3. Confirm Phase 7 image supports ARM64 and the required restricted security context.
4. Confirm Phase 8 ECR digest, signature, SBOM and build metadata are available.
5. Create or update namespace bootstrap inputs and labels through the platform infrastructure repository.
6. Apply quota, LimitRange, Pod Security Admission labels, default NetworkPolicy and approved allow rules.
7. Create service-specific Pod Identity role and association through Terraform (Phase 2/5 ownership).
8. Add the service values folder to `platform-gitops`; do not duplicate chart templates.
9. Configure image digest, replica bounds, requests/limits, port, probes, environment/config and secret references.
10. Render and lint all environment/Region overlays; validate against the target Kubernetes schema and policy checks.
11. Review rendered diff, security controls, resource sizing and dependency access.
12. Merge the reviewed configuration. Phase 10 Argo CD reconciliation applies it to the target cluster.
13. Verify Pod readiness, Service endpoints, ingress target health, secret sync, network paths and application smoke tests.
14. Exercise safe rollback by reverting the GitOps digest/config change in a non-production environment.
15. Record actual capacity, performance, cost and unresolved issues for the next phases.

## 21. Acceptance criteria and completion checklist

### 21.1 Functional acceptance

- [ ] Every service has a documented namespace, cluster, environment and owning squad.
- [ ] Golden-path chart renders valid resources for dev, staging, primary production and DR overlays.
- [ ] Production image reference is an immutable ECR digest from Phase 8.
- [ ] Service selector matches Pod labels and Service endpoints become ready.
- [ ] Startup, readiness and liveness probes match actual application health semantics.
- [ ] Requests, memory limits, replica bounds and quotas are based on measured workload needs.
- [ ] HPA and Karpenter responsibilities are separated and tested.
- [ ] PDB and topology spread are compatible with maintenance and AZ failure expectations.
- [ ] ConfigMaps contain non-sensitive configuration only.
- [ ] ExternalSecret references resolve to approved Secrets Manager paths.
- [ ] Service AWS access is through a dedicated Pod Identity role with least privilege.
- [ ] Default-deny network policy has explicit tested rules for ingress, DNS and required upstreams.
- [ ] The payment workload remains in its dedicated account and cluster.

### 21.2 Security acceptance

- [ ] Pods run as non-root with seccomp RuntimeDefault, no privilege escalation, read-only root filesystem where compatible and dropped capabilities.
- [ ] Restricted Pod Security Admission is enforced after remediation.
- [ ] No secret values exist in Git, chart values, ConfigMaps, image layers or CI logs.
- [ ] Kubernetes Secret encryption/access controls are validated for the EKS cluster.
- [ ] ECR pull permissions are assigned to the correct node/runtime principal.
- [ ] NetworkPolicy enforcement is verified on the deployed CNI.
- [ ] Human production access is read-only by default; approved reconciler owns deployment changes.
- [ ] Admission verification of image signature/attestation is assigned to the Phase 10/security policy implementation.

### 21.3 Operational acceptance

- [ ] Chart and tool versions are pinned and upgrade ownership is documented.
- [ ] Render/lint/schema/policy checks run in pull requests.
- [ ] Rollout surge and quota headroom are validated.
- [ ] Graceful termination and disruption behaviour are tested.
- [ ] Troubleshooting commands and runbook ownership are documented.
- [ ] Logs, metrics and traces carry stable service/environment/version metadata for Phase 11.
- [ ] No production deployment has been claimed without evidence from the actual cluster.

## 22. Practical exercises

### Exercise A – Read a Deployment

Render the `orders` chart. Identify the Deployment selector, Pod labels, ServiceAccount, image digest, resource requests, probes and termination grace period. Explain which fields are chart-owned and which come from values.

### Exercise B – Namespace guardrails

Create a disposable namespace in a local test cluster. Apply a ResourceQuota, LimitRange and default-deny NetworkPolicy. Demonstrate that a Pod without required DNS egress cannot resolve a service, then add a narrow DNS allow rule and repeat the test.

### Exercise C – Resource sizing

Deploy a harmless test workload with measured CPU and memory behaviour. Change requests and limits. Observe scheduling, throttling and OOM behaviour. Do not use production workloads or data.

### Exercise D – Probe design

Create a test application with slow startup, a temporary readiness failure and a simulated process deadlock. Show how startup, readiness and liveness probes produce different outcomes.

### Exercise E – ExternalSecret reference

In a sandbox AWS account, create a non-sensitive test secret and a narrowly scoped ESO role. Synchronise it into a test namespace. Validate status without printing the secret value. Rotate the test secret and demonstrate application reload behaviour.

### Exercise F – Helm validation

Add an invalid image digest, missing resource request and invalid port to a values file. Confirm the schema or policy checks fail. Fix the values and render again.

### Exercise G – ARM64 compatibility

Build or use a sample multi-platform image. Inspect its manifest list and schedule it on an ARM64 test node. Compare with an x86-only image and explain the failure mode.

### Exercise H – Rollback rehearsal

In a non-production cluster, deploy version A, update to digest B and deliberately fail readiness. Observe the Deployment rollout. Revert the GitOps values to digest A and verify the desired state returns. Record why direct production `kubectl` edits are not the standard path.

## 23. Knowledge check

1. What is the difference between a Pod, ReplicaSet and Deployment?
2. Why does Meridian use a namespace per microservice while still retaining a separate payments account and cluster?
3. What is the responsibility of the golden-path chart versus the service values file?
4. Why is an image digest a stronger release identity than a tag?
5. Why should production chart values not contain secret values?
6. What is the difference between a ConfigMap, Kubernetes Secret and AWS Secrets Manager?
7. Why does External Secrets Operator need its own narrowly scoped identity?
8. Why are ECR pull permissions normally associated with the node/runtime path rather than the application's Pod Identity role?
9. How do requests and limits influence scheduling and runtime enforcement?
10. Why can a CPU limit harm a latency-sensitive service?
11. What is the difference between readiness and liveness?
12. What problem does a startup probe solve?
13. Why must DNS be explicitly allowed when default-deny egress is enabled?
14. How do HPA and Karpenter work together?
15. Why must quota allow for rollout surge?
16. What does a PDB protect against, and what does it not protect against?
17. Why is `helm template` not proof that a workload will run successfully?
18. What is the difference between native Deployment rolling updates and Argo Rollouts progressive delivery?
19. Why is a namespace not equivalent to an AWS account security boundary?
20. Which phase owns Argo CD reconciliation and canary/blue-green rollout orchestration?

## 24. Phase 9 completion summary and hand-off

Phase 9 defines Meridian's application runtime contract: namespace-per-service tenancy; the platform-owned golden-path Helm chart; values-only service configuration in `platform-gitops`; immutable image digest consumption; Deployment/Service/Ingress; resource requests and limits; HPA/PDB/topology; probes and graceful termination; ConfigMaps; External Secrets Operator integration with AWS Secrets Manager; EKS Pod Identity; Pod Security Admission; NetworkPolicy; and validation/troubleshooting.

**Documentation completion does not mean** that Helm charts, namespaces, policies, ExternalSecret resources, service accounts, workloads, HPA/PDB settings or application smoke tests have been deployed or validated in a live EKS cluster. The actual service inventory, resource profiles, secret paths, ingress annotations, Kubernetes/Helm/ESO versions, policy enforcement and account/Region mappings remain implementation validation items.

### Handoff to Phase 10 – CD and GitOps

Phase 10 consumes:

- The `platform-charts` golden-path chart and its pinned version.
- The `platform-gitops/apps/<service>/` values-only directory convention.
- Environment and Region overlays for dev, staging, `prod-use1` and `prod-usw2`.
- Namespace and cluster labels used by ApplicationSets.
- The immutable ECR image digest produced by Phase 8.
- The workload object model and health/resource/security contract from this chapter.

Phase 10 will define Argo CD hub/spoke architecture, ApplicationSets, AppProjects, repository credentials, sync policy, drift correction, Argo Rollouts, canary/blue-green traffic management, analysis and rollback. Phase 9 does not claim to have implemented those controllers.

**Next roadmap phase:** Phase 10 – CD and GitOps.

## 25. References

### Meridian primary source

- *Production AWS Platform Blueprint: Infra and DevOps for a 10M-User Commerce Company*, Section 6 – “The EKS platform, nodes, add-ons and upgrades”, PDF pages 37–43: EKS cluster model, Graviton/ARM64, Karpenter, add-ons, namespace tenancy and golden-path Spring Boot values.
- Blueprint Section 8.2–8.4, PDF pages 49–51: EKS Pod Identity, KMS and Secrets Manager/External Secrets Operator.
- Blueprint Section 10, PDF pages 62–67: GitOps repository values layout, ApplicationSets, AppProjects and Argo Rollouts; implementation belongs to Phase 10.
- Blueprint Section 17.4–17.5, PDF pages 100–101: service values-only GitOps example and runtime deployment verification.
- Blueprint Section 19.6, PDF page 115: infrastructure, deployment and runtime-behaviour configuration separation.
- `README.md`: repository navigation, scope and documentation roadmap.
- `Phase-15-End-to-End-Implementation-Roadmap.md`: the 18-phase sequence and end-to-end delivery gates.
- `Phase-5-Compute-Platform-EKS.md`: cluster and add-on foundation (recorded in tracker; restore/attach if a fresh content audit is required).
- `Phase-6-Database-and-Data-Infrastructure.md`: data dependencies and service access boundaries.
- `Phase-7-Containerisation.md`: image compatibility, ECR and runtime security prerequisites.
- `Phase-8-CI-Pipeline.md`: immutable digest, SBOM/signature evidence and GitOps PR hand-off.

### Current external technical references

- Kubernetes – Workloads: https://kubernetes.io/docs/concepts/workloads/
- Kubernetes – Deployments: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- Kubernetes – Pods, resource requests/limits and security settings: https://kubernetes.io/docs/concepts/workloads/pods/
- Kubernetes – Startup, readiness and liveness probes: https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- Kubernetes – NetworkPolicies: https://kubernetes.io/docs/concepts/services-networking/network-policies/
- Kubernetes – Pod disruptions and PDBs: https://kubernetes.io/docs/concepts/workloads/pods/disruptions/
- Helm – Charts: https://helm.sh/docs/topics/charts/
- Helm – Chart best practices: https://helm.sh/docs/chart_best_practices/
- Helm – Values best practices: https://helm.sh/docs/chart_best_practices/values/
- AWS – EKS data encryption and secrets management: https://docs.aws.amazon.com/eks/latest/best-practices/data-encryption-and-secrets-management.html

---

**Roadmap integrity:** exactly 18 phases, Phase 0 through Phase 17. Phase 17 remains the final phase. No Phase 18 exists.


## Cluster placement dependency

The canonical EKS cluster inventory is owned by Phase 5. The PDF's EKS inventory lists one `platform-hub` (Section 6.1, page 37), while its GitOps section describes `mgmt-nonprod` and `mgmt-prod` (Section 10.1, pages 62–63). Follow the shared project rule:

- The practical lab uses one small `platform-hub` and one sample workload cluster (or local Kind before AWS).
- The production target uses `mgmt-nonprod` and `mgmt-prod` as separate EKS management clusters. Alongside dev, staging, perf and the four production workload clusters, this produces a nine-cluster production fleet. The management-cluster Region and node capacity are explicit pre-provisioning decisions; do not infer them from the PDF's inconsistent inventory.
- The production target uses separate non-production and production Argo CD hubs, managing the workload clusters listed in Phase 5.

Do not invent additional workload cluster names in application values or ApplicationSet selectors. Production cluster destinations must include both payments Regions (`prod-pay-use1` and `prod-pay-usw2`) as well as both application Regions. The payments workloads remain isolated from the non-payment application cluster and account. Any change to this inventory must be made in Phases 5, 9, 10, 12 and 15 together.
