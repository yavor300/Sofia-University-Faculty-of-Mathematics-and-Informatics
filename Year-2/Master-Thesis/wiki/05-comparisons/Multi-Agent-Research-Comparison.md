---
type: comparison
title: Multi-Agent Research Comparison
status: ai-draft
updated: 2026-12-15
source_ids:
  - SRC-001
  - SRC-002
  - SRC-003
  - SRC-004
  - SRC-005
reading_status: unread
---

# Scope and Evidence Boundary

**Актуален обхват (2026-12-15):** пет източника с различен вид доказателства. Първоначалната матрица запазва сравнението A/Z; датираните допълнения добавят VulAgent, индустриалния white paper и [[Zhang-2025-G-Memory]]. Последното сканиране открива нерешени несъответствия в отпечатъците на PDF файловете за SRC-001, SRC-002 и SRC-003. Предишните им анализи остават исторически до съпоставка на версиите; добавянето на G-Memory не ги валидира повторно.

This comparison covers [[Alaanzy-2026-Autonomous-Agents-Review]] (`SRC-001`, A) and [[Zhu-2026-Multi-Agent-Orchestration]] (`SRC-002`, Z). They are not independent replications of the same system. “Not evaluated” below means not demonstrated in these supplied papers, not an absent capability of the underlying technology. See [[Evidence-and-Uncertainties]] for conflicts and extraction qualifications.

# Comparison Matrix

| Dimension | Ala’anzy et al. | Zhu et al. | Thesis interpretation |
| --- | --- | --- | --- |
| Research scope | Cross-domain architecture, capabilities and evaluation; reported 107 original studies plus contextual sources (pp. 9–11, 16–18). | Structured narrative orchestration survey with public-trace reanalysis and a small live illustration (pp. 5–7, 37–40, 54–56). | Use A for component vocabulary and Z for operational distinctions; do not pool their corpora as disjoint evidence. |
| Agent architecture | Profile, memory, planning, action and security are conceptual responsibilities (pp. 6, 13, 16). | Stateful graphs, roles, conversations, handoffs, artifacts and compiled pipelines are organizing abstractions (pp. 14–22). | Map each runtime’s responsibilities before designing adapters. |
| Orchestration approaches | Centralized, decentralized and hybrid authority (pp. 14–15). | Centralized, decentralized and hierarchical topology, independently static/adaptive (pp. 8–13). | Hybrid and adaptive are different properties. |
| Coordination strategies | Role specialization, negotiation, semantic and structured coordination (pp. 15, 20). | Task allocation, dependencies, recruitment and learned connectivity (pp. 5, 20, 28–29, 47–49). | Separate workflow execution from changes to the organization. |
| Memory management | Implicit, explicit and cross-episode agentic memory; update-validation concerns (pp. 19–20). | Shared/private state, checkpoints, sessions, roster/policy persistence and memory–coordination coupling (pp. 27–28, 47–48). | Distinguish task state from organizational knowledge and policy versions. |
| Communication protocols | General discussion of structured coordination and tool integration (pp. 15, 19–20). | Detailed historical MCP/A2A/ANP comparison and bridging discussion (pp. 22–27, 44). | Protocol scope helps design interfaces; verify current versions before implementation. |
| Agent interoperability | Notes inconsistent integration across frameworks (p. 19). | Examines capability discovery, task lifecycles and trust-boundary translation (pp. 23–28, 44). | Test semantics and recovery, not only transport exchange. |
| Reliability and fault tolerance | Compound uncertainty, distribution shift, limited deployment validation (pp. 28–31). | Failure layers, recovery controls, side-effect limits and small perturbation experiment (pp. 21, 29–31, 55–56). | A checkpoint and a retry do not by themselves provide exactly-once external effects. |
| Controlled self-improvement | Memory revision and learning; stability after repeated updates is underexamined (pp. 19–20). | Existing prompt/topology evolution, recruitment, transfer and continual learning methods (pp. 20, 47–49). | Investigate admission criteria, regression checks and rollback; self-evolution itself is prior work. |
| Evaluation | Six conceptual dimensions; no independent validation of the synthesis (pp. 17–18, 29–30). | Six different process/resource dimensions, three text-derived measures and three live telemetry measures across separate studies (pp. 35–40, 54–56). | Combine dimensions only through explicit definitions and a new evaluation protocol. |
| Research limitations | Search terminology, English/indexing, manual selection and secondary unreplicated results (pp. 29–30). | Approximate selection flow, single reviewer, proxy bias, heterogeneous benchmarks and simple tasks (pp. 6, 14, 38–40, 56). | Treat both as maps to primary literature, not proof of global novelty. |

Source attribution for all A cells: [@alaanzy2026autonomous, PDF §§3–10, pages specified in cells]. Source attribution for all Z cells: [@zhu2026orchestration, PDF §§3–10, Appendix B, pages specified in cells]. The last column is analyst synthesis.

# Evaluation Framework Crosswalk

| Evaluation concern | A: Table 8, pp. 17–18 | Z: Eqs. 1–6, pp. 35–36 | Interpretation |
| --- | --- | --- | --- |
| Task outcome | Task performance | Task performance | Requires matched tasks and success definitions. |
| Resource use | Efficiency | Coordination efficiency, scalability, cost efficiency | Z separates several mechanisms; cost/attempt is not cost/success. |
| Output quality | Quality | Partly represented in task scoring | No one-to-one correspondence. |
| Failure response | Robustness | Perturbed/baseline success | A conceptual label and a particular ratio are not equivalent protocols. |
| Safety | Explicit dimension | Discussed in threat analysis; not a separate metric in the six | Off-plan behavior cannot stand in for safety violations. |
| Interpretability | Explicit dimension | Process traces and emergent-behavior discussion | Trace availability is not a demonstration of causal explanation. |
| Emergent interaction | Discussed in collaboration | Off-plan message fraction, with retry density used as a proxy | Planned-edge violations and retry words measure different constructs. |

[@alaanzy2026autonomous, PDF pp. 17–18, 20, 29; A06, A08; @zhu2026orchestration, PDF pp. 29–31, 35–40; Z06, Z09]

# Shared Support and Differences

**Both support, at review level:** explicit attention to coordination, persistent information, evaluation beyond raw accuracy, and limits to comparing heterogeneous benchmark results. Agreement between two reviews is not independent experimental confirmation because their underlying literature may overlap. [@alaanzy2026autonomous, PDF pp. 19–20, 28–31; @zhu2026orchestration, PDF pp. 27–35]

**Detailed in only one of these texts:** A supplies a ten-domain capability map and an explicit security responsibility in its five-module architecture. Z supplies a layered protocol comparison, topology-by-adaptivity definitions, public-trace proxies, and a live perturbation harness. This is a difference of coverage, not proof that either framework cannot represent the other’s concerns. [@alaanzy2026autonomous, PDF pp. 13, 16–18; @zhu2026orchestration, PDF pp. 8–13, 22–27, 37–40, 54–56]

**Tension requiring preservation:** A emphasizes a lack of cross-domain benchmarks, while Z discusses limited cross-domain transfer evaluations and continual topology adaptation. These statements concern different scopes: existence of particular transfer experiments does not establish a widely adopted benchmark suite. Likewise Z’s §10.6 concerns six selected self-evolving systems, while §10.8 discusses additional systems. Avoid flattening either into “no transfer research exists.” [@alaanzy2026autonomous, PDF pp. 17–18, 28; @zhu2026orchestration, PDF pp. 47–49]

# What Has Not Been Demonstrated Here

Neither paper reports an end-to-end experiment combining heterogeneous runtimes, governed organizational knowledge, controlled policy promotion and reliable cross-session recovery in one implementation. A explicitly leaves its synthesis unvalidated; Z explicitly separates its trace and telemetry studies and defers cross-session tests. This corpus-bounded observation motivates [[Research-Gaps]]; it is not a field-wide novelty claim. [@alaanzy2026autonomous, PDF pp. 29–30; @zhu2026orchestration, PDF pp. 35, 37–38, 47–48]

# Implications for the Thesis

**Proposed synthesis:** begin with a fixed orchestrator, two different agent runtimes and versioned task/artifact contracts. Add organizational knowledge as a separately governed resource. Test one form of controlled update only after basic handoff and restart behavior is measurable. This provides separable experimental factors rather than attributing every improvement to a complete architecture.

Related: [[Agent-Orchestration]], [[Organizational-Memory]], [[Agent-Interoperability]], [[Controlled-Self-Improvement]], [[Agent-Evaluation]], [[Research-Gaps]].

# Допълнение: VulAgent като първично емпирично изследване

От 2026-12-02 сравнението включва [[Wang-2026-VulAgent]] (`SRC-003`, V). Предходните раздели A/Z са запазен синтез от 2026-11-12. Техните текущи PDF отпечатъци се различават от регистрираните; старите странични позовавания изискват съпоставка на версиите. Новият източник не е независимо потвърждение на числовите резултати в обзорите.

| Измерение | A/Z: запазен обзорен контекст | V: конкретна реализация и доказателства | Значение за тезата — аналитична интерпретация |
| --- | --- | --- | --- |
| Обхват | Широки архитектурни и оркестрационни класификации, виж предходната матрица. | Откриване на уязвимости върху PrimeVul/SVEN, с. 5–9. | Различаваме обзорна аргументация от първичен експеримент. |
| Архитектура | Модули, роли, графи и зависимости. | MetaAgent, анализатори, агрегатор, планировчик и два валидиращи етапа, с. 3–5. | Конкретен пример за разделени отговорности. |
| Оркестрация | Топология и адаптивност като различни оси. | Централна последователност с избор на анализатори според функцията, с. 3, 15, 17. | Изборът по време на изпълнение не доказва самообучение. |
| Координация | Разпределяне, роли, зависимости и обучаеми връзки. | Зависимости чрез предаване на сигнали, предпоставки и решения; няма отделно обучение на координационна политика, с. 3–5, 17–19. | Различаваме използването на обучен LLM от обучение на политиката за съвместна работа. |
| Памет | Задачно състояние, споделена и устойчива памет. | Извличане на програмен контекст; не е оценена памет между задачи, с. 9, 15–16. | Организационната памет е предложено разширение. |
| Комуникация | Протоколи, артефакти и семантика на обмена. | Вътрешни JSON договори с различия между описанията и примерите, с. 15, 17–19. | Версионирането и валидирането на схемите изискват собствен тест. |
| Съвместимост | Свързване на рамки и граници на доверие. | Сравняват се различни модели, но няма експеримент за съвместна работа на различни агентни среди, с. 5, 8. | Ролева специализация не означава доказана междусистемна съвместимост. |
| Надеждност | Възстановяване, откази и контрол на действията. | Оценяват се правилност и фалшиви сигнали; липсват тестове за срив и възстановяване, с. 6–9. | Разделяме качество на решението от устойчивост на изпълнението. |
| Самоусъвършенстване | Промени в памет, инструкции и топология. | Не е реализирано оценявано самоусъвършенстване, с. 3–9. | Валидирането може да мотивира критерии за приемане, но това остава хипотеза. |
| Оценяване | Различни измерения и несъпоставими протоколи. | ACC/F1/FPR, метрики по двойки, аблации, oracle-CWE и изходни токени, с. 5–9. | Нужни са еднакви бюджети и ясно разграничени постановки. |
| Ограничения | Граници на подбор, косвени доказателства и прокси метрики. | Непълен контекст, непълно покритие, разход, несъответствия V-U1–V-U6, с. 9, 12–19. | Възпроизвеждането предхожда силни изводи за механизма. |

Всички клетки V са основани на [@wang2026vulagent, PDF с. 3–19, страниците са посочени по редове]. Клетките A/Z препращат към историческата матрица по-горе; не представляват ново прочитане на променените файлове.

**Съществено различие:** VulAgent добавя проверка на конкретен механизъм, но не установява, че повече агенти сами по себе си дават ползата. При еднакъв базов модел изходните токени са около 2.26 пъти повече от VulTrial. Показателите се изменят различно: при oracle-CWE по-ниският FPR съществува заедно с по-ниски P-C и F1 спрямо Direct Evaluation. [@wang2026vulagent, PDF с. 5, 8–9]

**Предложен тест:** един агент и многоагентен процес да изпълняват еднакви стъпки на [[Hypothesis-Validation]] с еднакъв контекст и бюджет. Отделно да се включи версионирана памет. Така се разграничават ефектите на специализацията, валидирането и повторната употреба. Виж [[Research-Gaps#G7 — Проверка на хипотези и актуалност на организационната памет]].

# Допълнение: индустриална архитектура за устойчиви агенти — 2026-12-11

[[Runkle-2026-Building-Persistent-Agents]] (`SRC-004`, P) е индустриален white paper. Не сравняваме заявени продуктови функции с експерименталните резултати на VulAgent като равностойни измервания. A/Z остават исторически обзорен синтез; несъответстващите им отпечатъци не са разрешени с този анализ.

| Измерение | SRC-004: описан подход | Отношение към предходния корпус — наш синтез |
| --- | --- | --- |
| Обхват и вид | Работа по цели през множество изпълнения; продуктово архитектурно изложение (редове 1–12, 39–59). | Допълва двата обзора и тясното емпирично изследване на VulAgent; не ги репликира. |
| Архитектура | Harness, runtime и среда; отделни функции за наблюдение и контрол (редове 151–168, 202–289). | Дава конкретна индустриална интеграция на компоненти, които обзорите класифицират. |
| Оркестрация | Събития, графици, опашки, промяна на текуща задача, възобновяване (редове 70–102, 202–229). | Разширява хоризонта отвъд последователността за една функция във VulAgent. |
| Координация | Оркестратор и фонови работници; избор на следваща задача (редове 91–102, 181–186). | Не е представено отделно обучение на координационна политика или сравнителен тест на топологии. |
| Памет | Потребителски, агентен и организационен обхват; фоново компактиране (редове 103–126, 188–195). | Различава се от извличането на контекст за конкретен анализ във VulAgent; ползата между задачи остава неизмерена в white paper. |
| Комуникация | API, събития, потоци и канали; споделено състояние между интерфейси (редове 197–229, 243–246). | Вътрешният JSON във VulAgent и комуникационната инфраструктура тук решават различни проблеми. |
| Съвместимост | Връзки към услуги и MCP сървъри (редове 248–255). | Не е оценен пренос на работещ агент, състояние и права между независими рамки. |
| Надеждност | Контролни точки, запазени одобрения и ограничени повторения (редове 222–229). | За разлика от FPR/ACC във VulAgent, това са заявления за надеждност на изпълнението, без публикувана инжекция на откази. |
| Самоусъвършенстване | Траси, оценяване, препоръки и промени в harness (редове 292–320). | Конкретизира практиката, но не доказва стабилно подобрение след всяка промяна. |
| Управление | Идентичност на потребител/агент, политики, спиране и одит (редове 322–368). | Стеснява кандидата за принос към проверими гаранции, вместо само наличие на компоненти. |
| Оценяване и ограничения | Онлайн/офлайн оценки са препоръчани; липсват контролирани сравнителни резултати (редове 305–320). | Не извеждаме числово превъзходство над VulAgent или друга платформа. |

Всички P клетки се отнасят до [@runkle2026persistent, редове 1–380, локаторите са посочени по редове]. Сравнението с VulAgent използва [[Wang-2026-VulAgent]], V01–V09 [@wang2026vulagent, PDF с. 3–9, 15–19]. A/Z са предходният синтез по-горе, без нова верификация на променените файлове.

**Промяна в извода за новост:** интегриране на памет, графици, наблюдение и политики вече е публично описано. Източникът не позволява да се заключи, че всички заявени гаранции са постигнати, но прави твърдението „липсва интегрирана платформа“ незащитимо само въз основа на този корпус. [[Research-Gaps]] запазва проверимите въпроси за междусистемна семантика, актуалност на знанието и ефектите от прекъсване/промяна на права. [@runkle2026persistent, редове 231–289, 322–378; аналитична интерпретация]

# Допълнение: G-Memory и емпирично оценена колективна памет — 2026-12-15

[[Zhang-2025-G-Memory]] (`SRC-005`, G) добавя първично емпирично изследване на повторната употреба на памет между многоагентни задачи. Анализиран е локалният 24-страничен arXiv v2 от юни 2025 г. Съобщените от авторите резултати не са независимо възпроизведени. Предходните раздели за A/Z/V са запазени с уговорките за версиите на източниците; P остава индустриално архитектурно описание.

| Измерение | G: механизъм и доказателства | Отношение към съществуващия корпус и тезата — аналитичен синтез |
| --- | --- | --- |
| Изследователски обхват | Обогатяване с памет на многоагентни системи за решаване на задачи; пет бенчмарка в три области, с. 1–3, 7, 15. | Добавя конкретна намеса чрез памет отвъд обзорните категории и продуктовите описания; за разлика от VulAgent, обектът е запазеното сътрудничество, а не установяването на уязвимости. |
| Архитектура | Графи на взаимодействията, заявките и изводите; представяне на агент чрез модел/роля/памет/инструменти, с. 4–6. | Йерархията на паметта е независима от координационната топология на приемащата система. Тя не обхваща автоматично графиците и устойчивото изпълнение в P. |
| Оркестрация | Извличане и приспособяване в началото на заявка, изпълнение на приемащата система и обновяване на йерархията, с. 5–6. | Допълва оркестрацията с опит, без да демонстрира обучено рутиране или промени в състава на приемащата система. |
| Координация | Предишни насоки според ролята и съкратени междуагентни корекции, с. 6, 9, 24. | Запазва процедурни подробности за сътрудничеството отвъд крайните артефакти; аблациите не отделят всеки координационен механизъм. |
| Памет | Резултатите и траекториите на заявките подкрепят многократно използваеми изводи; графово обхождане свързва равнищата, с. 4–6. | Организационният опит и връзките към подкрепящи епизоди са реализирана предходна работа; правата, версиите на контекста и обезсилването са допълнителни предложени въпроси. |
| Комуникация | Възли с изказвания и моделирани зависимости между съобщения, с. 4. | Нито това представяне, нито JSON във VulAgent е протокол за оперативна съвместимост. Записаното влияние не е измерен причинен ефект. |
| Съвместимост и хетерогенност | Отделни конфигурации с AutoGen, DyLAN и MacNet; отделни базови модели, с. 7, 16, 18–19. | Приложимостта на модула в тестваните системи се различава от едновременна работа между среди или миграция със запазени права. |
| Надеждност | Метрики за резултатите и предупреждение за усилване на компрометирани разсъждения, с. 7–9, 15. | По-високите резултати в бенчмаркове не установяват възстановяване след срив, контрол на конкурентно изпълнение, устойчивост срещу отравяне или прилагане на политики. |
| Самоусъвършенстване | Нови траектории, заявки и обобщени изводи се включват след обратна връзка, с. 6; инструкции на с. 18–24. | Конкретната адаптация на паметта е предходна работа; приемането чрез регресионни проверки и връщането на версии остават предложени фактори за оценяване. Не е описано обучение на базовия модел. |
| Оценяване | Успеваемост в ALFWorld; напредък в ScienceWorld/PDDL; пълно съвпадение в HotpotQA/FEVER; графики за токени и избрани аблации, с. 7–9, 15, 18–20. | Резултатите не позволяват пряко класиране спрямо FPR/ACC във VulAgent или измеренията на A/Z. Хронологичното разделяне на задачите и пълното отчитане на ресурси изискват одит. |
| Ограничения | Непълен протокол за възпроизвеждане; несъответствия във формулировките за базовите методи и аблацията; обхват по области и усилване на грешки, с. 8–10, 15–24. | G-U1–G-U8 в [[Evidence-and-Uncertainties]] ограничават повторната употреба на съобщените резултати. Липсващ тест в този PDF не установява отсъствие на изследване в цялата област. |

Всички клетки G се отнасят до [@zhang2025gmemory, PDF страниците са посочени в клетките]. Сравненията с по-ранните източници използват съществуващите литературни бележки и историческите допълнения по-горе, а не нов прочит на променените PDF файлове.

**Какво вече е пряко подкрепено:** G представя експерименти за запазване и повторна употреба на опит от задачи с връзки към подкрепящи епизоди и извличане според ролята. Това са по-силни доказателства за тези конкретни механизми от продуктовите описания в [[Runkle-2026-Building-Persistent-Agents]]. Те не потвърждават независимо гаранциите на продукта, а нито един от двата източника не демонстрира управляван обмен на памет между рамки. [@zhang2025gmemory, PDF с. 4–9, 18–24; @runkle2026persistent, редове 103–126, 188–195, 262–267; аналитично сравнение]

**Точност на основата за сравнение:** MacNet/Qwen-2.5-14b в ALFWorld се подобрява от 58.21 до 79.10, или с +20.89 п.п. спрямо липсата на памет, но само с +5.97 п.п. спрямо най-добрата друга показана реализация на памет (73.13). AutoGen/Qwen-2.5-14b в HotpotQA дава +10.12 п.п. спрямо липсата на памет и +1.40 п.п. спрямо най-добрата друга показана реализация на памет. Това са изчисления от таблицата, а не възпроизведени ефекти. [@zhang2025gmemory, PDF с. 19, табл. 3]

**По-тесен кандидат за принос:** описаната йерархия да се сравни с вариант, който версионира доказателствата, при остарели факти, повредена обратна връзка и замяна на агент. Да се използват хронологично отделени тестови задачи и еднакви общи бюджети и да се оценяват едновременно полезната и вредната повторна употреба. Това уточнява G2/G4/G7, без да твърди отсъствие на организационна памет или адаптация чрез опит. Виж [[Research-Gaps#G9 — Управление на йерархична памет при променящи се доказателства]] и [[ReReview-Proposals-2026-12-15]].
