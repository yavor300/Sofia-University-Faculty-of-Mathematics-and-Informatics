---
type: research-gaps
title: Research Gaps and Testable Thesis Questions
status: ai-draft
updated: 2026-12-15
source_ids:
  - SRC-001
  - SRC-002
  - SRC-003
  - SRC-004
  - SRC-005
gap_status: hypotheses-requiring-literature-validation
reading_status: unread
---

# Status and Scope

**Актуален обхват (2026-12-15):** пет източника. G1–G6 запазват първоначалните предложения от обзорите; G7/G8 и датираните уточнения добавят по-късни доказателства. G-Memory вече предоставя първични експерименти за колективна памет, така че G9 стеснява G2/G4/G7 до управление при променящи се доказателства. Това са кандидатни въпроси, а не установени отсъствия в цялата област. Предходните уговорки за версиите остават: текущите SRC-001/002/003 се различават от регистрираните им хешове. Всеки предложен експеримент е аналитичен синтез. Виж [[Multi-Agent-Research-Comparison]] и [[Evidence-and-Uncertainties]].

# G1 — Cross-Framework Orchestration Semantics

**Problem and evidence:** Zhu distinguishes protocol integration layers but describes unresolved translation and resumption concerns; Ala’anzy notes inconsistent framework interoperability. Interface compatibility is therefore an insufficient outcome for the proposed system. [@zhu2026orchestration, PDF pp. 23–28, 44; Z04, Z05; @alaanzy2026autonomous, PDF p. 19]

**Why it matters:** a thesis about heterogeneous agents needs an explicit definition of what survives a runtime boundary.

**Research question:** Can a versioned task-and-artifact contract preserve completion, cancellation and failure semantics across two independently implemented agent runtimes?

**Proposed test:** compare direct custom integration with contract-based adapters on identical tasks; inject duplicate messages, incompatible artifact versions and worker restarts. Measure task completion, invalid state transitions, integration effort and recovery delay.

**Further review:** current versioned protocol specifications, conformance tests, workflow interchange, distributed task queues and cross-framework empirical studies. Refresh post-cutoff literature before declaring the bridge novel.

Related: [[Agent-Interoperability]], [[Agent-Orchestration]].

# G2 — Persistent Organizational Memory

**Problem and evidence:** agentic memory validation is weakly specified in A; Z describes persistent state/rosters/policies and entanglement between retrieval and coordination. Neither supplied paper evaluates a unified governance mechanism for reusable organizational knowledge. [@alaanzy2026autonomous, PDF p. 19; A04; @zhu2026orchestration, PDF pp. 27–28, 47–48; Z05]

**Why it matters:** retained information must remain interpretable after the original agent or session ends.

**Research question:** Does provenance-aware, versioned memory improve continuity across agent replacement without increasing harmful reuse of stale knowledge?

**Proposed test:** compare no cross-task memory, an unrestricted shared store, and governed memory. Change selected facts and replace workers between task episodes. Measure successful reuse, stale-answer rate, provenance completeness, retrieval cost and correction propagation.

**Further review:** organizational learning and organizational memory theory; continual/episodic agent memory; knowledge revision, temporal databases and retrieval evaluation. The working definition in [[Organizational-Memory]] must be reconciled with this broader literature.

# G3 — Knowledge Sharing Between Heterogeneous Agents

**Problem and evidence:** shared/private state and role-filtered messaging address access and context pressure, but do not establish that differently implemented agents interpret reusable knowledge equivalently. This is an inference from the described mechanisms. [@zhu2026orchestration, PDF pp. 21, 27–28; @alaanzy2026autonomous, PDF pp. 16, 19]

**Why it matters:** a common store can distribute contradictory or unusable artifacts as easily as useful ones.

**Research question:** Do typed, evidence-linked knowledge records reduce semantic loss and conflicting updates compared with free-text handoffs?

**Proposed test:** hold model budget constant and compare free text with structured records; introduce contradictory facts, inaccessible evidence and simultaneous edits. Measure receiver accuracy, unresolved conflicts, unauthorized disclosure and added latency.

**Further review:** ontology alignment, semantic interoperability, collaborative knowledge bases, access-control-aware retrieval and distributed consistency. These established fields may already provide appropriate mechanisms.

Related: [[Shared-Memory]], [[Agent-Communication]].

# G4 — Controlled Evolution of Agent Capabilities

**Problem and evidence:** A questions how self-revising memory is validated; Z surveys concrete self-evolving systems and reports limited evidence on stability, user-intent preservation and safeguard transfer. Existing recruitment and topology optimization must be treated as prior work. [@alaanzy2026autonomous, PDF pp. 19–20; A04; @zhu2026orchestration, PDF pp. 20, 47–49; Z11, Z12]

**Why it matters:** improvement on a local objective may coincide with regressions on earlier tasks or authority constraints.

**Research question:** Can an evaluation-and-promotion gate preserve prior-task performance and policy constraints while admitting useful prompt, skill or memory updates?

**Proposed test:** compare a frozen baseline, ungated updates and gated updates under a changing task stream. Separate development tasks from held-out acceptance tests. Record accepted/rejected changes, prior-task regressions, cost, unauthorized behavior and rollback effectiveness. Select one update type first to keep the thesis tractable.

**Further review:** the primary self-evolution studies cited in Z, continual learning, topology forgetting, safe policy improvement, regression selection and evaluation gaming. Review evidence that may already close this candidate gap.

Related: [[Controlled-Self-Improvement]], [[Agent-Evaluation]].

# G5 — Reliable Task Handoffs and Resumption

**Problem and evidence:** Z distinguishes internal state from external effects and identifies limited cross-runtime resumption evaluation. A highlights compounding failures and the gap between benchmark success and deployed reliability. [@zhu2026orchestration, PDF pp. 21, 28–29, 35, 48; Z05; @alaanzy2026autonomous, PDF pp. 28–31]

**Why it matters:** completing most of a task before losing state can waste work or duplicate an external action.

**Research question:** Which handoff invariants preserve task progress and avoid duplicate side effects across worker failure and process restart?

**Proposed test:** interrupt before a side effect, after the side effect but before acknowledgement, and after checkpointing. Compare ordinary retry with explicit attempt identity and idempotency/compensation. Measure duplicate effects, lost artifacts, resumption fidelity, partial progress and time to recovery.

**Further review:** durable workflow execution, idempotency keys, sagas, transactional messaging and checkpoint/replay. These are candidate foundations; an agent-specific contribution must be demonstrated beyond reimplementing known distributed-systems methods.

Related: [[Reliability-and-Fault-Tolerance]], [[Agent-Interoperability]].

# G6 — Validation and Auditability Across Changing Teams

**Problem and evidence:** A separates safety and interpretability from task performance. Z’s format-sensitive trace proxies cannot compare coordination overhead across frameworks and its small experiment does not test cross-session operation. [@alaanzy2026autonomous, PDF pp. 17–18, 29; A06, A08; @zhu2026orchestration, PDF pp. 35–40, 53–56; Z06–Z10]

**Why it matters:** missing telemetry can appear as zero failure or overhead, undermining claims about reliable orchestration.

**Research question:** Can a common event schema distinguish state drift, policy drift, missing observations and harmful updates across heterogeneous agents?

**Proposed test:** log task/attempt identifiers, artifact and policy versions, causal parent events and authority decisions; compare measurements with manually audited traces. Inject missing events and changed policies. Report trace completeness, agreement with human annotations, failure localization accuracy, runtime overhead and explicit “unobservable” outcomes.

**Further review:** primary MAST work and dataset annotation rules, distributed tracing, causal provenance, process mining and long-horizon agent benchmarks. Validate the metric construct before computing framework rankings.

Related: [[Agent-Evaluation]], [[Controlled-Self-Improvement]].

# Recommended Research Sequence

1. Resolve the highest-impact source uncertainties and review primary work on memory, failure analysis and self-evolution. Keep unread references on a reading queue, outside the analyzed bibliography.
2. Choose one measurable contribution: G2 plus G5 is a coherent memory-and-continuity foundation; G4 can be limited to one controlled update mechanism.
3. Specify a fixed task suite, two runtimes, a single-agent baseline, matched budgets, repeated trials and held-out tests.
4. Implement the minimal experiment and record both failures and improvements. Make any novelty claim only after a broader, updated search.

This sequence is a proposed study design, not a forecast of positive results. No thesis chapters are changed by these knowledge-base notes.

# G7 — Проверка на хипотези и актуалност на организационната памет

**Допълнение от 2026-12-02; изследователска хипотеза, не доказана новост.** Предходните G1–G6 са запазени от първоначалния анализ; променените отпечатъци на SRC-001/002 изискват отделна проверка на версиите.

**Проблем и доказателства:** VulAgent предава хипотези и проверява предпоставките им спрямо контекста. Непълният контекст оставя фалшиви сигнали в примера с Cairo, а знанията на модела за проектни инварианти могат да се окажат неподходящи. Не е оценено съхраняване и повторна проверка на такива основания между задачи или версии на проект. Това е граница на разгледания метод, не твърдение за липса на подобни изследвания изобщо. [@wang2026vulagent, PDF с. 3–5, 9, 12–16, 18–19; V01, V07, V09]

**Изследователски въпрос:** намалява ли версионираната памет с проследими предпоставки повторното използване на невалидни решения, без неприемливо увеличение на пропуските и разхода?

**Предложен експеримент:** фиксираме модел, роли, задачи и бюджет; сравняваме липса на памет между задачи, обикновено споделено хранилище и записи с произход, версия на контекста и зависимости между предпоставки и решения. Между епизодите променяме контролирано релевантна предпоставка, запазваме несвързана информация и заменяме изпълняващ агент. Разделяме разработката на критериите от скритите тестови случаи. Отделна аблация сравнява процеса със и без проверка на хипотези при еднакъв бюджет; сравнява се и един агент, изпълняващ същите стъпки.

**Измервания:** дял на погрешна повторна употреба след промяна; коректно открити засегнати решения; ненужни повторни проверки; точност на крайния резултат; пропуски; FPR; пълнота на произхода; общи входни/изходни токени, време и разход за коректно решена задача. За задачи по уязвимости отчитаме P-C/P-R отделно от индивидуалната класификация. Използваме повторения и интервали на неопределеност; изчезването на фалшиви сигнали не се приема автоматично за успех, ако растат пропуските.

**Критерий за опровержение:** ако версионираната памет не намали вредната повторна употреба спрямо простото хранилище при предварително определен бюджет, или цената и пропуските надхвърлят предварително зададените допустими граници, хипотезата за полезност не се подкрепя.

**Необходим допълнителен преглед:** системи за поддържане на истинността и ревизия на убеждения; произход и зависимости на знанието; обезсилване на кеширани резултати; агентна памет между епизоди; първични работи за обучение на координацията. Нужен е одит на реализацията на VulAgent за V-U1–V-U6 преди използване като възпроизведена базова система.

Свързани: [[Wang-2026-VulAgent]], [[Hypothesis-Validation]], [[Organizational-Memory]], [[Agent-Evaluation]], [[Controlled-Self-Improvement]], [[ReReview-Proposals-2026-12-02]].

# Уточнение на G2, G4, G5 и G6 след SRC-004

На 2026-12-11 е добавен [[Runkle-2026-Building-Persistent-Agents]]. Той описва памет между изпълнения, управлявана инфраструктура, траси, регресионни случаи и контрол на достъпа в обща платформа. Следователно наличието на такава интеграция не е достатъчна претенция за новост. Липсващият в white paper сравнителен експеримент не доказва, че експеримент или решение не съществува другаде. [@runkle2026persistent, редове 231–320, 322–378]

- **G2:** фокусът остава върху измерима актуалност, произход и безопасно повторно използване; файловото съхраняване и разделянето по обхват вече са описани механизми.
- **G4:** цикълът траси → препоръки → промени съществува като продуктово описание. Нужни са проверими критерии за приемане, регресии и връщане на версия.
- **G5:** запазване на състояние и възобновяване са описани. Въпросът трябва да се стесни към външни ефекти и гаранции при прехвърляне между среди.
- **G6:** наличието на траси и регистър само по себе си не е принос. Изследването може да измери пълнотата на причинните връзки и свързването на отложени резултати с правилната версия на памет и политика.

Тези уточнения са наш синтез върху P04–P08 [@runkle2026persistent, редове 103–126, 188–229, 262–267, 292–368]. Предходните въпроси са запазени като история на изследователската позиция.

# G8 — Права и отложени действия при устойчиво изпълнение

**Статус:** предложена проверима хипотеза; не установена празнота в цялата литература.

**Доказателства и проблем:** източникът съчетава график, който наследява самоличност, одобрение, което може да чака дни, и политика, която се проверява при всяко извикване. Не е даден тест как тези механизми взаимодействат при промяна на права, възобновяване и прехвърляне между независими среди. [@runkle2026persistent, редове 222–225, 257–260, 338–359]

**Въпрос:** може ли общ договор за задача и действие да запази връзката с действащата самоличност и да предотврати изпълнение по остаряло разрешение след прехвърляне между две среди?

**Предложен тест:** еднакви задачи, модели и бюджети; сравнение между запазено при създаване разрешение и повторна авторизация непосредствено преди външния ефект. Използва се имитирана външна услуга с регистър на действията. Контролирани сценарии: отнемане на права по време на изчакване; изтичане на одобрение; повторно доставено събитие; смяна на работник; срив след ефект, преди потвърждение; последващ тригер след спиране на агента. Отделни сценарии без откази измерват ненужното блокиране.

**Измервания:** недопустими действия след промяна на права; дублирани ефекти; правилно блокирани и неправилно блокирани задачи; време до възстановяване/отнемане на достъп; пълнота на връзката задача–опит–идентичност–версия на политика–одобрение; разход. Одобрението се обвързва с конкретно действие и неговите аргументи като предложен договор, не като описана гаранция на LangSmith.

**Критерий за опровержение:** ако повторната авторизация не намали действията по остарели права спрямо базовия вариант или наруши предварително зададените граници за изпълнение на разрешените задачи и разход, хипотезата за полезност не се подкрепя. Без нарушения в ограничения тестов набор не означава доказана безопасност за всички сценарии.

**Допълнителен преглед:** времеви промени на права, делегирана авторизация, обвързване на одобрение с версия/аргументи, отнемане на достъп, устойчиви работни потоци и идемпотентност. Проверка на актуални първични спецификации и реализации предхожда твърдение за новост. Това е кандидат за ограничен експеримент към G1/G5/G6, не задължение да се реализират всички G1–G8.

Свързани: [[Persistent-Agents]], [[Agent-Interoperability]], [[Agent-Orchestration]], [[Reliability-and-Fault-Tolerance]], [[Agent-Evaluation]], [[ReReview-Proposals-2026-12-11]].

# Уточнение на G2, G3, G4 и G7 след G-Memory

**2026-12-15:** [[Zhang-2025-G-Memory]] предоставя първични експерименти за повторна употреба на колективен опит, извличане според ролята и обновявания чрез обратна връзка. Йерархията включва връзки към подкрепящи заявки, така че самото наличие на връзки за произход или графова памет също е предходна работа. Механизмът за памет е изпитан отделно в три приемащи системи; това не установява едновременна оперативна съвместимост между рамки. [@zhang2025gmemory, PDF с. 4–9, 16, 18–24]

- **G2:** запазва се въпросът за надеждна повторна употреба след промяна, но сравнението следва да включва структурирана архитектура за памет, а не само плоско хранилище.
- **G3:** семантичният обмен се стеснява до пренос на предпоставките на поуките, подкрепата и значението на ролите при замяна на агенти или среди; извличане според ролята вече съществува тук.
- **G4:** приемането на знания в паметта се избира като един вид обновяване, с измерени регресии и връщане на версии. Автоматичното обновяване на паметта само по себе си не е нов принос.
- **G7:** да се провери дали обезсилването според зависимости от доказателства подобрява силен базов метод за памет. Проверката на хипотези във VulAgent и графът на подкрепата в G-Memory са различни механизми; интеграцията им не е оценена в нито една от двете предоставени статии.

Това са аналитични уточнения на съществуващите въпроси, а не твърдение, че в по-широката литература липсва управлявана памет. G-U1–G-U8 в [[Evidence-and-Uncertainties]] трябва да бъдат разрешени или контролирани, преди G-Memory да се използва като възпроизведен базов метод.

# G9 — Управление на йерархична памет при променящи се доказателства

**Статус:** предложен ограничен експеримент, уточняващ G2/G4/G7, а не нова самостоятелна празнота в цялата област.

**Проблем и доказателства:** G-Memory съхранява множества от подкрепящи заявки и обновява изводите след обратна връзка от средата, но предоставеното оценяване не установява как поуките се обезсилват след промяна на факти или политики. Разделът за въздействието изрично предупреждава за усилване на компрометирани разсъждения. Следователно връзката към подкрепящ епизод е основа за управление, а не доказателство за продължаваща валидност на поуката. [@zhang2025gmemory, PDF с. 4–6, 15, 18–24]

**Защо е важно:** успешен предишен епизод може да подкрепя съвет, който става погрешен след промяна на инструмент, среда или право. Високата успеваемост върху непроменящ се набор от задачи не измерва този режим на отказ.

**Изследователски въпрос:** намаляват ли версионираното приемане и обезсилването според зависимостите от доказателства вредната повторна употреба на йерархична колективна памет, като запазват полезния пренос при фиксиран ресурсен бюджет?

**Предложена постановка:** сравняват се (a) липса на памет между задачи, (b) плоска споделена памет, (c) възпроизведена йерархия от типа G-Memory и (d) същата йерархия с явни предпоставки, версии на доказателствата и контекста, проверки за приемане и целево обезсилване. Първоначално се фиксират приемащият екип, версиите на моделите, инструментите и общият бюджет от токени. Замяна на среда или агент се добавя като последващ фактор, за да се отдели ефектът ѝ. Всяко отклонение от оригиналната реализация на G-Memory се отчита; нова реализация не означава автоматично точно възпроизвеждане.

**Протокол на задачите:** първо се установява представянето при непроменени факти. Паметта се изгражда само от по-ранни разрешени епизоди в хронологична последователност. След това се променят контролирани факти или предпоставки на инструментите, въвежда се известен дял погрешна обратна връзка за резултата и се запазва незасегнат поднабор задачи за регресионни проверки. Задачите за разработване на критериите за приемане се отделят от тестовите задачи. Целевото обезсилване се сравнява с изтриване на цялата памет, така че намаляването на вредната повторна употреба да не се обяснява единствено с премахването на всички поуки.

**Измервания:** полезна повторна употреба на поуки; повторна употреба на остарели или погрешни поуки; прецизност и пълнота при откриване на засегнати поуки; регресии по незасегнати задачи; пълнота на проследимостта; възстановяване след връщане на версия; общи входни и изходни токени, разходи за векторни представяния и поддръжка и закъснение. Нарушенията на външни политики се оценяват отделно от правилността на отговора. Изпълняват се повторения с различни случайни семена и редове на задачите, интервали на неопределеност и запис на всяка версия на паметта.

**Критерий за опровержение:** допустимите граници за резултат, разход и регресии се задават преди изпитването. Хипотезата не се подкрепя, ако управляваната памет не намали вредната повторна употреба спрямо непроменената йерархия или ако полезната повторна употреба, представянето по незасегнати задачи или ресурсният разход преминат тези граници. Успехът при инжектираните случаи не установява универсална безопасност.

**Необходим допълнителен първичен преглед:** теорията за организационната памет, цитирана от G-Memory; ревизия на убеждения и поддържане на истинността; произход на данни и модели; отравяне на паметта и извличане с контрол на достъпа; продължаващо оценяване на агенти; съвременни системи за управление на паметта, които може вече да решават този проблем. Това са цели за прочит, а не допълнителни анализирани библиографски записи. Преди числово възпроизвеждане авторският код трябва да се провери за хронология, граници на нулиране на паметта, видимост на резултатите и пълно отчитане на разходите.

Свързани: [[Hierarchical-Multi-Agent-Memory]], [[Organizational-Memory]], [[Controlled-Self-Improvement]], [[Hypothesis-Validation]], [[Agent-Evaluation]], [[ReReview-Proposals-2026-12-15]].
