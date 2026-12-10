---
title: "1.2.1 Enterprise AI architecture: from ingress to models and tools"
date: "2026-12-10"
updated: "2026-12-10"
category: "FDE Interview"
language: "en"
tags:
  - FDE
  - Applied AI
  - System Design
pairKey: "fde-enterprise-architecture"
slug: "fde-enterprise-architecture-en"
series: "fde-interview"
seriesOrder: 3
excerpt: "1.2.1 Enterprise AI architecture: from ingress to models and tools"
draft: false
---

[Back to playbook](/blog/fde-interview-playbook-en)

![Client / IAM → Orchestrator → Model + retrieval → Policy / tools](/blog/fde/fde-enterprise-architecture-en.svg)

Conceptual main flow, not a vendor-specific implementation. [Editable Excalidraw source](/blog/fde/fde-enterprise-architecture-en.excalidraw)

## Why not just an LLM API?
A support assistant answers policy questions, looks up orders and initiates refunds. An LLM can generate or select actions, but it cannot be the source of truth for identity, authorization or accounting.

| Layer | Responsibility |
| --- | --- |
| Ingress | Authentication, tenant, rate limits, request ID |
| Orchestration | Session state, routing, timeouts, tool calls |
| Knowledge | Ingestion, retrieval, document ACLs, versions and citations |
| Model | Structured generation, reasoning, model routing |
| Execution | Server-side authorization, approval, idempotency and audit |
| Cross-cutting | Redacted logs, evaluation, tracing and alerts |

## Follow one request
“Can I return my order?” The gateway authenticates the user. The orchestrator identifies intent. The order service returns authorized records, and retrieval finds applicable policy. The model composes an evidence-grounded response. A refund request triggers fresh authorization, eligibility, amount and approval checks. Model output never grants permission.

## Capacity and latency
At 20 requests/second with two seconds mean residence time, steady-state average concurrency is about 40 by Little's Law. This is not peak capacity; load-test tail latency, retries and bursts. Sequential retrieval at 150 ms, model generation at 1,400 ms and a tool at 300 ms total 1,850 ms, before queues and network overhead.

## Interview
**Q: Design an enterprise support assistant.**

**A:** I would separate identity and policy enforcement from probabilistic model decisions, build retrieval and tool interfaces around authoritative systems, and instrument each stage for quality, cost and reliability. Write operations require explicit authorization and idempotency.

Follow-up: What prevents one customer from reading another customer's order? The order service must enforce object-level authorization itself, not rely on a prompt.

## Further reading

- [Official reference](https://docs.cloud.google.com/architecture/rag-reference-architectures)

[Next article: 1.2.2 Workflow or agent? Control flow and trust boundaries](/blog/fde-workflow-boundaries-en)
