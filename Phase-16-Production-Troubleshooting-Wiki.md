# Phase 16 – Production Troubleshooting Wiki

**Project:** Meridian Commerce Platform  
**Roadmap:** Phase 16 of exactly 18 (Phase 0–Phase 17)  
**Status:** Documentation completed; live operational validation remains outstanding  
**Architecture baseline:** Primary `us-east-1`; DR `us-west-2`; three-AZ production; dedicated `prod-payments` account and cluster; EKS on Graviton/ARM64; Terraform/Terragrunt; GitHub Actions; ECR; Argo CD and Argo Rollouts; AMP, Managed Grafana, CloudWatch, OpenSearch/S3 logs, ADOT/OpenTelemetry and Tempo.

> **Purpose.** This chapter is the practical fault-isolation reference for the Meridian production platform. It covers the first minutes of an incident, safe diagnostic commands, EKS and Kubernetes, networking and AWS edge, Terraform, CI and GitOps, databases and messaging, observability, capacity, security and recovery. It complements Phase 14's incident-management process and Phase 15's implementation/go-live gates. It does not replace service-specific runbooks, approved change procedures or incident command.

---

## 1. Objectives and operating principles

A troubleshooting wiki should help an engineer answer five questions quickly:

1. What is broken, and how many customers or services are affected?
2. What changed immediately before the symptom appeared?
3. Which layer owns the failure: application, Kubernetes, network, AWS service, data dependency, delivery pipeline or identity/security?
4. What is the safest mitigation that restores service without expanding the blast radius?
5. What evidence must be preserved so the root cause can be found after recovery?

### 1.1 Meridian priorities

When symptoms compete, investigate in this order:

1. **Tier 0 customer journeys:** checkout, payments, authentication/login and order placement.
2. **Payment isolation:** incidents in `prod-payments` must be treated as a distinct security and availability boundary. Do not troubleshoot by bypassing its network, identity or policy controls.
3. **Shared platform dependencies:** DNS, ingress, EKS control/data plane, CI runners, ECR, Argo CD hubs, secrets and observability.
4. **Tier 1/2 application services:** isolate by service, version, AZ, region and dependency.
5. **Non-production systems:** investigate after production impact is understood and contained.

Never assume that an error in a dashboard proves the application is down. Correlate synthetic checks, real user traffic, load balancer target health, service-level metrics and dependency health.

### 1.2 Safety rules

- Declare SEV1/SEV2 early using the Phase 14 definitions; do not wait for a perfect diagnosis.
- Mitigate first, diagnose second. A known-good rollback or safe traffic shift is often preferable to live debugging during customer impact.
- Use read-only commands first. Make one controlled change at a time.
- Do not run `terraform apply`, delete resources, force-unlock state, terminate database sessions, flush caches, change WAF rules or fail over a region without the required approval and runbook.
- Never paste secrets, tokens, customer data, payment data or unredacted logs into incident chat or tickets.
- Preserve UTC timestamps, request IDs, deployment IDs, pod/node identifiers and relevant log/trace links.
- Do not disable Kyverno, SCPs, security groups, NetworkPolicies, signature verification or audit logging as a shortcut.
- Do not run destructive commands copied from an example. Replace placeholders and confirm account, region, cluster, namespace and resource identity first.

---

## 2. Universal first five minutes

### 2.1 Triage sequence

```text
Alert / customer report
        |
        v
Confirm symptom and customer impact
        |
        v
Check recent changes: app deploy, Argo sync, Terraform apply, AWS Health
        |
        v
Split impact: service / version / AZ / region / customer segment
        |
        v
Check Tier 0 dependencies and payment boundary
        |
        v
Declare incident if severity criteria are met
        |
        v
Choose safest mitigation, assign owner, preserve evidence
        |
        v
Verify recovery against customer-facing SLIs and error budget
```

### 2.2 First-response checklist

- [ ] Acknowledge the alert and identify the service owner.
- [ ] Record incident start time in UTC and the first known failing request or synthetic check.
- [ ] Identify affected service(s), customer journey, region, AZ, release version and account/cluster.
- [ ] Check Grafana deployment annotations, Argo CD history, Argo Rollouts state, GitHub Actions runs and Terraform apply logs.
- [ ] Check AWS Health Dashboard and relevant external provider status pages.
- [ ] Compare error rate, latency and saturation with a healthy AZ, previous version or unaffected service.
- [ ] Check whether the issue is isolated to `prod-payments` or crosses the account boundary.
- [ ] Declare SEV1/SEV2 and start the incident channel/roles when appropriate.
- [ ] State the current hypothesis, evidence and next check; avoid parallel speculative changes.

The blueprint notes that a large share of incidents follow a change. Therefore, “what changed?” is an early diagnostic question, not proof that the latest deployment is at fault.

### 2.3 Change correlation

| Change source | Where to inspect | Useful evidence |
|---|---|---|
| Application release | Argo Rollouts, Argo CD history, GitOps PR | Image digest, rollout step, analysis result, manifest diff |
| Infrastructure | GitHub Actions Terraform workflow, plan/apply artifact | Commit SHA, workspace/stack, resource diff, actor/role |
| Cluster/add-on | EKS update history, Terraform plan, add-on status | Kubernetes version, add-on version, node image, rollout |
| Security policy | Kyverno PolicyReports, policy repo history | Policy name/version, audit/enforce change, denial message |
| Network/edge | WAF logs, ALB target health, VPC Flow Logs, route changes | Source/destination, action, target health, rule ID |
| Data platform | RDS events, CloudWatch, MSK/OpenSearch health | Failover, throttling, lag, shard state, maintenance event |

### 2.4 Incident roles

For SEV1/SEV2, Phase 14's roles apply:

- **Incident commander (IC):** coordinates, prioritises and makes incident decisions; does not become the primary debugger.
- **Operations lead:** directs technical investigation and mitigation.
- **Communications lead:** publishes internal/customer updates on schedule.
- **Scribe:** maintains UTC timeline, evidence, decisions and action owners.
- **Service/platform/security responders:** investigate their owned components.

Blueprint update cadence: SEV1 every 15 minutes; SEV2 every 30 minutes. SEV3 is handled by the owning squad during business hours unless impact increases.

---

## 3. Diagnostic command safety and context

### 3.1 Establish the target before running commands

```bash
aws sts get-caller-identity
aws configure list
aws eks list-clusters --region us-east-1
kubectl config current-context
kubectl get nodes -o wide
```

These commands help identify the active AWS identity, CLI profile, cluster list and Kubernetes context. They do not prove that the selected context is the intended production cluster. Confirm the account, region, cluster name and change ticket before any write operation.

### 3.2 Standard read-only Kubernetes checks

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get events -A --sort-by=.lastTimestamp
kubectl get deploy,rs,sts,ds -A
kubectl get svc,endpoints,endpointslices -A
kubectl top nodes
kubectl top pods -A
```

If Metrics Server or another metrics provider is unavailable, `kubectl top` may fail; use CloudWatch Container Insights/Prometheus data and node-level telemetry instead. Kubernetes events are short-lived, so capture relevant events promptly.

### 3.3 Scope-aware AWS CLI examples

```bash
aws eks describe-cluster \
  --name <cluster-name> \
  --region us-east-1

aws ec2 describe-subnets \
  --subnet-ids <subnet-id-1> <subnet-id-2> \
  --region us-east-1

aws rds describe-db-clusters --region us-east-1
aws elbv2 describe-target-groups --region us-east-1
aws health describe-events --region us-east-1
```

Examples are diagnostic starting points. Some commands return large inventories; narrow queries to the affected resource and use least-privilege read-only roles. The AWS Health API may require the appropriate support/business access and permissions.

---

## 4. EKS and Kubernetes troubleshooting

### 4.1 Pod stuck in `Pending`

**Likely causes:** insufficient CPU/memory, NodePool limits reached, no matching instance type/AZ capacity, taint/toleration mismatch, node affinity conflict, unbound PVC, subnet IP exhaustion or quota limits.

**Confirm:**

```bash
kubectl describe pod <pod> -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp
kubectl get nodes -L topology.kubernetes.io/zone
kubectl get nodeclaims
kubectl get nodepools
kubectl logs -n karpenter deploy/karpenter --since=20m
```

`NodeClaim`/`NodePool` commands depend on the installed Karpenter API version. Check the CRDs in the target cluster before using them.

**Remediation:** fix incorrect requests/affinity/tolerations; review NodePool limits and allowed instance families; verify EC2 quotas and AZ capacity; confirm PVC/storage class and subnet free IPs. Do not simply reduce resource requests on a Tier 0 service without load and memory evidence.

### 4.2 `CrashLoopBackOff`

**Likely causes:** invalid configuration, failed startup dependency, missing Secret, wrong environment variable, failed migration, permission denied, incompatible image architecture or application panic.

```bash
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --previous
kubectl get externalsecret,secretstore,clustersecretstore -A
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

Do not print Secret values. Inspect only metadata and sync conditions. Verify the workload's EKS Pod Identity association/role, Secrets Manager policy, KMS decrypt permissions and External Secrets controller health. Compare the failing image digest and configuration revision with the last known-good release.

### 4.3 `OOMKilled` or memory pressure

**Confirm:** `kubectl describe pod` shows `Reason: OOMKilled`; inspect container memory working set, restart count, node memory pressure and application heap/GC telemetry.

**Remediation:** if necessary, apply a reviewed temporary limit increase within node capacity, then identify the leak or heap sizing issue. For JVM workloads, validate container-aware heap sizing (for example `MaxRAMPercentage`) against actual memory limit and native memory use. Check sidecars too. Avoid raising limits until the scheduler can place the resulting requests safely.

### 4.4 `ImagePullBackOff` / `ErrImagePull`

**Likely causes:** incorrect immutable digest, ECR repository/region mismatch, missing node pull permissions, registry/network endpoint issue, image deleted by lifecycle policy, wrong architecture or Kyverno signature policy denial.

```bash
kubectl describe pod <pod> -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp
aws ecr describe-images --repository-name <repository> --region us-east-1
```

Check the exact event message before changing IAM. Confirm ECR pull permissions for the node/runtime identity, image digest existence, ECR connectivity and ARM64 manifest. If Kyverno rejects an unsigned image, repair the approved build/signing/provenance path; do not bypass admission policy.

### 4.5 Pods are Ready but users cannot reach the service

Check each hop independently:

1. Service selector matches pod labels.
2. Endpoints/EndpointSlices contain ready pod IPs.
3. NetworkPolicy allows the intended source and destination.
4. Pod security group/node security group and ALB security group rules allow the path.
5. ALB target group has healthy targets and the configured health check matches the application.
6. Ingress/Service annotations and listener rules point to the intended target group.
7. Application binds to the expected interface and port.

```bash
kubectl get svc,endpoints,endpointslices -n <namespace>
kubectl describe ingress <name> -n <namespace>
kubectl get networkpolicy -n <namespace>
```

Use an approved diagnostic pod/image and approved namespace. Avoid launching arbitrary debug containers in the payments cluster.

### 4.6 Brief errors during rollout or pod termination

**Likely causes:** application exits before load balancer deregistration completes, no graceful SIGTERM handling, too-short termination grace period, readiness probe remains true during shutdown or PDB/rollout settings conflict.

**Remediation:** implement graceful shutdown; stop accepting new work; use a carefully validated `preStop` hook where needed; align `terminationGracePeriodSeconds`, readiness behaviour and ALB deregistration delay; test under realistic request duration. A fixed sleep is not a substitute for correct drain semantics.

### 4.7 Karpenter node churn

**Likely causes:** consolidation and PDB conflict, overly aggressive disruption settings, Spot interruptions, workload requests/limits, AZ capacity or incompatible NodePool constraints.

```bash
kubectl get nodeclaims
kubectl get events -A --sort-by=.lastTimestamp
kubectl logs -n karpenter deploy/karpenter --since=30m
kubectl get pdb -A
```

Review disruption budgets, `consolidateAfter`, workload PDBs and capacity mix. Keep Tier 0 critical capacity on an approved On-Demand baseline; use Spot only for workloads designed to tolerate interruption. Do not disable disruption controls globally.

### 4.8 `kubectl` returns `Unauthorized` or `Forbidden`

- `Unauthorized`: often expired SSO credentials, wrong profile/account, or authentication plugin issue.
- `Forbidden`: identity authenticated but lacks Kubernetes/EKS authorization.

```bash
aws sts get-caller-identity
aws sso login --profile <profile>
aws eks list-access-entries --cluster-name <cluster-name> --region us-east-1
```

Check the cluster access entry, access policy association/RBAC mapping and intended permission set through the approved identity workflow. Never solve an access problem by granting cluster-admin broadly.

### 4.9 DNS timeouts inside the cluster

Check CoreDNS pod health, CPU/memory, request latency, upstream resolver reachability, NodeLocal DNSCache status (if deployed), VPC resolver rules and query amplification (`ndots`). Compare failures across nodes/AZs.

```bash
kubectl get pods -n kube-system -o wide
kubectl logs -n kube-system deploy/coredns --since=15m
kubectl get svc -n kube-system kube-dns
```

Use an approved test pod to query the affected name and resolver. Scale CoreDNS or adjust caching only after confirming capacity/traffic; review `ndots` and search domains to reduce unnecessary lookups.

### 4.10 `NodeNotReady` or pods cannot obtain IPs

Check node conditions, kubelet/container runtime, EC2 instance status checks, disk pressure, VPC CNI logs and subnet free addresses. If many nodes fail in one AZ, suspect AZ-specific network/IP capacity before replacing every node. Validate prefix delegation and secondary CIDR design before enabling or changing CNI allocation modes.

---

## 5. Networking, ingress and AWS edge

### 5.1 A pod cannot reach an AWS service

Work through the path:

`Pod → Pod Identity credentials → IAM policy → DNS → route/VPC endpoint → endpoint policy → security group/NACL → AWS service`

Use a test request to the service endpoint without exposing credentials. Check CloudTrail for `AccessDenied`, VPC Flow Logs for `REJECT`, Resolver query logs for DNS failures, and endpoint policy/route tables for missing paths. Distinguish network timeout from HTTP 403/AccessDenied: they indicate different layers.

### 5.2 CloudFront returns 502/504

Check:

- CloudFront origin health, origin protocol and timeout settings.
- Internal ALB target health and listener rules.
- TLS certificate validity and SNI/host header configuration.
- Application latency and connection saturation.
- WAF logs for blocks/rate limits.
- Recent changes to VPC origin, routing, security groups or origin configuration.

A 502 can indicate origin connection/TLS failure; a 504 often indicates origin response timeout, but confirm with logs and timing rather than assuming.

### 5.3 Legitimate users receive 403

Inspect WAF sampled requests and full WAF logs, identify the managed/custom rule ID, URI, source cohort and request pattern. If a false positive is confirmed, create a narrow, time-bounded exception or use Count mode for the specific rule after security approval. Do not turn off the entire Web ACL. Validate the exception with both legitimate and malicious test cases.

### 5.4 ALB target health fails

Check target health reason codes, target port, health check path/protocol, readiness endpoint, security group references, NetworkPolicy and application bind address. Ensure health checks do not depend on a non-critical downstream system in a way that ejects all targets during a partial dependency outage.

### 5.5 DNS or routing failure between VPCs/accounts

Check Route 53 Resolver rules/associations, private hosted zones, Transit Gateway route tables and attachments, VPC route tables, firewall inspection routes and return paths. Validate both forward and return route. For cross-region connectivity, check the intended inter-region route and security policy; do not assume peering/TGW route propagation is symmetric.

### 5.6 AWS API throttling or `RequestLimitExceeded`

Check CloudTrail/API metrics and Service Quotas for EC2 launches, ELB, IAM, EKS or other affected APIs. Determine whether a controller retry loop is amplifying calls. Apply backoff/jitter and reduce duplicate reconciliation before requesting quota increases. Capacity increases for peak events must be requested and tested well ahead of the event.

### 5.7 NAT Gateway cost spike

Filter Cost Explorer/CUR by NAT Gateway usage and region; correlate with VPC Flow Logs and top talkers. Determine whether traffic to S3, ECR, CloudWatch or another AWS service is unexpectedly traversing NAT rather than a suitable VPC endpoint. Add/change endpoints only after route, DNS, endpoint policy and security implications are reviewed.

### 5.8 Certificate expiry or renewal failure

Inspect ACM certificate status, DNS validation records, cert-manager events (if used), ingress references and expiry alerts. Verify certificate SANs and region (CloudFront certificates have region-specific requirements). Escalate before expiry; do not upload private keys into tickets or chat.

### 5.9 EC2 `InsufficientInstanceCapacity`

Check affected AZ, instance family/size, architecture and capacity type. Broaden approved instance families/sizes and AZ choices in the NodePool; maintain suitable On-Demand options for Tier 0. Capacity Reservations may be considered for predictable critical demand, subject to cost and architecture approval.

---

## 6. Terraform and infrastructure pipeline

### 6.1 State lock acquisition failure

**Do not immediately run `terraform force-unlock`.** First confirm the GitHub Actions workflow, Terragrunt run or operator session is not still active. Identify the backend key and lock owner/operation. Check whether a prior job was cancelled or lost connectivity.

Only the state owner/platform lead may approve lock removal after confirming no active writer. Preserve state backup and lock metadata. Force-unlock against a live operation can corrupt state or cause concurrent applies.

### 6.2 Plan unexpectedly replaces or destroys a stateful resource

Stop. Do not apply. Inspect the exact attribute marked `forces replacement`, provider/schema change, immutable field, naming, subnet group, engine/version or module ref. Compare with the previous known-good plan and current state. Use an in-place change, staged migration, blue/green resource, import/moved-block strategy or explicit maintenance plan as appropriate. `prevent_destroy` is a guardrail, not a migration strategy.

### 6.3 Terraform drift

Identify the resource and attribute changed outside code. Check CloudTrail actor/event and change ticket. If the manual change is intended, reconcile it into code and review a fresh plan; otherwise restore the declared configuration through the normal pipeline. Never run a blind apply just to “clear drift”.

### 6.4 `AccessDenied` during apply

Find the exact denied API action/resource in the error and CloudTrail. Check the assumed OIDC role, session context, permission boundary, resource policy, KMS key policy and Organizations SCP. An explicit SCP deny cannot be fixed by adding a broader IAM allow. Request a reviewed policy change through the governance process.

### 6.5 Layer dependency or resource-not-found error

Check Terraform outputs, remote state references, Terragrunt dependency blocks and apply ordering. Confirm the upstream layer was applied in the same intended account/region/environment. Avoid hard-coded resource IDs and avoid applying dependent layers before their prerequisites are ready.

### 6.6 Slow plans or provider/module init failures

For slow plans, inspect stack size, data sources, provider refresh and remote API throttling. Split overly broad stacks along ownership/lifecycle boundaries. `-refresh=false` is a diagnostic aid only; it can hide drift and must not be used as a routine production workaround.

For `terraform init` failures, check module tag/ref exists, GitHub runner network access, private repository credentials and provider lock file. Do not use a floating module branch in production.

### 6.7 State lost or resource manually deleted

Freeze changes to the affected stack. Securely back up the current state and backend object versions. Determine whether the real resource still exists. If it exists but is missing from state, evaluate import. If it was intentionally deleted, reconcile configuration and state carefully. `terraform state rm` only removes Terraform's tracking; it does not delete the real resource. Any state surgery requires peer review and a recovery plan.

### 6.8 Terraform pre-apply checklist

- [ ] Correct AWS account, region, role and backend key.
- [ ] Correct commit, module version and provider lock file.
- [ ] Plan artifact reviewed; no unexplained replacement/deletion.
- [ ] Policy/security/tag/cost checks passed.
- [ ] State lock is held by this execution only.
- [ ] Change window, approver and rollback/recovery plan recorded.
- [ ] Post-apply health and drift checks assigned.

---

## 7. CI, ECR, Argo CD and progressive delivery

### 7.1 GitHub Actions OIDC `AssumeRoleWithWebIdentity` denied

Check the workflow's OIDC `sub` and `aud` claims against the IAM role trust policy. Confirm repository, branch/tag/environment condition, token audience and permissions (`id-token: write`). Avoid broad wildcard trust across all repositories. Check whether the workflow is using the expected AWS account and role ARN.

### 7.2 Build fails or suddenly becomes slow

Inspect runner availability, disk, memory, Docker/BuildKit cache hit rate, dependency registry latency and base image changes. Compare the same commit on a known-good runner. Do not solve a cache problem by embedding credentials in Docker build arguments; use approved BuildKit secret mounts.

### 7.3 Image digest exists but deploy cannot pull

Check ECR repository and region, digest, manifest list architecture, replication status, lifecycle policy and pull identity. Confirm Graviton nodes can pull the ARM64 image (or a multi-architecture manifest). Promote the same immutable digest between environments; do not rebuild a different artifact for production.

### 7.4 SBOM/signature or provenance verification fails

Identify whether the failure is missing SBOM, missing/invalid signature, untrusted signer identity, expired/rotated trust material, wrong repository/workflow identity or digest mismatch. Verify the artifact in the approved pipeline. Never bypass signature enforcement to meet a release deadline; repair the trusted build path or roll back to a previously verified digest.

### 7.5 Argo CD `OutOfSync` forever

```bash
argocd app get <application>
argocd app diff <application>
argocd app history <application>
```

Find the exact field difference. Common causes include HPA-owned replicas, mutating webhooks, defaulted API fields, controller-managed status and manifest drift. Use a narrowly scoped `ignoreDifferences` only when ownership is understood and documented. Do not ignore entire resources or entire applications.

### 7.6 Argo CD sync fails

Read the resource-level error. Common causes: CRD not installed before custom resource, admission webhook denial, schema/API version mismatch, missing secret/config, invalid Helm values or sync-wave dependency. Validate manifests with the pinned schema/tooling and ensure CRDs precede dependent custom resources. Do not repeatedly force sync without reading the failure.

### 7.7 Git merged but no deployment appears

Check ApplicationSet generation, cluster labels, Git path, target revision, repository credentials, webhook delivery and repo-server cache. Confirm the commit was merged to the branch/tag Argo CD watches. A successful GitHub merge does not guarantee an Argo CD Application was generated.

### 7.8 Argo CD repo-server `ComparisonError`

Inspect repo-server logs, memory/CPU, Helm rendering duration, chart size, plugin health and repository fetch errors. Scale within capacity if resource exhaustion is confirmed; split very large charts or reduce expensive template operations. Keep plugin and repo-server versions compatible.

### 7.9 Rollout stuck or analysis is inconclusive

```bash
kubectl argo rollouts get rollout <rollout-name> -n <namespace>
kubectl describe rollout <rollout-name> -n <namespace>
```

Inspect analysis template, Prometheus query, label filters, sample window, request volume and metric availability. “No data” is not equivalent to healthy. Set minimum traffic/sample requirements, use stable metric labels and define a safe abort/rollback path. If customer impact is rising, abort/rollback according to the runbook rather than waiting indefinitely.

### 7.10 Kyverno blocks a deployment

```bash
kubectl get policyreport -A
kubectl get clusterpolicy
kubectl describe clusterpolicy <policy-name>
```

Read the policy result and identify the exact failed rule. Correct the manifest, image provenance, security context or exception process. If a new policy causes broad unintended denials, follow the security-approved policy rollback/change procedure; do not independently switch all policies to Audit.

---

## 8. Data platform troubleshooting

### 8.1 Aurora PostgreSQL: connection exhaustion

**Causes:** per-pod pool size multiplied by replica count exceeds database capacity; leaked connections; long transactions; retry storm; connection proxy misconfiguration.

Estimate worst-case app connections:

`maximum application connections ≈ replicas × pool maximum per replica`

Add migration, admin, monitoring and other clients to the estimate. Compare with `DatabaseConnections`, RDS Proxy metrics and application pool wait metrics. Reduce pool sizes safely, fix leaks and use RDS Proxy where designed. Do not increase database max connections blindly; memory and backend process costs matter.

### 8.2 Aurora CPU high / API slow

Use Performance Insights/Database Insights and top SQL by load; correlate with deploy annotations, query plans, lock waits, buffer/cache behaviour and replica lag. Roll back a query regression if customer impact is active. Add indexes only after plan review and using an online/concurrent approach supported by the engine/version. A long-running query may be cancelled only with database owner approval and impact assessment.

### 8.3 Writer failover completed but applications do not recover

Check DNS caching, connection pool stale sockets, JDBC/driver retry behaviour, RDS Proxy target health and application reconnect logic. Ensure retry backoff/jitter prevents a connection storm. Verify application recovers without manual pod deletion. Test this behaviour in a controlled failover exercise.

### 8.4 Replica lag or lock contention

Inspect replica lag, heavy read queries, long transactions, vacuum/maintenance and replication metrics. For locks, query `pg_stat_activity` and identify blocker/waiter relationships. Terminate sessions only after identifying owner, transaction purpose and business impact. Break large schema migrations into smaller compatible steps.

### 8.5 DynamoDB throttling

Inspect `ThrottledRequests`, consumed capacity, key distribution, hot partitions, GSI capacity and retry behaviour. A hot partition key may throttle even when table-wide capacity appears available. Redesign key distribution or capacity mode based on access patterns; use exponential backoff with jitter. Do not treat a capacity increase as a permanent fix for a skewed partition key.

### 8.6 Valkey evictions or latency

Inspect per-shard memory, CPU, evictions, key sizes, hot keys, slow log and client connection counts. Confirm TTL policy and cache hit ratio. Break up oversized values, fix unbounded keys and scale shards when justified. Cache flushes can create a thundering herd against Aurora; never flush production cache without a coordinated recovery plan.

### 8.7 MSK consumer lag

Check consumer group lag by topic/partition, consumer health, rebalance frequency, processing duration, poison messages, downstream database latency and partition skew. Scale consumers only if partitions and downstream dependencies can support it. Use a DLQ/quarantine flow for poison messages where designed. Tune `max.poll.interval.ms` and poll/batch settings only after measuring processing time. Preserve ordering and idempotency requirements.

### 8.8 OpenSearch cluster red / unassigned shards

Inspect cluster health, shard allocation explanation, disk watermarks, node availability, JVM pressure and index/replica settings. Free capacity safely or add capacity; avoid deleting indices before retention and recovery approval. A single-node or AZ failure may make replicas unassignable if topology/replica count is incorrect.

### 8.9 S3 access denied or missing object

Check caller identity, bucket policy, access point policy, KMS key policy/grant, object ownership, VPC endpoint policy, SCP and CloudTrail. Distinguish `NoSuchKey` from `AccessDenied`; a deliberately obscured 404 may still mask access denial. For replicated objects, inspect replication status and destination KMS permissions. Do not weaken bucket public-access controls to troubleshoot access.

---

## 9. Observability and alerting failures

### 9.1 Metrics missing from AMP/Prometheus

Check target discovery, ServiceMonitor/PodMonitor labels, scrape endpoint/port/path, network policy, TLS/auth, scrape errors and relabel rules. Determine whether the metric is absent at source or lost during remote write. Check ingestion throttling and cardinality. Avoid adding unbounded labels such as user IDs, order IDs or raw URLs.

### 9.2 Grafana dashboard empty

Verify data source health, time range, region/account, dashboard variables, label filters and query syntax. Check whether the underlying metric/log exists in AMP, CloudWatch or OpenSearch. A dashboard can be broken while the service is healthy; verify with independent synthetic checks.

### 9.3 Logs missing or delayed

Check ADOT/Fluent Bit collector health, node disk pressure, buffer saturation, IAM permissions, CloudWatch/OpenSearch destination, endpoint connectivity and ingestion throttling. Check timestamps/time zones and parsing pipelines. Do not assume absence of logs means absence of events.

### 9.4 Traces incomplete

Check SDK instrumentation, context propagation across HTTP/Kafka boundaries, sampling configuration, collector export errors and Tempo ingestion. Confirm trace IDs are propagated and that service names/resource attributes are consistent. Do not increase sampling globally without estimating telemetry cost and backend capacity.

### 9.5 Alert storm or noisy alert

Group alerts by service/cluster/region, inspect common cause and alert dependencies, then identify whether thresholds, missing data, label cardinality or duplicate rules are responsible. Preserve paging for real Tier 0 symptoms. Tune alert conditions with SRE and service owners; every alert should have an owner, severity, dashboard and runbook.

### 9.6 SLO burn-rate alert but no obvious outage

Check traffic volume, request classification, SLI numerator/denominator, synthetic traffic, excluded status codes and recent instrumentation changes. Validate that the burn is real and not a telemetry defect. Do not silence the alert until the underlying SLI calculation is understood.

---

## 10. Performance and capacity diagnosis

| Symptom | Likely areas | First checks |
|---|---|---|
| p99 high, p50 normal | Slow dependency, GC pauses, hot shard, uneven pod load | Distributed trace slow span; per-pod latency; dependency metrics |
| CPU throttling despite modest average CPU | CPU limits/CFS quota, bursty single-thread workload | Container throttling metrics; requests/limits; node pressure |
| Latency spikes after scale-up | Cold JVM, cache miss storm, slow readiness, connection ramp-up | Startup/GC, cache hit ratio, HPA events, warm-up duration |
| Errors appear after 10+ minutes | Connection/thread/file descriptor exhaustion, memory leak | Soak-test graphs; open connections; heap; FD/thread counts |
| Retries multiply load | Missing retry budget, no jitter, no circuit breaker | Retry rate by dependency; timeout hierarchy; queue depth |
| One AZ degraded | AZ capacity, subnet IP, NAT/endpoint, node or target health | Split every key metric by AZ; compare healthy AZ |

### 10.1 Retry and timeout discipline

Retries must be bounded, use exponential backoff with jitter and respect an end-to-end deadline. A downstream timeout should be shorter than the upstream request budget, leaving time for controlled fallback/response. Avoid retries at every layer: three retries in multiple layers can multiply load dramatically. Use circuit breakers and bulkheads for dependencies whose failure must not consume all application threads.

### 10.2 Peak event readiness

Before Black Friday or another peak event, validate quotas, AZ capacity, Karpenter instance diversity, database connection budgets, MSK partitions/consumer throughput, OpenSearch capacity, NAT/endpoint throughput, WAF rate limits, observability ingestion and cost anomaly alerts. Pre-scale based on tested forecasts; do not rely on autoscaling to solve an untested cold-start event.

---

## 11. Security, identity and payments isolation incidents

### 11.1 Unexpected `AccessDenied`

Capture the exact API action, resource ARN, principal ARN, region and timestamp. Inspect CloudTrail, IAM policy simulator where appropriate, role trust, permission boundary, session policy, resource policy, KMS policy and SCP. An explicit deny takes precedence over an allow. Do not attach `AdministratorAccess` as a diagnostic shortcut.

### 11.2 Suspicious activity or possible credential compromise

Escalate to Security on-call immediately. Follow the incident response plan: preserve logs, identify principal/session, contain with approved credential/session revocation and access controls, assess affected accounts/resources and customer/data impact. Do not delete evidence or rotate keys in an uncoordinated way that breaks recovery. Treat suspected payment-data exposure as a security incident with the client/security owner accountable for risk decisions.

### 11.3 Payments cluster policy rejection

Check the dedicated payments cluster/account, Kyverno reports, image signature, namespace controls, network policy, Pod Identity and approved deployment workflow. Keep payment isolation intact. Do not route workloads into a general cluster or relax segmentation to restore availability; use the approved payment recovery and failover design.

### 11.4 KMS decrypt failure

Check key state, region, key policy, grants, caller principal, encryption context, service-linked role and whether ciphertext was encrypted under a different key/region. Confirm replica key availability for DR. Do not disable encryption or copy plaintext secrets to work around a KMS issue.

---

## 12. Incident scenarios and response playbooks

These are scenario guides, not permission to perform unapproved production changes. Phase 14 runbooks and the incident commander govern execution.

### Scenario A – Checkout 5xx rises after a release

1. Declare SEV1 if customer impact meets the Phase 14 definition.
2. Compare error rate and latency by version/AZ; inspect rollout analysis and deploy annotation.
3. Check whether payments provider, authentication and order services are healthy.
4. If the new version is implicated, abort/roll back to the last verified image digest using the approved Argo Rollouts procedure.
5. Verify error rate, checkout success, payment authorisation and queue lag recover.
6. Preserve traces, release SHA, rollout history and customer impact window.

### Scenario B – Payment API unavailable but other services healthy

1. Activate payment incident roles and Security if there is any suspicious activity.
2. Confirm whether failure is inside `prod-payments`, external provider, DNS, network path or credential dependency.
3. Compare provider status, ALB target health, service SLO and payment-specific dependency telemetry.
4. Use only the approved payment provider fallback/retry policy; avoid duplicate charge risk.
5. Reconcile idempotency keys and payment outcomes before replaying any messages.
6. Do not fail over payment data or change isolation boundaries without explicit approval.

### Scenario C – EKS nodes fail to scale during a traffic surge

1. Identify Pending pods, AZ distribution and affected NodePool.
2. Check Karpenter logs/events, NodePool limits, EC2 quota, instance availability and subnet IPs.
3. Check whether workload affinity/tolerations or ARM64 constraints exclude available capacity.
4. Protect Tier 0 capacity; apply approved NodePool/limit changes only after capacity review.
5. Verify node registration, CNI IP assignment, pod readiness and end-to-end latency.

### Scenario D – Aurora writer failover causes API timeouts

1. Check RDS events and writer endpoint state.
2. Inspect connection pool errors, RDS Proxy health, DNS TTL and application reconnect behaviour.
3. Ensure retry/backoff does not create a connection storm.
4. Validate writes are succeeding and no ambiguous transaction is duplicated.
5. Reconcile application and database metrics before closing incident.

### Scenario E – Argo CD production hub unavailable

1. Determine whether applications continue running; a control-plane GitOps outage does not automatically mean workload outage.
2. Freeze non-emergency production changes; avoid manual edits that create drift.
3. Check hub cluster health, repo-server, Redis/cache, repo credentials, network and AWS dependencies.
4. Follow the documented Argo CD hub restore/rebuild procedure; verify Git is the source of truth.
5. Reconcile applications in controlled batches and confirm no unexpected destructive sync.

### Scenario F – Suspected regional outage in `us-east-1`

1. Check AWS Health, synthetic checks and region/AZ-split telemetry.
2. IC confirms impact and invokes the Phase 12 regional recovery decision process.
3. Confirm `us-west-2` data replication/lag and readiness for each stateful dependency.
4. Obtain required human authorisation before regional failover; verify DNS, secrets/KMS, ECR, identity, quotas and ingress dependencies.
5. Follow service-specific order and RTO/RPO. Do not assume every datastore is globally consistent or safe for concurrent writes.
6. Validate customer journeys and write ownership; record recovery point and any data reconciliation required.

### Scenario G – Terraform pipeline proposes deleting a production database

1. Stop the apply and mark the change blocked.
2. Verify account/region/state key/module ref and compare with previous plan.
3. Identify forced replacement attribute and source commit.
4. Engage database/platform owners; evaluate migration/blue-green path and backups.
5. Re-run plan after correction and obtain required approvals.
6. Treat this as a near miss and add a policy/test if the plan was not caught earlier.

### Scenario H – WAF false positive blocks a legitimate customer cohort

1. Determine affected URI, geography/client cohort and exact rule ID from sampled/full logs.
2. Compare WAF block rate with application and synthetic traffic.
3. Security approves a narrow Count-mode test or scoped exception.
4. Validate legitimate requests and security test cases.
5. Return rule to intended enforcement posture and record expiry/owner for exception.

---

## 13. Runbook structure and evidence standards

Every alert and service catalogue entry should link to an owned runbook. Recommended structure:

```text
runbooks/
├── platform/
│   ├── eks-pending-pods.md
│   ├── karpenter-capacity.md
│   ├── argocd-hub-recovery.md
│   └── terraform-state-lock.md
├── network/
│   ├── cloudfront-502-504.md
│   ├── waf-false-positive.md
│   └── vpc-endpoint-access-denied.md
├── data/
│   ├── aurora-connection-exhaustion.md
│   ├── dynamodb-throttling.md
│   ├── msk-consumer-lag.md
│   └── opensearch-red-cluster.md
└── services/
    └── <service-name>/<alert-name>.md
```

Each runbook must include:

- Alert name, severity, owner, service tier and escalation target.
- Customer symptoms and impact boundaries.
- Preconditions, access role and required approvals.
- Safe read-only checks with expected outputs.
- Decision tree and mitigation steps.
- Explicitly prohibited/destructive actions.
- Rollback/recovery and validation steps.
- Dashboard, log, trace, AWS Health and change-history links.
- Evidence to capture and post-incident follow-up.
- Last tested date, test environment, reviewer and version.

### 13.1 Incident evidence bundle

Capture only approved, redacted evidence:

- UTC timeline and incident channel link.
- Service, cluster, account, region, AZ and release digest.
- Grafana dashboard snapshots/links and SLO/error-budget state.
- Relevant trace IDs, log query links and CloudWatch alarms.
- Argo CD/Rollouts history, Git commit and CI run IDs.
- Terraform plan/apply artifact and CloudTrail event IDs.
- AWS Health events, RDS/MSK/OpenSearch events and dependency status.
- Mitigation decision, approver, execution time and verification evidence.

Do not store credentials, payment payloads or unnecessary personal data in the bundle.

---

## 14. Troubleshooting decision matrix

| First symptom | Start here | Escalate to |
|---|---|---|
| Pods Pending / nodes absent | Scheduler events, Karpenter, quotas, subnet IPs | Kubernetes platform / network |
| Pods crash / restart | Previous container logs, config, secrets sync, identity | Service squad / platform |
| Users receive 502/504 | CloudFront, WAF, ALB target health, app latency | Edge/network / service squad |
| `AccessDenied` | Principal, CloudTrail, SCP, IAM/resource/KMS policy | Security / cloud foundation |
| Terraform lock/replace | Active workflow, backend, plan diff, state owner | IaC L3 / platform lead |
| Argo CD not deploying | AppSet, repo path/revision, repo-server, sync error | CI/CD and GitOps |
| Canary stuck | Rollout state, analysis query, sample volume | Squad SRE / delivery |
| Aurora connection timeout | Connection pools, DB connections, RDS Proxy | Data platform / service squad |
| DynamoDB throttling | Hot keys, consumed capacity, GSI | Data platform / application owner |
| MSK lag | Consumer health, partition skew, downstream dependency | Data platform / squad |
| OpenSearch red | Shard allocation, disk watermark, node health | Data platform |
| Metrics/logs absent | Collector, scrape/export, IAM, endpoint and ingestion | Observability/SRE |
| Tier 0 SLO burn | Customer journey, dependency graph, recent change | Incident commander immediately |
| Suspected breach/payment data exposure | Security incident plan, preserve evidence, contain | Security on-call / client security owner |

---

## 15. AWS Console navigation quick reference

Console labels can change. Use the AWS account/region selector carefully and confirm the production account before investigating.

| Service | Console navigation | Troubleshooting focus |
|---|---|---|
| EKS | Amazon EKS → Clusters → target cluster | Cluster health, Kubernetes version, add-ons, compute, access |
| EC2/VPC | VPC → Subnets / Route tables / Endpoints / Flow Logs | IP capacity, routes, endpoint path, rejected flows |
| ELB | EC2 → Load Balancing → Target Groups | Target health, reason codes, health checks, listeners |
| CloudFront/WAF | CloudFront → Distributions; WAF & Shield → Web ACLs | Origin errors, rule matches, sampled requests |
| IAM/CloudTrail | IAM → Roles; CloudTrail → Event history | Caller, trust, denied action, policy evaluation evidence |
| Terraform state | S3 → state bucket → object versions (read-only unless approved) | Backend object version, encryption, version history |
| Aurora | RDS → Databases → cluster/instances; Performance Insights/Database Insights | Events, writer/reader, connections, query load, failover |
| DynamoDB | DynamoDB → Tables → Metrics / Monitoring | Throttles, capacity, hot partition indicators |
| MSK | MSK → Clusters → Monitoring | Broker health, throughput, consumer lag (where exported) |
| OpenSearch | OpenSearch Service → Domains → cluster health | Shards, storage, JVM, node status |
| CloudWatch | CloudWatch → Alarms / Logs / Metrics | Alarm history, log insights, service metrics |
| AWS Health | AWS Health Dashboard | Regional/service events and account-specific impact |

Use read-only access for investigation. Production modifications still require Phase 14 change approval and the relevant service runbook.

---

## 16. Prevention and recurring health checks

### Daily / per shift

- Review Tier 0 SLOs, active burn-rate alerts and unresolved SEV2/SEV3 incidents.
- Review node readiness, Pending pods, restart spikes and Karpenter disruption events.
- Review Argo CD application health, stuck Rollouts and failed CI workflows.
- Review database connections/lag, MSK consumer lag, OpenSearch health and cache evictions.

### Weekly

- Review page volume, false positives, out-of-hours pages and alert ownership.
- Review failed deployments, rollback frequency and recurring dependency failures.
- Review cost anomalies, NAT traffic and observability ingestion/cardinality.
- Review open postmortem actions and runbook gaps.

### Monthly

- Test restore procedures and inspect backup/replication evidence.
- Review production access and privileged roles.
- Review certificates, secrets rotation status, vulnerability findings and patch posture.
- Test key runbooks in staging and refresh screenshots/commands after platform upgrades.

### Quarterly / scheduled

- AZ failure drill, Aurora failover test, peak load test and regional DR game day per Phase 12/14 schedule.
- Rehearse Argo CD hub recovery and CI runner recovery.
- Test payment isolation and security incident response.
- Review EKS upgrade compatibility and node/AMI lifecycle.

---

## 17. Common troubleshooting mistakes

1. **Changing several things at once:** destroys evidence and makes causality unclear.
2. **Restarting everything:** may erase useful state, increase load or trigger a thundering herd.
3. **Treating missing telemetry as healthy:** collector failures can hide real incidents.
4. **Blindly increasing capacity:** can worsen database saturation, cost or downstream throttling.
5. **Using `force-unlock` casually:** risks concurrent Terraform writers and state corruption.
6. **Applying a destructive Terraform plan to clear drift:** may delete stateful infrastructure.
7. **Disabling WAF/Kyverno/NetworkPolicy:** expands attack surface and bypasses compliance boundaries.
8. **Rebuilding an image during rollback:** breaks artifact immutability; roll back to the known-good digest.
9. **Assuming a healthy pod means healthy customer traffic:** ingress, DNS, policy, target health and dependencies may still fail.
10. **Failing over all databases together:** replication modes and consistency guarantees differ by datastore.
11. **Retrying without a budget:** multiplies load during dependency failure.
12. **Closing incidents when dashboards turn green:** verify customer journeys, backlog drain, data integrity and error-budget recovery.

---

## 18. Practical exercises (staging only)

Use isolated staging accounts/clusters, synthetic data and approved fault-injection procedures. Never deliberately break production.

| Exercise | Injected fault | Expected diagnostic path | Pass condition |
|---|---|---|---|
| 1. Pending pod | Increase request beyond available test capacity | Scheduler events → NodePool → Karpenter → quota | Identify root cause and restore scheduling within exercise target |
| 2. Missing secret | Reference a non-existent staging secret | Pod events → ExternalSecret condition → IAM/KMS | Detect without exposing secret contents |
| 3. ECR pull failure | Use a test digest without pull permission | Pod event → ECR identity/permissions | Restore approved pull path; no broad IAM grant |
| 4. NetworkPolicy deny | Block a test namespace flow | Endpoint check → policy → flow evidence | Restore least-privilege connectivity |
| 5. Argo Rollout abort | Publish a deliberately unhealthy test version | Rollout analysis → abort/rollback | Stable digest restored and SLO verified |
| 6. Terraform lock | Hold a test state lock in a controlled run | Actions status → lock metadata | Resolve only after proving no active writer |
| 7. Aurora connection pressure | Lower staging pool/connection budget | DB connections → pool wait → pod count | Mitigate without indiscriminate DB scaling |
| 8. Kafka poison message | Publish malformed synthetic event | Consumer lag → error log → DLQ | Quarantine and continue safely |
| 9. WAF false positive | Use an approved test request matching a test rule | WAF sample/log → rule ID | Narrow exception validated by security |
| 10. Telemetry loss | Stop a staging collector | Collector health → export errors → backend gap | Alert detects telemetry pipeline failure |

Every exercise needs a facilitator, a rollback plan, expected evidence and a short blameless review.

---

## 19. Acceptance criteria and completion checklist

Phase 16 documentation is complete when:

- [x] Universal first-five-minute triage and incident severity integration are documented.
- [x] EKS/Kubernetes scheduling, pod, node, identity, DNS, CNI and rollout failures are covered.
- [x] AWS networking, CloudFront, WAF, ALB, VPC endpoints, routing, quotas and certificates are covered.
- [x] Terraform state, drift, permissions, dependency, plan and recovery failures are covered.
- [x] GitHub Actions, OIDC, ECR, SBOM/signing, Argo CD, Rollouts and Kyverno failures are covered.
- [x] Aurora, DynamoDB, Valkey, MSK, OpenSearch and S3 troubleshooting is covered.
- [x] Metrics, logs, traces, alerting and SLO failure modes are covered.
- [x] Incident scenarios, runbook standards, evidence bundle and Console navigation are included.
- [x] Safe staging exercises, common mistakes and preventive checks are included.
- [ ] Every production service has a tested, owner-approved runbook linked from its alert and catalogue entry.
- [ ] Exercises have been executed in staging and evidence retained.
- [ ] Production responders have completed access, tabletop and supervised operational training.
- [ ] Commands and procedures have been validated against deployed AWS/provider/Kubernetes versions.

The final four items are **implementation/operational validation gates**, not claims satisfied by writing this chapter.

## 20. Knowledge-check questions

1. What is the difference between `Unauthorized` and `Forbidden` from `kubectl`?
2. Why should a Pending pod investigation inspect scheduler events before changing Karpenter limits?
3. What evidence distinguishes a network timeout from IAM `AccessDenied`?
4. Why is `terraform force-unlock` dangerous while an apply may still be running?
5. What does an Argo Rollouts analysis result of “no data” mean, and why is it not healthy?
6. How can connection pool size multiplied by replica count exhaust Aurora connections?
7. Why can a DynamoDB table throttle even if aggregate capacity looks available?
8. Why should a WAF exception be narrow and time-bounded?
9. Why can a missing metrics stream make an SLO alert misleading without proving the service is healthy?
10. What must be checked before regional failover in the Meridian warm-standby design?
11. Why should a production rollback use the previously verified immutable image digest?
12. What evidence must be preserved for a suspected payment/security incident?

## 21. Relationship to the remaining project phase

Phase 16 supplies the diagnostic knowledge base. **Phase 17 – Complete End-to-End Project Walkthrough** remains the final phase and will connect the whole Meridian lifecycle: developer commit, CI, image/SBOM/signing, ECR, Terraform-managed AWS infrastructure, EKS, Helm, Argo CD/Rollouts, production traffic, data dependencies, observability, incident response, rollback and DR.

There are exactly 18 phases, numbered 0–17. No Phase 18 exists.

---

## 22. Source alignment and assumptions

This chapter follows the Meridian Production AWS Platform Blueprint's troubleshooting section (section 16, pages 92–97), operating model (section 14, pages 84–87), and the previously documented architecture across Phases 0–15. Commands are representative diagnostic examples and must be checked against the deployed versions, IAM model, cluster names, namespaces and approved runbooks. Some CRDs, CLI subcommands and Console labels vary by release.

Architecture and operational assumptions that still require real-world validation include the exact EKS/Karpenter versions, cluster/account identifiers, network CIDRs, IAM/SCP policies, service-specific SLOs, database sizing and topology, MSK partitioning/retention, OpenSearch shard strategy, WAF rule set, observability retention/cardinality, recovery objectives and payments compliance scope. No live AWS environment was accessed, no production command was run, and no failure exercise or incident simulation was executed while creating this documentation.
