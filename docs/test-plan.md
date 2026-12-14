# English

**English** | [Русский](#russian)

# Test Plan — Kenshi Stealth Mechanics

**Document version:** 0.1  
**Status:** Draft

## 1. Objective

Test how the stealth system works in Kenshi. Focus on how NPCs detect the player. Find and record how Stealth skill and game conditions affect detection by sight and sound.

The project aims to produce repeatable observations, test cases, evidence and a short test summary. It does not aim to reverse-engineer the whole game engine.

## 2. Background and test basis

Community-maintained Kenshi reference pages describe the following as related to stealth or detection:

- distance, lighting and cover;
- carried weight, armor/equipment and wounds;
- player skill, movement, enemy vision range and line of sight;
- differences between visual detection and hearing.

Older patch notes also describe changes to NPC vision range and hearing. These sources help design the tests. However, they do not confirm how the system works in the current game version.

References:

1. https://kenshi.wiki/stealth
2. https://kenshi.wiki/getting-started
3. https://kenshi.wiki/changelog
4. https://kenshi.wiki/loading-screen

## 3. Scope

### 3.1 In scope

**Visual detection**
- Meaning and changes of the stealth eye indicator.
- Distance between player and NPC.
- Player Stealth skill level.
- NPC line of sight and facing direction.
- Environmental cover and obstacles.
- Surrounding light and time of day.
- Player movement state while stealth is active.

**Detection by sound**
- Whether NPCs can react to player movement while the player is outside their line of sight.
- Stealth mode versus non-stealth mode.
- Walking versus running, if the difference is clear.
- Relevant environmental conditions such as closed doors and weather, in a later test phase.

**Player state and environment**
- Equipment and carried weight.
- Injuries.
- Weather comparisons under matched conditions.

### 3.2 Out of scope for the first study version

- Full reverse-engineering of the game's detection formula or AI source code.
- Pickpocketing, lockpicking, theft success calculations and assassination success calculations.
- Disguise and bounty detection, except as possible follow-up research.
- Testing every race, NPC type, faction, biome and difficulty setup.

These topics may be added in a later version if the initial study is completed.

## 4. Test strategy

### Phase 0 — Environment and baseline

1. Record the installed game version, OS, language, exact mod names, mod versions and load order.
2. Create a separate baseline test save and a backup.
3. Choose a location where tests can be repeated. Choose an NPC that stays in the same position and behaves consistently during a trial.
4. Record player race, Stealth level, equipment, carried weight, injuries, time, weather and NPC type/faction.
5. Run initial observations without changing save data or using external tools.

### Phase 1 — Visual detection

Test one variable at a time. Start with the current Stealth level of 1. After the baseline tests, compare other skill levels. Use separate save copies if there is a safe and repeatable way to set the skill.

Suggested skill comparison points: 1, 25, 50, 75 and 100. These are planned test values. They do not describe the game formula or how the skill limit works.

For each condition, record:
- estimated or measured player-to-NPC distance and the measurement method;
- NPC facing direction and whether line of sight is clear;
- lighting and time of day;
- player movement state;
- eye indicator state and any directional indicator;
- actual NPC response (turning, dialogue, alert, pursuit, attack or no visible response);
- time from entering the related condition to a change in state, if it can be measured.

### Phase 2 — Detection by sound

Keep the player outside the NPC's direct line of sight. Compare movement conditions and record NPC reactions. Before linking a reaction to sound, check other possible causes: sight, scripted behavior, patrol changes and other factors.

Use standing still as the baseline. Compare walking with stealth mode on and off, and add running if conditions remain comparable. Compare open and closed doors while keeping line of sight blocked.

### Phase 3 — Equipment and player condition

Compare equipment, carried weight and injuries separately. Keep other variables as stable as possible. Record base and effective Stealth, worn equipment, carried weight, visible modifiers, health and limb condition, movement mode and speed, the stealth indicator and NPC reactions.

### Phase 4 — Weather comparisons

Repeat selected scenarios in clear weather, rain, dust storms or other available conditions, using the same location, character, NPC and route where possible. Record lighting changes and any conditions that cannot be held constant. For KS-STEALTH-011, vary weather and door state in separate comparisons.

### Phase 5 — Analysis and reporting

- Compare observations between controlled conditions.
- Separate confirmed observations from hypotheses and unexplained variation.
- Report repeatable bugs only when there is enough evidence for the expected behavior. Check other possible causes first.
- Document limitations, untested combinations and follow-up questions.

## 5. Test design and controls

### 5.1 Controlled variables

Keep these factors the same unless the test checks one of them:

- player character, race and base Stealth level;
- target NPC and NPC type/faction;
- location and test route;
- player-to-NPC starting position and NPC facing direction;
- time of day, lighting, weather and game speed;
- equipment and carried weight;
- injuries and limb condition;
- movement mode and stealth toggle state;
- active mods and mod load order;
- save state and related NPC state.

Restore baseline conditions before each trial where possible. Record NPC changes caused by the test action as observations. If an unrelated change invalidates the trial, record the reason and exclude the trial from the controlled comparison.

### 5.2 Repetitions

Run at least **5 trials per condition** during the initial exploratory pass. If results vary, increase the sample and describe the variation. Five trials are enough for an initial check. Record total, valid and invalid attempts, reasons for exclusion, and observations for each series. An exact detection probability requires more data.

### 5.3 Measurement

Do not invent exact distances. First check if the game has a reliable way to measure character coordinates or distance. Until then, use repeatable landmarks and clearly label distance as estimated. Keep the measurement method consistent within a comparison. For timing, record the measurement method and specify whether it uses real time or game time.

### 5.4 Detection signals

Record two separate categories:

1. **UI signal:** stealth eye state, directional arrow and any light indicator.
2. **NPC behavior:** visible turn/attention, dialogue, alert, pursuit, attack or other reproducible reaction.

Record the timing and order of indicator changes. A UI change alone cannot establish which NPC detected the character or what triggered detection. If the NPC does not attack, it may still have noticed the character.

## 6. Entry criteria

Testing may begin when:

- the game launches and the chosen save loads;
- the original save has a backup;
- the game version and active mods are recorded;
- the player character's race and Stealth level are recorded;
- a suitable NPC and repeatable location have been chosen;
- the test case's preconditions can be set up.

## 7. Exit criteria

The first version of the study is complete when:

- all P1 test cases have been run or clearly marked blocked;
- each run test has actual results and evidence or a reason why evidence was not available;
- major observations have been repeated;
- results distinguish visual detection from possible detection by sound and document which observations remain hypotheses;
- limitations and open questions are documented;
- unrun cases have recorded statuses;
- a test summary has been written.

Run P2 cases as conditions permit.

## 8. Risks and limitations

| Risk | Mitigation |
|---|---|
| NPC movement or AI state changes between attempts | Use a stable NPC if possible; record state; mark inconsistent trials as invalid |
| Other NPCs influence the indicator | Prefer an isolated NPC and record other NPCs nearby |
| The stealth skill levels up during testing | Check the displayed level before and after every test series; use a save copy for controlled levels |
| Distance cannot be measured precisely | Use repeatable landmarks; record the measurement method and uncertainty |
| NPC draw distance obscures position or facing | Record when position or facing cannot be established reliably |
| UI state is mistaken for actual NPC detection | Record UI and NPC behavior separately |
| The cause of an NPC reaction is unclear | Check possible causes and document which ones remain hypotheses |
| A single random outcome is mistaken for a rule | Repeat trials and report the sample size |
| Time of day or weather changes during a trial | Record starting and ending conditions and repeat the trial if needed |
| Variables cannot be changed independently | Record coupled variables and limits on the comparison |
| Save editing changes more than the intended value | Keep a backup; use a duplicate save; record every edit |

## 9. Deliverables

Project documentation is available in English and Russian.

- `README.md` — project overview and status (English).
- `README.ru.md` — project overview and status (Russian).
- `docs/en/` — English test plan and test cases.
- `docs/ru/` — Russian test plan and test cases.
- `test-results/` — test execution records, run notes, and final summary.
- `bug-reports/` — reproducible issues only.
- `evidence/` — screenshots and videos supporting observations.

## 10. Result classification

Use the following statuses:

- **IN PROGRESS** — execution started and has yet to finish.

- **PASS** — observed behavior matches the documented expected result under the stated conditions.
- **FAIL** — the actual result differs from the documented, justified expected result.
- **BLOCKED** — the test cannot be completed because a precondition or required tool is not available.
- **NOT RUN** — the test has not been run.
- **INCONCLUSIVE** — observations vary or available evidence is not enough to determine the result.
- **COMPLETED** — the research scenario was completed without a PASS/FAIL evaluation.

Use PASS or FAIL when the expected behavior has a documented basis. Mark an exploratory case COMPLETED when execution is complete. Record INCONCLUSIVE as the result when the evidence does not settle the question.

If a result differs from a wiki description or an untested hypothesis, record it as an observation or an inconclusive result first. Do not automatically report it as a bug.

# Russian

[English](#english) | **Русский**

# Тест-план — механика скрытности в Kenshi

**Версия:** 0.1
**Статус:** Черновик

## 1. Цель

Исследовать работу системы скрытности в игре Kenshi, уделяя основное внимание механике обнаружения игрового персонажа NPC.

Выяснить и задокументировать, как уровень навыка скрытности и различные игровые условия влияют на визуальное обнаружение и обнаружение по звуку.

Цель проекта — получить воспроизводимые результаты наблюдений, подготовить тест-кейсы, собрать подтверждающие материалы и составить итоговый отчёт о тестировании.

Проект не предполагает полного реверс-инжиниринга игрового движка.

## 2. Основания тестирования

В справочных материалах по игре Kenshi, поддерживаемых сообществом, описываются следующие факторы, связанные со скрытностью и обнаружением:

- Расстояние, освещение и укрытия.
- Переносимый вес, броня, экипировка и травмы.
- Уровень навыка скрытности и режим передвижения.
- Дальность зрения NPC, направление взгляда и прямая видимость.
- Различия между визуальным обнаружением и обнаружением по звуку.

В более ранних описаниях обновлений игры также упоминаются изменения механик зрения и слуха NPC.

Эти источники используются при разработке тест-кейсов и формировании гипотез. Однако они не гарантируют, что описанное поведение соответствует текущей версии игры.

### Источники

1. https://kenshi.wiki/stealth
2. https://kenshi.wiki/getting-started
3. https://kenshi.wiki/changelog
4. https://kenshi.wiki/loading-screen

## 3. Область тестирования

### 3.1 Входит в область тестирования

**Визуальное обнаружение**

- Значение и изменение состояний индикатора скрытности.
- Расстояние между игровым персонажем и NPC.
- Уровень навыка скрытности.
- Прямая видимость и направление взгляда NPC.
- Укрытия и препятствия.
- Освещение и время суток.
- Режим передвижения при активной скрытности.

**Обнаружение по звуку**

- Возможность обнаружения игрового персонажа вне прямой видимости NPC.
- Сравнение поведения NPC при активном и отключённом режиме скрытности.
- Сравнение ходьбы и бега, если условия позволяют провести такое сравнение.
- Влияние открытых и закрытых дверей на обнаружение.

**Состояние игрового персонажа**

- Экипировка.
- Переносимый вес.
- Травмы и состояние конечностей.

**Окружающая среда**

- Влияние различных погодных условий на обнаружение.
- Сравнение результатов тестирования при разных погодных условиях.

### 3.2 Не входит в область тестирования

- Полный реверс-инжиниринг формулы обнаружения или исходного кода ИИ.
- Расчёт вероятности успешного выполнения карманных краж, взлома замков, краж и скрытных нокаутов.
- Механики маскировки и распознавания разыскиваемых персонажей.
- Тестирование всех рас, типов NPC, фракций, биомов и настроек сложности.

Эти направления могут быть добавлены в последующих версиях исследования.

## 4. Стратегия тестирования

### Этап 0 — Тестовое окружение и исходные условия

1. Зафиксировать версию игры, операционную систему, язык игры, названия установленных модификаций, их версии и порядок загрузки, если эти данные доступны.
2. Создать отдельное базовое тестовое сохранение и его резервную копию.
3. Выбрать локацию, позволяющую воспроизводить условия тестирования.
4. Выбрать NPC с максимально стабильным поведением.
5. Зафиксировать расу игрового персонажа, уровень навыка скрытности, экипировку, переносимый вес, травмы, время суток, погоду, тип и фракцию NPC.
6. Провести первоначальное исследовательское тестирование без изменения данных сохранения внешними инструментами.

### Этап 1 — Визуальное обнаружение

Проводить тестирование, изменяя по одной переменной за раз. Остальные параметры по возможности оставлять неизменными.

Начать с базового уровня навыка скрытности — 1.

После завершения базовых тестов сравнить результаты при других уровнях навыка. Использовать отдельные копии базового сохранения, если доступен безопасный и воспроизводимый способ изменения уровня навыка.

Запланированные значения навыка скрытности:

- 1
- 25
- 50
- 75
- 100

Эти значения выбраны для сравнительного тестирования. Они не предполагают существования определённых пороговых значений или линейной зависимости между уровнем навыка и обнаружением.

Для каждого условия фиксировать:

- Измеренное или приблизительное расстояние между игровым персонажем и NPC.
- Метод определения расстояния.
- Направление взгляда NPC.
- Наличие или отсутствие препятствий на линии видимости.
- Освещение и время суток.
- Режим передвижения игрового персонажа.
- Состояние индикатора скрытности и индикаторов направления.
- Фактическую реакцию NPC: поворот, диалог, тревогу, преследование, атаку или отсутствие видимой реакции.
- Время до изменения состояния индикатора или реакции NPC, если его можно измерить.

### Этап 2 — Обнаружение по звуку

Расположить игрового персонажа вне прямой видимости NPC.

Сравнить различные режимы передвижения и зафиксировать реакции NPC.

Прежде чем связывать реакцию NPC со звуком, необходимо рассмотреть другие возможные причины:

- Визуальное обнаружение.
- Скриптовое поведение.
- Изменение маршрута патрулирования.
- Реакцию на других персонажей или события окружающего мира.

Сравнить следующие условия:

- Неподвижное состояние.
- Передвижение с активным режимом скрытности.
- Передвижение с отключённым режимом скрытности.
- Ходьба и бег, если возможно обеспечить сопоставимые условия.

Сравнить открытое и закрытое состояние двери, сохраняя перекрытую прямую видимость в обоих условиях.

### Этап 3 — Экипировка и состояние персонажа

Исследовать влияние экипировки, переносимого веса и травм по отдельности.

Остальные переменные по возможности оставлять неизменными.

Фиксировать:

- Базовый уровень навыка скрытности.
- Эффективный уровень навыка с учётом модификаторов, если он доступен.
- Используемую экипировку.
- Переносимый вес.
- Видимые модификаторы характеристик.
- Состояние здоровья и конечностей.
- Скорость и режим передвижения.
- Состояние индикатора скрытности.
- Реакцию NPC.

### Этап 4 — Погодные условия

Повторить выбранные тест-кейсы при различных погодных условиях, чтобы определить, влияет ли погода на обнаружение игрового персонажа.

Возможные условия для сравнения:

- Ясная погода.
- Дождь.
- Пыльная буря.
- Другие доступные погодные условия.

Использовать одну и ту же локацию, игрового персонажа, NPC и маршрут тестирования, если это возможно.

Фиксировать изменения освещения, если они связаны с погодными условиями.

Если невозможно изменить погоду без изменения других параметров, задокументировать это ограничение.

Не предполагать заранее, что погодные условия обязательно влияют на скрытность. В KS-STEALTH-011 сравнивать погоду и состояние двери отдельно.

### Этап 5 — Анализ результатов

- Сравнить результаты, полученные в контролируемых условиях.
- Определить повторяющиеся закономерности.
- Отделить подтверждённые наблюдения от гипотез и необъяснимых отклонений.
- Проверить возможные причины обнаруженных отклонений.
- При наличии достаточных оснований зарегистрировать воспроизводимые дефекты.
- Задокументировать ограничения, непроверенные комбинации условий и открытые вопросы.
- Подготовить итоговый отчёт о тестировании.

## 5. Методика и контроль

### 5.1 Контролируемые переменные

Следующие параметры должны оставаться неизменными, если они не являются предметом текущего тестирования:

- Игровой персонаж и его раса.
- Базовый уровень навыка скрытности.
- Целевой NPC, его тип и фракция.
- Локация и маршрут тестирования.
- Начальное положение игрового персонажа относительно NPC.
- Начальное направление взгляда NPC.
- Время суток и освещение.
- Погодные условия.
- Экипировка и переносимый вес.
- Травмы и состояние конечностей.
- Режим передвижения.
- Состояние режима скрытности.
- Скорость игрового времени.
- Активные модификации и порядок их загрузки.
- Исходное состояние сохранения.

Перед каждой попыткой необходимо по возможности восстановить исходные условия тестирования.

Если NPC изменяет своё состояние в результате действий игрового персонажа, это изменение фиксируется как результат тестирования.

Если состояние NPC изменяется по посторонним причинам, не связанным с проверяемым действием, попытка может быть признана недействительной.

Причина признания попытки недействительной должна быть задокументирована. Такая попытка не включается в сравнение результатов контролируемых условий.

### 5.2 Повторения

На этапе первоначального исследовательского тестирования проводить не менее **5 попыток для каждого проверяемого условия**.

Если результаты различаются, увеличить количество попыток и задокументировать наблюдаемые различия.

Пяти попыток достаточно для первоначального исследования, но недостаточно для точной статистической оценки вероятности обнаружения.

Для каждой серии фиксировать:

- Общее количество попыток.
- Количество действительных попыток.
- Количество недействительных попыток.
- Причины исключения попыток.
- Полученные результаты.

### 5.3 Измерения

Не использовать неподтверждённые точные значения расстояния.

Необходимо определить, существует ли надёжный способ измерения координат персонажей или расстояния между ними.

Если точное измерение недоступно, использовать фиксированные ориентиры и воспроизводимые тестовые позиции.

В таком случае расстояние должно быть обозначено как приблизительное либо описано через выбранные ориентиры.

В рамках одного сравнения необходимо придерживаться единого метода измерения.

При измерении времени необходимо указывать используемый метод и различать реальное и игровое время.

### 5.4 Признаки обнаружения

Фиксировать две отдельные категории наблюдений:

1. **Состояние интерфейса:**
   - Цвет индикатора скрытности.
   - Направление стрелки индикатора.
   - Состояние индикатора освещения.
   - Время и последовательность изменений.

2. **Поведение NPC:**
   - Поворот в сторону игрового персонажа.
   - Изменение направления движения.
   - Диалог.
   - Переход в состояние тревоги.
   - Приближение или преследование.
   - Атака.
   - Отсутствие видимой реакции.

Изменение индикатора скрытности необходимо фиксировать отдельно от фактического поведения NPC.

Само по себе изменение индикатора не позволяет определить, какой именно NPC обнаружил персонажа и что стало причиной обнаружения.

Отсутствие атаки также не означает, что игровой персонаж остался незамеченным.

## 6. Критерии начала тестирования

Тестирование может быть начато, когда:

- Игра запущена и загружено выбранное тестовое сохранение.
- Создана резервная копия базового сохранения.
- Зафиксированы версия игры и активные модификации.
- Зафиксированы раса игрового персонажа и уровень навыка скрытности.
- Выбраны подходящие NPC и локация, позволяющая воспроизводить условия тестирования.
- Выполнены предусловия соответствующего тест-кейса.

## 7. Критерии завершения тестирования

Первая версия исследования считается завершённой, когда:

- Все тест-кейсы с приоритетом P1 выполнены либо имеют обоснованный статус BLOCKED.
- Для каждого выполненного тест-кейса задокументированы фактические результаты.
- Собраны подтверждающие материалы либо указаны причины их отсутствия.
- Основные наблюдения проверены повторными попытками.
- Подтверждённые наблюдения отделены от гипотез.
- Визуальное обнаружение и возможное обнаружение по звуку рассматриваются отдельно.
- Задокументированы ограничения исследования и открытые вопросы.
- Зафиксированы статусы невыполненных тест-кейсов.
- Подготовлен итоговый отчёт о тестировании.

Тест-кейсы с приоритетом P2 выполняются по возможности в рамках первой версии исследования.

## 8. Риски и ограничения

| Риск | Меры по снижению риска |
|---|---|
| Изменение положения или состояния NPC между попытками | Использовать NPC с максимально стабильным поведением, восстанавливать исходные условия и фиксировать посторонние изменения |
| Влияние других NPC на индикатор скрытности | По возможности выбирать изолированного NPC и фиксировать присутствие других NPC |
| Повышение уровня навыка скрытности во время тестирования | Проверять уровень навыка до и после попыток, при необходимости загружать базовое сохранение |
| Невозможность точного измерения расстояния | Использовать фиксированные ориентиры и документировать метод измерения |
| Ограниченная дальность прорисовки NPC | Фиксировать невозможность надёжного определения положения или направления взгляда NPC |
| Ошибочная интерпретация состояния индикатора скрытности | Фиксировать состояние интерфейса и фактическое поведение NPC отдельно |
| Ошибочное определение причины обнаружения | Рассматривать альтернативные причины реакции NPC и отделять наблюдения от гипотез |
| Случайный результат принимается за закономерность | Повторять попытки и указывать размер выборки |
| Изменение времени суток или погоды во время попытки | Фиксировать начальные и конечные условия, при необходимости повторять попытку |
| Невозможность независимо изменять отдельные параметры | Документировать связанные переменные и ограничения сравнения |
| Повреждение или случайная перезапись базового сохранения | Создавать резервные копии и использовать отдельные копии сохранения для экспериментов |

## 9. Итоговые материалы

Основная документация проекта представлена на английском и русском языках.

- `README.md` — описание и статус проекта на английском языке.
- `README.ru.md` — описание и статус проекта на русском языке.
- `docs/en/` — тест-план и тест-кейсы на английском языке.
- `docs/ru/` — тест-план и тест-кейсы на русском языке.
- `test-results/` — результаты выполнения тест-кейсов, исследовательские наблюдения и итоговый отчёт.
- `bug-reports/` — отчёты о подтверждённых дефектах.
- `evidence/` — скриншоты и видеозаписи, подтверждающие наблюдения.

Подтверждающие материалы и исходные результаты тестирования могут использоваться обеими языковыми версиями документации.

## 10. Статусы тестирования

Используются следующие статусы:

- **NOT RUN** — тест-кейс ещё не выполнялся.
- **IN PROGRESS** — выполнение тест-кейса начато, но не завершено.
- **PASS** — фактический результат соответствует задокументированному ожидаемому результату.
- **FAIL** — фактический результат не соответствует задокументированному ожидаемому результату.
- **BLOCKED** — выполнение тест-кейса невозможно из-за невыполненных предусловий, отсутствия инструментов или других ограничений.
- **INCONCLUSIVE** — имеющихся данных недостаточно для однозначного определения результата.
- **COMPLETED** — исследовательский сценарий завершён и результаты задокументированы без оценки PASS или FAIL.

Статусы PASS и FAIL используются для тест-кейсов с определённым и обоснованным ожидаемым результатом.

Для завершённого исследовательского сценария используется статус COMPLETED. Если данных недостаточно для вывода, отдельно указывается результат INCONCLUSIVE.

Отклонение от непроверенной гипотезы или описания в справочных материалах не является достаточным основанием для регистрации дефекта.

Перед составлением баг-репорта необходимо проверить воспроизводимость проблемы, собрать подтверждающие материалы и обосновать ожидаемое поведение.