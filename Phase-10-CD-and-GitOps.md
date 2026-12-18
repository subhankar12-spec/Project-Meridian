# Phase 10 – CD and GitOps

> **Project:** Meridian Commerce Platform  
> **Phase:** 10 of 18  
> **Documentation status:** Complete for this chapter; implementation and production validation remain open  
> **Primary Region:** `us-east-1`  
> **DR Region:** `us-west-2`  
> **GitOps source of truth:** `platform-gitops`  
> **Delivery controllers:** Argo CD and Argo Rollouts  
> **Next phase:** Phase 11 – Observability

> **Accuracy and scope:** This chapter follows Section 10 of the uploaded *Meridian: Production AWS Platform Blueprint*, PDF pages 62–67, and the contracts established in Phases 8 and 9. It distinguishes blueprint requirements from implementation guidance and open decisions. YAML, Helm values, PromQL and commands are instructional examples, not evidence of deployed infrastructure. No Argo CD hub, ApplicationSet, Rollout, traffic rule, production release or rollback was provisioned or tested as part of writing this chapter. Pin and validate all controller, CRD, chart and AWS Load Balancer Controller versions before implementation.

---

## 1. Purpose and outcomes

Phase 10 defines how a verified application artifact becomes a running release in Meridian's EKS clusters. Phase 8 ends when CI has produced a tested, scanned, signed container image, recorded its immutable digest and opened a pull request against `platform-gitops`. Phase 9 defines the workload's Helm values and runtime contract. Phase 10 starts with the approved Git change and owns reconciliation, progressive traffic exposure, promotion, abort and rollback.

The central rule is:

**Git describes what should run. Argo CD continuously compares that desired state with the live cluster and reconciles approved changes. Argo Rollouts controls how a new application version receives traffic and whether it is safe to continue.**

Routine production deployment is not performed by a CI job running `kubectl apply`, nor by an engineer manually editing a Deployment. The production record is the reviewed Git change. This gives an auditable answer to who changed what, when and why, while reducing the credentials held by CI. The blueprint explicitly states that CI does not hold cluster credentials and that rollback is a Git revert.

By the end of this phase, the reader should be able to:

1. Explain the GitOps reconciliation loop and the difference between CI, CD and progressive delivery.
2. Describe Meridian's non-production and production Argo CD hub-and-spoke topology.
3. Structure `platform-gitops` for clusters, add-ons, applications, ApplicationSets and AppProjects.
4. Explain the roles of Argo CD Applications, ApplicationSets, AppProjects, sync policies, sync waves and hooks.
5. Generate service Applications from cluster metadata and service folders without hand-writing every Application.
6. Explain how the Phase 8 image digest is promoted unchanged through dev, staging, production and the DR Region.
7. Configure a canary Rollout with ALB traffic splitting and Prometheus analysis.
8. Compare canary and blue-green releases and select a suitable strategy.
9. Distinguish an in-flight Rollout abort from a Git-based desired-state rollback.
10. Operate, observe, secure, upgrade and recover the Argo CD control plane.
11. Troubleshoot sync, drift, health, traffic routing, analysis and rollback failures.

### 1.1 In scope

- GitOps principles and the CI-to-CD hand-off.
- `platform-gitops` repository organisation and change governance.
- Argo CD hub/spoke design, bootstrap, Applications, ApplicationSets and AppProjects.
- Automated sync, self-heal, pruning, retry, sync waves and hooks.
- Cross-account EKS cluster registration and least-privilege access.
- Argo Rollouts CRDs, canary, blue-green, traffic management and analysis.
- Prometheus-gated promotion, abort and rollback.
- Environment and Region promotion sequence.
- Notifications, audit, drift handling, upgrades and disaster recovery of the GitOps hubs.
- Console/UI, CLI, kubectl, Git and Helm operating procedures.

### 1.2 Out of scope

- Source compilation, tests, image creation, SBOM and signing (Phase 8).
- Golden-path chart templates and application runtime object design (Phase 9).
- Full metrics, logs, traces, dashboards, alerting and SLO implementation (Phase 11). This phase defines the metrics contract Rollouts consumes.
- Full multi-Region failover and disaster recovery for customer workloads (Phase 12). This phase covers recovery of Argo CD itself and orderly release progression between Regions.
- Production incident management and on-call process design (Phase 14).

---

## 2. Meridian architecture baseline

The blueprint specifies two Argo CD hubs, both hosted in the shared-services account on dedicated management EKS clusters:

| Hub | Management cluster | Managed workload clusters |
|---|---|---|
| `argocd-nonprod` | `mgmt-nonprod` | Dev, staging and performance clusters |
| `argocd-prod` | `mgmt-prod` | `prod-apps-use1`, `prod-apps-usw2`, `prod-payments-use1`, `prod-payments-usw2` |

The production hub is described as a three-node cluster spread across three AZs. The blueprint's production planning example has approximately 45 applications across four production clusters, with the application controller sharded three ways, two repo-server replicas with cache and Redis in HA mode. The blueprint also gives a rough sizing example of about 6 vCPU and 12 GiB total for several hundred applications. These are planning inputs, not sizing guarantees; benchmark reconciliation throughput, manifest generation, API rate limits, memory and repository volume before final sizing.

### 2.1 Why hub-and-spoke

A central hub provides one interface, one RBAC model and one place to inspect drift across a class of environments. It reduces the number of Argo CD control planes that must be patched and operated. The trade-off is concentration of deployment authority: if a hub is unavailable, already-running workloads continue to run, but new reconciliation and releases cannot proceed through that hub.

The blueprint therefore requires the hubs to be highly available, their configuration to be recoverable through Terraform and Git, and an emergency deployment path to exist. A central hub is not a data-plane dependency for every request. Do not design applications so that user traffic requires Argo CD to be healthy.

### 2.2 Delivery flow

```text
Developer merges application change
              |
              v
Phase 8 GitHub Actions CI
  tests -> scan -> ARM64 image -> ECR digest
  -> SBOM -> Cosign signature/attestation
              |
              v
GitOps PR updates platform-gitops service values
              |
       review / approval
              |
              v
Argo CD observes approved Git revision
              |
       render Helm chart + values
              |
              v
Argo CD syncs desired objects to EKS
              |
              v
Argo Rollouts creates new ReplicaSet
              |
     ALB shifts controlled traffic
              |
              v
Prometheus analysis evaluates release health
        /                 \
   success                 failure
      |                       |
progress next step       abort / stable traffic
      |                       |
100% traffic              notify / investigate
      |
post-release bake and Region promotion
```

The Phase 8 GitOps PR bot should have permission only to propose the narrowly scoped digest update. It must not have EKS credentials or permission to sync production. Argo CD reads Git and uses its registered cluster identity to reconcile the destination. Argo Rollouts handles the progressive application release after the Rollout resource is updated.

### 2.3 Trust boundaries

- **Source repository:** application code and service CI caller.
- **CI trust domain:** protected workflows build and sign the artifact; untrusted pull requests do not receive release credentials.
- **GitOps repository:** reviewed deployment intent, immutable image digest and environment configuration. No plaintext secrets.
- **Argo CD hub:** trusted deployment controller with scoped access to spoke clusters.
- **Workload cluster:** runs application resources and Rollouts; application Pods use their own EKS Pod Identity role for AWS APIs.
- **Observability plane:** provides the metric data Rollouts uses for automated analysis.

A workload IAM role is not a deployment role. A service Pod should not inherit the Argo CD hub's cross-cluster permissions. Likewise, a GitHub Actions job should not inherit the hub's Kubernetes access.

---

## 3. GitOps concepts and control loop

GitOps is an operating model in which desired infrastructure or application state is declared, version-controlled and reconciled by an agent. In Meridian, `platform-gitops` records the desired state for application and add-on releases. Argo CD compares rendered manifests from Git with live Kubernetes objects.

### 3.1 Desired state versus live state

- **Desired state:** manifests rendered from the selected Git revision, chart version and values.
- **Live state:** objects currently stored by the Kubernetes API server.
- **Synced:** Argo CD considers the live objects aligned with desired state.
- **OutOfSync:** a difference exists between the rendered desired state and live state.
- **Healthy / Degraded:** health assessment of managed resources; sync status and health status are different dimensions.

A successful sync does not prove that the service is meeting its SLO. It proves the controller applied the declared resources. Application health, user-visible behaviour and progressive release metrics need separate checks.

### 3.2 Reconciliation loop

1. Argo CD obtains the desired revision from Git.
2. The repo-server fetches source and renders Helm/Kustomize or other configured sources.
3. The application controller compares rendered resources with live objects.
4. The Application is reported as Synced or OutOfSync and health is evaluated.
5. According to sync policy and approval model, Argo CD either waits for a human sync or applies the change.
6. The controller observes the result and continues reconciling drift.

The API server exposes UI, CLI and API operations and enforces authentication/RBAC. The repo-server fetches repositories and generates manifests. The application controller performs comparison and sync. The ApplicationSet controller generates Applications from cluster and repository generators. Redis is a cache, not the durable source of desired state. Argo CD architecture and HA characteristics are described in the official documentation. [Argo CD architecture](https://argo-cd.readthedocs.io/en/stable/operator-manual/architecture/) [Argo CD HA](https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/)

### 3.3 Why not CI push directly to Kubernetes?

A push-style pipeline typically needs cluster credentials, needs to understand target cluster details and may create a second deployment mechanism outside the repository's declared state. In a pull/reconcile model, CI updates Git and Argo CD independently observes the change. This reduces CI privileges and makes drift visible. Argo CD's automated sync documentation explicitly describes this pattern: pipelines can commit to the tracking Git repository without direct access to the Argo CD API or cluster. [Automated sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)

### 3.4 Git is not a secret store

Never commit passwords, tokens, private keys, database credentials, customer data or plaintext Kubernetes Secret values to `platform-gitops`. Store secret material in AWS Secrets Manager and use the Phase 9 External Secrets Operator integration. Git may contain an `ExternalSecret` reference, secret name or non-sensitive configuration, but not the secret payload.

---

## 4. `platform-gitops` repository design

The blueprint deliberately separates service source code, reusable CI, platform Helm charts and deployment desired state. `platform-charts` owns the golden-path Helm chart. A service folder in `platform-gitops` contains values and deployment metadata, not a copied copy of Kubernetes templates.

### 4.1 Blueprint repository layout

The blueprint's Section 10 shows this structure:

```text
platform-gitops/
├── bootstrap/
│   └── root-app.yaml
├── clusters/
│   ├── prod-apps-use1/cluster.yaml
│   ├── prod-apps-usw2/cluster.yaml
│   └── prod-payments-use1/cluster.yaml
├── addons/
│   ├── karpenter/values.yaml
│   ├── kyverno/values.yaml
│   └── ...
├── apps/
│   └── orders/
│       ├── base.yaml
│       ├── values-dev.yaml
│       ├── values-staging.yaml
│       ├── values-prod-use1.yaml
│       └── values-prod-usw2.yaml
├── applicationsets/
│   ├── addons.yaml
│   └── services.yaml
└── projects/
    └── projects.yaml
```

The blueprint's tree is illustrative and abbreviated. Extend it carefully for every environment and cluster without changing the ownership model. In particular, the full production topology includes both application and payments clusters in both Regions. The sample tree lists three cluster files only; add and validate the missing cluster metadata file as part of implementation. Do not infer that payments is intentionally omitted.

### 4.2 Recommended expanded structure

```text
platform-gitops/
├── bootstrap/
│   ├── root-app-nonprod.yaml
│   └── root-app-prod.yaml
├── clusters/
│   ├── dev-use1/cluster.yaml
│   ├── staging-use1/cluster.yaml
│   ├── perf-use1/cluster.yaml
│   ├── prod-apps-use1/cluster.yaml
│   ├── prod-apps-usw2/cluster.yaml
│   ├── prod-payments-use1/cluster.yaml
│   └── prod-payments-usw2/cluster.yaml
├── projects/
│   ├── platform.yaml
│   ├── services.yaml
│   └── payments.yaml
├── applicationsets/
│   ├── addons.yaml
│   ├── services-nonprod.yaml
│   ├── services-prod-apps.yaml
│   └── services-prod-payments.yaml
├── addons/
│   ├── karpenter/values.yaml
│   ├── kyverno/values.yaml
│   ├── external-secrets/values.yaml
│   ├── aws-load-balancer-controller/values.yaml
│   └── argo-rollouts/values.yaml
├── apps/
│   ├── orders/
│   │   ├── base.yaml
│   │   ├── values-dev.yaml
│   │   ├── values-staging.yaml
│   │   ├── values-prod-use1.yaml
│   │   └── values-prod-usw2.yaml
│   └── catalogue/...
├── policies/
│   └── ...
└── README.md
```

This expanded layout is an implementation recommendation, not an exact tree mandated by the PDF. Separate ApplicationSets by workload boundary when that makes permissions, cluster selectors and payments isolation easier to reason about. Do not use a broad generator that accidentally deploys ordinary application services to the payments cluster or vice versa.

### 4.3 Cluster metadata

Argo CD cluster registration provides the destination cluster identity and labels. The blueprint's ApplicationSet uses labels such as `env`, `workload` and `region` to select destinations. A conceptual cluster metadata file might contain:

```yaml
# clusters/prod-apps-use1/cluster.yaml
name: prod-apps-use1
region: us-east-1
environment: prod
workload: apps
accountBoundary: prod-apps
```

The exact cluster secret labels and registration process are Argo CD implementation details and must match the selected Argo CD version and authentication method. This file is descriptive metadata in the GitOps repository; it does not, by itself, register a cluster with Argo CD.

### 4.4 Change governance

Every desired-state change must be reviewed under repository branch protection and CODEOWNERS. Suggested ownership:

| Change | Required reviewers |
|---|---|
| Service image digest / service values | Owning service squad; platform policy checks |
| Production values | Service owner plus production approver; platform review when shared controls change |
| AppProject / ApplicationSet / cluster selector | Platform engineering; security review for permission expansion |
| Add-on version or cluster-wide policy | Platform engineering; affected service owners where needed |
| Payments deployment boundary | Payments platform owner and security approver |
| Emergency change | Incident commander / authorised SRE under documented break-glass process; follow-up Git PR required |

A PR should show the exact digest, target environment, target Region, chart version, configuration delta, expected rollout strategy, health criteria and rollback reference. Production approval should be a repository control, not an undocumented UI click.

---

## 5. Argo CD bootstrap and hub operations

### 5.1 Bootstrap ownership

The blueprint states that Terraform layer 40 installs Argo CD and one root Application. After bootstrap, Argo CD manages itself and the platform/application resources. This creates a clear ownership hand-off:

1. Terraform provisions the management EKS cluster and foundational dependencies.
2. Terraform installs a pinned Argo CD release and its initial configuration.
3. Terraform applies the root Application (the bootstrap anchor).
4. The root Application points to the GitOps repository path that manages Argo CD configuration, Projects, ApplicationSets and add-ons.
5. Argo CD takes over ongoing declarative reconciliation.

Do not create a circular bootstrap dependency in which Argo CD must be running to install the only configuration capable of installing Argo CD. Keep the minimal recovery/bootstrap path under Terraform and version control.

### 5.2 Root Application example

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: platform-root
  namespace: argocd
spec:
  project: platform
  source:
    repoURL: https://github.com/meridian/platform-gitops.git
    targetRevision: main
    path: applicationsets
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      selfHeal: true
      prune: false
```

This is a simplified illustration. A production root may use a dedicated bootstrap path, multiple sources, a root app-of-apps directory, or a controlled set of Applications. Validate path semantics and avoid a root definition that accidentally grants broad permissions or prunes critical bootstrap resources. `prune: false` is conservative for a bootstrap anchor; define pruning intentionally for child resources.

### 5.3 Hub components and availability

The hub's critical components include:

- **API server:** UI/API, authentication and RBAC enforcement.
- **Repo-server:** Git fetch and manifest generation; monitor CPU, memory, disk and generation latency.
- **Application controller:** compares desired/live state and performs sync; scale/shard based on application count and reconciliation load.
- **ApplicationSet controller:** generates Applications from generators and templates.
- **Redis:** cache layer; do not treat it as the durable desired-state store.
- **Kubernetes API/etcd:** persists Argo CD custom resources and other control-plane objects.

The blueprint specifies HA Redis, two repo-server replicas and three-way controller sharding in its production sizing example. Official Argo CD HA guidance describes the HA installation model and notes that Argo CD state is largely persisted as Kubernetes objects, while Redis is a disposable cache. [Argo CD HA](https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/)

### 5.4 Cross-account spoke access

The blueprint's identity model says cross-account Argo CD access uses an IAM role assumed by the hub cluster for each spoke, not static kubeconfig files. Implement a dedicated role and trust relationship per spoke/account boundary, with only the Kubernetes permissions needed by the Applications assigned to that hub. Validate EKS access entries or the selected authentication mechanism, role assumption, API endpoint reachability, certificate trust and audit logging.

Avoid a single broad role with cluster-admin across every account. The payments cluster should retain a separately reviewed deployment boundary even though the production hub manages it. Where practical, use separate Projects, selectors and scoped destination permissions for payments.

### 5.5 Version and upgrade discipline

Pin Argo CD, its CRDs, ApplicationSet controller, Argo Rollouts, chart dependencies and AWS Load Balancer Controller versions. Upgrade non-production first, run reconciliation and progressive-delivery tests, then upgrade production hubs in a controlled window. Avoid unreviewed `stable` or `latest` tags in production manifests. Check the compatibility matrix for Kubernetes versions and installed CRDs before upgrades.

---

## 6. Applications, ApplicationSets and AppProjects

### 6.1 Application resource

An Argo CD `Application` represents one desired application instance: source repository/revision/path and destination cluster/namespace, with optional Helm or Kustomize rendering configuration and sync policy. In Meridian, the service chart is in `platform-charts`; service-specific values are in `platform-gitops`.

The blueprint uses a multi-source Application: one source retrieves the golden-path chart, while another supplies values files. This allows the chart to be versioned and platform-owned while the service team changes only its values. Pin the chart to an explicit version (the blueprint example uses `v2.7.0`) and avoid tracking an unreviewed floating chart branch in production.

### 6.2 ApplicationSet purpose

Without ApplicationSets, a platform team could end up hand-maintaining an Application for each service/cluster pair. The blueprint estimates approximately 45 services across four production clusters, or 180 Applications. An ApplicationSet can generate those Applications from a matrix of matching clusters and service directories. Adding a service folder or a correctly labelled cluster can then create the corresponding Application automatically.

### 6.3 Blueprint-style services ApplicationSet

The following preserves the blueprint's core matrix generator pattern. It is a teaching example: verify the ApplicationSet API version, Go-template field names, generator output and multi-source Helm value-file syntax against the installed Argo CD release before use.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: services
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - matrix:
        generators:
          - clusters:
              selector:
                matchLabels:
                  env: prod
                  workload: apps
          - git:
              repoURL: https://github.com/meridian/platform-gitops
              revision: main
              directories:
                - path: apps/*
  template:
    metadata:
      name: "{{.name}}-{{.path.basename}}"
    spec:
      project: services
      sources:
        - repoURL: https://github.com/meridian/platform-charts
          targetRevision: "v2.7.0"
          path: charts/service
          helm:
            valueFiles:
              - "$values/apps/{{.path.basename}}/base.yaml"
              - "$values/apps/{{.path.basename}}/values-prod-{{.metadata.labels.region}}.yaml"
        - repoURL: https://github.com/meridian/platform-gitops
          targetRevision: main
          ref: values
      destination:
        server: "{{.server}}"
        namespace: "{{.path.basename}}"
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=false
          - ServerSideApply=true
        retry:
          limit: 3
          backoff:
            duration: 30s
            factor: 2
            maxDuration: 5m
```

**Important:** The example selector intentionally targets `workload: apps`; it must not match payments clusters. A separate payments ApplicationSet and AppProject should be created with payments-specific repositories, namespaces, destinations and approval controls. The blueprint's original excerpt uses the same broad services project and includes a permissive namespace destination example; treat those as a starting pattern, not a finished least-privilege policy. Narrow it before production.

### 6.4 AppProject: permission boundary

An AppProject limits which source repositories an Application may read, which destination clusters/namespaces it may write to, and which resource kinds it may create. It is an important multi-tenancy boundary inside Argo CD. It complements, but does not replace, Kubernetes RBAC, AWS account separation, IAM roles and admission policy.

Example restricted project for ordinary services:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: services
  namespace: argocd
spec:
  sourceRepos:
    - https://github.com/meridian/platform-charts
    - https://github.com/meridian/platform-gitops
  destinations:
    - server: https://EKS-CLUSTER-API
      namespace: orders
    - server: https://EKS-CLUSTER-API
      namespace: catalogue
  clusterResourceWhitelist: []
  namespaceResourceBlacklist:
    - group: ""
      kind: ResourceQuota
    - group: ""
      kind: LimitRange
```

This deliberately illustrates explicit destinations rather than `server: "*", namespace: "*"`. At scale, generate or validate allowed destinations through controlled automation. Do not grant service teams permission to create ClusterRoles, CRDs, ResourceQuotas, LimitRanges or other platform-owned cluster-wide objects through their service Applications.

Suggested project separation:

- `platform`: cluster add-ons and platform-owned resources, controlled by platform engineering.
- `services`: ordinary application namespaces and approved chart sources.
- `payments`: payments cluster destinations and payment-specific source/reviewer controls.

### 6.5 RBAC and human access

The blueprint specifies SSO through the identity provider and these role patterns:

- `platform-admin`: platform team administration.
- `squad-<name>`: read and sync within the squad's own project; no production delete permission.
- `readonly`: read-only access for other users.

The blueprint also says production sync for Tier 0 services is gated by pull-request approval rather than a UI click. Translate that into enforceable repository protection, CODEOWNERS and promotion automation. UI permissions must not allow a user to bypass the approval gate by manually syncing a different revision. Production humans are view-only by default; squad write access is in dev and staging only.

---

## 7. Sync policies, drift and ordering

### 7.1 Automated sync

Automated sync allows Argo CD to apply a new Git revision without a person clicking Sync. The blueprint's generated service Applications use automated sync, `prune: true` and `selfHeal: true`. The desired-state PR review is therefore the key human approval boundary. The exact production gate should be implemented so that a production Application cannot observe an unapproved revision as deployable desired state.

### 7.2 Prune

Pruning removes live resources that are no longer present in the desired manifests. It is useful for preventing abandoned objects, but a mistaken deletion from Git can then delete live resources. Use branch protection, code ownership, review, sync windows and conservative treatment for critical resources. Keep `prune` disabled for bootstrap anchors and resources whose deletion could cause data loss unless there is an explicit lifecycle design.

### 7.3 Self-heal and drift

With `selfHeal: true`, Argo CD reconciles manual live-cluster changes back to Git. The blueprint says a manual edit should be reverted within minutes and gives a five-minute checkpoint. That is a target to test, not a universal controller timing guarantee. A manual `kubectl edit` is not a supported production change path.

Fields owned by other controllers may need carefully scoped `ignoreDifferences` rules. The blueprint specifically mentions HPA-owned `spec.replicas` and Karpenter annotations. Ignore only fields that are truly controller-owned; broad ignore rules can conceal drift and security changes.

### 7.4 Sync waves and hooks

The blueprint orders cluster add-on dependencies in waves:

| Wave | Resource category |
|---:|---|
| 0 | CRDs and operators |
| 1 | Controllers |
| 2 | Policies |
| 3 | Workloads |

Sync waves establish ordering, but they do not guarantee an external dependency is operational merely because its Deployment object exists. Add health checks, hooks or explicit readiness conditions where necessary. Use PreSync/Sync/PostSync hooks deliberately and ensure retries are safe and idempotent.

The blueprint says database schema migrations run as a Flyway Kubernetes Job in an Argo CD PreSync hook and follow expand-then-contract: add the new column in release N, switch code in N+1, drop the old column in N+2. This is designed so an application rollback does not immediately encounter a schema it cannot read. Never assume that reverting application YAML also reverses a database migration. Database migration ownership, backup and compatibility review remain mandatory.

### 7.5 Retry and failure policy

The blueprint's ApplicationSet example uses a bounded retry with exponential backoff. A retry can recover transient API or repository errors; it cannot fix invalid manifests, denied IAM permissions or a permanently failing hook. Keep retries bounded, surface exhausted retries and do not allow a loop to hide a configuration defect.

---

## 8. Immutable artifact promotion

### 8.1 Promote the same digest

Phase 8 builds an image once and records its ECR digest. The GitOps PR updates the service's values to that digest. The exact same digest should move from dev to staging, then to production in `us-east-1`, and only after a bake period to production in `us-west-2`. Do not rebuild the application separately for each environment or Region.

A human-readable commit-SHA tag helps trace the image to source. The digest identifies the actual OCI content. The GitOps desired state should use the digest form:

```yaml
image:
  repository: 123456789012.dkr.ecr.us-east-1.amazonaws.com/orders
  digest: sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

The sample digest is illustrative. The actual chart's values schema may use a single `repository@sha256:...` string or separate repository and digest fields; standardise one representation and validate the rendered Pod template. Never deploy a mutable tag such as `latest`.

### 8.2 Promotion PR content

A promotion PR should include:

- Service and owning squad.
- Source commit and CI workflow run.
- ECR repository and exact digest.
- SBOM and signature/attestation references.
- Environment and target cluster/Region.
- Chart version and values diff.
- Rollout strategy and analysis template.
- Required approvals and planned release window.
- Prior known-good digest and rollback commit reference.

The Phase 8 GitOps automation should update only the intended service/environment file. It should not change a chart version, replica count, permissions or unrelated values unless those changes are explicitly part of the reviewed PR.

### 8.3 Environment promotion order

The blueprint defines this sequence:

1. Merge application change and update dev desired state; dev deploys automatically.
2. Staging follows after 15 minutes healthy and smoke tests.
3. A production PR is approved.
4. `prod-apps-use1` canary runs for approximately 35 minutes for a Tier 0 service.
5. Bake for 30 minutes.
6. `prod-apps-usw2` canary follows.

Do not deploy both production Regions at once. `us-east-1` is first because it carries the majority of traffic and exposes the release to representative load. `us-west-2` follows only after the bake period. The blueprint's release windows are weekdays 09:00–15:00 Eastern, excluding Friday afternoon and peak-event freezes; Tier 0 hotfixes use the documented emergency change path. These are project planning rules and must be confirmed against the actual release calendar and operational policy.

---

## 9. Argo Rollouts and progressive delivery

Argo Rollouts is a Kubernetes controller with CRDs that adds advanced rollout strategies to the normal Kubernetes Deployment model. A `Rollout` is a workload resource with ReplicaSet management, canary/blue-green strategies, traffic integration and metric-driven analysis. It is not the same controller as Argo CD: Argo CD reconciles the Rollout specification from Git; Argo Rollouts executes the rollout state machine described by that specification.

The blueprint says the golden-path chart creates an Argo Rollout instead of a plain Deployment so services can use automated canary analysis. The chart should expose a controlled values interface; service teams should not invent their own rollout controller configuration for each application.

Official Argo Rollouts documentation describes canary and blue-green strategies, traffic shaping, analysis and automated promotion/rollback. [Argo Rollouts overview](https://argoproj.github.io/rollouts/) [Rollout concepts](https://github.com/argoproj/argo-rollouts/blob/master/docs/concepts.md)

### 9.1 Canary deployment concept

A canary exposes a small percentage of production traffic to the new ReplicaSet while the stable ReplicaSet continues serving the majority. If metrics remain within defined thresholds, the controller increases the canary weight in stages. If analysis fails, the Rollout can abort and return traffic to stable.

Canary is useful when:

- A service has enough traffic to produce statistically useful signals.
- The ALB or service mesh can split traffic between stable and canary Services.
- Metrics are attributable to the canary ReplicaSet, not blended with stable traffic.
- A gradual exposure reduces the blast radius of a regression.

A canary is not automatically safe simply because it is 5%. A low-traffic service may receive too few requests to make error-rate or latency measurements meaningful. The blueprint explicitly warns that low-volume services need a minimum request count in the analysis.

### 9.2 Meridian canary sequence

The blueprint's Tier 0 example uses the following traffic weights and pauses:

| Stage | New version traffic | Action |
|---|---:|---|
| 1 | 5% | Shift traffic; pause 5 minutes; run analysis |
| 2 | 25% | Increase traffic; pause 10 minutes; run analysis |
| 3 | 50% | Increase traffic; pause 10 minutes |
| 4 | 100% | Promote the new version |

The blueprint describes a full Tier 0 canary as approximately 35 minutes. This duration is a planning estimate based on the example, not a controller guarantee. Actual duration depends on analysis count, metric intervals, pauses, traffic volume, controller behaviour and manual approvals.

### 9.3 Rollout example

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: orders
  namespace: orders
spec:
  replicas: 30
  selector:
    matchLabels:
      app: orders
  template:
    metadata:
      labels:
        app: orders
    spec:
      containers:
        - name: orders
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/orders@sha256:REPLACE_WITH_REAL_DIGEST
  strategy:
    canary:
      canaryService: orders-canary
      stableService: orders-stable
      trafficRouting:
        alb:
          ingress: orders
          servicePort: 80
      steps:
        - setWeight: 5
        - pause:
            duration: 5m
        - analysis:
            templates:
              - templateName: success-rate-and-latency
        - setWeight: 25
        - pause:
            duration: 10m
        - analysis:
            templates:
              - templateName: success-rate-and-latency
        - setWeight: 50
        - pause:
            duration: 10m
        - setWeight: 100
```

This illustrates the blueprint's Rollout shape and traffic steps. A complete chart must include selectors, stable/canary Services, Ingress configuration, correct ALB annotations, service ports, readiness gates and the actual digest value. Validate the rendered manifests and the installed Rollouts/ALB integration before use.

### 9.4 ALB traffic routing

The blueprint uses AWS Load Balancer Controller and ALB traffic routing. The controller can configure ALB listener rules with weighted target groups; Argo Rollouts updates the relevant action weights as the canary progresses. The stable and canary Services select different ReplicaSets. The ALB integration is not a generic automatic capability for every Ingress controller; it requires the supported AWS Load Balancer Controller integration and correctly configured Ingress/Services.

The official Argo Rollouts ALB integration guide documents the weighted target group mechanism and the required AWS Load Balancer Controller support. Confirm the current minimum compatible controller version, IAM permissions, target type, Ingress annotations and listener rule behaviour for the selected release. [Argo Rollouts ALB traffic routing](https://argoproj.github.io/argo-rollouts/features/traffic-management/alb/)

### 9.5 Prometheus analysis

The blueprint uses Prometheus metrics through an AMP proxy endpoint. The example analysis measures:

- 5xx error rate for Pods belonging to the canary ReplicaSet.
- p99 request latency for the canary ReplicaSet.

A simplified AnalysisTemplate following the blueprint's metric intent:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate-and-latency
  namespace: orders
spec:
  metrics:
    - name: error-rate
      interval: 1m
      count: 5
      failureLimit: 1
      successCondition: result[0] < 0.01
      provider:
        prometheus:
          address: http://amp-proxy.observability:9090
          query: |
            sum(rate(http_server_requests_seconds_count{
              service="orders",
              rollouts_pod_template_hash="{{args.canary-hash}}",
              status=~"5.."
            }[2m]))
            /
            sum(rate(http_server_requests_seconds_count{
              service="orders",
              rollouts_pod_template_hash="{{args.canary-hash}}"
            }[2m]))
    - name: p99-latency
      interval: 1m
      count: 5
      failureLimit: 1
      successCondition: result[0] < 0.6
      provider:
        prometheus:
          address: http://amp-proxy.observability:9090
          query: |
            histogram_quantile(
              0.99,
              sum(rate(http_server_requests_seconds_bucket{
                service="orders",
                rollouts_pod_template_hash="{{args.canary-hash}}"
              }[2m])) by (le)
            )
```

The 1% error threshold and 600 ms p99 threshold are the blueprint's example values, not universal SLOs. Service owners must define thresholds from approved SLOs, baseline performance and customer impact. The metric names, labels, histogram buckets, proxy URL, authentication and query semantics must be verified against the actual Phase 11 telemetry pipeline.

**Metric safety requirements:**

- Query only the canary hash for canary-specific decisions.
- Guard against empty or missing result vectors.
- Define minimum request volume so near-zero traffic does not look healthy.
- Treat telemetry outage or invalid data as an explicit analysis error, not a silent success.
- Choose sample count and interval to balance confidence and release duration.
- Test the query against both healthy and intentionally failing workloads.
- Ensure metric labels do not expose sensitive customer data.

### 9.6 Analysis failure and abort

If analysis fails, Argo Rollouts aborts the canary and shifts traffic back to stable according to the configured strategy and traffic integration. The release owner receives a notification with the failing query/metric and rollout context. An abort prevents promotion of the candidate version; it does not automatically revert the Git repository's desired image digest to the previous value. The desired-state record and live rollout state must be reconciled deliberately after an abort.

This distinction matters: a Rollout abort is an operational action inside the current rollout state machine. A Git revert is a durable change to the declared desired state and audit history. Use both when needed: abort immediately to protect users, then create/review a Git revert or corrective PR so Git and the cluster converge on the intended known-good version.

### 9.7 Low-traffic services and lower tiers

For Tier 2 and Tier 3 services, the blueprint permits a shorter canary or a rolling update. Do not use a percentage-based analysis with too few requests to support a meaningful decision. Possible controls include a minimum request count, longer observation interval, synthetic probes, business transaction checks or a manual judgement pause. These controls should be chosen per service tier and recorded in its release values/analysis configuration.

### 9.8 Database compatibility

Database migrations do not ride on the canary. The blueprint requires schema changes to ship first and remain backward compatible. Use expand-and-contract:

- Release N: add new schema elements without breaking old code.
- Release N+1: move application reads/writes to the new schema.
- Release N+2: remove obsolete schema only after all old versions and rollback windows have passed.

A canary may run old and new application versions concurrently. Both versions must be able to operate against the schema during that overlap. Do not assume rolling back the application can roll back a destructive database migration.

---

## 10. Blue-green deployments

Blue-green deploys a full new version alongside the stable version. The old environment (blue) continues to receive production traffic while the new environment (green) is started and validated. Traffic switches to green when checks pass. The old version remains available for a defined rollback window.

Argo Rollouts blue-green strategy commonly uses an active Service for production traffic and a preview Service for the candidate. The preview can receive test traffic before promotion. `autoPromotionEnabled: false` can require an explicit promotion decision; `scaleDownDelaySeconds` keeps the old ReplicaSet available briefly after switching, allowing traffic-routing changes to settle. Validate exact behaviour and fields against the installed Argo Rollouts version. [Argo Rollouts concepts](https://github.com/argoproj/argo-rollouts/blob/master/docs/concepts.md) [Argo Rollouts FAQ](https://argoproj.github.io/argo-rollouts/FAQ/)

### 10.1 Example

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: catalogue
  namespace: catalogue
spec:
  replicas: 8
  selector:
    matchLabels:
      app: catalogue
  template:
    metadata:
      labels:
        app: catalogue
    spec:
      containers:
        - name: catalogue
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/catalogue@sha256:REPLACE_WITH_REAL_DIGEST
  strategy:
    blueGreen:
      activeService: catalogue-active
      previewService: catalogue-preview
      autoPromotionEnabled: false
      previewReplicaCount: 2
      scaleDownDelaySeconds: 60
      prePromotionAnalysis:
        templates:
          - templateName: catalogue-preview-checks
      postPromotionAnalysis:
        templates:
          - templateName: catalogue-live-checks
```

This is an illustrative shape, not a complete production configuration. The active and preview Services must select the intended ReplicaSets, and traffic routing must be validated for the chosen ingress/ALB topology. Define analysis templates, promotion authority, scale-down delay and rollback window explicitly.

### 10.2 Blue-green strengths and trade-offs

**Strengths**

- The candidate can be tested before receiving normal production traffic.
- Traffic switch is conceptually simple once the candidate is ready.
- The old ReplicaSet can remain available for quick reversion during the rollback window.
- Useful for services where a full preview environment is practical and capacity is available.

**Trade-offs**

- Requires capacity for old and new versions concurrently.
- A full switch can expose all customers to a defect at once if preview checks miss it.
- Stateful sessions, long-lived connections and background consumers need careful handling.
- A rollback may not undo external side effects or incompatible database changes.
- Keeping the old version available costs compute and may affect autoscaling/capacity planning.

### 10.3 When to choose blue-green versus canary

| Consideration | Canary | Blue-green |
|---|---|---|
| Traffic exposure | Gradual weighted shift | Candidate preview, then switch |
| Risk control | Incremental blast-radius increase | Pre-promotion validation; switch can be large |
| Metrics | Repeated checks at each weight | Preview and/or post-promotion analysis |
| Capacity | Often needs surge capacity | Usually needs substantial parallel capacity |
| Low traffic | Hard to get meaningful percentages | Preview/synthetic tests may be more useful |
| Best fit | High-volume Tier 0 APIs with strong metrics | Services with robust preview checks and spare capacity |
| Rollback | Abort and restore stable weight | Switch active traffic back while old version remains |

Meridian's blueprint makes canary the standard golden-path strategy, with shorter canaries or rolling updates for lower tiers. Blue-green is an available Argo Rollouts strategy and should be enabled for services whose requirements justify it, not silently substituted for the blueprint's default.

---

## 11. Rollback: three different operations

Rollback is not one universal button. Distinguish three related but different operations.

### 11.1 Abort an in-progress canary

Use when the current candidate fails its analysis or exhibits customer impact before promotion completes. Argo Rollouts aborts the rollout and directs traffic back to the stable ReplicaSet. Investigate the failed analysis and candidate. Do not promote the candidate. Then correct the Git desired state if necessary.

### 11.2 Blue-green traffic switchback

If the green version has become active and the old ReplicaSet remains available, restore the active Service to the stable version through the Rollout controller's supported abort/undo process. Confirm traffic routing and readiness before scaling down the old ReplicaSet. If the old ReplicaSet has already been removed, recovery may require recreating it from the known-good digest.

### 11.3 Git revert (durable desired-state rollback)

The blueprint states that a rollback is a Git revert. This is the durable, auditable method to return the declared deployment state to a previous known-good digest/configuration.

Procedure:

1. Identify the failed GitOps merge commit and affected service/environment/Region.
2. Identify the last known-good GitOps commit and exact image digest.
3. Open a revert PR (or use the approved emergency change procedure for an active incident).
4. Keep the diff narrowly scoped to the failed service/environment values.
5. Obtain the required production approval; record incident/change reference.
6. Merge the revert.
7. Argo CD observes the new desired revision and reconciles it.
8. Argo Rollouts performs the resulting transition to the prior digest.
9. Confirm Synced/Healthy status, traffic distribution, error rate, latency and business transaction checks.
10. Preserve logs, rollout history, analysis runs, Git commits and incident evidence.

Example Git commands for a controlled branch:

```bash
# Inspect the target history first
git log --oneline -- apps/orders/values-prod-use1.yaml

# Create a dedicated rollback branch
git switch -c rollback/orders-prod-use1

# Revert the specific GitOps merge commit (review merge-parent handling)
git revert <commit-sha>

# Inspect and validate the exact change
git diff --check
git diff -- apps/orders/values-prod-use1.yaml

# Push and open a reviewed PR
git push -u origin rollback/orders-prod-use1
```

Do not copy/paste the placeholder commit. For merge commits, determine the correct mainline parent and follow repository policy. Avoid `git reset --hard` and force-push on a shared production branch: rewriting history weakens the audit trail and may not create a new desired-state revision that the controller can safely reconcile.

### 11.4 Why Argo CD UI rollback is not the normal production rollback

An imperative rollback in the Argo CD UI may temporarily apply an older revision, but if the tracked Git branch still points to the newer desired state, reconciliation can bring the newer version back. The durable source of truth must be changed. Use Git revert/corrective PR for production desired-state changes. UI/CLI rollback controls may be useful for diagnosis or controlled non-production workflows, but they do not replace the Git history update.

### 11.5 Rollback readiness checklist

- Previous image digest still exists in ECR and is not expired by lifecycle policy.
- Signature and SBOM evidence for the previous digest are retained and verifiable.
- Previous chart version and values remain available.
- Database schema is backward compatible with the previous application.
- External APIs/events/messages remain compatible.
- Rollout stable ReplicaSet or blue-green old ReplicaSet is still available when relying on fast traffic switchback.
- Rollback approver and Git revert path are known.
- Customer-facing health checks confirm recovery.

---

## 12. Notifications, visibility and release evidence

The blueprint requires Argo CD Notifications to post to Slack for sync failure, degraded health and Rollout abort. It also requires deployment annotations on Grafana dashboards so engineers can correlate a latency/error change with a release (for example, a deployment marker at 14:02).

The following evidence should be retained per release:

- GitOps PR, approvals, merge commit and diff.
- Application source commit and CI workflow run.
- ECR repository and image digest.
- Signature verification and SBOM/attestation references.
- Argo CD Application revision, sync result, health result and operation history.
- Argo Rollout revision, ReplicaSet hashes, step progression and AnalysisRun results.
- Traffic weights and timestamps.
- Prometheus query results and thresholds.
- Region, cluster, namespace, service and release owner.
- Promotion, abort, rollback and incident references.

Argo CD events can contribute to deployment frequency and change failure rate reporting. Phase 11 will define the broader metrics, logs, traces, SLOs and alerting architecture. Do not invent DORA values from incomplete event data; define consistent event semantics and reporting windows first.

---

## 13. Argo CD hub upgrade and disaster recovery

### 13.1 Upgrade sequence

The blueprint requires upgrades one minor version at a time, validating the non-production hub first. A practical sequence:

1. Read the Argo CD and Argo Rollouts release notes and compatibility matrix.
2. Confirm supported EKS/Kubernetes version and CRD upgrade path.
3. Back up GitOps repository state, hub configuration and required secrets/identity configuration using the approved secure method.
4. Upgrade `argocd-nonprod` first.
5. Verify repository fetch, rendering, ApplicationSet generation, sync, health checks, notifications and spoke access.
6. Run test canary and blue-green workloads; test abort and Git revert.
7. Observe for an agreed soak period.
8. Upgrade `argocd-prod` in a controlled window.
9. Confirm all production Applications remain visible and healthy; validate controller sharding and repo-server performance.
10. Record the upgrade PR, evidence and rollback plan.

Do not assume a Helm chart upgrade automatically migrates all CRDs safely. Validate CRD installation/upgrade behaviour for the selected version.

### 13.2 Hub recovery

The blueprint's recovery model is to re-run Terraform layer 40 in a new management cluster and allow the root Application to recreate the configuration from Git. It states that this recovery should be tested twice a year. Since the desired application state is in Git and Argo CD state is largely represented by Kubernetes resources, the hub can be rebuilt; however, repository credentials, SSO integration, cluster registration roles, network reachability, KMS/secret dependencies and controller configuration must also be recoverable.

A recovery exercise should:

- Provision a replacement management cluster using the approved Terraform state.
- Install the pinned Argo CD version and CRDs.
- Restore repository authentication and SSO integration securely.
- Register the spoke clusters using IAM role assumption, not static kubeconfigs.
- Apply the root Application.
- Confirm ApplicationSets regenerate the expected Applications.
- Verify that existing workloads continue running while the hub is unavailable.
- Confirm reconciliation resumes without unintended prune or mass rollout.
- Validate notifications and rollout control after recovery.

The blueprint's twice-yearly test cadence is a target. Capture actual recovery time and gaps; do not claim an RTO until a drill has measured it.

### 13.3 Emergency deployment path

The blueprint refers to a documented emergency path for deploying without Argo CD and notes that an authorised on-call SRE role may use an emergency Helm path, with the change back-ported into Git within 24 hours or Argo CD will revert it. This is an exception, not a parallel normal workflow.

Before enabling it, define:

- Which SRE role may invoke it and how access is approved/time-limited.
- MFA and audit requirements.
- Exact commands and permitted namespaces/resources.
- How to prevent concurrent Argo CD reconciliation conflicts.
- How to capture the live diff and back-port it into Git within 24 hours.
- How to verify Git and live state converge after the incident.

The emergency path must not bypass payments account isolation, security admission, image signature verification or required production change evidence. Test it in a controlled environment.

---

## 14. Operational procedures and commands

These commands are examples for a configured operator workstation. They are not commands to run against a production cluster without the required role, approval and change record.

### 14.1 Argo CD CLI: inspect Applications

```bash
# List Applications
argocd app list

# Inspect a service Application
argocd app get orders-prod-apps-use1

# Show desired/live differences
argocd app diff orders-prod-apps-use1

# Inspect operation history
argocd app history orders-prod-apps-use1

# Show controller-managed resources
argocd app resources orders-prod-apps-use1
```

### 14.2 Read-only kubectl inspection

```bash
kubectl get applications -n argocd
kubectl get applicationsets -n argocd
kubectl get appprojects -n argocd
kubectl get rollouts -A
kubectl get analysisruns -A
kubectl describe rollout orders -n orders
kubectl get rs,pods,svc,ingress -n orders -o wide
```

### 14.3 Argo Rollouts CLI

```bash
# Watch rollout progression
kubectl argo rollouts get rollout orders -n orders --watch

# Inspect rollout details
kubectl argo rollouts get rollout orders -n orders

# List recent analysis runs
kubectl get analysisruns -n orders --sort-by=.metadata.creationTimestamp

# Abort an active rollout when authorised
kubectl argo rollouts abort orders -n orders
```

The Rollouts CLI plugin version must be compatible with the controller. Use an approved incident/change procedure for an abort; do not treat this command as a substitute for a Git revert.

### 14.4 GitOps PR validation

Before merging a PR:

```bash
# Validate whitespace and patch formatting
git diff --check

# Inspect only the intended service values
git diff -- apps/orders/

# Search for accidental secrets (supplement with approved scanners)
grep -RniE 'password:|token:|secretKey:|BEGIN PRIVATE KEY' apps/
```

The grep is a basic sanity check, not a secrets scanner. Use the repository's approved secret detection and policy checks. Validate YAML, Helm schema and rendered output in CI using the exact pinned chart version. Ensure the rendered image reference is the intended immutable digest.

### 14.5 AWS Console checks

In the AWS Console, an operator may need to inspect:

- EKS management cluster health and node/AZ distribution.
- EKS cluster access configuration and IAM role trust for spokes.
- AWS Load Balancer Controller deployment and IAM role.
- ALB listener rules and weighted target groups during canary.
- ECR repository retention and existence of both current and rollback digests.
- CloudWatch logs/metrics for controller and AWS integration failures.
- AMP/Grafana telemetry endpoints used by Rollouts analysis.

The Argo CD UI remains the primary view for Application sync/health and rollout status is surfaced through Rollouts tooling and Kubernetes resources. AWS Console checks complement, but do not replace, Git review and controller-level evidence.

---

## 15. Security controls and production guardrails

1. **No CI cluster credentials:** GitHub Actions opens a GitOps PR; it does not deploy directly to EKS.
2. **OIDC and role assumption:** Argo CD hub-to-spoke access uses IAM role assumption with tightly scoped trust; no static kubeconfig credentials.
3. **Repository allowlists:** AppProjects allow only approved chart and GitOps repositories.
4. **Destination allowlists:** Applications may target only their approved clusters and namespaces.
5. **Resource allowlists:** Service projects cannot create cluster-scoped RBAC, CRDs or platform-owned quotas/limits.
6. **Payments separation:** payments Applications, clusters, account access and reviewer controls remain isolated from general services.
7. **Digest-only production:** use the signed image digest from Phase 8, not a mutable tag.
8. **Admission verification:** Phase 8 signatures/SBOM attestations must be verified by the platform admission control path (for example, the blueprint's Kyverno policy path). Argo CD syncing a manifest does not prove its image is trusted.
9. **No secrets in Git:** reference Secrets Manager through External Secrets Operator.
10. **Production review:** branch protection, CODEOWNERS and production approvals gate changes before the prod hub observes them.
11. **Human access:** production users are view-only by default; avoid manual edits and direct sync bypasses.
12. **Prune protection:** tightly govern deletion and never enable broad prune without a resource ownership and recovery design.
13. **Audit:** retain Git approvals, Argo events, rollout analysis and emergency action records.
14. **Controller hardening:** pin versions, restrict network/API access, use SSO/RBAC, monitor controller health and patch on schedule.

---

## 16. Troubleshooting guide

| Symptom | Likely causes | Investigation | Corrective action |
|---|---|---|---|
| Application remains `OutOfSync` | Git revision changed; live manual edit; rendering difference; ignored field misconfigured | `argocd app diff`; inspect target revision and managed resources | Fix the Git manifest or narrow the diff rule; do not patch production manually |
| Application `Unknown` / cannot compare | Repo-server unavailable; Git auth failure; cluster API unreachable; expired trust | Inspect Application conditions, repo-server logs, cluster registration and network path | Restore repository/cluster connectivity and credentials through approved IaC |
| Manifest generation fails | Invalid YAML/Helm values; missing chart; incompatible plugin; wrong value file | Inspect repo-server error and render locally with pinned chart | Fix the PR; add render/schema checks to CI |
| Sync fails with permission denied | AppProject destination/resource restriction; spoke IAM/Kubernetes RBAC | Inspect sync event, Project policy and assumed role mapping | Grant only the required resource/namespace permission after review |
| Namespace missing | `CreateNamespace=false`; bootstrap dependency absent | Inspect destination namespace and platform bootstrap state | Create namespace through platform/Terraform ownership; do not let service chart own it |
| Argo CD keeps reverting manual change | `selfHeal: true` | Compare Git desired state and live object | Make an approved Git change; manual edits are not the production workflow |
| Resource unexpectedly deleted | `prune: true` and resource removed from Git | Review commit, Application events and prune history | Revert the Git change; restore from approved manifests and assess data impact |
| ApplicationSet creates no Application | Cluster labels mismatch; Git directory pattern mismatch; generator template error | Inspect ApplicationSet status/conditions and registered cluster labels | Correct selector/path/labels and test generator output before merge |
| Wrong services appear on payments cluster | Broad cluster selector or shared project/destination policy | Inspect generated Application destination and labels | Stop promotion; split selectors/projects and validate payment isolation |
| Rollout stuck at 5% | Pause not elapsed; analysis pending; ALB routing issue; pods not ready | `kubectl argo rollouts get rollout`; inspect AnalysisRun, Services, Ingress and ALB target groups | Fix readiness/traffic/analysis dependency; do not force promotion without evidence |
| Canary receives no traffic | Service selector/hash mismatch; ALB action annotation incorrect; target group unhealthy | Inspect stable/canary Services, endpoints, listener rules and target health | Correct chart and ALB integration; repeat in non-production |
| Analysis fails despite healthy app | Wrong PromQL labels; metric absent; denominator zero; stale scrape | Run query manually and inspect canary hash/time series | Fix query and minimum-volume handling; rerun after evidence validates metrics |
| Canary passes with no requests | No minimum request count; empty vector treated incorrectly | Inspect request count and analysis result semantics | Fail closed or pause for sufficient traffic; add synthetic/business probes |
| Rollout aborts repeatedly | Genuine regression; bad threshold; unstable dependency; insufficient resources | Compare stable/canary metrics, events and logs | Keep stable traffic, investigate and fix artifact/config; do not widen thresholds merely to pass |
| Blue-green preview unhealthy | Candidate readiness/config/secrets/dependency failure | Inspect preview Service, Pods, probes, logs and AnalysisRun | Correct candidate; do not promote active traffic |
| Git reverted but old version does not return | Wrong file/branch, Application tracks different revision, digest missing, Rollout still progressing | Check merged revert, target revision, rendered digest and rollout status | Fix correct environment file and confirm retained digest; let Argo reconcile |
| Rollback image cannot be pulled | ECR lifecycle removed image; cross-account/Region permissions missing | Verify digest in registry and node pull permissions | Restore artifact from approved replication/backup process; revise retention policy |
| Region 2 deploys before Region 1 bake | Promotion automation lacks sequential gate | Review promotion workflow and PR conditions | Add explicit dependency/approval gate; stop parallel production promotion |
| Hub outage blocks deployment | Management cluster or Argo CD control plane unavailable | Check EKS control plane, nodes, Argo components and dependencies | Keep workloads running; invoke documented hub recovery or emergency process |
| Hub restored but no Applications | Root Application, credentials or cluster registrations missing | Inspect root sync, repo credentials, Project and cluster registration | Restore Terraform-managed bootstrap dependencies and reconcile carefully |
| Argo CD fights HPA | `spec.replicas` continuously rendered by chart while HPA owns scale | Inspect diff and HPA ownership | Use supported chart pattern and narrow `ignoreDifferences` if required |
| Notifications absent | Notification config, Slack integration or event subscription broken | Inspect notification controller logs and configuration | Restore integration; keep release evidence in Git/controller until alerting recovers |

### 16.1 Incident priority

If customer impact is ongoing, first protect traffic: abort the canary or switch blue-green traffic back using the authorised Rollouts procedure. Then ensure the Git desired state is corrected through a revert/corrective PR. Do not spend incident time trying to repair a cosmetic sync status while users are affected. Conversely, do not assume traffic has recovered merely because the Rollout says Aborted; validate ALB target weights, service health and customer-facing signals.

---

## 17. Implementation sequence

A practical implementation order for Phase 10:

1. Confirm the exact cluster inventory, environment labels and account boundaries from Phase 5 and the blueprint.
2. Decide and document the Argo CD version, chart source, CRD management and upgrade policy.
3. Provision `mgmt-nonprod` and `mgmt-prod` foundations using the approved Terraform layers.
4. Install the non-production Argo CD hub and bootstrap root Application.
5. Configure Git repository authentication and SSO/RBAC.
6. Register dev, staging and performance clusters with narrowly scoped access.
7. Create AppProjects and validate source, destination and resource restrictions.
8. Build the non-production GitOps tree and ApplicationSets.
9. Deploy one low-risk service using the Phase 9 chart and a Phase 8 signed digest.
10. Validate sync, drift detection, pruning safeguards, hooks and notifications.
11. Install Argo Rollouts and required CRDs in non-production; validate ALB integration.
12. Run canary analysis with known-good and deliberately failing test versions.
13. Run blue-green preview/promotion/switchback exercises.
14. Test Git revert and confirm Argo CD converges to the prior digest.
15. Validate hub backup/rebuild and emergency path in non-production.
16. Establish production approval, release-window and sequential Region promotion gates.
17. Provision production hub and register production clusters, keeping payments isolated.
18. Roll out to `prod-apps-use1`, observe canary and bake period, then separately promote `prod-apps-usw2`.
19. Repeat the controlled process for the payments cluster pair under its own project and approval model.
20. Record operational runbooks, ownership, monitoring and acceptance evidence before declaring implementation ready.

---

## 18. Acceptance criteria

### 18.1 GitOps repository and governance

- [ ] `platform-gitops` is separate from service source repositories and `platform-charts`.
- [ ] Service folders contain values/metadata, not duplicated workload templates.
- [ ] Every environment and production cluster is represented by validated metadata and labels.
- [ ] Payments clusters cannot be selected by ordinary application generators.
- [ ] Branch protection, CODEOWNERS and production approvals are enforced.
- [ ] No secret payloads or credentials exist in Git history.
- [ ] CI can open a digest-update PR but cannot access an EKS API or sync production.

### 18.2 Argo CD

- [ ] Two hubs exist: `argocd-nonprod` and `argocd-prod` in shared-services management clusters.
- [ ] Terraform bootstrap installs Argo CD and a root Application without circular dependency.
- [ ] Hub-to-spoke access uses IAM role assumption and least privilege, not static kubeconfigs.
- [ ] SSO and RBAC implement platform-admin, squad-scoped and readonly roles.
- [ ] AppProjects restrict source repositories, destinations and resource kinds.
- [ ] ApplicationSets generate expected Applications from validated cluster labels and service folders.
- [ ] Sync, health, drift, self-heal, pruning and retries behave as designed.
- [ ] HPA/Karpenter-owned fields are not fought by Argo CD.
- [ ] Add-on sync waves and migration hooks are tested.
- [ ] Production Tier 0 sync cannot bypass the Git approval gate.

### 18.3 Progressive delivery

- [ ] Argo Rollouts CRDs/controller versions are pinned and compatible with EKS/Kubernetes.
- [ ] Golden-path chart renders a Rollout with stable/canary Services.
- [ ] AWS Load Balancer Controller splits traffic correctly between weighted target groups.
- [ ] Prometheus AnalysisTemplates query canary-specific metrics and handle insufficient traffic safely.
- [ ] A deliberately failing analysis aborts and restores stable traffic.
- [ ] Blue-green preview is tested before promotion; switchback works while old ReplicaSet is retained.
- [ ] Rollout history and analysis evidence are retained.
- [ ] Database schema changes remain backward compatible through the rollout and rollback window.

### 18.4 Promotion, rollback and operations

- [ ] Same immutable digest is promoted through environments and Regions.
- [ ] Dev and staging gates, production approval and Region bake sequence are enforced.
- [ ] `us-east-1` is deployed and observed before `us-west-2`; no simultaneous production rollout.
- [ ] Git revert restores the intended digest and Argo CD converges to it.
- [ ] Previous image digests and signatures are retained for the rollback window.
- [ ] Slack notifications and Grafana deployment annotations work.
- [ ] Hub upgrade is tested in non-production before production.
- [ ] Hub recovery is rehearsed twice yearly and measured.
- [ ] Emergency deployment path is controlled, audited and back-ported to Git within 24 hours.
- [ ] Live deployment and production validation claims are supported by recorded evidence.

---

## 19. Practical exercises

### Exercise A – Build the GitOps repository

Create a test `platform-gitops` repository with `bootstrap`, `clusters`, `projects`, `applicationsets`, `addons` and `apps/orders`. Add dev, staging and production values. Explain which files are owned by the platform team and which are owned by the service squad.

### Exercise B – ApplicationSet generator

Register two test clusters with labels `env=prod` and `workload=apps`. Add an `apps/orders` folder. Render the ApplicationSet and verify that only the intended cluster/service Applications are generated. Add a payments-labelled cluster and prove that it is excluded from the ordinary services generator.

### Exercise C – AppProject boundary

Attempt to generate an Application that targets a namespace outside the project's allowlist or creates a ClusterRole. Confirm that Argo CD rejects the destination/resource. Document the exact error and correct the Project policy only if the intended ownership boundary changes.

### Exercise D – Drift and self-heal

Change a harmless test Deployment field directly in a non-production cluster. Observe OutOfSync and self-heal. Measure the actual correction time. Then make the same change through a Git PR and confirm the change persists.

### Exercise E – Canary with a failing release

Deploy a stable service. Publish a test candidate that deliberately returns elevated 5xx responses. Shift a small traffic percentage and confirm Prometheus analysis fails, Rollouts aborts and stable receives traffic. Capture AnalysisRun, target group weights and notification evidence.

### Exercise F – Blue-green

Deploy a new preview version, run smoke/business checks, hold manual promotion, then promote. Trigger a controlled switchback while the previous ReplicaSet remains available. Document how the active Service and traffic are restored.

### Exercise G – Git-based rollback

Promote a new digest through a GitOps PR, then create a revert PR to the previous digest. Confirm Argo CD observes the new revision and Rollouts transitions the service back. Verify that the image and signature evidence still exist in ECR.

### Exercise H – Hub recovery tabletop

Assume the non-production Argo CD hub is lost. Rebuild the management cluster and controller from Terraform/bootstrap. Confirm that running workloads remain available during the outage and that reconciliation resumes without unexpected deletion or rollout.

---

## 20. Knowledge check

1. What is the difference between CI, CD and progressive delivery in Meridian?
2. Why does Phase 8 open a GitOps PR rather than deploying directly to EKS?
3. What is the difference between an Argo CD Application, ApplicationSet and AppProject?
4. Why does Meridian use two Argo CD hubs instead of one hub in every workload cluster?
5. Why must payments clusters be excluded from general application generators?
6. What are the consequences of enabling both `prune` and `selfHeal`?
7. Why might Argo CD need `ignoreDifferences` for HPA-owned replicas?
8. What is the purpose of sync waves and a PreSync migration hook?
9. Why is an image digest more appropriate than a mutable tag for production promotion?
10. How does a canary differ from blue-green?
11. Why must analysis metrics be labelled with the canary ReplicaSet hash?
12. Why is a 5% canary not necessarily meaningful for a low-volume service?
13. What happens when an AnalysisRun fails?
14. Why does aborting a Rollout not necessarily update the Git desired state?
15. Why is a Git revert the durable production rollback mechanism?
16. Why must database migrations be backward compatible across old and new application versions?
17. What happens to running workloads when the Argo CD hub is unavailable?
18. Why should the non-production hub be upgraded before the production hub?

---

## 21. Blueprint decisions, assumptions and open items

The following points must remain visible in implementation planning:

1. **Cluster inventory:** The blueprint's production hub table lists four clusters, while the abbreviated GitOps tree lists only three cluster files. Confirm and represent both payments Regions and all non-production clusters.
2. **Payments boundary:** The blueprint calls for dedicated payments clusters and account isolation. It does not fully specify separate ApplicationSet/AppProject implementation; this chapter recommends dedicated selectors/projects as a least-privilege implementation pattern.
3. **ApplicationSet generator correctness:** The blueprint provides a matrix example. Validate exact Go-template field names, multi-source Helm value-file references and generator behaviour against the pinned Argo CD release.
4. **AppProject policy:** The blueprint's sample includes broad wildcard destinations. Tighten destination/resource permissions before production and prove that one squad cannot deploy to another squad's namespace.
5. **Hub sizing:** Three-way controller sharding, two repo-server replicas and HA Redis are blueprint design inputs. Benchmark with actual app counts, manifests, repo sizes, cluster API limits and reconciliation rates.
6. **Traffic routing:** Confirm AWS Load Balancer Controller version, ALB listener rules, target type, service selectors, readiness gates and IAM permissions for the Argo Rollouts ALB integration.
7. **Analysis metrics:** The blueprint gives example 1% 5xx and 600 ms p99 thresholds. Validate telemetry names, histogram semantics, canary hash labels, minimum request volume and service-specific SLOs.
8. **Blue-green scope:** The blueprint selects canary as the standard golden-path strategy; it does not mandate blue-green for every service. Select blue-green only where the service's capacity and validation model justify it.
9. **Rollback retention:** Ensure ECR lifecycle and replication retain active and rollback digests, signatures and SBOMs for the defined release/incident window.
10. **Database migrations:** PreSync Flyway hooks and expand/contract are blueprint guidance. Validate job retry/idempotency, database locks, permissions and schema compatibility before use.
11. **Emergency process:** The blueprint describes an authorised SRE emergency path and Git back-port within 24 hours. Detailed approval, pause/reconcile and audit mechanics need a runbook and drill.
12. **DR and RTO:** Rebuilding a hub from Terraform/Git is the blueprint recovery model, but no measured recovery time is provided here. Test twice yearly and record actual results.
13. **Release calendar:** Weekday 09:00–15:00 Eastern, no Friday afternoon releases and peak-event freeze are blueprint planning rules; operational owners must approve the calendar.
14. **No live validation:** No AWS account, EKS cluster, Argo CD hub, ApplicationSet, Rollout, ALB traffic split, Prometheus analysis, Slack notification, Git revert or DR recovery was deployed or production-tested by this documentation task.

---

## 22. Phase 10 completion and hand-off

Phase 10 documents the Meridian CD/GitOps model from the approved GitOps pull request through Argo CD reconciliation, Argo Rollouts progressive delivery, production Region promotion, notification, abort and Git-based rollback. It preserves the blueprint's two-hub topology, shared-services management clusters, Terraform bootstrap, ApplicationSets, AppProjects, canary metric gates, sequential Region release and hub recovery approach.

**Documentation completion is not implementation completion.** The acceptance checklist remains the implementation test plan. Do not claim that production delivery is operational until the required AWS, EKS, GitHub, Argo CD, ALB, Prometheus, security and rollback tests have passed and evidence is retained.

### Inputs consumed

- Phase 4: Terraform state, modules, OIDC and platform provisioning foundation.
- Phase 5: EKS clusters, IAM, network and cluster add-on foundations.
- Phase 7: OCI image conventions, ECR repositories, ARM64 and immutable digest principles.
- Phase 8: signed image digest, SBOM/attestation, CI metadata and GitOps PR hand-off.
- Phase 9: golden-path Helm chart contract, service values, namespaces, Services, Ingress and runtime policies.

### Outputs produced

- `platform-gitops` repository structure and change governance.
- Argo CD hub/spoke topology and bootstrap pattern.
- ApplicationSet/AppProject model and cluster promotion boundaries.
- Sync, drift, ordering and hook conventions.
- Argo Rollouts canary/blue-green patterns and Prometheus analysis contract.
- Environment/Region promotion sequence and rollback procedures.
- Hub upgrade/recovery and operational acceptance plan.

### Next roadmap phase

**Phase 11 – Observability**: Prometheus, Grafana, CloudWatch, OpenTelemetry, logs, traces, metrics, alerting and SLOs. Phase 11 will provide the telemetry foundation that makes the Phase 10 rollout analysis, service health and release correlation measurable.

---

## References

### Primary project source

- *Meridian: Production AWS Platform Blueprint: Infra and DevOps for a 10M-User Commerce Company*, Section 10 – “GitOps with Argo CD”, PDF pages 62–67. Also used: Section 3.5 machine identity (PDF page 23), Section 6 platform add-ons and multi-tenancy (PDF page 41), Section 7.4 schema compatibility (PDF page 46), Section 9 CI/GitOps hand-off (PDF pages 56–61), and Section 11 observability (PDF page 67 onward).
- `README.md` – repository navigation, scope and documentation roadmap.
- `Phase-15-End-to-End-Implementation-Roadmap.md` – the 18-phase sequence and end-to-end delivery gates.
- `Phase-8-CI-Pipeline.md` – immutable digest, SBOM/signature and GitOps PR hand-off.
- `Phase-9-Application-Deployment-Architecture.md` – golden-path chart, service values, namespaces and runtime contract.
- `AWS-Corporate-Project-Master-Progress-Tracker.md` – phase status and open decisions.

### Official technical references

- Argo CD architecture: https://argo-cd.readthedocs.io/en/stable/operator-manual/architecture/
- Argo CD declarative setup: https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/
- Argo CD high availability: https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/
- Argo CD automated sync: https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/
- Argo Rollouts overview and concepts: https://argoproj.github.io/rollouts/ and https://github.com/argoproj/argo-rollouts/blob/master/docs/concepts.md
- Argo Rollouts analysis: https://argoproj.github.io/argo-rollouts/features/analysis/
- Argo Rollouts AWS ALB traffic routing: https://argoproj.github.io/argo-rollouts/features/traffic-management/alb/
- Argo Rollouts FAQ: https://argoproj.github.io/argo-rollouts/FAQ/


## Management-cluster topology reconciliation

The PDF itself has a presentation inconsistency: its EKS inventory lists one `platform-hub` (Section 6.1, page 37), while its GitOps section specifies two environment-class hubs, `mgmt-nonprod` and `mgmt-prod` (Section 10.1, pages 62–63).

Use one hub for the practical lab and retain the two-hub model as the production target:

| Target | Hub topology | Purpose |
|---|---|---|
| Practical lab | One `platform-hub` | One sandbox environment; lowest operational and cost overhead |
| Production | `mgmt-nonprod` and `mgmt-prod` in `shared-services` | Separate non-production and production control planes; production hub manages all four production workload clusters |

This resolves what to build first without rewriting the PDF's production design. The production target has nine EKS clusters: two management clusters plus the seven workload clusters (dev, staging, perf and four production clusters). The PDF does not unambiguously assign Regions or node capacity to both management clusters; approve those values, network placement, IAM trust, cluster registrations, backup/rebuild, access boundaries and cost before deployment. Phase 5 and Phase 15 use the same distinction.

Regardless of hub count, enforce AppProject source/destination/resource allowlists, least-privilege cluster credentials, protected GitOps branches and an emergency recovery path. Canary analysis must fail closed when telemetry is absent, stale or invalid. Do not claim that either hub topology is deployed until its bootstrap and recovery tests have passed.
