---
type: index
title: Начало — Knowledge Base за магистърската теза
aliases:
  - Master Thesis Research Knowledge Base
  - Research Map
status: ai-draft
reading_status: unread
updated: 2026-12-17
---

> [!abstract] Тема
> **Управление и оркестрация на хетерогенни автономни AI агенти с организационна памет и контролирано самоусъвършенстване.**
> Задание: [MasterThesisAssignment](../../docs/MasterThesisAssignment.md) · [PreMasterThesisAssignment](../../docs/PreMasterThesisAssignment.md)

Отвори `Year-2/Master-Thesis` като Obsidian vault. Път през базата: **литература → понятия → сравнение → празноти**. Преди да преизползваш числа, виж [[Evidence-and-Uncertainties]] — три PDF файла се различават от анализираните версии.

# Карта

```mermaid
flowchart LR
  A[Ala’anzy 2026 — обзор] --> C[Понятия за агенти и координация]
  Z[Zhu 2026 — обзор на оркестрацията] --> C
  W[VulAgent — емпирично] --> H[Проверка на хипотези]
  P[Runkle 2026 — white paper] --> PA[Устойчиви агенти]
  GM[G-Memory — емпирично] --> HM[Йерархична памет]
  A --> M[Памет и самоусъвършенстване]
  Z --> M
  PA --> M
  HM --> M
  H --> E[Оценяване и надеждност]
  PA --> E
  C --> X[Сравнение на източниците]
  M --> X
  E --> X
  X --> G[Изследователски празноти G1–G9]
```

# Литература

| ID | Бележка | Вид | Ключ | Основни понятия |
| --- | --- | --- | --- | --- |
| SRC-001 | [[Alaanzy-2026-Autonomous-Agents-Review]] | обзор, Article in Press | `alaanzy2026autonomous` | [[Autonomous-AI-Agents]], [[Multi-Agent-Systems]], [[Agent-Memory]], [[Agent-Coordination]], [[Agent-Evaluation]] |
| SRC-002 | [[Zhu-2026-Multi-Agent-Orchestration]] | обзор, Future Internet | `zhu2026orchestration` | [[Agent-Orchestration]], [[Agent-Communication]], [[Agent-Interoperability]], [[Shared-Memory]], [[Controlled-Self-Improvement]], [[Reliability-and-Fault-Tolerance]] |
| SRC-003 | [[Wang-2026-VulAgent]] | емпирично, Findings of ACL | `wang2026vulagent` | [[Hypothesis-Validation]], [[Multi-Agent-Systems]], [[Agent-Orchestration]], [[Agent-Evaluation]] |
| SRC-004 | [[Runkle-2026-Building-Persistent-Agents]] | индустриален white paper | `runkle2026persistent` | [[Persistent-Agents]], [[Agent-Memory]], [[Organizational-Memory]], [[Reliability-and-Fault-Tolerance]] |
| SRC-005 | [[Zhang-2025-G-Memory]] | емпирично, arXiv preprint | `zhang2025gmemory` | [[Hierarchical-Multi-Agent-Memory]], [[Organizational-Memory]], [[Shared-Memory]], [[Controlled-Self-Improvement]] |

Библиография: [library.bib](../../references/library.bib) · Произход и хешове: [source-manifest.json](../../references/source-manifest.json)

# Понятия

| Група | Бележки |
| --- | --- |
| Основи | [[Autonomous-AI-Agents]] · [[Multi-Agent-Systems]] |
| Колективно изпълнение | [[Agent-Orchestration]] · [[Agent-Coordination]] · [[Agent-Communication]] · [[Agent-Interoperability]] |
| Памет и знание | [[Agent-Memory]] · [[Shared-Memory]] · [[Organizational-Memory]] · [[Hierarchical-Multi-Agent-Memory]] |
| Работа във времето | [[Persistent-Agents]] |
| Подобряване и оценка | [[Controlled-Self-Improvement]] · [[Hypothesis-Validation]] · [[Agent-Evaluation]] · [[Reliability-and-Fault-Tolerance]] |

Бележките с `[!todo]` блок съдържат предложени допълнения, които чакат твоя преглед.

# Изследователски въпроси

| Група понятия | Въпрос | Празнота |
| --- | --- | --- |
| Оркестрация и съвместимост | Каква семантика на задачата оцелява при преминаване между среди за изпълнение? | [[Research-Gaps#G1 — Семантика на оркестрацията между рамки\|G1]] |
| Организационна памет | Какво оцелява при смяна на агент/сесия и остава надеждно? | [[Research-Gaps#G2 — Устойчива организационна памет\|G2]] |
| Комуникация и споделена памет | Могат ли различни агенти да тълкуват и ревизират един артефакт последователно? | [[Research-Gaps#G3 — Споделяне на знание между хетерогенни агенти\|G3]] |
| Контролирано подобряване | Как полезните промени се приемат без неприемливи регресии? | [[Research-Gaps#G4 — Контролирана еволюция на агентните възможности\|G4]] |
| Надеждност и устойчивост | Какво става, когато изпълнението спре между ефекта и потвърждението му? | [[Research-Gaps#G5 — Надеждно предаване и възобновяване на задачи\|G5]] |
| Оценка и произход | Различават ли измерванията липсваща телеметрия от успешно поведение? | [[Research-Gaps#G6 — Валидиране и одитируемост при променящи се екипи\|G6]] |
| Проверка и актуалност | Как се преоценява решение, когато предпоставките му се променят? | [[Research-Gaps#G7 — Проверка на хипотези и актуалност на организационната памет\|G7]] |
| Права и отложено изпълнение | Остава ли действие разрешено след промяна на правата или в друга среда? | [[Research-Gaps#G8 — Права и отложени действия при устойчиво изпълнение\|G8]] |
| Йерархична памет | Запазват ли поуките полезността си при обезсилване на остаряла подкрепа? | [[Research-Gaps#G9 — Управление на йерархична памет при променящи се доказателства\|G9]] |

Синтез: [[Multi-Agent-Research-Comparison]] → [[Research-Gaps]]. Празнотите са хипотези за проверка, не установени празноти в цялата област.

# Работа с базата

- [Въпроси и отговори](../../outputs/qa/index.md) — запазени отговори на изследователски въпроси.
- [[Research-Workflow]] — как се добавя нов източник, проверки и дневник на промените.
- [[Evidence-and-Uncertainties]] — версии на източниците и отворени неопределености.
