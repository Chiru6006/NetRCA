# Roadmap

Each milestone is independently shippable and demoable.

- [ ] **M1 — Ingestion pipeline**: parse a real log/config dataset into structured events, stored in Postgres
- [ ] **M2 — RAG layer**: embed runbooks + past incidents, working retrieval with citations
- [ ] **M3 — Single-agent RCA**: one agent, one incident type, end-to-end working demo
- [ ] **M4 — Multi-agent orchestration**: LangGraph planner routes to specialist agents
- [ ] **M5 — Eval harness**: golden dataset + metrics + CI integration
- [ ] **M6 — Observability + streaming UI**: SSE token streaming, Langfuse traces, cost dashboard
- [ ] **M7 — Containerization + K8s deploy**: Docker Compose → K8s manifests, CI/CD pipeline
- [ ] **M8 — Polish**: ADRs, README, demo video
