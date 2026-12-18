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

S3 lifecycle transition (for example to Glacier after 90 days) is