# Agentic AI Observability & Compliance Platform

An **AWS CloudWatch**-integrated observability and governance platform for monitoring AI agent activity in **Coder** workspaces. Leverages Coder's native **AI Bridge** OpenTelemetry instrumentation and **Amazon Bedrock Guardrails** to provide real-time visibility into LLM usage, tool execution, cost accumulation, and security posture across enterprise development teams.

## Problem

Organizations deploying AI coding agents at scale lack unified visibility into agent behavior, token consumption, tool execution patterns, and compliance posture — creating blind spots in cost management, security auditing, and operational governance.

## Solution

A CloudWatch-native observability dashboard with integrated Bedrock Guardrails that:

- **Monitors** — Token usage, invocation latency, tool calls, and reasoning cycles across all AI clients
- **Governs** — Content filters, cost ceilings, tool execution boundaries, and behavioral anomaly detection
- **Audits** — Full prompt/response capture, MCP server interactions, and per-user cost attribution
- **Alerts** — Anomaly detection on token surges, scope creep, and guardrail violations

## Tech Stack

| Layer | Technology |
|-------|------------|
| Telemetry Source | Coder AI Bridge (`aibridge/`) — OTLP traces + Prometheus metrics |
| Trace Collection | AWS Distro for OpenTelemetry (ADOT) Collector |
| Trace Backend | AWS X-Ray |
| Metrics Backend | Amazon CloudWatch (custom namespace: `CoderAIBridge`) |
| Log Analytics | CloudWatch Logs Insights |
| Dashboard | CloudWatch GenAI Observability (prebuilt + custom) |
| Guardrails | Amazon Bedrock Guardrails |
| Alerting | CloudWatch Alarms → SNS → Slack/Email |
| Audit Persistence | Coder `aibridge_*` database tables + CloudTrail |

## Documentation

- [Product Requirements Document](./PRD.md) — Functional and non-functional requirements
- [Technical Specification](./TECHNICAL_SPEC.md) — Architecture, integrations, and implementation details
- [Data Model](./DATA_MODEL.md) — Metrics schemas, trace attributes, and guardrail policies
- [Observability Recommendations](./OBSERVABILITY.md) — Original analysis and dashboard design

## Architecture

```
Coder Platform (EKS via AWS Marketplace)
│
├── AI Bridge (aibridge/)
│     ├── OTLP/gRPC ──────────▶ ADOT Collector (sidecar)
│     │                              ├── Traces ──▶ X-Ray
│     │                              └── Metrics ─▶ CloudWatch
│     │
│     └── Prometheus /metrics ─▶ CloudWatch Agent
│                                    └── EMF ──▶ CoderAIBridge namespace
│
├── Bedrock Guardrails
│     ├── Content Filters (PII, credentials, off-topic)
│     ├── Token Ceilings (per-invocation, per-session)
│     └── Behavioral Anomaly Detection (3σ threshold)
│
└── Agent Firewall
      ├── Network Policy (allowlisted endpoints only)
      ├── Command Blocklist (destructive operations)
      └── Filesystem Isolation (workspace-scoped writes)

AWS CloudWatch GenAI Observability
├── X-Ray Traces (agent spans, tool calls, trace map)
├── Custom Metrics (tokens, latency, errors, circuit breakers)
├── Logs Insights (prompt search, cost queries, anomaly detection)
├── Prebuilt GenAI Dashboard
└── Alarms + SNS Notifications
```

## Getting Started

```bash
# 1. Configure Coder OTLP export
export OTEL_EXPORTER_OTLP_ENDPOINT="http://adot-collector:4317"

# 2. Deploy ADOT Collector sidecar on EKS
kubectl apply -f infrastructure/adot-collector.yaml

# 3. Configure CloudWatch Agent for Prometheus scrape
kubectl apply -f infrastructure/cloudwatch-agent.yaml

# 4. Deploy Bedrock Guardrails
aws bedrock create-guardrail --cli-input-json file://guardrails/content-filter.json

# 5. Create CloudWatch Dashboard
aws cloudwatch put-dashboard --dashboard-name CoderAI-Observability \
  --dashboard-body file://dashboards/main-dashboard.json
```

## Status

**Phase:** Requirements Complete — Ready for Development
