# Phase 11 – Observability

**Project:** Meridian Commerce Platform  
**Phase:** 11 of 18  
**Status:** Documentation chapter  
**Primary reference:** *Meridian: Production AWS Platform Blueprint*, Section 11, PDF pages 67–72  
**Predecessors:** Phases 5–10 (EKS, data, containers, CI, application deployment, CD/GitOps)

> **Scope and evidence note:** This chapter documents a production-oriented design for Meridian. Configuration and commands are implementation examples, not evidence that AWS resources, collectors, dashboards, alerts or SLOs have been deployed or tested. Blueprint cost, volume, scale and retention figures are planning assumptions until measured and approved.

## 1. Purpose and operating model

Observability answers: **Are customers being hurt right now, and where is the cause?** The design begins with customer-visible service-level objectives (SLOs), detects symptoms through alerts, and then uses metrics, logs and traces to diagnose the cause. Telemetry has material cost and must be governed as a platform capability.

The three signals answer different questions:

- **Metrics:** What is happening, how often, and how is it changing? Metrics are aggregated numeric time series suited to alerting and trends.
- **Logs:** What happened in an individual event? Logs provide detailed, timestamped records and contextual fields.
- **Traces:** Where did time go across a request's path through services and dependencies? Traces connect spans using trace context.

They become much more useful when correlated. A dashboard latency spike should link to a representative trace; a trace span should link to logs sharing its `trace_id`; deployment events should appear as dashboard annotations.

### 1.1 Outcomes

1. Detect customer-impacting failures quickly, with actionable alerts and runbooks.
2. Provide a consistent service dashboard from the golden-path application template.
3. Correlate metrics, logs, traces, deployment events and customer journeys.
4. Measure availability and latency against service-tier SLOs and error budgets.
5. Control cardinality, ingestion, retention, sampling and query cost.
6. Prevent personal, payment-card and other sensitive data from entering telemetry.
7. Provide the evidence needed by Phase 10 Argo Rollouts to make safe promotion or abort decisions.

## 2. Meridian observability architecture

### 2.1 Blueprint stack selection

| Signal / capability | Meridian selection | Responsibility |
|---|---|---|
| Metrics | Amazon Managed Service for Prometheus (AMP) | Prometheus-compatible metrics, PromQL and alerting/rules without operating the primary Prometheus storage fleet |
| Dashboards | Amazon Managed Grafana | SSO-backed shared dashboards for metrics, logs and traces |
| AWS service logs | CloudWatch Logs | AWS control-plane/service telemetry and selected platform logs |
| Application log search | Amazon OpenSearch Service | Hot searchable application logs; blueprint target is 14 days |
| Cold log archive | Amazon S3, Parquet | Long-term lower-cost retention; blueprint target is one year |
| Telemetry instrumentation and collection | OpenTelemetry SDKs and Collector / AWS Distro for OpenTelemetry (ADOT) | Vendor-neutral instrumentation, enrichment, processing, routing and export |
| Trace backend | Grafana Tempo on S3 | Trace storage with tail sampling; AWS X-Ray is an alternative if a fully managed trace backend is preferred |
| Alerting | Grafana alerting and Alertmanager rules | Route actionable pages and tickets to PagerDuty and Slack |
| Synthetics | CloudWatch Synthetics | External checkout journeys from three Regions |
| Real-user monitoring | CloudWatch RUM (or approved vendor) | Browser performance and JavaScript errors |

The blueprint estimates approximately USD 46,000 per month for its managed AWS/open-source observability stack and contrasts this with a higher commercial-platform estimate. These are **illustrative planning estimates**, not quotes or current pricing. Validate using current pricing, measured telemetry volume, retention, workspace users, OpenSearch sizing, data transfer and support requirements. The blueprint suggests observability should generally remain around 8–12% of infrastructure spend; treat this as a budgeting heuristic, not a service guarantee.

AWS currently documents AMP as a managed Prometheus-compatible service. Its default retention is 150 days and can be configured up to 1,095 days; do not assume a universal fixed retention limit without checking the workspace configuration and Region. [AWS AMP overview](https://docs.aws.amazon.com/prometheus/latest/userguide/what-is-Amazon-Managed-Service-Prometheus.html). Amazon Managed Grafana supports AWS and third-party data sources including AMP, CloudWatch, OpenSearch, X-Ray and Tempo (plugin availability can vary by workspace version). [Grafana user guide](https://docs.aws.amazon.com/grafana/latest/userguide/).

### 2.2 Logical telemetry flow

```text
                    MERIDIAN EKS CLUSTERS (us-east-1 / us-west-2)
+-----------------------------------------------------------------------+
| Applications                                                         |
|  OTel SDKs / Prometheus endpoints / structured stdout JSON            |
|      | metrics, traces, logs                                            |
|      v                                                                 |
|  OTel Collector DaemonSet (per node)                                   |
|  - receive / scrape, batch, memory limit, enrich K8s attributes        |
|  - drop health-check/debug noise, redact sensitive fields             |
|      |                                                                 |
|      +-------------------------> OTel gateway Deployment (3+ replicas) |
|                                  - tail sampling                       |
|                                  - routing / retries / queueing        |
+----------------------------------|------------------------------------+
                                   |
             +---------------------+----------------------+----------------+
             |                     |                      |                |
             v                     v                      v                v
        Metrics                 Traces                App logs          AWS logs
        remote write            OTLP                  Fluent Bit        CloudWatch
             |                     |                      |                |
             v                     v                      v                |
            AMP                 Tempo on S3           OpenSearch <---------+
                                                       hot 14d
                                                          |
                                                          v
                                                    Firehose -> S3
                                                    Parquet / 1 year

     Amazon Managed Grafana: dashboards, Explore, correlations, alerting
     Alertmanager / Grafana alerting -> PagerDuty and Slack
     CloudWatch Synthetics (3 Regions) + RUM -> customer journey signals
```

**Important:** the diagram is a logical data flow, not a claim that all telemetry uses one collector or one transport. The blueprint explicitly places Fluent Bit in the application log path and OTel Collector in the metrics/traces pipeline. AWS's current EKS guidance also recommends considering the CloudWatch Observability EKS add-on for Container Insights and Application Signals; ADOT remains an option for custom OTLP pipelines. Choose one ownership model per signal to avoid duplicate ingestion and double billing. [ADOT EKS add-on guidance](https://aws-otel.github.io/docs/getting-started/adot-eks-add-on/).

### 2.3 Regional and account boundaries

- Primary workload Region: `us-east-1`.
- DR workload Region: `us-west-2`.
- EKS remains multi-AZ in each production Region as established in Phase 5.
- Central observability accounts/workspaces and cross-account access must follow the AWS Organizations and account boundaries from Phases 1–3.
- Payments telemetry must remain inside the approved payments security boundary unless an explicit data-flow review authorises a specific redacted signal to leave it. Never export cardholder data, secrets, tokens or raw personal identifiers.
- Keep data-source access read-only for dashboard users wherever possible. Collector write permissions must be narrowly scoped to the intended workspace, log group, stream or bucket prefix.

The blueprint establishes the services and logical flow but does not fully enumerate account IDs, workspace topology, cross-Region query model, encryption-key ownership or exact payments telemetry exceptions. These require architecture decisions before Terraform implementation.

## 3. Metrics engineering

### 3.1 Prometheus model

Prometheus represents a metric as a named time series with labels and timestamped samples. A label set identifies a unique series. Adding a label with many possible values can multiply series count dramatically.

Use counters for monotonically increasing events, gauges for values that rise and fall, histograms for distributions such as request duration, and summaries only when their aggregation limitations are understood. For cross-pod latency percentiles, prefer histograms: aggregate bucket counts across instances before calculating quantiles. Do not average per-pod p99 values.

### 3.2 RED for services and USE for infrastructure

Every service emits the same baseline metrics through the golden path.

**RED per endpoint:**
- **Rate:** requests per second.
- **Errors:** failed requests and error ratio, with a consistent definition of customer-visible failure.
- **Duration:** request latency histogram with p50/p95/p99 views.

**USE for infrastructure:**
- **Utilisation:** CPU, memory, network, storage and connection-pool usage.
- **Saturation:** throttling, queue depth, pending work, pool wait time and exhausted capacity.
- **Errors:** node, network, storage and dependency errors.

**Business metrics:** orders per minute, checkout conversion, payment authorisation success (excluding legitimate card declines), cart abandonment and order-confirmation delay. Business metrics catch silent failures that infrastructure health cannot reveal.

**Dependency metrics:** Kafka consumer lag, database connections, Aurora replica lag, cache hit ratio, OpenSearch indexing/search latency and external provider latency/error rates.

### 3.3 Naming and labels

Adopt stable names such as:

```text
http_requests_total
http_request_duration_seconds_bucket
http_request_duration_seconds_count
http_request_duration_seconds_sum
process_cpu_seconds_total
kafka_consumer_group_lag
```

Required bounded dimensions should include `service`, `environment`, `cluster`, `namespace`, `region`, `method`, `route` (normalised template, not raw path), `status_code` and `team` where useful. Define a schema and enforce it in libraries, charts and CI.

Never use these as metric labels:

- `user_id`, `customer_id`, `order_id`, email or phone number.
- Full URL, query string, session ID, request ID or trace ID.
- Raw exception text, SQL text, payment token or card data.
- Unbounded tenant or arbitrary client-provided values.

The blueprint sets an approximate target cap of 50,000 series per service and estimates about 12 million active fleet series and 400,000 samples/second at a 30-second scrape interval. These are scale assumptions to load-test and budget, not guaranteed AMP limits. Set per-workspace ingestion limits and alerting based on measured cardinality. Use longer scrape intervals for low-value targets where appropriate; preserve adequate resolution for customer-critical signals.

### 3.4 Histogram and percentile example

Assuming a classic histogram named `http_request_duration_seconds_bucket` with `le` bucket labels:

```promql
histogram_quantile(
  0.99,
  sum by (le, service) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

This computes a fleet-level p99 by aggregating bucket rates before calculating the quantile. Ensure all service instances expose compatible buckets and units.

### 3.5 Recording rules

Precompute expensive expressions for dashboards and alerting. Keep recording rule names in the `level:metric:operations` style and preserve the underlying metric name where possible. Validate rule files with `promtool check rules`. See [Prometheus recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/).

```yaml
# Illustrative rule file; adapt metric names and labels to the service library.
groups:
  - name: checkout-recording-rules
    interval: 30s
    rules:
      - record: service:requests:rate5m
        expr: sum by (service) (rate(http_requests_total[5m]))
      - record: service:errors:rate5m
        expr: sum by (service) (rate(http_requests_total{code=~"5.."}[5m]))
      - record: service:error_ratio:rate5m
        expr: |
          sum by (service) (rate(http_requests_total{code=~"5.."}[5m]))
          /
          sum by (service) (rate(http_requests_total[5m]))
```

Handle an absent or zero denominator explicitly in dashboards and alerts. Do not interpret missing telemetry as 100% healthy.

## 4. Logs

### 4.1 Structured JSON contract

All application logs use structured JSON, not free-form strings. The blueprint requires at least `trace_id`, `service`, `env`, `level` and `request_id`; add timestamp, version, region, cluster, namespace, logger and a stable event name where appropriate.

```json
{
  "timestamp": "2026-12-18T10:15:30.123Z",
  "level": "ERROR",
  "event": "checkout_dependency_timeout",
  "service": "checkout",
  "env": "prod",
  "region": "us-east-1",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "request_id": "opaque-correlation-id",
  "error_type": "dependency_timeout",
  "duration_ms": 1200
}
```

All values are illustrative. The request ID must be opaque and must not encode a customer identity. Do not put secrets, access tokens, credentials, card data, raw payment payloads, full addresses, email or phone values in logs.

### 4.2 Collection, redaction and routing

- Collect container stdout/stderr using the approved node-level log agent (Fluent Bit in the blueprint path).
- Parse JSON and normalise field names and timestamps.
- Drop routine health-check access logs and debug noise at the collector where safe.
- Apply redaction before export, not after data has already reached a backend.
- Attach Kubernetes metadata with bounded labels; avoid copying arbitrary annotations into indexed fields.
- Route searchable application logs to OpenSearch and archive eligible records through Firehose to S3 in Parquet format.
- Send AWS service/control-plane logs to CloudWatch Logs, with explicit log-group ownership and retention.

The blueprint estimates around 2 TB/day of application log volume before filtering and expects filtering to remove roughly one-third. Treat those as capacity assumptions; instrument bytes ingested by service and environment before sizing OpenSearch or estimating cost.

### 4.3 Retention and storage tiers

| Store | Blueprint target | Intended use |
|---|---:|---|
| OpenSearch hot | 14 days | Fast interactive application-log search |
| S3 cold archive | 1 year | Lower-cost audit/debug history; Parquet queryable with Athena |
| CloudWatch Logs | Per log-group policy | AWS service/platform logs; set explicit retention rather than indefinite defaults |

S3 lifecycle transition (for example to an appropriate Glacier storage class after 90 days) is a cost-control option, not a universal default. Confirm minimum storage duration, retrieval latency and retrieval charges against audit and incident-response needs before enabling transitions. Define lifecycle rules by data classification and prefix, and test retrieval before declaring the archive operational.

## 5. Distributed tracing

### 5.1 Instrumentation contract

Use OpenTelemetry APIs and SDKs in application code. Prefer automatic instrumentation for supported HTTP, database and messaging libraries, then add manual spans around business operations where framework instrumentation cannot express the customer journey.

Every inbound request should:
1. Extract W3C Trace Context from trusted upstream headers.
2. Create a server span with a stable service and operation name.
3. Propagate context through synchronous HTTP/gRPC calls and asynchronous message metadata.
4. Create producer and consumer spans for Kafka workflows, preserving trace context across the message boundary.
5. Record status and bounded attributes; never attach secrets, payment payloads, raw user identifiers or arbitrary request bodies.

Use semantic conventions supported by the deployed SDK versions. Pin and test SDK and Collector versions together. Treat semantic-convention migrations as deliberate changes because they can break dashboards and alert queries.

### 5.2 Span design and sampling

Use normalised route names such as POST /checkout or GET /orders/{orderId}, not raw URLs containing identifiers. Attributes should be bounded and operationally useful: service, environment, Region, deployment version, normalised route, response status and dependency type. Keep high-cardinality values out of indexed span attributes unless the backend cost and privacy model explicitly permits them.

Use head sampling for predictable baseline volume and tail sampling when decisions depend on the completed trace. A starting policy may retain all error traces, slow traces above an approved threshold, a small baseline percentage of successful traces, and selected synthetic and canary journeys. These are policy examples, not fixed percentages; derive values from traffic, backend capacity and cost.

Ensure all spans for a trace reach the same tail-sampling decision point. Do not independently tail-sample each Collector replica. Load-test the decision window, memory use and peak spans per second.

### 5.3 Collector topology and failure behaviour

Use a node-level Collector DaemonSet for local collection and Kubernetes enrichment, and a gateway Deployment for central processing, tail sampling and export. Run gateways across at least three Availability Zones in production, with topology spread constraints, disruption budgets, resource requests/limits and autoscaling based on queue depth, CPU and memory.

Configure bounded sending queues, exponential backoff with jitter, memory limiters, batching and exporter timeouts. Telemetry export must not block customer request processing. Define what is dropped first during sustained overload (for example debug logs and low-priority successful traces) and expose Collector self-telemetry for dropped spans, queue saturation, export failures and refused data.

Do not assume an in-memory queue survives a gateway restart. If persistent buffering is required, document its storage, encryption, sizing, cleanup and recovery behaviour. Test exporter outage, gateway restart, node drain and sudden traffic spikes.

## 6. Service-level objectives and error budgets

SLOs describe customer outcomes, not infrastructure component uptime. Each service owner must define the eligible event population, measurement window, exclusions, data source and error-budget policy. The following are proposed starting points; they must be reconciled with Phase 0 service-tier targets and business requirements before approval.

| Service tier | Availability SLO (rolling 28 days) | Latency SLO | Initial owner |
|---|---:|---|---|
| Tier 0: checkout and payment authorisation | 99.95% successful eligible requests | 99% within the approved Phase 0 target | Commerce / Payments |
| Tier 1: orders, inventory, catalogue, identity | 99.9% successful eligible requests | 99% within the approved service-specific target | Owning product squad |
| Tier 2: wishlist and supporting experiences | 99.5% successful eligible requests | Set a customer-journey target with product owner | Owning product squad |

Phase 0 remains authoritative for latency targets until architecture owners resolve any inconsistencies. Do not copy illustrative values into production alert rules before approval.

For a 99.9% SLO over a 28-day window, the error budget is 0.1% of eligible events. Calculate burn rate as observed error ratio divided by allowed error ratio. Use multi-window, multi-burn-rate alerts to detect both rapid outages and sustained degradation. Test thresholds against historical traffic to avoid noisy paging.

Define an explicit error-budget policy: healthy budget permits normal release policy; rapid burn increases release scrutiny; exhausted budget pauses non-essential risky changes and prioritises reliability work; exceptions require an approver, reason, expiry and compensating controls. Measure customer-visible success at the edge rather than treating a dependency's availability as the application's SLO.

## 7. Alerting and incident integration

Every page must identify a customer-impacting symptom or a condition requiring immediate human intervention. Each alert definition must include a stable name, severity, service/environment/Region/owner labels, customer-impact description, dashboard and runbook links, threshold rationale, tested query and first response.

Route production pages to the on-call schedule defined in Phase 14. Route lower-severity notifications to the owning service channel or ticket queue. Provide a fallback for unowned alerts and failed notification delivery. Keep routing configuration in version control and test it with synthetic alerts.

Illustrative Alertmanager route structure (adapt to the deployed version and approved notification integrations):

~~~yaml
route:
  receiver: platform-notifications
  group_by: [alertname, service, environment]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers:
        - severity="page"
        - environment="prod"
      receiver: production-oncall
    - matchers:
        - severity="ticket"
      receiver: service-ticket-queue
receivers:
  - name: platform-notifications
  - name: production-oncall
  - name: service-ticket-queue
~~~

The example omits credentials and provider-specific receiver configuration. Store integration secrets in the approved secret manager; never commit webhook URLs or API tokens. Validate configuration with the exact deployed version.

Initial alert catalogue:

| Signal | Trigger intent | Severity | First response |
|---|---|---|---|
| Tier 0 fast error-budget burn | Rapid customer-visible failure increase | Page | Check checkout SLO and current release |
| Checkout latency objective breach | Latency outside approved target for sustained window | Page | Inspect traces, database and payment-provider latency |
| Payment provider failures | Provider error/timeout rate rises beyond baseline | Page | Follow payments runbook and verify provider status |
| Kafka consumer lag | Lag threatens order-processing freshness | Page/ticket by tier | Inspect consumer health, partition skew and downstream saturation |
| Aurora connection exhaustion | Pool wait or connection use approaches safe limit | Page | Inspect pool budgets and database health |
| Collector export failures | Sustained telemetry loss or queue saturation | Ticket/page by impact | Check Collector capacity and exporter availability |
| Synthetic checkout failure | External journey fails across independent probes | Page | Confirm customer impact and regional scope |
| Certificate or secret expiry | Renewal window is at risk | Ticket, escalating if critical | Rotate through approved automation |

Thresholds must be derived from service baselines and SLOs. Every alert needs rule validation and an end-to-end notification test. Avoid paging on every pod restart, transient CPU spike or isolated dependency timeout.

## 8. Dashboards and operational views

Create a small set of standard, owned dashboards:

1. Executive service health: SLO attainment, error-budget remaining, successful orders, checkout conversion and active incidents.
2. Service RED: request rate, error ratio, latency distributions, saturation, build/version and Region.
3. Dependency health: Aurora connections/latency/replica lag, Kafka lag, cache health, OpenSearch and external provider latency.
4. Kubernetes platform: node and pod capacity, pending pods, restarts, HPA/KEDA state, Karpenter provisioning, network and ingress errors.
5. Observability pipeline: scrape failures, active series, ingestion rate, dropped samples/spans/logs, Collector queues, export errors, indexing and storage.
6. Synthetic/RUM: journey success, browser performance, geographic comparison and JavaScript error rate.
7. Release health: deployment markers, canary weight, version comparison, SLO impact and rollback events.

Each dashboard must show service, environment, Region, owner and last successful telemetry timestamp; display SLO and error-budget consumption; use consistent units; link to traces, logs and runbooks; distinguish no data from zero; avoid unbounded variables and expensive default queries; and annotate deployments, configuration changes and incidents. Keep dashboard definitions in version control.

## 9. Synthetic monitoring and real-user monitoring

CloudWatch Synthetics should exercise approved, non-destructive customer journeys from multiple Regions. A synthetic must never create real charges, consume real inventory or send customer communications. Use dedicated synthetic identities and test data, rotate credentials, and store secrets in Secrets Manager.

Run probes at a cadence appropriate to the SLO and cost model. Alert on sustained failures across independent locations, not one isolated transient. Record journey step, Region, build/version and a safe correlation identifier. Synthetic results complement, but do not replace, real-user measurements.

CloudWatch RUM or an approved equivalent should measure browser load, Core Web Vitals, JavaScript errors and user-perceived latency. Configure consent, sampling, data minimisation, retention and masking. Do not collect form contents, payment details, session replay or identifying values unless a formal privacy/security review explicitly approves the collection.

## 10. Security, privacy and retention controls

Telemetry is a data store and must be classified accordingly.

- Define an allowlist of fields for logs, metrics and spans; denylist-only filtering is insufficient.
- Redact secrets and personal/payment data before telemetry leaves the workload boundary.
- Encrypt in transit and at rest; use customer-managed KMS keys where required by data classification and account design.
- Scope IAM roles to exact workspaces, log groups, S3 prefixes and KMS keys. Separate writer, reader, administrator and audit roles.
- Restrict Grafana data-source permissions by team and environment.
- Keep payments telemetry inside its approved security boundary unless a documented exception permits a redacted export.
- Apply S3 bucket policies, public-access blocks, lifecycle rules and access logging.
- Define deletion, legal hold, audit retention and data-subject request handling with Security and Privacy.
- Review OpenSearch snapshots, S3 archive encryption, KMS rotation and key-deletion safeguards.
- Do not assume trace or request IDs are anonymous if they can be joined to identity data elsewhere.

Retention targets are proposals. Data owners, Security and Legal must approve retention by data class and purpose. Verify lifecycle transitions, retrieval time and costs before relying on cold data during an incident.

## 11. Capacity, cost and resilience

Measure telemetry volume per service and environment. Build a monthly cost model from actual samples/second, active series, log GB/day, trace spans/second, retention, OpenSearch storage/compute, S3 requests/retrieval, cross-Region transfer and Grafana users. Attribute costs to service teams where possible.

Control cost through metric cardinality budgets, removal of unused series, log-level defaults, sampling, duplicate-ingestion prevention, bounded trace attributes, hot/cold retention tiers, recording rules, query limits, per-team ingestion budgets and anomaly alerts.

Resilience requirements:
- Collectors buffer bounded bursts and shed low-priority telemetry safely.
- Observability failure must not take down application request paths.
- Dashboards and alert delivery have a documented degraded mode.
- Critical service alerting must not rely solely on the component being monitored.
- Preserve an independent path for platform and security-critical alarms.
- Back up dashboards, rules, configuration and required metadata.
- Document Region failure behaviour and telemetry visibility during a primary-Region outage.

## 12. Runbooks and failure scenarios

| Scenario | Detection | Immediate response | Recovery evidence |
|---|---|---|---|
| AMP ingestion stops | Missing samples, scrape failures, remote-write errors | Check targets, Collector health, IAM and workspace limits | Confirm new samples and quantify any gap |
| Collector saturation | Queue growth, refused/dropped spans, OOM restarts | Check traffic, tail-sampling memory and exporter latency | Scale gateway and verify drop counters |
| Tempo/S3 export failure | Exporter errors and trace search gaps | Check S3 access, KMS, network and backend health | Restore export and verify complete traces |
| OpenSearch unhealthy | Cluster health, indexing rejection, query latency | Check storage, JVM, shard pressure and ingestion burst | Restore capacity and verify index freshness |
| Alert notifications fail | Synthetic alert not delivered | Check routing config, credentials and provider status | Verify primary and fallback routes |
| Grafana unavailable | Dashboard synthetic check fails | Use direct service APIs/CloudWatch and independent alert route | Restore workspace and verify data sources |
| Sensitive data detected | DLP/security finding or audit | Stop or quarantine affected pipeline; notify Security/Privacy | Remove/expire affected data per incident process and document scope |
| SLO dashboard has no data | Missing telemetry indicator | Treat as unknown, not healthy; check pipeline first | Restore telemetry and verify source reliability |

Runbooks must specify read-only diagnostics first, the owner to contact, safe rollback steps and evidence to capture. Commands that delete indices, change retention, restart production collectors or modify alert routing require an approved change procedure.

## 13. Implementation sequence and acceptance criteria

Delivery sequence:
1. Approve telemetry classification, account/workspace boundaries, IAM roles, KMS keys and retention owners.
2. Deploy one supported collection path per signal; validate metadata, redaction, queue limits and self-monitoring.
3. Add standard RED metrics, structured logs and trace propagation to one representative service in each language.
4. Configure AMP, Grafana, OpenSearch, Tempo and S3 archive with least-privilege access.
5. Approve SLOs, create recording/alert rules and verify routing to Phase 14 on-call.
6. Deploy safe synthetics and privacy-reviewed RUM.
7. Expose stable canary metrics/traces for Phase 10 analysis; missing or stale telemetry must fail analysis closed.
8. Run failure-injection, load, retention, restore and cost tests before production handover.

Acceptance checklist:
- [ ] Service owners and telemetry data owners are recorded.
- [ ] Account, Region, workspace, KMS and payments-boundary decisions are approved.
- [ ] Metric/log/trace schemas are documented and tested in each supported language.
- [ ] Sensitive-field tests prove redaction happens before export.
- [ ] Cardinality and ingestion budgets are measured under representative peak load.
- [ ] Collector capacity, memory limits, queues, retries and loss behaviour are load-tested.
- [ ] Trace context crosses HTTP and asynchronous messaging boundaries.
- [ ] Tail sampling retains error/slow traces and produces complete traces during gateway scaling.
- [ ] SLO definitions, eligible events, windows and error budgets are approved.
- [ ] Alert rules pass validation and test notifications reach primary and fallback routes.
- [ ] Dashboards show no-data state, deployment annotations and runbook links.
- [ ] Synthetic journeys are non-destructive and RUM privacy controls are approved.
- [ ] OpenSearch/S3/CloudWatch retention and lifecycle policies are tested, including retrieval.
- [ ] Backup/restore and Region-failure procedures are exercised.
- [ ] Telemetry cost is measured and attributed; budget alerts are active.
- [ ] Phase 10 canary analysis fails closed on absent or stale telemetry.
- [ ] Phase 14 on-call owners accept alerts and runbooks.
- [ ] Implementation evidence (PRs, test reports, dashboards, alert tests, restore reports and cost baseline) is linked here.

## 14. Decisions required before production

| Decision | Required owner(s) | Why it cannot be assumed |
|---|---|---|
| Central vs per-account AMP/Grafana/OpenSearch/Tempo topology | Platform + Security | Determines trust boundaries, data transfer, cost and failure domains |
| Payments telemetry export allowlist | Payments + Security + Privacy | Prevents sensitive telemetry leaving the approved boundary |
| Final SLOs and Phase 0 latency reconciliation | Product + service owners | Determines alert thresholds and release/error-budget policy |
| Trace backend and tail-sampling ownership | Platform | Determines scaling, retention, operations and cost |
| Log archive retention and Glacier class | Security + Legal + Finance | Retrieval needs and legal requirements vary by data class |
| RUM provider, consent and sampling | Product + Privacy + Security | Browser telemetry may contain personal information |
| Alerting provider and escalation policy | Operations / Phase 14 owner | Must match actual on-call schedules and fallback ownership |
| Cost allocation and telemetry budgets | FinOps + service owners | Prevents unbounded ingestion and shared-cost ambiguity |

## 15. Handover contract to adjacent phases

- Phase 5 (EKS): cluster/node/pod telemetry, Collector deployment model, capacity and upgrade compatibility.
- Phase 6 (data): database, cache and streaming dependency metrics; no sensitive query or payload logging.
- Phase 7 (containers): standard instrumentation and health endpoints in approved templates.
- Phase 8 (CI): validate metric names, alert rules, dashboards, Collector configuration and privacy policies.
- Phase 9 (application deployment): templates include RED metrics, structured logs, trace propagation, probes and resource profiles.
- Phase 10 (CD/GitOps): canary analysis uses stable SLO-aligned metrics; missing/stale data is a failed analysis, not a pass.
- Phase 12 (DR): observability availability and telemetry visibility during Region failover are part of recovery exercises.
- Phase 13 (FinOps): ingestion and backend costs are measured and allocated.
- Phase 14 (operations): alert routing, runbooks, incident evidence and escalation ownership are accepted before go-live.
- Phase 16 (troubleshooting): diagnostic procedures link to the dashboards and runbooks defined here.

## 16. References

- [Amazon Managed Service for Prometheus User Guide](https://docs.aws.amazon.com/prometheus/latest/userguide/what-is-Amazon-Managed-Service-Prometheus.html)
- [Amazon Managed Grafana User Guide](https://docs.aws.amazon.com/grafana/latest/userguide/)
- [AWS Distro for OpenTelemetry](https://aws-otel.github.io/docs/)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [Prometheus alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [Prometheus recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)
- [Amazon CloudWatch Synthetics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html)
- [Amazon CloudWatch RUM](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-RUM.html)

---
**Document status:** design chapter; implementation and acceptance checklist remain unverified until evidence is linked.