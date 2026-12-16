---
type: quality-register
title: Evidence and Uncertainties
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

# Evidence Policy

Доказателствената база включва пет източника с отделни записи в `references/source-manifest.json`. Разграничават се авторски твърдения, аналитични интерпретации и изследователски хипотези. Сверяването на твърдение с PDF не възпроизвежда експеримента. Цитираните в анализираните статии трудове остават косвени доказателства до независимия им преглед.

**Текущо състояние на целостта (2026-12-15):** SRC-001, SRC-002 и SRC-003 имат различни SHA-256 стойности от регистрираните анализирани версии. SRC-003 е допълнително несъответствие спрямо запазената проверка от 2026-12-11. Самото несъответствие не установява промяна на научния текст. Предишните записи и странични позовавания са запазени; интеграцията на G-Memory не приема променен хеш на по-стар източник. [[Processing-Report-2026-12-15]] записва текущите и регистрираните отпечатъци.

**2026-12-02 — отклонение от регистрираните версии:** SRC-001 и SRC-002 имат променени SHA-256 отпечатъци. Техните бележки, номера на страници и записи A/Z по-долу са запазен анализ на предходните версии, а не потвърден анализ на текущите файлове. Самата промяна на отпечатък не доказва промяна на научния текст. До съпоставка на версиите проверката за цялост остава `FAIL`; старите хешове не са подменени. Виж [[Processing-Report-2026-12-02]].

Page references use one-based physical PDF positions. A’s repeated “1 3” footer is not a page number. Z’s printed page positions match the PDF. The extraction includes every page, including references. No OCR was needed; text order, equations and diagram-only labels require visual checks.

# Open Review Register

All entries remain open for human review; none is silently repaired in `raw/`.

| ID | Location | Observation and consequence | Required follow-up |
| --- | --- | --- | --- |
| A-U1 | A pp. 10–11, 36–37 | The corpus is described as peer-reviewed, but the exclusions explicitly permit some arXiv exceptions and the reference list contains them. | Audit the supplementary source categories before stating every included original study passed peer review. |
| A-U2 | A pp. 22, 39; also p. 13 versus p. 40 | Author-year suffixes are inconsistent: radiotherapy is Wang 2025a in prose but 2025b in references; unsuffixed Zhang 2026 can refer to distinct entries. | Identify primary works by full title/DOI, not copied suffixes. |
| A-U3 | A pp. 16, 28–29 | Frequent absence of a security module is asserted without a numerical study-level count in the main PDF. | Inspect the coding data; retain qualitative attribution meanwhile. |
| A-U4 | A p. 1 and publisher record | Article in Press; no verified volume, issue or final publication pagination. | Recheck the final version before thesis submission; preserve this version’s hash and page citations. |
| Z-U1 | Z pp. 3, 6, 37, 51, 61 | Declared March 2026 cutoff coexists with May snapshot access and May arXiv identifiers. The text says 104 references; the PDF numbers 106. | Separate core search from revision additions; inspect screening logs before quoting a final corpus count. |
| Z-U2 | Z pp. 6, 49 | About 120 papers pass full-text screening, but about 80 form the primary corpus; the main-text transition is underexplained. | Reconcile the flow from supplementary records. Do not present approximate counts as a reproducible systematic review. |
| Z-U3 | Z pp. 8, 11, 13, 15 | CrewAI peer delegation is in a static cell in Fig. 2/Table 1 but described as dynamic in §5.1; GPTSwarm/DyLAN appear hierarchical in Fig. 2 but decentralized in Fig. 3’s modifier examples. | Classify concrete configurations; do not reproduce example assignments as settled facts. |
| Z-U4 | Z pp. 32, 40 | Buggy-file identification and issue-resolution performance are different endpoints. The later text acknowledges this, but stronger memorization attribution appears earlier. | Review the primary study; do not interpret a 23-point localization difference as a measured fraction of resolution success due to memorization. |
| Z-U5 | Z pp. 35–40, 53–54 | Formal coordination usefulness/off-plan metrics differ from role-tag/retry proxies. Table A1 lists five coord-proxy rows, whereas its following text refers to seven of eight; “no single metric covers all 14” also conflicts with the explicitly defined binary all-flag aggregate unless “covers” means diagnostic coverage. | Audit extraction code and annotations; distinguish aggregate flag coverage from diagnostic identification. |
| Z-U6 | Z pp. 39–40, 54 | Table 8 reports full cell counts; Table A2 uses n=30 per selected cell. Some prose calls subset summaries inputs to headline statistics. | Keep full-corpus and subset results separate; inspect CSV provenance before statistical comparisons. |
| Z-U7 | Z pp. 55–56 | Reported costs, slopes and token totals depend on per-call delta accounting and historical backend/pricing assumptions. Raw telemetry was not reviewed here. | Recompute from deposited telemetry before using cost magnitudes; these are unreplicated figures, not an established arithmetic error. |
| Z-U8 | Z pp. 30–31, 44 | Containment and permission claims are architectural arguments; signed identity does not certify safe content, and a tree alone does not prove subtree isolation. | Check runtime enforcement and protocol versions; test authenticated malicious content and cross-level propagation. |
| Z-U9 | Z pp. 14, 33 | Fig. 4 is explicitly qualitative. Fig. 7 mixes historical benchmark results and human baselines, with insufficient per-point provenance for a current ranking. | Do not convert radar ratings into measurements or reuse Fig. 7 as a contemporary leaderboard. |
| X-U1 | A pp. 17–18, 28; Z pp. 47–49 | Broad benchmark-gap language coexists with cited transfer/continual-learning studies. The reviewed subsets and endpoints differ. | Preserve both accounts; narrow claims to particular benchmarks, systems and dates. |

Sources for the register: [@alaanzy2026autonomous, PDF pages listed above]; [@zhu2026orchestration, PDF pages listed above]. These observations are analyst critiques, not author-issued corrections. Supplementary artifacts and the underlying primary studies have not been reviewed in this pass.

# Visual Inspection Record

| Source | Items inspected as rendered PDF pages | Interpretation and reuse limits |
| --- | --- | --- |
| A | Fig. 4 (p. 6); Fig. 5 and Tables 2–3 (p. 14); Table 6 (p. 16); Tables 7–8 (p. 17); Figs. 6–7 (p. 21); Table 9 (p. 26); Fig. 8 (p. 30); Fig. 9 and Table 10 (p. 33) | Architecture/taxonomy labels are readable. Capability/domain/challenge links are qualitative, not measured graphs. The year histogram describes this selected corpus, not field-wide publication growth. |
| Z | Fig. 2 (p. 8); Table 2/Fig. 3 (p. 13); Fig. 4 (p. 14); Figs. 5–6 (p. 24); Fig. 7 (p. 33); Eqs. 1–6 (p. 35); Table 8 (p. 39); Tables A1–A3 (pp. 53–55) | Layout and key numbers checked. Taxonomy discrepancies and benchmark provenance remain open. Qualitative ratings, proxy counts and synthetic-task results are not interchangeable evidence. |

Other tables were read in the text extraction. A’s historical/market Figs. 1–3 and Z’s organizational Fig. 1 were not used as substantive thesis evidence. No unread graphical value is asserted. Figure 7 in Z requires manual source-to-point verification before numerical reuse even though its rendered labels are readable.

# Verification Boundary

Автоматичните проверки валидират връзки, метаданни, статуси, отпечатъци и библиографско покритие. Те не доказват научна коректност или новост. Таблиците с доказателства в литературните бележки и този регистър дават следата за преглед. Човешките статуси на съществуващите документи са запазени; новите документи започват като `ai-draft` / `unread`.

Related: [[Home]], [[Research-Map]], [[Research-Workflow]], [[Processing-Report-2026-11-12]].

# Отворени въпроси за VulAgent — 2026-12-02

Записите са аналитични наблюдения върху SRC-003, не авторски корекции. Числата са сверени с визуализираните таблици; експерименти не са изпълнявани. Подробният контекст е в [[Wang-2026-VulAgent]].

| ID | Местоположение | Наблюдение и следствие | Необходима проверка |
| --- | --- | --- | --- |
| V-U1 | PDF с. 1, 5–6 | Резюмето смесва кратно и процентно подобрение: 26.5/4.82≈5.50×, а относителното увеличение е ≈449.8%. Средната разлика на ACC от избраните редове е 6.7 пункта срещу 6.6 в резюмето. GPT-3.5/GPTLens има VPS=−0.91 при P-C=10.1 и P-R=6.44. | Изчисляване от предсказванията и уточняване на базата за усредняване; без мълчаливо поправяне на източника. |
| V-U2 | PDF с. 7–8 | Твърдението за най-нисък FPR на DeepSeek и в двата набора противоречи на SVEN в табл. 3: Qwen=28.9, DeepSeek=31.3. | Ползване на конкретните клетки с уговорка; проверка на суровите резултати. |
| V-U3 | PDF с. 4, 7, 14–15, 18–19 | Разлика между премахване на опровергана предпоставка и отхвърляне на цялата хипотеза; различни статуси и имена на проверяващите агенти. | Проверка на изпълнимия процес и правилата за зависимост между предпоставки и решение. |
| V-U4 | PDF с. 3, 15–19 | Общото описание на схемата и инструкциите се различават; има конкретни API примери и незадължително ограничаване на сигналите до 1–4. | Установяване на точните инструкции, активираните опции и преобразуванията между JSON схеми. |
| V-U5 | PDF с. 4, 18–19 | Проверява се кандидатен път, не всички пътища; позоваване на проектни практики може да замени липсващо доказателство. Фиг. 3 не дава размера на целевия буфер. | Проверими препратки към код, явни неизвестни условия и независими контрапримери. |
| V-U6 | PDF с. 5–8, 15–17 | Липсват отчетени интервали на неопределеност; изходните токени не са пълен разход. PrimeVul има различни стойности в основния и контекстния експеримент. | Точни разделяния, версии на контекста и моделите, общ бюджет и резултати по повторения; да не се смесват постановките. |

Източник: [@wang2026vulagent, PDF с. 1–19, конкретните страници са посочени по редове].

**Визуален преглед на SRC-003:** с. 4 — фиг. 2–3 и уравнения; с. 6–9 — основни таблици, аблации, сравнение на модели/контекст и oracle-CWE; с. 14 — процес и табл. 7; с. 17–19 — публикуваните инструкции. Номерацията е физическа PDF номерация; издателската страница е PDF номер + 18597. Останалите страници са прочетени чрез текстовото извличане.

Следващи действия: [[ReReview-Proposals-2026-12-02]] и [[Processing-Report-2026-12-02]].

# Building Persistent Agents — 2026-12-11

[[Runkle-2026-Building-Persistent-Agents]] (`SRC-004`) е 380-редово Markdown копие на индустриален white paper. Заглавие, автори и дата са сверени с [официалната публикация](https://www.langchain.com/blog/building-persistent-agents); няма посочен DOI. Анализът цитира редовете на локалния файл, не измислени страници. Прочетен е целият текст; описанията на диаграмите не са отчетени като визуална проверка. Няма възпроизвеждане на платформата или независим одит на продуктовите казуси.

| ID | Местоположение | Наблюдение | Последваща проверка |
| --- | --- | --- | --- |
| P-U1 | редове 12, 25–37, 283–290 | Продуктов автор и подбрани случаи; няма контролирано сравнение на ефективността. | Използване като индустриална архитектурна позиция, не експериментално доказателство. |
| P-U2 | редове 1–12, 17, 162, 380 | Липсват библиографска заглавка, изображения и оригинални връзки; видим краен артефакт в копието. | Запазване на суровия файл; метаданни от издателя, локатори обвързани с хеша. |
| P-U3 | редове 103–126, 262–267, 292–313 | Паметта е представена като механизъм за подобрение, но са признати регресии; няма измерени критерии за приемане. | Сравнение на политики за обновяване и контролен набор от предходни задачи. |
| P-U4 | редове 222–229 | Възобновяването от контролна точка не установява точно еднократен външен ефект. | Срязване на изпълнението преди/след ефекта и преди потвърждението. |
| P-U5 | редове 257–260, 338–359 | Връзката между наследена самоличност, актуални права, отложено одобрение и следващи тригери не е изпитана. | Сценариите в G8; отмяна на изпълнение и окончателно спиране да се различават. |
| P-U6 | редове 298–303, 361–368 | Gateway записите и пълните траси не са едно и също; Tool Gateway според текста не пази аргументи/резултати. | Проверка на свързването и достатъчността на одитните данни. |
| P-U7 | редове 27, 190–195, 262–272 | Локален пример срещу обща формулировка за облак; три обхвата в harness срещу два слоя управлявана памет. | Без универсално изискване за облак; разграничаване на продуктови слоеве и работни определения. |

Източник: [@runkle2026persistent, редове 1–380, конкретните локатори са посочени по редове]. Наблюденията са аналитични, не авторски корекции. Числата 50%, 30 минути и 120 милиона траси не са измерен ефект от архитектурата (редове 49, 101, 319).

Предишните несъответствия в отпечатъците на SRC-001/002 остават отворени. Този анализ не променя старите им записи. [[Processing-Report-2026-12-11]] · [[ReReview-Proposals-2026-12-11]].

# G-Memory — 2026-12-15

[[Zhang-2025-G-Memory]] (`SRC-005`, `zhang2025gmemory`) е локалният 24-страничен arXiv v2, преработен на 2025-06-16. Прочетени са всички страници, включително библиографията и приложенията. Заглавие, автори, година, DOI и история на версиите са проверени спрямо [записа за конкретната версия в arXiv](https://arxiv.org/abs/2506.07398v2). Локалният PDF остава първично доказателство за научните твърдения. Не се твърди по-късна публикация, одит на кода или възпроизведен експеримент.

| ID | Местоположение | Наблюдение | Проверка преди по-силни твърдения |
| --- | --- | --- | --- |
| G-U1 | PDF с. 7–9, 15–19 | Точните извадки, границите на инициализиране и нулиране на паметта, хронологията на задачите, пълните настройки на параметрите и неопределеността при повторения не са изцяло зададени. Фиг. 6 е описана чрез брой опити, а оста ѝ е означена „Trajectory Length“ („дължина на траекторията“). | Преглед на експерименталните регистри, изграждането на паметта и реда на оценяване; установяване на достъпа до отделените тестови данни и повторения със записани случайни семена. Само от липсата на подробности не се извежда изтичане на данни. |
| G-U2 | PDF с. 1, 8, 18–19 | Водещите 20.89 и 10.12 са п.п. спрямо липсата на памет, а не относителни подобрения спрямо най-добрата друга памет. Средните 6.80/5.47 за Qwen-7b също използват липсата на памет въпреки формулировката в §5.2. | Запазване на явна основа за сравнение: съответните средни разлики спрямо най-добрата друга памет са 3.61/2.40 п.п. За по-прецизна статистика са нужни незакръглените резултати. |
| G-U3 | PDF с. 8–9 | Вариантът само с взаимодействия има средни спадове 4.47/3.82 п.п.; този само с изводи — 3.95/3.39 п.п. Това не подкрепя общия извод за по-голям принос на взаимодействията. | Използване на четирите отделни аблационни клетки; разграничаване на зависимата от задачата полза, причинното обяснение и изчислителния бюджет. |
| G-U4 | PDF с. 8, 20 | Няма пълен протокол за отчитане на токените или резултати за закъснение и финансов разход. При FEVER+AutoGen във фиг. 7 оста е приблизително 13.9–14.4 милиона, а означенията на точките — приблизително 1.1–1.9 милиона. | Извличане на дневниците и разграничаване на вход/изход, поддръжка, векторни представяния и общи стойности спрямо стойности за една заявка. Примерът с PDDL във фиг. 3 е описан компромис, а не по-нисък разход спрямо липсата на памет. |
| G-U5 | PDF с. 6, 15, 18–24 | Връзките към подкрепящи епизоди, обратната връзка и инструкциите за обобщаване според доказателствата не установяват разрешаване на конфликти, обезсилване на остарели поуки или контролирано приемане. Разделът за въздействието предупреждава за усилване на компрометирани разсъждения. | Оценяване на ограниченото предложение G9; тези механизми са неоценени в конкретния източник, а не доказано отсъстващи в цялата област. |
| G-U6 | PDF с. 8, 15–16 | Обяснението за влошаването на базовите методи подчертава липсата на памет според ролята, но приложение A.2 описва адаптирано извличане за отделните агенти. Точната референтна информация, видима за Ground Truth Agent, не е зададена тук. | Одит на съответствието на базовите реализации, достъпа до резултатите, инструкциите и равностойността на бюджетите; името на агент не доказва изтичане на данни. |
| G-U7 | PDF с. 4, 6 | Общ насочен многоагентен граф след това се подрежда топологично, което изисква ацикличен граф или времево разгъване; означенията IS/Iret и QR при обновяване не са изцяло съгласувани. | Съпоставка на дефинициите с реализацията преди превеждане на формулите в договори за изпълнение. |
| G-U8 | PDF с. 5, 14–15 | Препратка [73], приложена към общото извличане с MiniLM, идентифицира „Microsoft academic graph“; §5.1 посочва ALL-MINILM-L6-V2, а [81] е MiniLM. | Проверка на модела за векторни представяния и идентификатора му, без възпроизвеждане на несъответстващата препратка. |

Всички записи са аналитични наблюдения върху [@zhang2025gmemory, PDF страниците са посочени по-горе], а не авторски корекции. Числовите проверки използват отпечатаните клетки, а не първични предсказвания. Подробната таблица G01–G09 е в литературната бележка.

**Визуален запис:** PDF с. 2, 4, 5, 7, 8, 9, 17, 18, 19, 20, 21, 22, 23 и 24 са визуализирани и прегледани. Това обхваща фиг. 1, дефинициите на паметта, фиг. 2, табл. 1–3, фиг. 3–5, трите криви за опити/траектории, панелите за разход във фиг. 7, графовите изображения във фиг. 8–11 и релевантните блокове с инструкции. Уравненията за обновяване на с. 6 също са прегледани във визуализирания PDF. Графиките не установяват ефективност на преноса; цветовете на графовите групи не са самостоятелен експеримент. Неясните точни стойности на разходите остават за ръчна проверка и преглед на дневниците. Извличането на текста не изискваше OCR.

Цитираните в статията теория за организационната памет, A-Mem, Mem0 и базови методи за памет не са независимо прегледани като оригинални трудове при тази обработка. Те не са добавени като анализирани библиографски записи. [[Processing-Report-2026-12-15]] · [[ReReview-Proposals-2026-12-15]].
