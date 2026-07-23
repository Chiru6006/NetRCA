# Architecture

## Overview
```
React UI ──▶ FastAPI Gateway ──▶ LangGraph Orchestrator
   ▲            │                       │
   └────────────┘          ┌────────────┼────────────────┐
                            ▼            ▼                ▼
                      PostgreSQL      Redis          Qdrant (RAG:
                      (incidents,   (session,        runbooks, past
                       audit log)    cache)            incidents)
                                                          │
                                              Log/Config Ingestion
                                              (syslog, SNMP, config
                                               snapshots)

Observability: OpenTelemetry + Langfuse traces on every LLM call,
tool call, and cost event.
```

## Agents
| Agent | Responsibility |
|---|---|
| Planner | Routes incident to relevant specialist agents |
| Log Analysis | Parses syslog/SNMP, extracts anomalies and timing |
| Config Diff | Compares current vs last-known-good config, flags drift |
| Retriever (RAG) | Pulls similar past incidents and runbook excerpts |
| RCA Synthesis | Combines evidence into ranked, cited hypotheses |
| Report Writer | Drafts the incident report in structured format |

## Deployment
- Local dev: Docker Compose
- Prod-like: Kubernetes manifests (`infra/k8s`)
- CI/CD: GitHub Actions — lint, unit tests, eval suite, build/push image

## Design Decisions
See [ADRs](ADRs/) for rationale on each major choice (data store selection, agent framework, eval methodology, etc). Add one ADR per significant decision as the project develops.
