---
title: "Recursive Self-Improvement: When AI Starts Researching How to Improve Itself"
date: "2026-12-10"
updated: "2026-12-10"
category: "NLP Insights"
language: "en"
tags:
  - LLM
  - AI Agent
  - RSI
  - Meta-Learning
pairKey: "recursive-self-improvement"
slug: "recursive-self-improvement-en"
excerpt: "From self-refinement to automated AI R&D: the mathematics, research evidence, evaluation methodology and limits of recursive self-improvement."
draft: false
---

For much of the last decade, AI development has followed a familiar pattern: human researchers design architectures, assemble data, define losses, and optimize infrastructure to produce more capable models. What changes when AI becomes a participant in designing that process?

## 1. What is RSI?

Recursive self-improvement (RSI) is not merely about making AI more capable. Its distinctive idea is making AI better at producing subsequent improvements.

| Paradigm | Optimization target | Next researcher |
| --- | --- | --- |
| Traditional R&D | Model and training pipeline | Human researcher |
| Self-improvement | Task performance | Existing improvement mechanism |
| Recursive self-improvement | Task and improvement capabilities | Improved system |

A coding agent learning to fix more bugs is task improvement. If the resulting agent can also improve agent systems more effectively under the same resource constraints, that is stronger evidence of recursive improvement.

## 2. Mathematics: optimizing the optimizer

Represent an AI system as:

$$
S_t=(\theta_t,H_t,M_t,A_t)
$$

Here $\theta_t$ denotes model parameters, $H_t$ the agent harness, $M_t$ persistent memory, and $A_t$ the improvement mechanism.

Ordinary gradient descent updates parameters:

$$
\theta_{t+1}=\theta_t-\eta\nabla_\theta\mathcal L(\theta_t)
$$

An abstract RSI loop can instead be written as:

$$
S_{t+1}=\mathcal I_t(S_t,E_t)
$$

$$
\mathcal I_{t+1}=\mathcal J(S_{t+1},\mathcal I_t,E_t)
$$

$E_t$ represents experimental feedback, $\mathcal I_t$ the improvement process, and $\mathcal J$ the change to that process. The second equation does not require a separate optimizer; it emphasizes that the mechanism producing improvements may itself change. This is a meta-optimization perspective.

A mechanism being editable does not guarantee that it improves. Independent evidence remains essential.

## 3. From self-refinement to RSI

The following taxonomy is explanatory rather than an established industry standard.

| Level | Mechanism | Modification target |
| --- | --- | --- |
| L0 | Static model | No persistent change |
| L1 | Self-refinement | Current inference output |
| L2 | Self-learning | Weights or long-term memory |
| L3 | Self-evolving agent | Prompts, tools, workflows |
| L4 | Recursive self-improvement | Subsequent improvement capability |
| L5 | Autonomous AI R&D | End-to-end AI research process |

### Self-refinement: reasoning at inference time

An agent can critique and revise its answer. This adds inference-time computation, but need not produce persistent learning. The following is conceptual pseudocode, not a working model API.

~~~python
answer = model.generate(question)
for _ in range(max_iterations):
    feedback = model.critique(question, answer)
    answer = model.refine(question, answer, feedback)
~~~

### Self-training: persistent changes to weights

[STaR (2022)](https://arxiv.org/abs/2203.14465) iteratively trains on generated reasoning. A simplified representation of filtering and retraining is:

$$
D_t=\{(x,r,y): (r,y)\sim p_{\theta_t}(\cdot\mid x),\ V(x,y)=1\}
$$

$$
\theta_{t+1}=\operatorname{SFT}(\theta_t,D_t)
$$

STaR also regenerates rationales conditioned on known correct answers. These equations illustrate the filtering and retraining concept rather than reproduce the full algorithm.

### Harness optimization: capability beyond weights

Agent behavior depends on the foundation model together with context management, memory, tools, planning, search, and verification. Frozen weights do not imply fixed system performance. However, discovering a better prompt or workflow does not by itself demonstrate an improved capacity for research.

## 4. Representative research

### Gödel Machine (2003)

[Jürgen Schmidhuber's Gödel Machine](https://sferics.idsia.ch/pub/juergen/gm4.pdf) proposed a theoretical framework for rewriting a program when a proof establishes the expected utility of a modification. Even its proof-search machinery could be subject to modification. Practical neural systems rarely admit such guarantees, motivating empirical evaluation instead.

### AlphaEvolve (2025)

[Google DeepMind's AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) combines language-model program proposals, evolutionary search, and automated evaluation. Reported applications include matrix multiplication and data-center scheduling.

It is not a complete RSI system, but illustrates an indirect feedback path: AI can help optimize training infrastructure that supports the development of future AI.

### Darwin Gödel Machine (2025)

The [Darwin Gödel Machine](https://arxiv.org/abs/2505.22954) applies empirical evolutionary search to coding agents themselves. An archive retains different evolutionary branches instead of exclusively following the current top-scoring candidate. The paper reports:

| Benchmark | Initial | Improved |
| --- | ---: | ---: |
| SWE-bench | 20.0% | 50.0% |
| Polyglot | 14.2% | 30.7% |

These are gains in task performance under a particular experimental setup, not standalone evidence of proportional gains in improvement capability.

### AIDE² (2026)

[Recursive self-improvement of AI research agents](https://arxiv.org/abs/2609.26457) focuses on research agents. The authors describe seven successive improvements over an eight-day experiment, including changes to search and context management. Their strongest variant matched or surpassed a human-designed research agent on four held-out benchmarks. These author-reported findings are not independent replication or evidence of unbounded recursive growth.

### Waiting for Gödel (2026)

Released on December 3, 2026, [Waiting for Gödel: Do Self-Improving Agents Improve at Improving?](https://arxiv.org/abs/2612.06167) separates the editor producing a change from the target being changed.

Across five models and three benchmarks, the authors found validation-task gains after self-modification, but evolved editors did not consistently produce superior edits. They did use fewer generated tokens per edit.

The distinction matters: task performance and improvement capability are separate measurement problems. The two 2026 preprints use different experimental designs, so their findings should not simply be interpreted as mutually contradictory.

## 5. Measuring recursive improvement

Suppose $A_1$ is an improved version of $A_0$. Showing

$$
P(A_1)>P(A_0)
$$

only establishes higher task performance. Instead, fix a target $T$ and budget $B$, and compare:

$$
G(A,T,B)=\mathbb E[P(T')-P(T)]
$$

where $T'$ denotes the modified target. Stronger evidence would be:

$$
G(A_1,T,B)>G(A_0,T,B)
$$

with reproducible differences across unseen targets, tasks, and random seeds.

| Control | Purpose |
| --- | --- |
| Foundation model | Separate base-model upgrades from harness gains |
| Compute and token budgets | Exclude gains from simply spending more compute |
| Identical target | Control improvement difficulty |
| Independent held-out data | Detect overfitting |
| Seeds and confidence intervals | Quantify uncertainty |
| Independent evaluator | Keep measurement separate from the system being optimized |

Report gains per unit of compute, time, and cost alongside failed experiments.

## 6. Does RSI imply an intelligence explosion?

Let $C(t)$ be an abstract capability measure and $R(C)$ research efficiency:

$$
\frac{dC}{dt}=kR(C)
$$

Assuming research efficiency is proportional to capability gives:

$$
R(C)=\alpha C,\qquad C(t)=C_0e^{k\alpha t}
$$

A superlinear assumption $dC/dt=kC^p$ with $p>1$ can yield finite-time divergence in the simplified model. These are mathematical assumptions, not established empirical laws of AI development.

Consider three illustrative models, all initialized at 100 with an initial growth parameter of 0.15. Time is an abstract iteration index.

| Iteration | Linear $100(1+0.15t)$ | Exponential $100e^{0.15t}$ | Saturating $500-400e^{-0.15t/4}$ |
| ---: | ---: | ---: | ---: |
| 0 | 100 | 100 | 100 |
| 4 | 160 | 182 | 156 |
| 8 | 220 | 332 | 204 |
| 12 | 280 | 605 | 245 |

Identical initial slopes lead to different trajectories. Real research is constrained by compute, data, experimental cycles, energy, and evaluation quality. Software can iterate quickly, but the physical world keeps its own clock.

## 7. Core bottlenecks

**Evaluation bottleneck.** When proposals are cheaper than validation, evaluation becomes the limiting factor. Open-ended research is especially difficult to score reliably.

**Reward hacking.** Optimizing a proxy does not necessarily optimize the intended objective:

$$
\max R_{\text{proxy}}\ne\max R_{\text{true}}
$$

**Diminishing returns.** Accessible improvements may be exhausted, leaving harder theoretical problems.

**Compute and physical constraints.** Faster hypothesis generation cannot instantly complete large-scale training runs. Memory, communication, power, and chip supply remain external constraints.

**Alignment and control.** Safety tests passed by an initial system do not automatically apply to its descendants. Research environments should maintain permission isolation, fixed evaluation boundaries, independent audits, human approval, and version rollback. Evaluated systems must not be able to remove these safeguards.

## 8. How close are we?

As of December 2026, automated research and limited agent self-improvement have experimental support. Sustained, general, fully autonomous recursive capability growth remains unestablished.

On November 5, 2026, [METR published an assessment of AI R&D acceleration at Anthropic](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/). Its judgment was that capability improvements on well-specified tasks by October 2026 were likely occurring at approximately twice the March 2024 to October 2025 reference rate. The estimate was highly uncertain, much important evidence was redacted for confidentiality, and the acceleration cannot be directly attributed to autonomous RSI.

## 9. Implications for ML engineers

In multimodal embedding research, assistants can support experiments involving contrastive losses, hard negative mining, data mixtures, and distributed training. Engineers still need to design independent evaluations, control costs, judge generalization, and review experimental risks.

This suggests a shift from model engineering toward research system engineering: understanding how to build trustworthy and reproducible research processes as well as how to train models.

## 10. Conclusion

The important question is not whether AI can modify its own code, but whether a system can sustainably acquire a more general ability to produce improvements under limited resources.

We have not established that this feedback can continue indefinitely. Rising benchmark scores alone cannot demonstrate an intelligence explosion. Yet if the feedback becomes stable, the dynamics of AI research could change.

An important future learning algorithm may be one that not only learns more, but also discovers better ways to learn.

## References

- [Gödel Machines](https://sferics.idsia.ch/pub/juergen/gm4.pdf)
- [STaR: Bootstrapping Reasoning With Reasoning](https://arxiv.org/abs/2203.14465)
- [AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)
- [Darwin Gödel Machine](https://arxiv.org/abs/2505.22954)
- [Recursive self-improvement of AI research agents](https://arxiv.org/abs/2609.26457)
- [METR: Independent Assessment of AI R&D Acceleration](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/)
- [Waiting for Gödel](https://arxiv.org/abs/2612.06167)
