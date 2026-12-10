---
title: "1.3.1 Model selection: the quality, cost and latency triangle"
date: "2026-12-10"
updated: "2026-12-10"
category: "FDE Interview"
language: "en"
tags:
  - FDE
  - Applied AI
  - System Design
pairKey: "fde-model-selection"
slug: "fde-model-selection-en"
series: "fde-interview"
seriesOrder: 5
excerpt: "1.3.1 Model selection: the quality, cost and latency triangle"
draft: false
---

[Back to playbook](/blog/fde-interview-playbook-en)

![Task benchmark → Candidate models → Quality / cost / latency → Route or reject](/blog/fde/fde-model-selection-en.svg)

Conceptual main flow, not a vendor-specific implementation. [Editable Excalidraw source](/blog/fde/fde-model-selection-en.excalidraw)

## Start with the task, not the model
Intent classification, policy reasoning, multimodal documents and structured tool arguments require different capabilities. Build representative evaluation slices by language, difficulty, context length and risk instead of relying on a generic leaderboard.

## A worked example
The following rates and results are fictional, not vendor prices.

| Model | Success | Cost/request | P95 |
| --- | --- | --- | --- |
| Small | 84% | $0.002 | 0.8 s |
| Large | 94% | $0.015 | 2.8 s |

Routing 25% of requests to Large and the remainder to Small yields average model cost 0.75 × 0.002 + 0.25 × 0.015 = $0.00525. Do not average the aggregate success rates directly: routing changes each model's task distribution. P95 latency also cannot be linearly averaged.

## Routing strategy
Use rules or a classifier for simple cases and reserve a stronger model for harder requests. A fallback that invokes Small then Large incurs both calls' costs and latency. Measure router mistakes and fallback frequency.

## Interview
**Q: How would you choose between a small and a large model?**

**A:** I would benchmark both on representative slices, set non-negotiable safety and quality gates, then optimize cost and latency among eligible options. I would validate routing and fallback end to end, not extrapolate from aggregate benchmark scores.

Exercise: If Large handles difficult requests exclusively, how would you build an evaluation set to estimate deployed cost and quality?

## Further reading

- [Official reference](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)

[Next article: 1.3.2 Prompting, RAG or fine-tuning: what should you choose?](/blog/fde-rag-or-finetune-en)
