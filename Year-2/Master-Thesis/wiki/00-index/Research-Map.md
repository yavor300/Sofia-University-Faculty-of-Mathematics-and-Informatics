---
type: index
title: Research Map
status: ai-draft
updated: 2026-12-15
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
  GM[G-Memory - емпирично изследване на памет] --> L
  GM --> HM[Йерархична колективна памет]
  HM --> M
  HM --> E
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
| [[Zhang-2025-G-Memory]] | [[Hierarchical-Multi-Agent-Memory]], [[Organizational-Memory]], [[Agent-Memory]], [[Shared-Memory]], [[Agent-Coordination]], [[Controlled-Self-Improvement]], [[Agent-Evaluation]] |

Двата обзора подкрепят работната дефиниция на [[Organizational-Memory]]; SRC-004 добавя продуктово описание на памет с различни обхвати. Нито една архитектурна схема сама по себе си не доказва експерименталната полза от управлението на паметта.

SRC-005 добавя първични експерименти за повторна употреба на колективен опит. Йерархията на паметта е независима от топологията на приемащия екип; връзките към подкрепящи епизоди и извличането според ролята са реализирани механизми, а ревизията на доказателствата и контролираното приемане остават предложени разширения. [[Zhang-2025-G-Memory]] записва съобщените резултати и ограниченията им.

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
| Йерархична памет и управление | Могат ли поуките да запазят полезността си при обезсилване на остаряла или повредена подкрепа? | [[Research-Gaps#G9 — Управление на йерархична памет при променящи се доказателства]] |

The evidence and proposed experiments for each question are in [[Research-Gaps]]. Read [[Multi-Agent-Research-Comparison]] for differences in source scope and [[Evidence-and-Uncertainties]] for unresolved issues.

# Return and Maintenance

[[Home]] · [[Research-Workflow]] · [[Processing-Report-2026-11-12]]

Допълнението от 2026-12-02 е описано в [[Processing-Report-2026-12-02]]. [[ReReview-Proposals-2026-12-02]] съдържа предложенията към прегледаните понятия. За SRC-001/002 остава отворена проверката на променените файлови отпечатъци; старите връзки са историческа навигация, не потвърждение за еквивалентност на версиите.

Допълнение от 2026-12-11: [[Processing-Report-2026-12-11]] и [[ReReview-Proposals-2026-12-11]].

2026-12-15: [[Processing-Report-2026-12-15]] и [[ReReview-Proposals-2026-12-15]]. Текущото сканиране открива несъответствия в отпечатъците на SRC-001/002/003; по-старите анализи остават исторически до съпоставка на версиите. [[Evidence-and-Uncertainties]].
