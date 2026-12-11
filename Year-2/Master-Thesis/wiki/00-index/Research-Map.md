---
type: index
title: Research Map
status: ai-draft
updated: 2026-12-11
reading_status: unread
---

# Research Map

The following navigation is an **analyst organization of the knowledge base**, not a causal model or measured graph.

```mermaid
flowchart LR
  A[Cross-domain agent review] --> L[Literature notes]
  Z[Orchestration survey] --> L
  W[VulAgent — емпирично изследване] --> L
  W --> H[Проверка на хипотези]
  P[LangChain — индустриален white paper] --> L
  P --> PA[Устойчиво действащи агенти]
  PA --> M
  PA --> E
  H --> E
  L --> C[Agent and coordination concepts]
  L --> M[Memory and improvement concepts]
  L --> E[Evaluation and reliability concepts]
  C --> X[Cross-paper comparison]
  M --> X
  E --> X
  X --> G[Candidate research gaps]
  G --> V[Primary-source review and experiments]
```

# Literature to Concepts

| Literature | Principal connections |
| --- | --- |
| [[Alaanzy-2026-Autonomous-Agents-Review]] | [[Autonomous-AI-Agents]], [[Multi-Agent-Systems]], [[Agent-Memory]], [[Agent-Coordination]], [[Agent-Evaluation]] |
| [[Zhu-2026-Multi-Agent-Orchestration]] | [[Agent-Orchestration]], [[Agent-Communication]], [[Agent-Interoperability]], [[Shared-Memory]], [[Controlled-Self-Improvement]], [[Reliability-and-Fault-Tolerance]] |
| [[Wang-2026-VulAgent]] | [[Hypothesis-Validation]], [[Multi-Agent-Systems]], [[Agent-Orchestration]], [[Agent-Coordination]], [[Agent-Communication]], [[Agent-Evaluation]] |
| [[Runkle-2026-Building-Persistent-Agents]] | [[Persistent-Agents]], [[Agent-Orchestration]], [[Agent-Memory]], [[Organizational-Memory]], [[Controlled-Self-Improvement]], [[Reliability-and-Fault-Tolerance]], [[Agent-Evaluation]] |

Двата обзора подкрепят работната дефиниция на [[Organizational-Memory]]; SRC-004 добавя продуктово описание на памет с различни обхвати. Нито една архитектурна схема сама по себе си не доказва експерименталната полза от управлението на паметта.

# Concepts to Research Questions

| Concept cluster | Comparison question | Candidate gap |
| --- | --- | --- |
| Orchestration and interoperability | Which task semantics survive a runtime boundary? | [[Research-Gaps#G1 — Cross-Framework Orchestration Semantics]] |
| Memory and organizational knowledge | What survives agent/session replacement and remains trustworthy? | [[Research-Gaps#G2 — Persistent Organizational Memory]] |
| Communication and shared memory | Can different agents interpret and revise the same artifact consistently? | [[Research-Gaps#G3 — Knowledge Sharing Between Heterogeneous Agents]] |
| Controlled improvement | How are beneficial changes admitted without unacceptable regressions? | [[Research-Gaps#G4 — Controlled Evolution of Agent Capabilities]] |
| Reliability and persistence | What happens when execution stops between an effect and its acknowledgement? | [[Research-Gaps#G5 — Reliable Task Handoffs and Resumption]] |
| Evaluation and provenance | Can the measurements distinguish missing telemetry from successful behavior? | [[Research-Gaps#G6 — Validation and Auditability Across Changing Teams]] |
| Проверка и актуалност на знанието | Как се преоценява решение, когато неговите предпоставки или доказателства се променят? | [[Research-Gaps#G7 — Проверка на хипотези и актуалност на организационната памет]] |
| Права и отложено изпълнение | Остава ли разрешено действие след промяна на правата или възобновяване в друга среда? | [[Research-Gaps#G8 — Права и отложени действия при устойчиво изпълнение]] |

The evidence and proposed experiments for each question are in [[Research-Gaps]]. Read [[Multi-Agent-Research-Comparison]] for differences in source scope and [[Evidence-and-Uncertainties]] for unresolved issues.

# Return and Maintenance

[[Home]] · [[Research-Workflow]] · [[Processing-Report-2026-11-12]]

Допълнението от 2026-12-02 е описано в [[Processing-Report-2026-12-02]]. [[ReReview-Proposals-2026-12-02]] съдържа предложенията към прегледаните понятия. За SRC-001/002 остава отворена проверката на променените файлови отпечатъци; старите връзки са историческа навигация, не потвърждение за еквивалентност на версиите.

Допълнение от 2026-12-11: [[Processing-Report-2026-12-11]] и [[ReReview-Proposals-2026-12-11]].
