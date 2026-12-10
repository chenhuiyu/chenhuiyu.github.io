---
title: "1.1.2 Customer discovery: from vague goals to acceptance criteria"
date: "2026-12-10"
updated: "2026-12-10"
category: "FDE Interview"
language: "en"
tags:
  - FDE
  - Applied AI
  - System Design
pairKey: "fde-discovery"
slug: "fde-discovery-en"
series: "fde-interview"
seriesOrder: 2
excerpt: "1.1.2 Customer discovery: from vague goals to acceptance criteria"
draft: false
---

[Back to playbook](/blog/fde-interview-playbook-en)

![Business goal → Baseline & slices → Pilot gate → Rollout / stop](/blog/fde/fde-discovery-en.svg)

Conceptual main flow, not a vendor-specific implementation. [Editable Excalidraw source](/blog/fde/fde-discovery-en.excalidraw)

## “We need an AI agent” is not a requirement
Identify users, current workflow, source systems, permissions, error severity and timeline. A support organization may want to reduce handling time rather than maximize chatbot containment.

## Establish a baseline and acceptance agreement
Assume 100,000 monthly tickets, six minutes of human work per ticket and $30 per hour. If the pilot reliably automates 30%, gross theoretical savings are 100000 × 0.3 × 6 / 60 × 30 = $90,000 per month. Subtract model, infrastructure, review and maintenance costs; fixed staffing costs may not actually fall.

| Metric | Illustrative gate, subject to agreement |
| --- | --- |
| Eligible task resolution | ≥ 85% |
| Severe unauthorized action | Zero in test suite; ongoing monitoring |
| P95 latency | ≤ 4 seconds for lookup |
| Escalation rate | Compare by task type against baseline |

Zero observed incidents do not establish zero risk. Cover unusual orders, cross-tenant attempts, policy changes and API failures. Set gates by risk tier.

## Interview structure
Clarify users, baseline and failure costs. Define outcome metrics, constraints and experiment design. Compare a fixed pilot dataset with the baseline; roll out gradually with a rollback path.

**Q: What if the customer cannot define success?**

**A:** I would shadow the current workflow, quantify its baseline, and agree on a measurable pilot with a decision owner. I would propose quality, safety and cost guardrails rather than optimizing a single metric.

Exercise: Design metrics that prevent a chatbot from achieving a deceptively low error rate by refusing every request.

## Further reading

- [Official reference](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)

[Next article: 1.2.1 Enterprise AI architecture: from ingress to models and tools](/blog/fde-enterprise-architecture-en)
