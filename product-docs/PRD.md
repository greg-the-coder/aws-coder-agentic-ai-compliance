# Agentic AI Observability & Compliance Platform — Product Requirements Document

**Version:** 1.0
**Author:** Platform Engineering
**Status:** Ready for Development
**Last Updated:** 2026-06-01
**Target Platform:** AWS (CloudWatch, Bedrock, X-Ray, EKS)

---

## 1. Overview

### 1.1 Problem Statement

Enterprise organizations running AI coding agents (Kiro, Claude Code, Cursor, Copilot) through Coder workspaces lack a unified observability layer that provides real-time visibility into agent behavior, LLM token consumption, tool execution patterns, cost attribution, and security compliance — creating operational blind spots that inhibit governed scale-out of agentic AI development.

### 1.2 Solution

A CloudWatch-native observability and governance platform that integrates with Coder's existing AI Bridge OTEL instrumentation to deliver:

- Real-time dashboards for LLM activity, tool usage, and cost accumulation
- Bedrock Guardrails for content safety, cost control, and behavioral boundaries
- Anomaly detection and automated alerting for erroneous or malicious activity
- Per-user, per-team, and per-project cost attribution and audit trails

### 1.3 Target Users

| Persona | Role | Primary Need |
|---------|------|-------------|
| Platform Engineer | Operates Coder + EKS infrastructure | Health monitoring, capacity planning, incident response |
| Security/Compliance Lead | Enforces governance policies | Audit trails, guardrail configuration, violation alerts |
| Engineering Manager | Owns team productivity + budget | Cost attribution, usage trends, developer efficiency |
| FinOps Analyst | Manages cloud spend | Token cost forecasting, anomaly detection, chargeback reports |
| Developer | Uses AI agents daily | Visibility into own usage, understanding rate limits |

### 1.4 Success Criteria

- Reduce mean-time-to-detect (MTTD) for LLM-related anomalies from >24 hours to <5 minutes.
- Achieve 100% coverage of AI interactions through governance controls within 30 days of deployment.
- Maintain token cost variance within ±15% of forecasted budget per team per month.
- Deliver per-user cost attribution with <1 hour data freshness.
- Detect and alert on guardrail violations within 30 seconds of occurrence.
- Reduce security audit preparation time from days to <1 hour via automated compliance reports.

---

## 2. User Stories

### 2.1 Platform Engineer

- As a platform engineer, I want to see all AI agent invocations across the fleet in a single dashboard, so that I can identify performance bottlenecks and failing agents quickly.
- As a platform engineer, I want automated alerts when token consumption spikes beyond 3σ of baseline, so that I can investigate potential runaway agents before cost impact escalates.
- As a platform engineer, I want to trace a single AI interaction end-to-end (prompt → model → tool call → response), so that I can debug latency issues and tool failures.

### 2.2 Security/Compliance Lead

- As a security lead, I want to configure Bedrock Guardrails that block PII, credentials, and sensitive data in agent outputs, so that no confidential information reaches external systems.
- As a compliance lead, I want a complete audit trail of every prompt, tool invocation, and model response, so that I can satisfy SOC2 and regulatory audit requirements.
- As a security lead, I want alerts when an agent attempts to access services outside its allowed scope, so that I can investigate potential privilege escalation.

### 2.3 Engineering Manager

- As an engineering manager, I want to see token usage broken down by team and developer, so that I can allocate AI budgets effectively and identify power users.
- As a manager, I want weekly automated reports showing model usage, cost trends, and productivity metrics, so that I can justify AI investment to leadership.

### 2.4 FinOps Analyst

- As a FinOps analyst, I want real-time cost accumulation per session mapped to Bedrock pricing, so that I can forecast monthly spend with confidence.
- As a FinOps analyst, I want anomaly detection on per-user cost that triggers before budget thresholds are breached, so that I can implement tiered model routing proactively.

---

## 3. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | The system SHALL ingest OpenTelemetry traces from Coder's AI Bridge via ADOT Collector and route them to AWS X-Ray. | P0 |
| FR-2 | The system SHALL scrape Prometheus metrics from Coder's `/metrics` endpoint and publish them to CloudWatch under the `CoderAIBridge` namespace. | P0 |
| FR-3 | The system SHALL provide a CloudWatch Dashboard with panels for token usage, invocation latency, tool usage, and cost accumulation. | P0 |
| FR-4 | The system SHALL implement Bedrock Guardrails with content filters for PII, credentials, and sensitive data patterns. | P0 |
| FR-5 | The system SHALL enforce per-session token ceilings with automated throttling when thresholds are exceeded. | P0 |
| FR-6 | The system SHALL create CloudWatch Alarms for token anomaly detection (3σ above rolling baseline). | P1 |
| FR-7 | The system SHALL generate per-user and per-team cost attribution reports using `initiator_id` and `client` metric dimensions. | P1 |
| FR-8 | The system SHALL provide X-Ray Trace Map visualization showing agent → model → tool dependency topology. | P1 |
| FR-9 | The system SHALL implement Agent Firewall policies restricting network access, command execution, and filesystem scope. | P0 |
| FR-10 | The system SHALL log all guardrail violations to CloudWatch Logs with severity, context, and remediation metadata. | P0 |
| FR-11 | The system SHALL support Logs Insights queries for prompt/response search, high-token-consumer identification, and cost breakdown analysis. | P1 |
| FR-12 | The system SHALL provide a weekly automated compliance report summarizing guardrail activations, cost trends, and anomaly events. | P2 |

### 3.1 Dashboard Layout

```
┌─────────────────────────────────────────────────────────────────────┐
│  CoderAI Observability Dashboard                          [Live] 🟢 │
├─────────────────┬───────────────────┬───────────────────────────────┤
│ Token Usage     │ Invocation Latency│ Cost Accumulation (24h)       │
│ [Area Chart]    │ [Line p50/p95]    │ [Running Total + Forecast]    │
│ Input ■ Output ■│                   │                               │
├─────────────────┼───────────────────┼───────────────────────────────┤
│ Tool Usage      │ Agent Sessions    │ Guardrail Violations          │
│ [Pie/Bar]       │ [Count + Active]  │ [Counter + Severity Bar]      │
│ by MCP server   │ by client type    │ Content | Token | Scope       │
├─────────────────┴───────────────────┴───────────────────────────────┤
│ Recent Traces (X-Ray)                                               │
│ [Table: Trace ID | Duration | Model | Tools | Status | User]        │
├─────────────────────────────────────────────────────────────────────┤
│ Top Token Consumers (Logs Insights)                                 │
│ [Table: User | Sessions | Total Tokens | Est. Cost | Trend]         │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.2 Guardrail Enforcement Flow

```
AI Client Request → Coder AI Bridge
        │
        ├─── [Pre-Request] ──▶ Bedrock Guardrail: Content Filter
        │                       ├── PASS → Continue
        │                       └── BLOCK → Return error + log violation
        │
        ├─── [Token Check] ──▶ Session Token Counter
        │                       ├── Under ceiling → Continue
        │                       └── Over ceiling → Throttle to smaller model + alert
        │
        ├─── [Tool Call] ──▶ Agent Firewall
        │                    ├── Allowed endpoint → Execute
        │                    └── Blocked endpoint → Deny + log violation
        │
        └─── [Post-Response] ──▶ Output Validation
                                  ├── Clean → Return to client
                                  └── Violation → Redact/block + log
```

---

## 4. Non-Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| NFR-1 | Telemetry ingestion latency SHALL be <30 seconds from event to CloudWatch visibility. | P0 |
| NFR-2 | The dashboard SHALL support 250+ concurrent developer workspaces without degradation. | P0 |
| NFR-3 | Guardrail evaluation latency SHALL add <200ms to end-to-end request time. | P0 |
| NFR-4 | Anomaly detection alarms SHALL fire within 60 seconds of threshold breach. | P1 |
| NFR-5 | The system SHALL retain trace data for 30 days and metric data for 15 months. | P1 |
| NFR-6 | All telemetry data SHALL be encrypted at rest (KMS) and in transit (TLS 1.2+). | P0 |
| NFR-7 | The system SHALL operate within a monthly infrastructure budget of <$50 for the observability layer (excluding Bedrock model costs). | P2 |

---

## 5. Data Requirements

### 5.1 Telemetry Sources

| Source | Data Type | Refresh | Protocol |
|--------|-----------|---------|----------|
| Coder AI Bridge (traces) | OTLP spans | Real-time (streaming) | gRPC to ADOT |
| Coder AI Bridge (metrics) | Prometheus counters/gauges/histograms | 15-second scrape | HTTP pull |
| Coder Database (`aibridge_*` tables) | Audit records | Per-request | PostgreSQL |
| GitHub Webhooks | Push/commit events | Event-driven | HTTPS → EventBridge |
| CloudTrail | AWS API calls | Near real-time | Native |
| Bedrock Guardrails | Violation events | Per-evaluation | CloudWatch Logs |

### 5.2 Metric Dimensions

The system SHALL support filtering and grouping by:

- `provider` — AI provider (Anthropic, OpenAI, AWS Bedrock)
- `model` — Specific model ID (claude-sonnet-4, gpt-4o, etc.)
- `initiator_id` — Coder user ID
- `client` — AI client application (Kiro, Cursor, Claude Code, etc.)
- `aws_bedrock` — Boolean flag for Bedrock-routed requests
- `mcp_server_name` — MCP server instance
- `mcp_tool_name` — Specific tool invoked

### 5.3 Retention

- Trace spans SHALL be retained for 30 days in X-Ray.
- Custom metrics SHALL be retained for 15 months in CloudWatch.
- Audit records in `aibridge_*` tables SHALL be retained for 1 year minimum.
- Guardrail violation logs SHALL be retained for 90 days in CloudWatch Logs.

---

## 6. Integration Requirements

### 6.1 Coder AI Bridge (Primary Telemetry Source)

- Integration via `OTEL_EXPORTER_OTLP_ENDPOINT` environment variable
- Zero code changes to Coder platform
- Traces include: `Intercept`, `RecordTokenUsage`, `RecordToolUsage`, `ProcessRequest.ToolCall` spans
- Metrics include: `tokens_total`, `interceptions_duration_seconds`, `injected_tool_invocations_total`

### 6.2 AWS Distro for OpenTelemetry (ADOT)

- Deployed as EKS sidecar or DaemonSet
- Receives OTLP/gRPC from Coder, exports to X-Ray (traces) and CloudWatch (metrics)
- Applies semantic convention mapping (Coder attributes → `gen_ai.*` conventions)

### 6.3 Amazon Bedrock Guardrails

- Guardrail policies defined as JSON configurations
- Evaluated per-request at the AI Bridge level
- Violation events emitted to CloudWatch Logs
- Supports: content filters, denied topics, word filters, sensitive information detection

### 6.4 CloudWatch Agent

- Prometheus scrape of Coder `/metrics` endpoint
- EMF log generation for custom metric namespace `CoderAIBridge`
- Metric declaration with multi-dimensional grouping

### 6.5 GitHub (Event Source)

- Webhook on push/PR events → Amazon EventBridge
- EventBridge rule → CloudWatch Logs
- Provides commit frequency, code volume, and deployment correlation

---

## 7. UI/UX Requirements

### 7.1 Primary Dashboard

The system SHALL provide a single CloudWatch Dashboard accessible at:
`https://console.aws.amazon.com/cloudwatch/home#dashboards:name=CoderAI-Observability`

### 7.2 Alert Routing

- Critical (P0) alerts SHALL route to PagerDuty/on-call via SNS
- Warning (P1) alerts SHALL route to Slack channel via SNS → Lambda → Slack webhook
- Informational (P2) alerts SHALL be visible in dashboard only

### 7.3 Report Generation

- Weekly compliance reports SHALL be auto-generated via CloudWatch Insights scheduled queries
- Reports SHALL be delivered as PDF to S3 and linked in Slack notification

---

## 8. Out of Scope

- **Custom UI:** The system SHALL NOT build a proprietary dashboard frontend — CloudWatch native dashboards only.
- **Model fine-tuning:** The system SHALL NOT modify or fine-tune foundation models.
- **Agent logic:** The system SHALL NOT modify Coder Agent behavior — observation only (except guardrail enforcement).
- **Multi-region:** Initial deployment SHALL target a single AWS region (us-east-1).
- **Third-party observability:** Integration with Datadog, Grafana, or Splunk is deferred to Phase 2.

---

## 9. Open Questions

| # | Question | Owner | Status |
|---|----------|-------|--------|
| 1 | Should guardrail violations block requests or only alert? | Security Lead | Open |
| 2 | What is the acceptable latency budget for guardrail evaluation? | Platform Eng | Resolved (200ms) |
| 3 | Should prompt content be stored in CloudWatch Logs or only in Coder DB? | Compliance | Open |
| 4 | How should cost attribution handle shared/team workspaces? | FinOps | Open |
| 5 | What model routing rules should trigger on cost ceiling breach? | Platform Eng | Open |

---

## 10. Appendix

### 10.1 Glossary

| Term | Definition |
|------|-----------|
| AI Bridge | Coder's HTTP handler that intercepts all AI client requests for governance and telemetry |
| Agent Firewall | Coder feature enforcing process-level network and command isolation |
| AI Gateway | Coder feature providing centralized API key management and LLM audit trails |
| ADOT | AWS Distro for OpenTelemetry — managed collector for traces and metrics |
| EMF | Embedded Metric Format — structured log format for publishing metrics from logs |
| MCP | Model Context Protocol — standard for tool connectivity between AI clients and servers |
| Guardrail | Bedrock feature for filtering, blocking, or alerting on AI input/output patterns |

### 10.2 Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-06-01 | Platform Engineering | Initial requirements document |
