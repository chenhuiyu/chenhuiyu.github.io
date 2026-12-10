---
title: "1.3.2 Prompting, RAG or fine-tuning: what should you choose?"
date: "2026-12-10"
updated: "2026-12-10"
category: "FDE Interview"
language: "en"
tags:
  - FDE
  - Applied AI
  - System Design
pairKey: "fde-rag-or-finetune"
slug: "fde-rag-or-finetune-en"
series: "fde-interview"
seriesOrder: 6
excerpt: "1.3.2 Prompting, RAG or fine-tuning: what should you choose?"
draft: false
---

[Back to playbook](/blog/fde-interview-playbook-en)

![Failure analysis → Missing knowledge? → Behavior gap? → Evaluate intervention](/blog/fde/fde-rag-or-finetune-en.svg)

Conceptual main flow, not a vendor-specific implementation. [Editable Excalidraw source](/blog/fde/fde-rag-or-finetune-en.excalidraw)

## Start with root-cause analysis
A model gives the wrong refund deadline. The cause may be stale policy, failure to follow a clear instruction, incorrect retrieval or a faulty order API. Each requires a different intervention.

| Approach | Use case | Limit |
| --- | --- | --- |
| Prompt / structured output | Instructions, format, examples | No reliable guarantee of facts or authorization |
| RAG | Private, changing, citable knowledge | Limited by retrieval and evidence quality |
| Fine-tuning | Stable task behavior, format, domain distribution | Needs data; not a live knowledge base |
| Tool | Live state, calculation and external actions | Needs interfaces, permissions and recovery |

## A minimal experiment
Freeze 200 fictional policy questions. Compare a baseline prompt with an oracle that supplies the correct evidence. If the oracle improves substantially but normal RAG does not, investigate recall, ACLs and context assembly. If the oracle still fails, examine instructions, model capability or representative supervised data. Keep an independent test set rather than repeatedly tuning on it.

## Engineering trade-offs
Daily-changing policies favor versioned, access-controlled retrieval. Order state must come from an authoritative tool. Only after identifying a persistent behavioral gap should you assess fine-tuning benefits, maintenance and regression risk. These approaches can be combined.

## Interview
**Q: A customer wants to fine-tune a model on internal documents. What do you recommend?**

**A:** I would first identify whether the problem is missing knowledge or inconsistent behavior. For changing facts and citations, I would start with access-controlled retrieval. If a stable behavioral gap remains after controlled experiments, I would consider fine-tuning and measure regressions on held-out data.

Follow-up: Do RAG citations guarantee faithfulness? No. Evaluate evidence consistency and abstain when adequate evidence is missing.

## Further reading

- [Official reference](https://docs.cloud.google.com/architecture/rag-reference-architectures)


