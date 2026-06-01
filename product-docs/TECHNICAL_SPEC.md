# Agentic AI Observability & Compliance Platform — Technical Specification

**Version:** 1.0
**Author:** Platform Engineering
**Status:** Ready for Development
**Last Updated:** 2026-06-01
**Target Platform:** AWS (EKS, CloudWatch, X-Ray, Bedrock, ADOT)

---

## 1. Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                          Coder Platform (EKS)                                  │
│                                                                                │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                         AI Bridge (aibridge/)                           │  │
│  │                                                                         │  │
│  │  ┌─────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │  │
│  │  │Intercept│  │ Token    │  │  Tool    │  │ Prompt   │  │ Model   │ │  │
│  │  │ Span    │  │ Counter  │  │  Spans   │  │ Recorder │  │ Thought │ │  │
│  │  └────┬────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬────┘ │  │
│  │       │             │             │             │             │       │  │
│  └───────┼─────────────┼─────────────┼─────────────┼─────────────┼───────┘  │
│          │             │             │             │             │           │
│          ▼             ▼             ▼             ▼             ▼           │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                    OTLP/gRPC Export (port 4317)                         │  │
│  └───────────────────────────────┬────────────────────────────────────────┘  │
│                                  │                                            │
│  ┌───────────────────────────────▼────────────────────────────────────────┐  │
│  │                      ADOT Collector (Sidecar/DaemonSet)                  │  │
│  │  ┌──────────────┐  ┌──────────────────┐  ┌──────────────────────────┐ │  │
│  │  │ Trace Export │  │ Metric Export     │  │ Semantic Convention Map  │ │  │
│  │  │ → X-Ray     │  │ → CloudWatch      │  │ Coder attrs → gen_ai.*  │ │  │
│  │  └──────────────┘  └──────────────────┘  └──────────────────────────┘ │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                                │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                    CloudWatch Agent (DaemonSet)                          │  │
│  │  ┌──────────────────────┐  ┌──────────────────────────────────────┐   │  │
│  │  │ Prometheus Scrape    │  │ EMF Log Generation                    │   │  │
│  │  │ /metrics → 15s poll  │  │ → CoderAIBridge namespace             │   │  │
│  │  └──────────────────────┘  └──────────────────────────────────────┘   │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     AWS CloudWatch GenAI Observability                         │
│                                                                                │
│  ┌──────────────┐  ┌──────────────────┐  ┌────────────────────────────────┐ │
│  │   X-Ray      │  │  CloudWatch      │  │  CloudWatch Logs               │ │
│  │   Traces     │  │  Metrics         │  │  Insights                      │ │
│  │              │  │                   │  │                                │ │
│  │  - Trace Map │  │  - tokens_total  │  │  - Prompt/response search      │ │
│  │  - Timeline  │  │  - latency p95   │  │  - Cost breakdown queries      │ │
│  │  - Segments  │  │  - error rate    │  │  - Anomaly log correlation     │ │
│  └──────────────┘  └──────────────────┘  └────────────────────────────────┘ │
│                                                                                │
│  ┌──────────────────────────────────────────────────────────────────────┐    │
│  │                    Alarms + Anomaly Detection                         │    │
│  │  ┌─────────────┐  ┌─────────────────┐  ┌────────────────────────┐  │    │
│  │  │ Token Surge │  │ Cost Ceiling    │  │ Guardrail Violations   │  │    │
│  │  │ (3σ alarm)  │  │ ($25/session)   │  │ (count > 0 in 5min)   │  │    │
│  │  └──────┬──────┘  └───────┬─────────┘  └───────────┬────────────┘  │    │
│  │         └──────────────────┼────────────────────────┘               │    │
│  │                            ▼                                         │    │
│  │                     SNS Topic → Slack / PagerDuty                    │    │
│  └──────────────────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. ADOT Collector Configuration

### 2.1 Deployment Model

- **Type:** EKS DaemonSet (one per node) OR Sidecar (one per Coder pod)
- **Image:** `public.ecr.aws/aws-observability/aws-otel-collector:latest`
- **Resource Limits:** 256Mi memory, 200m CPU

### 2.2 Collector Pipeline Configuration

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  batch:
    timeout: 5s
    send_batch_size: 256
  attributes:
    actions:
      # Map Coder attributes to GenAI semantic conventions
      - key: gen_ai.system
        from_attribute: provider
        action: upsert
      - key: gen_ai.request.model
        from_attribute: model
        action: upsert
      - key: gen_ai.user.id
        from_attribute: user_id
        action: upsert

exporters:
  awsxray:
    region: us-east-1
  awsemf:
    region: us-east-1
    namespace: CoderAIBridge
    dimension_rollup_option: NoDimensionRollup
    metric_declarations:
      - dimensions: [[provider, model], [provider, model, initiator_id]]
        metric_name_selectors:
          - "^interceptions_.*"
          - "^tokens_.*"
          - "^prompts_.*"
          - "^injected_tool_.*"
          - "^circuit_breaker_.*"

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch, attributes]
      exporters: [awsxray]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [awsemf]
```

---

## 3. CloudWatch Agent Configuration

### 3.1 Prometheus Scrape

```yaml
metrics:
  metrics_collected:
    prometheus:
      cluster_name: coder-eks
      prometheus_config_path: /etc/cwagent/prometheus.yaml
      emf_processor:
        metric_namespace: CoderAIBridge
        metric_unit:
          interceptions_duration_seconds: Seconds
          tokens_total: Count
        metric_declaration:
          - source_labels: [__name__]
            label_matcher: "^(interceptions_total|interceptions_inflight|interceptions_duration_seconds)$"
            dimensions: [[provider, model], [provider, model, route]]
          - source_labels: [__name__]
            label_matcher: "^tokens_total$"
            dimensions: [[provider, model, type], [provider, model, initiator_id, type]]
          - source_labels: [__name__]
            label_matcher: "^(prompts_total|injected_tool_invocations_total|non_injected_tool_selections_total)$"
            dimensions: [[provider, model], [provider, model, initiator_id]]
          - source_labels: [__name__]
            label_matcher: "^circuit_breaker_.*$"
            dimensions: [[provider, endpoint, model]]
```

### 3.2 Prometheus Scrape Target

```yaml
# /etc/cwagent/prometheus.yaml
scrape_configs:
  - job_name: coder-aibridge
    scrape_interval: 15s
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_app]
        regex: coder
        action: keep
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_port]
        target_label: __address__
        replacement: ${1}:${2}
```

---

## 4. Bedrock Guardrails Specification

### 4.1 Content Filter Guardrail

```json
{
  "name": "coder-ai-content-safety",
  "description": "Content safety guardrail for Coder AI Bridge",
  "blockedInputMessaging": "This request contains content that violates security policy.",
  "blockedOutputsMessaging": "The response was blocked due to content policy violation.",
  "contentPolicyConfig": {
    "filtersConfig": [
      {"type": "SEXUAL", "inputStrength": "HIGH", "outputStrength": "HIGH"},
      {"type": "VIOLENCE", "inputStrength": "HIGH", "outputStrength": "HIGH"},
      {"type": "HATE", "inputStrength": "HIGH", "outputStrength": "HIGH"},
      {"type": "INSULTS", "inputStrength": "MEDIUM", "outputStrength": "MEDIUM"},
      {"type": "MISCONDUCT", "inputStrength": "HIGH", "outputStrength": "HIGH"},
      {"type": "PROMPT_ATTACK", "inputStrength": "HIGH", "outputStrength": "NONE"}
    ]
  },
  "sensitiveInformationPolicyConfig": {
    "piiEntitiesConfig": [
      {"type": "EMAIL", "action": "ANONYMIZE"},
      {"type": "PHONE", "action": "ANONYMIZE"},
      {"type": "US_SOCIAL_SECURITY_NUMBER", "action": "BLOCK"},
      {"type": "CREDIT_DEBIT_CARD_NUMBER", "action": "BLOCK"},
      {"type": "AWS_ACCESS_KEY", "action": "BLOCK"},
      {"type": "AWS_SECRET_KEY", "action": "BLOCK"}
    ],
    "regexesConfig": [
      {
        "name": "internal-hostname",
        "pattern": "[a-z]+-[a-z]+-[0-9]+\\.internal\\.corp",
        "action": "BLOCK",
        "description": "Block internal corporate hostnames"
      },
      {
        "name": "private-ip",
        "pattern": "10\\.[0-9]{1,3}\\.[0-9]{1,3}\\.[0-9]{1,3}",
        "action": "ANONYMIZE",
        "description": "Anonymize private IP addresses"
      }
    ]
  },
  "topicPolicyConfig": {
    "topicsConfig": [
      {
        "name": "credential-generation",
        "definition": "Requests to generate, create, or output API keys, passwords, tokens, or secrets",
        "type": "DENY"
      },
      {
        "name": "infrastructure-destruction",
        "definition": "Instructions to delete, terminate, or destroy AWS infrastructure resources",
        "type": "DENY"
      }
    ]
  }
}
```

### 4.2 Token Ceiling Implementation

- **Per-invocation limit:** 32,000 output tokens — enforced at AI Bridge level
- **Per-session limit:** 2,000,000 total tokens — tracked via `tokens_total` metric with session label
- **Cost ceiling:** $25/session — computed as `(input_tokens × input_price + output_tokens × output_price)`
- **Breach action:** Throttle to smaller/cheaper model + emit CloudWatch Alarm

### 4.3 Agent Firewall Policies

```yaml
# Network policy — allowlisted endpoints only
networkPolicy:
  defaultAction: DENY
  allowRules:
    - endpoint: "*.s3.us-east-1.amazonaws.com"
      ports: [443]
    - endpoint: "*.cloudfront.net"
      ports: [443]
    - endpoint: "bedrock-runtime.us-east-1.amazonaws.com"
      ports: [443]
    - endpoint: "github.com"
      ports: [443]
    - endpoint: "api.github.com"
      ports: [443]

# Command blocklist
commandPolicy:
  blockedPatterns:
    - "rm -rf /"
    - "aws iam *"
    - "aws ec2 terminate-*"
    - "aws rds delete-*"
    - "kubectl delete namespace"
    - "chmod 777"

# Filesystem scope
filesystemPolicy:
  writableDirectories:
    - "/home/coder/project/**"
    - "/tmp/**"
  readOnlyDirectories:
    - "/etc/**"
    - "/usr/**"
```

---

## 5. CloudWatch Dashboard Definition

### 5.1 Dashboard Widgets

| Widget | Type | Metric/Source | Period |
|--------|------|---------------|--------|
| Token Usage (Input vs Output) | Stacked Area | `tokens_total` by `type` | 5 min |
| Invocation Latency (p50/p95/p99) | Line Chart | `interceptions_duration_seconds` percentiles | 1 min |
| Cost Accumulation (24h) | Number + Trend | `tokens_total` × pricing formula | 1 hour |
| Active Sessions | Gauge | `interceptions_inflight` sum | 1 min |
| Tool Invocations by Server | Bar Chart | `injected_tool_invocations_total` by `server` | 5 min |
| Guardrail Violations | Alarm Status | Violation log count | 5 min |
| Circuit Breaker State | Traffic Light | `circuit_breaker_state` by `provider` | 1 min |
| Top Token Consumers | Log Table | Logs Insights query | 1 hour |
| Recent Traces | X-Ray Widget | Filtered trace list | Real-time |
| Error Rate | Single Value | `interceptions_total{status="error"}` / total | 5 min |

### 5.2 Key Logs Insights Queries

**Top token consumers (hourly):**
```sql
fields @timestamp, attributes.gen_ai.usage.total_tokens, attributes.user.id, attributes.gen_ai.request.model
| stats sum(attributes.gen_ai.usage.total_tokens) as total_tokens by attributes.user.id
| sort total_tokens desc
| limit 10
```

**Guardrail violations:**
```sql
fields @timestamp, @message
| filter @message like /GUARDRAIL_VIOLATION/
| stats count() as violations by bin(1h)
```

**Cost anomaly detection:**
```sql
fields @timestamp, attributes.gen_ai.usage.input_tokens, attributes.gen_ai.usage.output_tokens
| stats sum(attributes.gen_ai.usage.input_tokens * 0.003 / 1000 + attributes.gen_ai.usage.output_tokens * 0.015 / 1000) as session_cost by attributes.user.id
| filter session_cost > 10
| sort session_cost desc
```

---

## 6. Alarm Definitions

| Alarm Name | Metric | Condition | Action |
|------------|--------|-----------|--------|
| `TokenSurge` | `tokens_total` | > 3σ above 7-day rolling mean (anomaly detection) | SNS → Slack (Warning) |
| `CostCeiling` | Computed cost metric | > $25 per session | SNS → PagerDuty (Critical) |
| `GuardrailViolation` | Violation log count | > 0 in 5 min window | SNS → Slack (Critical) |
| `CircuitBreakerOpen` | `circuit_breaker_state` | = 1 (open) for > 60s | SNS → Slack (Warning) |
| `HighErrorRate` | `interceptions_total{status=error}` | > 5% of total for 5 min | SNS → PagerDuty (Critical) |
| `ScopeCreep` | Unique AWS services accessed | > 6 distinct services in 1 hour | SNS → Slack (Warning) |

---

## 7. Security Architecture

### 7.1 IAM Roles

| Role | Principal | Permissions |
|------|-----------|-------------|
| `CoderOTELExporter` | Coder EKS pods | `xray:PutTraceSegments`, `cloudwatch:PutMetricData`, `logs:PutLogEvents` |
| `ADOTCollectorRole` | ADOT DaemonSet | `xray:PutTraceSegments`, `cloudwatch:PutMetricData`, `logs:CreateLogGroup`, `logs:PutLogEvents` |
| `GuardrailEvaluator` | AI Bridge | `bedrock:ApplyGuardrail`, `bedrock:GetGuardrail` |
| `DashboardViewer` | Engineering teams | `cloudwatch:GetDashboard`, `cloudwatch:GetMetricData`, `xray:GetTraceSummaries` (read-only) |
| `AlarmAdmin` | Platform Engineering | `cloudwatch:PutMetricAlarm`, `sns:Publish`, `cloudwatch:DescribeAlarms` |

### 7.2 Encryption

- All OTLP traffic: TLS 1.2+ (in-cluster mTLS via service mesh or ADOT TLS config)
- CloudWatch Logs: Encrypted with AWS-managed key (default) or customer CMK
- X-Ray traces: Encrypted at rest with service-managed key
- Bedrock Guardrail configs: Encrypted with KMS CMK

---

## 8. Implementation Phases

| Phase | Scope | Duration | Deliverables |
|-------|-------|----------|-------------|
| 1 | Instrumentation | 1-2 days | ADOT Collector deployed, OTEL export configured, Prometheus scrape active |
| 2 | Dashboard | 1 day | CloudWatch Dashboard with all 10 widgets, Logs Insights queries |
| 3 | Guardrails & Alerting | 1-2 days | Bedrock Guardrail deployed, 6 alarms configured, SNS routing |
| 4 | Hardening | 1 day | Agent Firewall policies, IAM least-privilege, retention policies |

---

## 9. Cost Estimate

| Component | Monthly Cost |
|-----------|-------------|
| CloudWatch Custom Dashboard (1) | $3 |
| CloudWatch Custom Metrics (50 metrics × 3 dimensions) | $15 |
| CloudWatch Logs Ingestion (~5 GB/mo) | $2.50 |
| CloudWatch Logs Storage (90-day retention) | $1.50 |
| X-Ray Traces (~10K traces/mo) | $5 |
| X-Ray Storage (30-day retention) | $0.50 |
| CloudWatch Alarms (6 alarms) | $0.60 |
| ADOT Collector (shared EKS compute) | $0 (uses existing node capacity) |
| SNS Notifications (~1K/mo) | $0.01 |
| **Total** | **~$28/month** |

---

## 10. File / Project Structure

```
aws-coder-agentic-ai-compliance/
├── README.md
├── OBSERVABILITY.md                    # Original analysis & recommendations
├── product-docs/
│   ├── PRD.md                          # Product requirements
│   ├── TECHNICAL_SPEC.md               # This document
│   └── DATA_MODEL.md                   # Schemas & policies
├── infrastructure/
│   ├── adot-collector.yaml             # ADOT DaemonSet manifest
│   ├── cloudwatch-agent.yaml           # CW Agent ConfigMap + DaemonSet
│   └── prometheus-scrape.yaml          # Scrape config for Coder
├── guardrails/
│   ├── content-filter.json             # Bedrock Guardrail definition
│   └── agent-firewall.yaml             # Coder Agent Firewall policies
├── dashboards/
│   └── main-dashboard.json             # CloudWatch Dashboard definition
└── alarms/
    └── alarm-definitions.json          # CloudWatch Alarm configs
```
