# English

**English** | [Русский](#russian)

# Test Cases — Kenshi Stealth Mechanics

**Document version:** 0.1  
**Status:** Execution complete within the current scope — 7 COMPLETED, 4 NOT RUN\
**Related document:** [`test-plan.md`](test-plan.md)

## Case register

For each test case, repeat each condition at least five times during the first exploratory tests. Add a row per attempt in the [run log](../test-results/test-summary.md). Use the [test plan](test-plan.md) for trial validity and status definitions. Do not combine results from different game versions or mod setups.

| Test Case ID | Title | Priority | Type | Status |
|---|---|---:|---|---|
| KS-STEALTH-001 | Record baseline stealth state | P1 | Baseline / exploratory | COMPLETED |
| KS-STEALTH-002 | Observe stealth eye indicator states | P1 | UI / functional | COMPLETED |
| KS-STEALTH-003 | Observe effect of distance on visual detection | P1 | Functional / exploratory | COMPLETED |
| KS-STEALTH-004 | Compare visual detection at different Stealth levels | P1 | Functional / comparative | COMPLETED |
| KS-STEALTH-005 | Observe effect of lighting on visual detection | P1 | Functional / comparative | COMPLETED |
| KS-STEALTH-006 | Observe effect of line of sight and obstacles | P1 | Functional / comparative | COMPLETED |
| KS-STEALTH-007 | Compare movement states while sneaking | P2 | Functional / comparative | NOT RUN |
| KS-STEALTH-008 | Observe effect of equipment and carried weight | P2 | Functional / comparative | NOT RUN |
| KS-STEALTH-009 | Observe effect of injuries on stealth | P2 | Functional / comparative | NOT RUN |
| KS-STEALTH-010 | Test detection by sound outside direct line of sight | P1 | Exploratory / AI behavior | COMPLETED |
| KS-STEALTH-011 | Compare detection by sound in different weather / door conditions | P2 | Functional / comparative | NOT RUN |

---

## KS-STEALTH-001 — Record baseline stealth state

**Priority:** P1  
**Type:** Baseline / exploratory  
**Status:** COMPLETED

### Preconditions

- The game version and active mods are recorded.
- A backup of the original save has been created.
- The player character has Stealth level 1.
- A suitable NPC and repeatable location have been chosen.

### Steps

1. Load the separate test save.
2. Record the player character's race, Stealth level, equipment, carried weight and injuries.
3. Record the NPC type/faction, location, time of day and weather.
4. Activate stealth mode.
5. Observe the character while standing still, then while moving under the same conditions.
6. Record the eye indicator and any visible NPC response.
7. Repeat the baseline observation at least five times.

### Expected result / observation target

The baseline record contains enough information to repeat the test. At this stage, there is no expected detection distance or probability.

### Record

Save ID, all environment details, UI state, NPC response, screenshots/video and any invalid trials.

---

## KS-STEALTH-002 — Observe stealth eye indicator states

**Priority:** P1  
**Type:** UI / functional  
**Status:** COMPLETED

### Preconditions

- Baseline environment is recorded.
- Stealth mode is active.
- At least one NPC is close enough for the indicator to change during the observation, if possible.

### Steps

1. Stand outside the NPC's apparent field of view.
2. Record the eye indicator and directional arrow, if present.
3. Move into a position where the NPC may have line of sight to the character.
4. Record any indicator change.
5. Continue only until the NPC visibly reacts or the trial becomes unsafe/unrepeatable.
6. Repeat the observation under the same conditions.

### Expected result / observation target

Record the order of indicator colors. Compare it with the reference: blue = unseen; yellow = in an NPC's line of sight but not yet seen; red = spotted. Check these meanings in the current build. Also record actual NPC behavior.

### Record

Indicator color/state, arrow direction, NPC behavior, time between changes and evidence.

---

## KS-STEALTH-003 — Observe effect of distance on visual detection

**Priority:** P1  
**Type:** Functional / exploratory  
**Status:** COMPLETED

### Preconditions

- Use the same player character and the same NPC for the entire series.
- Fix lighting, weather, equipment, injuries, movement state and NPC facing direction as similar as possible.
- Establish a repeatable distance measurement method. If exact measurement is not available, use fixed landmarks and label distances as estimated.

### Steps

1. Position the player at the most distant repeatable test point with a clear line of sight to the NPC.
2. Activate stealth mode and record the indicator and NPC behavior.
3. Move to the next fixed distance point.
4. Repeat the observation at each point, approaching the NPC without changing other test variables.
5. Repeat the sequence at least five times.

### Expected result / observation target

Check if the indicator and NPC reactions change as the player gets closer. The sources suggest that distance matters. No exact detection radius is expected for all NPCs.

### Record

Distance/landmark, measurement method, indicator state, NPC facing, reaction, time to reaction and trial outcome.

---

## KS-STEALTH-004 — Compare visual detection at different Stealth levels

**Priority:** P1  
**Type:** Functional / comparative  
**Status:** COMPLETED

### Preconditions

- The baseline series at Stealth 1 is complete.
- A safe method of setting or getting comparison skill levels has been set up.
- Each skill-level condition uses a separate copy of the same baseline save if possible.
- Player character, race, gear, weight, injuries, location, NPC, distance, lighting and movement are kept constant.

### Test data

Planned Stealth values: 1, 25, 50, 75 and 100. If a value cannot be set reliably, record it as blocked rather than using an unrecorded value.

### Steps

1. Load the baseline save copy at Stealth 1 and run the fixed visual-detection scenario.
2. Record indicator changes and NPC reactions across at least five trials.
3. Repeat using a separate save copy at the next planned Stealth value.
4. Continue for each available planned value.
5. Compare detection outcomes and time-to-detection observations between values.

### Expected result / observation target

Check if Stealth changes visual detection results, the change from yellow to detected, or both. The hypothesis is that higher Stealth helps the player stay hidden. Tests must show how it works and how large the effect is.

### Record

Displayed and effective skill if clear, save-copy ID, all controlled variables, indicator changes, NPC reactions and trial counts.

---

## KS-STEALTH-005 — Observe effect of lighting on visual detection

**Priority:** P1  
**Type:** Functional / comparative  
**Status:** COMPLETED

### Preconditions

- Same player, NPC, location and positions are used.
- Stealth level, equipment, weight, injuries, movement and line of sight are unchanged.
- Two or more repeatable lighting conditions are available.

### Steps

1. Run the baseline scenario under the first lighting condition.
2. Record the sun/light indicator and NPC response.
3. Repeat under the second lighting condition without changing other variables.
4. Repeat each condition at least five times.

### Expected result / observation target

Check if detection changes when the player is in different light conditions. The sources suggest that light affects stealth. Measure the effect in the game.

### Record

Time of day, local light conditions, light indicator, weather, eye indicator, NPC response and evidence.

---

## KS-STEALTH-006 — Observe effect of line of sight and obstacles

**Priority:** P1  
**Type:** Functional / comparative  
**Status:** COMPLETED

### Preconditions

- Use the same NPC, player, location, distance and lighting.
- Identify repeatable positions with clear line of sight and with a specific obstacle between the NPC and player.
- Avoid changing distance and obstacle type at the same time if possible.

### Steps

1. Perform the scenario with a clear line of sight.
2. Record the eye indicator and NPC response.
3. Repeat with the player behind a fixed obstacle, keeping distance as similar as possible.
4. Repeat the comparison for each chosen obstacle type in separate runs.
5. Record whether the NPC can still react while line of sight appears blocked.

### Expected result / observation target

Check if the obstacle blocks visual detection and if the NPC still reacts. A reaction behind an obstacle does not automatically mean the NPC saw the player. Sound or AI behavior may be the cause.

### Record

Obstacle type, player/NPC positions, line-of-sight check, distance, indicator, NPC response and evidence.

---

## KS-STEALTH-007 — Compare movement states while sneaking

**Priority:** P2  
**Type:** Functional / comparative  
**Status:** NOT RUN

### Preconditions

- Same NPC, distance, lighting, line of sight and player state.
- Player has no injuries and wears the same equipment during the series.

### Steps

1. Observe the player while standing still with stealth mode active.
2. Repeat while walking with stealth mode active.
3. If the game allows a comparable running condition, record it separately and note whether stealth mode remains active.
4. Compare indicator changes and NPC reactions.

### Expected result / observation target

Check if standing still, walking and running give different detection results under the same conditions. Do not judge the result only by the movement animation.

### Record

Movement command/state, whether stealth mode remained active, indicator, NPC response and evidence.

---

## KS-STEALTH-008 — Observe effect of equipment and carried weight

**Priority:** P2  
**Type:** Functional / comparative  
**Status:** NOT RUN

### Preconditions

- Same player character, NPC, location, route, skill level, injuries, lighting and movement.
- Select clearly documented equipment/weight setups.

### Steps

1. Run the baseline scenario with the first equipment/weight setup.
2. Record all worn items and carried weight.
3. Change only the chosen equipment or weight variable.
4. Repeat the same scenario.
5. If testing armor and carried weight separately, run separate comparisons rather than changing both at the same time.

### Expected result / observation target

Check if the chosen equipment or weight changes stealth or detection. The community sources list weight and armor as factors. Test their effect in the current setup.

### Record

Worn equipment, displayed modifiers if available, carried weight, skill, indicator, NPC response and evidence.

---

## KS-STEALTH-009 — Observe effect of injuries on stealth

**Priority:** P2  
**Type:** Functional / comparative  
**Status:** NOT RUN

### Preconditions

- Use a duplicate save for the injured condition.
- Keep the player, NPC, location, equipment, weight, lighting and movement as similar as possible.
- Record the affected body part and injury severity.

### Steps

1. Run the baseline scenario without injuries.
2. Record indicator and NPC response.
3. Load or prepare a separate save with a documented injury.
4. Repeat the same scenario.
5. Compare the observations.

### Expected result / observation target

Check if the chosen injury changes movement, noise or detection. Do not assume that all injuries have the same effect.

### Record

Body part, injury severity, movement speed/state, equipment, indicator, NPC response and evidence.

---

## KS-STEALTH-010 — Test detection by sound outside direct line of sight

**Priority:** P1  
**Type:** Exploratory / AI behavior\
**Status:** COMPLETED\
**Result:** INCONCLUSIVE

### Preconditions

- Select an NPC and a repeatable position where direct line of sight is blocked.
- Confirm the player is not visible to the NPC as far as the test setup allows.
- Keep distance, door state, weather and NPC activity constant during each comparison.

### Steps

1. Position the player behind the chosen obstacle or inside a separate room so direct line of sight is blocked.
2. Keep the player standing still and observe the NPC.
3. Repeat while walking with stealth mode active.
4. Repeat while walking without stealth mode, if safe and comparable.
5. If practical, repeat while running as a separate condition.
6. Record any NPC turn, dialogue, alert, approach or other behavior that follows the player action.

### Expected result / observation target

Check if NPCs react to player movement when they cannot see the player. Check if stealth mode or movement changes the result. Before linking a reaction to sound, check patrol timing and scripted behavior as far as possible.

### Record

Line-of-sight setup, player action, stealth toggle, distance, door state, weather, NPC behavior before/after action and evidence.

---

## KS-STEALTH-011 — Compare detection by sound in different weather / door conditions

**Priority:** P2  
**Type:** Functional / comparative  
**Status:** NOT RUN

### Preconditions

- A repeatable scenario from KS-STEALTH-010 has been set up to investigate possible detection by sound.
- Player action, NPC, distance, line of sight and equipment are fixed.
- Weather and door state can be varied independently.

### Steps

1. Run the scenario with the first weather/door condition.
2. Record NPC responses.
3. Change only the weather condition and repeat.
4. Restore baseline weather; change only the door state and repeat.
5. If comparing several conditions, do not change weather and door state at the same time.

### Expected result / observation target

Check if weather or door state changes NPC reactions that may be related to hearing. Treat published gameplay tips as hypotheses and test them.

### Record

Weather, door state, player action, distance, line-of-sight check, NPC response and evidence.

# Russian

[English](#english) | **Русский**

# Тест-кейсы — механика скрытности в Kenshi

**Версия документа:** 0.1  
**Статус:** Тестирование в текущем объёме завершено — 7 COMPLETED, 4 NOT RUN\
**Связанный документ:** [`test-plan.md`](test-plan.md)

## Реестр тест-кейсов

На этапе первоначального исследовательского тестирования выполнить не менее пяти попыток для каждого условия тест-кейса. Результат каждой попытки записать отдельной строкой в [журнале выполнения](../test-results/test-summary.md). Правила учёта попыток и определения статусов приведены в [тест-плане](test-plan.md). Не объединять результаты, полученные на разных версиях игры или с разными наборами модификаций.

| ID тест-кейса | Название | Приоритет | Тип | Статус |
|---|---|---:|---|---|
| KS-STEALTH-001 | Фиксация исходного состояния скрытности | P1 | Базовое / исследовательское | COMPLETED |
| KS-STEALTH-002 | Исследование состояний индикатора скрытности | P1 | UI / функциональное | COMPLETED |
| KS-STEALTH-003 | Исследование влияния расстояния на визуальное обнаружение | P1 | Функциональное / исследовательское | COMPLETED |
| KS-STEALTH-004 | Сравнение визуального обнаружения при разных уровнях навыка скрытности | P1 | Функциональное / сравнительное | COMPLETED |
| KS-STEALTH-005 | Исследование влияния освещения на визуальное обнаружение | P1 | Функциональное / сравнительное | COMPLETED |
| KS-STEALTH-006 | Исследование влияния прямой видимости и препятствий | P1 | Функциональное / сравнительное | COMPLETED |
| KS-STEALTH-007 | Сравнение состояний движения в режиме скрытности | P2 | Функциональное / сравнительное | NOT RUN |
| KS-STEALTH-008 | Исследование влияния экипировки и переносимого веса | P2 | Функциональное / сравнительное | NOT RUN |
| KS-STEALTH-009 | Исследование влияния травм на скрытность | P2 | Функциональное / сравнительное | NOT RUN |
| KS-STEALTH-010 | Проверка обнаружения по звуку вне прямой видимости | P1 | Исследовательское / поведение ИИ | COMPLETED |
| KS-STEALTH-011 | Сравнение обнаружения по звуку при разных погодных условиях и состояниях дверей | P2 | Функциональное / сравнительное | NOT RUN |

---

## KS-STEALTH-001 — Фиксация исходного состояния скрытности

**Приоритет:** P1  
**Тип:** Базовое / исследовательское  
**Статус:** COMPLETED

### Предусловия

- Версия игры и активные модификации задокументированы.
- Создана резервная копия оригинального сохранения.
- Игровой персонаж имеет 1-й уровень навыка скрытности (Stealth).
- Выбран подходящий NPC и локация, позволяющая воспроизводить условия тестирования.

### Шаги

1. Загрузить отдельное тестовое сохранение.
2. Зафиксировать расу игрового персонажа, уровень навыка скрытности, экипировку, переносимый вес и травмы.
3. Зафиксировать тип и фракцию NPC, локацию, время суток и погодные условия.
4. Активировать режим скрытности.
5. Наблюдать за персонажем сначала в неподвижном состоянии, затем во время движения при тех же условиях.
6. Зафиксировать состояние индикатора скрытности и любую видимую реакцию NPC.
7. Повторить базовое наблюдение не менее пяти раз.

### Ожидаемый результат / цель наблюдения

Запись исходного состояния содержит достаточно информации для повторного выполнения теста. На данном этапе конкретное расстояние или вероятность обнаружения не определены.

### Фиксируемые данные

Идентификатор сохранения, все параметры окружения, состояние интерфейса, реакция NPC, скриншоты или видеозаписи, а также любые некорректные попытки.

---

## KS-STEALTH-002 — Исследование состояний индикатора скрытности

**Приоритет:** P1  
**Тип:** UI / функциональное  
**Статус:** COMPLETED

### Предусловия

- Исходные условия тестирования задокументированы.
- Режим скрытности активен.
- По возможности хотя бы один NPC находится достаточно близко, чтобы состояние индикатора могло измениться во время наблюдения.

### Шаги

1. Расположить персонажа за пределами предполагаемого поля зрения NPC.
2. Зафиксировать состояние индикатора скрытности и направление стрелки, если она присутствует.
3. Переместить персонажа в позицию, в которой он может находиться в прямой видимости NPC.
4. Зафиксировать любые изменения индикатора.
5. Продолжать до появления видимой реакции NPC либо до момента, когда дальнейшее выполнение теста становится небезопасным или условия перестают быть воспроизводимыми.
6. Повторить наблюдение при тех же условиях.

### Ожидаемый результат / цель наблюдения

Зафиксировать последовательность изменения цветов индикатора. Сравнить её со справочным описанием:

- Синий — персонаж не замечен.
- Жёлтый — персонаж находится в прямой видимости NPC, но ещё не замечен.
- Красный — персонаж обнаружен.

Проверить соответствие этих значений текущей версии игры. Дополнительно зафиксировать фактическое поведение NPC.

### Фиксируемые данные

Цвет и состояние индикатора, направление стрелки, поведение NPC, время между изменениями состояния и доказательства.

---

## KS-STEALTH-003 — Исследование влияния расстояния на визуальное обнаружение

**Приоритет:** P1  
**Тип:** Функциональное / исследовательское  
**Статус:** COMPLETED

### Предусловия

- На протяжении всей серии тестов используются один и тот же игровой персонаж и NPC.
- Освещение, погодные условия, экипировка, травмы, состояние движения и направление взгляда NPC остаются максимально одинаковыми.
- Определён воспроизводимый метод измерения расстояния. Если точное измерение невозможно, используются фиксированные ориентиры, а расстояния обозначаются как приблизительные.

### Шаги

1. Расположить игрового персонажа в наиболее удалённой воспроизводимой тестовой точке с прямой видимостью NPC.
2. Активировать режим скрытности и зафиксировать состояние индикатора и поведение NPC.
3. Переместить персонажа в следующую фиксированную точку.
4. Повторить наблюдение в каждой точке, постепенно приближаясь к NPC и не изменяя остальные параметры тестирования.
5. Повторить последовательность не менее пяти раз.

### Ожидаемый результат / цель наблюдения

Проверить, изменяются ли состояние индикатора и реакция NPC при приближении игрового персонажа.

Источники предполагают, что расстояние влияет на обнаружение. При этом не предполагается существование единого точного радиуса обнаружения для всех NPC.

### Фиксируемые данные

Расстояние или ориентир, метод измерения, состояние индикатора, направление взгляда NPC, реакция NPC, время до реакции и результат попытки.

---

## KS-STEALTH-004 — Сравнение визуального обнаружения при разных уровнях навыка скрытности

**Приоритет:** P1  
**Тип:** Функциональное / сравнительное  
**Статус:** COMPLETED

### Предусловия

- Завершена базовая серия тестов с 1-м уровнем навыка скрытности.
- Подготовлен безопасный способ установки или получения уровней навыка для сравнения.
- По возможности для каждого уровня навыка используется отдельная копия одного и того же базового сохранения.
- Игровой персонаж, раса, экипировка, вес, травмы, локация, NPC, расстояние, освещение и состояние движения остаются неизменными.

### Тестовые данные

Запланированные значения навыка скрытности:

- 1
- 25
- 50
- 75
- 100

Если определённое значение невозможно надёжно установить, необходимо отметить соответствующее условие как BLOCKED, а не использовать незадокументированное значение.

### Шаги

1. Загрузить копию базового сохранения с 1-м уровнем навыка скрытности и выполнить фиксированный сценарий визуального обнаружения.
2. Зафиксировать изменения индикатора и реакции NPC в ходе не менее пяти попыток.
3. Повторить сценарий, используя отдельную копию сохранения со следующим запланированным значением навыка скрытности.
4. Продолжить для каждого доступного запланированного значения.
5. Сравнить результаты обнаружения и время до обнаружения между различными значениями навыка.

### Ожидаемый результат / цель наблюдения

Проверить, влияет ли уровень навыка скрытности на результаты визуального обнаружения, переход индикатора из жёлтого состояния в состояние обнаружения или на оба параметра.

Гипотеза заключается в том, что более высокий уровень навыка скрытности помогает персонажу оставаться незамеченным.

Тестирование должно показать, как работает эта зависимость и насколько выражен её эффект.

### Фиксируемые данные

Отображаемый и эффективный уровень навыка, если их можно определить, идентификатор копии сохранения, все контролируемые параметры, изменения индикатора, реакции NPC и количество попыток.

---

## KS-STEALTH-005 — Исследование влияния освещения на визуальное обнаружение

**Приоритет:** P1  
**Тип:** Функциональное / сравнительное  
**Статус:** COMPLETED

### Предусловия

- Используются один и тот же игровой персонаж, NPC, локация и позиции.
- Уровень навыка скрытности, экипировка, вес, травмы, состояние движения и прямая видимость остаются неизменными.
- Доступны два или более воспроизводимых условия освещения.

### Шаги

1. Выполнить базовый сценарий при первом условии освещения.
2. Зафиксировать состояние индикатора освещения и реакцию NPC.
3. Повторить сценарий при втором условии освещения, не изменяя остальные параметры.
4. Повторить каждое условие не менее пяти раз.

### Ожидаемый результат / цель наблюдения

Проверить, изменяется ли обнаружение персонажа при различных условиях освещения.

Источники предполагают, что освещение влияет на скрытность. Необходимо измерить этот эффект непосредственно в игре.

### Фиксируемые данные

Время суток, локальные условия освещения, состояние индикатора освещения, погода, состояние индикатора скрытности, реакция NPC и доказательства.

---

## KS-STEALTH-006 — Исследование влияния прямой видимости и препятствий

**Приоритет:** P1  
**Тип:** Функциональное / сравнительное  
**Статус:** COMPLETED

### Предусловия

- Используются один и тот же NPC, игровой персонаж, локация, расстояние и освещение.
- Определены воспроизводимые позиции с прямой видимостью и с конкретным препятствием между NPC и игровым персонажем.
- По возможности расстояние и тип препятствия не изменяются одновременно.

### Шаги

1. Выполнить сценарий при наличии прямой видимости.
2. Зафиксировать состояние индикатора скрытности и реакцию NPC.
3. Повторить сценарий, расположив игрового персонажа за фиксированным препятствием и сохраняя расстояние максимально близким к исходному.
4. Повторить сравнение для каждого выбранного типа препятствия в отдельных сериях тестирования.
5. Зафиксировать, способен ли NPC реагировать на персонажа, когда прямая видимость предположительно перекрыта.

### Ожидаемый результат / цель наблюдения

Проверить, блокирует ли препятствие визуальное обнаружение и продолжает ли NPC реагировать на игрового персонажа.

Реакция NPC на персонажа за препятствием не обязательно означает, что NPC увидел персонажа. Причиной реакции могут быть звук или особенности поведения ИИ.

### Фиксируемые данные

Тип препятствия, позиции игрового персонажа и NPC, наличие прямой видимости, расстояние, состояние индикатора, реакция NPC и доказательства.

---

## KS-STEALTH-007 — Сравнение состояний движения в режиме скрытности

**Приоритет:** P2  
**Тип:** Функциональное / сравнительное  
**Статус:** NOT RUN

### Предусловия

- Используются один и тот же NPC, расстояние, освещение, условия прямой видимости и состояние игрового персонажа.
- Игровой персонаж не имеет травм и использует одну и ту же экипировку на протяжении всей серии тестов.

### Шаги

1. Наблюдать за игровым персонажем в неподвижном состоянии при активном режиме скрытности.
2. Повторить наблюдение во время ходьбы при активном режиме скрытности.
3. Если игра позволяет создать сопоставимые условия для бега, зафиксировать их отдельно и отметить, остаётся ли режим скрытности активным.
4. Сравнить изменения индикатора и реакции NPC.

### Ожидаемый результат / цель наблюдения

Проверить, отличаются ли результаты обнаружения в неподвижном состоянии, при ходьбе и при беге в одинаковых условиях.

Не оценивать результат исключительно по анимации движения.

### Фиксируемые данные

Команда или состояние движения, активность режима скрытности, состояние индикатора, реакция NPC и доказательства.

---

## KS-STEALTH-008 — Исследование влияния экипировки и переносимого веса

**Приоритет:** P2  
**Тип:** Функциональное / сравнительное  
**Статус:** NOT RUN

### Предусловия

- Используются один и тот же игровой персонаж, NPC, локация, маршрут, уровень навыка, состояние травм, освещение и состояние движения.
- Выбраны и подробно задокументированы варианты экипировки и переносимого веса.

### Шаги

1. Выполнить базовый сценарий с первым вариантом экипировки и переносимого веса.
2. Зафиксировать все надетые предметы и переносимый вес.
3. Изменить только выбранный параметр экипировки или веса.
4. Повторить тот же сценарий.
5. При отдельном тестировании брони и переносимого веса проводить отдельные сравнения, не изменяя оба параметра одновременно.

### Ожидаемый результат / цель наблюдения

Проверить, влияет ли выбранная экипировка или переносимый вес на скрытность либо обнаружение персонажа.

Источники сообщества указывают вес и броню как факторы, влияющие на скрытность. Необходимо проверить их влияние в текущих условиях тестирования.

### Фиксируемые данные

Надетая экипировка, отображаемые модификаторы при их наличии, переносимый вес, уровень навыка, состояние индикатора, реакция NPC и доказательства.

---

## KS-STEALTH-009 — Исследование влияния травм на скрытность

**Приоритет:** P2  
**Тип:** Функциональное / сравнительное  
**Статус:** NOT RUN

### Предусловия

- Для тестирования состояния с травмами используется копия сохранения.
- Игровой персонаж, NPC, локация, экипировка, вес, освещение и состояние движения остаются максимально одинаковыми.
- Зафиксированы повреждённая часть тела и степень тяжести травмы.

### Шаги

1. Выполнить базовый сценарий без травм.
2. Зафиксировать состояние индикатора и реакцию NPC.
3. Загрузить или подготовить отдельное сохранение с задокументированной травмой.
4. Повторить тот же сценарий.
5. Сравнить результаты наблюдений.

### Ожидаемый результат / цель наблюдения

Проверить, влияет ли выбранная травма на движение, создаваемый шум или обнаружение игрового персонажа.

Не предполагать, что все травмы оказывают одинаковое влияние.

### Фиксируемые данные

Повреждённая часть тела, степень тяжести травмы, скорость и состояние движения, экипировка, состояние индикатора, реакция NPC и доказательства.

---

## KS-STEALTH-010 — Проверка обнаружения по звуку вне прямой видимости

**Приоритет:** P1  
**Тип:** Исследовательское / поведение ИИ  
**Статус:** COMPLETED\
**Результат:** INCONCLUSIVE

### Предусловия

- Выбран NPC и воспроизводимая позиция, в которой прямая видимость перекрыта.
- Насколько позволяют условия тестирования, подтверждено, что игровой персонаж не виден NPC.
- Расстояние, состояние двери, погодные условия и активность NPC остаются неизменными в рамках каждого сравнения.

### Шаги

1. Расположить игрового персонажа за выбранным препятствием или в отдельном помещении таким образом, чтобы прямая видимость была перекрыта.
2. Оставить игрового персонажа неподвижным и наблюдать за NPC.
3. Повторить наблюдение во время ходьбы с активным режимом скрытности.
4. Повторить наблюдение во время ходьбы с отключённым режимом скрытности, если это безопасно и условия остаются сопоставимыми.
5. Если это практически осуществимо, повторить наблюдение во время бега в качестве отдельного условия.
6. Зафиксировать любые повороты NPC, реплики, переходы в состояние тревоги, приближение к персонажу или другие изменения поведения, следующие за действием игрового персонажа.

### Ожидаемый результат / цель наблюдения

Проверить, реагируют ли NPC на движение игрового персонажа, когда не могут его видеть.

Проверить, влияет ли режим скрытности или состояние движения на результат.

Прежде чем связывать реакцию NPC со звуком, необходимо по возможности проверить расписание патрулирования и наличие заранее заданного скриптами поведения.

### Фиксируемые данные

Условия прямой видимости, действие игрового персонажа, состояние режима скрытности, расстояние, состояние двери, погода, поведение NPC до и после действия и доказательства.

---

## KS-STEALTH-011 — Сравнение обнаружения по звуку при разных погодных условиях и состояниях дверей

**Приоритет:** P2  
**Тип:** Функциональное / сравнительное  
**Статус:** NOT RUN

### Предусловия

- Подготовлен воспроизводимый сценарий из KS-STEALTH-010 для проверки возможного обнаружения по звуку.
- Действие игрового персонажа, NPC, расстояние, условия прямой видимости и экипировка остаются неизменными.
- Погодные условия и состояние двери могут изменяться независимо друг от друга.

### Шаги

1. Выполнить сценарий при первом сочетании погодных условий и состояния двери.
2. Зафиксировать реакции NPC.
3. Изменить только погодные условия и повторить сценарий.
4. Восстановить исходные погодные условия, изменить только состояние двери и повторить сценарий.
5. При сравнении нескольких условий не изменять погоду и состояние двери одновременно.

### Ожидаемый результат / цель наблюдения

Проверить, влияют ли погодные условия или состояние двери на реакции NPC, которые могут быть связаны со слухом.

Рассматривать опубликованные советы по игровым механикам как гипотезы и проверять их в ходе тестирования.

### Фиксируемые данные

Погодные условия, состояние двери, действие игрового персонажа, расстояние, проверка прямой видимости, реакция NPC и доказательства.
