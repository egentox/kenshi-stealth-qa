# English

**English** | [Русский](#russian)

# Kenshi Stealth Mechanics - QA Study

**Project type:** Personal QA / exploratory testing case study\
**Status:** Completed — all P1 test cases executed\
**Version:** 1.0\
**Platform:** PC / Steam\
**Testing period:** 2026-12-07 — 2026-12-14\

## Overview

This project tests how the stealth system works in **Kenshi**. The goal is to find out what affects NPC detection. It also checks how the stealth indicator relates to NPC behavior and whether NPCs react to movement when direct visibility appears blocked.

This personal QA project is designed to collect reproducible test evidence. I do not have access to the game source code or the internal detection formula.

## Research results

All seven high-priority test cases were completed. Four lower-priority test cases were postponed because of time limitations.

| Metric | Result |
|---|---:|
| Planned test cases | 11 |
| Completed test cases | 7 |
| Test cases not run | 4 |
| P1 test execution | 7/7 (100%) |
| Overall test execution | 7/11 (63.6%) |
| Confirmed defects | 0 |

### Key findings

- Higher Stealth levels generally allowed the player character to move closer to the guards before the indicator changed to yellow or red.
- At Stealth level 25, the player character could move closer to the guards at night than during the day.
- The indicator turned or stayed red near the tested rocks in some observations.
- In the recorded attempts, NPC reactions were observed more often during running than walking. However, sound as the cause of detection was not confirmed.
- Changes in the stealth indicator were not always accompanied by a visible NPC reaction.

Unexpected indicator behavior was also observed after pausing and unpausing the game. The effect of pausing is unclear. All P1 cases were completed within the planned scope. The study covers selected stealth conditions.

See the [Test Summary](test-results/test-summary.md) for detailed results and limitations.

### Observation map

The map shows the test route in Squin and approximate observation points. Exact distances were not measured.

![Observation map](evidence/screenshots/KS-STEALTH-004/map.svg)

See [KS-STEALTH-004](test-results/KS-STEALTH-004.md) for the detailed comparison of Stealth levels and individual attempts.

### Daytime and nighttime comparison

![Lighting comparison](evidence/screenshots/KS-STEALTH-005/map.svg)

See [KS-STEALTH-005](test-results/KS-STEALTH-005.md) for detailed observations.

## Project documentation and evidence

| Resource | Description |
|---|---|
| [Test Plan](docs/test-plan.md) | Test scope and methodology |
| [Test Cases](docs/test-cases.md) | 11 documented test cases |
| [Test Summary](test-results/test-summary.md) | Execution results and key findings |
| [Test Data](test-results/test-data.md) | Test environment and character parameters |
| [Test Reports](test-results/) | Detailed observations and conclusions |
| [Screenshots](evidence/screenshots/) | Visual evidence |
| [Videos](evidence/videos/) | Recorded test attempts |

## Research questions (original scope)

1. What do the stealth eye indicator states mean? Do they match NPC behavior?
2. How does the player's Stealth skill affect detection?
3. How do distance, line of sight, cover and lighting affect visual detection?
4. How do movement, equipment, carried weight and injuries affect the chance of being detected?
5. Can NPCs detect a character through sound, and how do stealth mode, movement, doors and weather affect this?

## Test environment

| Item | Current information |
|---|---|
| Game | Kenshi |
| Store / platform | Steam / PC |
| Installed game version | 1.0.68 |
| Operating system | Windows 10 |
| Game language | English |
| Baseline Stealth level | 1 |
| Baseline save | QA_Stealth_Baseline |
| Mods | Particle Fix; Reduce stones and some other foliage; Reduce Weather Effects; Transparent UI |
| Reported mod versions (in the order listed above) | v3; v2; v1; v2 |
| Exact Workshop titles and load order | Not yet verified |

## Test approach

The original test plan includes six stages:

1. **Baseline and exploratory observation** - capture the current game state and observe stealth behavior
2. **Visual detection** - test distance, Stealth skill, lighting, line of sight, cover and movement while controlling other variables.
3. **Detection by sound** — test whether NPCs react to movement/noise under controlled conditions, separately from visual detection.
4. **Equipment and condition** — test carried weight, equipment and injuries.
5. **Weather** — repeat selected scenarios under different weather conditions.
6. **Analysis and report** — summarize observations, limitations, reproducible issues and possible follow-up tests.

The P2 tests were postponed. Some variables could not be isolated, and fewer attempts were performed in some conditions than originally planned. The test reports describe these limitations.

See [`test-plan.md`](docs/test-plan.md) for the detailed scope and methodology and [`test-cases.md`](docs/test-cases.md) for the test cases.

## Important testing rules

These rules describe the intended test approach. Deviations are recorded in the reports.

- Change one variable at a time.
- Keep the same player character, NPC, location and test conditions within a comparison.
- Record both the stealth indicator and the NPC's actual behavior; do not treat the UI indicator as the only proof of detection.
- Keep a backup of the original save. Use a separate copy for FCS or save editing. Record all changes.
- Record game version, enabled mods and load order where available.

## Initial reference material

These sources help create test hypotheses. They do not replace tests in the game. The Kenshi Wiki is maintained by the community.

- [Kenshi Wiki — Stealth](https://kenshi.wiki/stealth) — describes Stealth, stealth indicators and factors listed as affecting stealth (cover, distance, light, weight and wounds).
- [Kenshi Wiki — Getting Started](https://kenshi.wiki/getting-started) — notes that stealth success can depend on light, skills, equipment, movement, enemy vision range and line of sight.
- [Kenshi Wiki — Changelog](https://kenshi.wiki/changelog) — includes historical patch notes about AI vision ranges and hearing.
- [Kenshi Wiki — Loading Screen](https://kenshi.wiki/loading-screen) — includes gameplay tips about weather, visibility and hearing range.

Treat the mechanics in these sources as **test hypotheses or reference expectations** until tests confirm them in the current environment.

## Project limitations

- The exact detection formula and internal NPC perception values are not currently known.
- Exact distances could not be measured. Observation positions were estimated using landmarks.
- Sound and visual detection could not be isolated.
- Time of day and lighting were tested together, as were distance and terrain.
- Only one main location and NPC type were tested.
- The current environment contains mods, so results may not represent an unmodded game.
- Results describe behavior in the tested build and conditions. They may not apply to every NPC, faction, biome or game situation.

# Russian

[English](#english) | **Русский**

# Kenshi — исследование механики скрытности (QA)

**Тип проекта:** личный QA-проект, исследовательское тестирование\
**Статус:** завершён — все тест-кейсы P1 выполнены\
**Версия:** 1.0\
**Платформа:** PC / Steam\
**Период тестирования:** 07.12.2026 — 14.12.2026\

## Описание

В рамках этого проекта проверяется, как работает система скрытности в игре **Kenshi**. Цель проекта — выяснить, какие факторы влияют на обнаружение игрового персонажа со стороны NPC. Кроме того, в ходе проекта проверяется, как индикатор скрытности соотносится с поведением NPC, а также реагируют ли NPC на движение при предположительно перекрытой прямой видимости.

Это личный QA-проект по сбору воспроизводимых результатов тестирования. У меня нет доступа к исходному коду игры или к внутренней формуле обнаружения.

## Результаты исследования

Все семь приоритетных тест-кейсов выполнены. Четыре тест-кейса с более низким приоритетом отложены из-за ограничений по времени.

| Показатель | Результат |
|---|---:|
| Запланировано тест-кейсов | 11 |
| Выполнено тест-кейсов | 7 |
| Не выполнено тест-кейсов | 4 |
| Выполнение тест-кейсов P1 | 7/7 (100%) |
| Общий прогресс тестирования | 7/11 (63,6%) |
| Подтверждённые дефекты | 0 |

### Основные результаты

- При более высоком уровне скрытности персонаж в целом мог подойти ближе к охранникам до изменения индикатора на жёлтый или красный.
- При уровне скрытности 25 ночью персонаж мог подойти к охранникам ближе, чем днём.
- В отдельных наблюдениях рядом с проверенными камнями индикатор становился красным или оставался красным.
- В записанных попытках при беге реакции NPC наблюдались чаще, чем при ходьбе. Однако обнаружение именно по звуку подтвердить не удалось.
- Изменения индикатора скрытности не всегда сопровождались видимыми изменениями поведения NPC.

Также наблюдалось неожиданное поведение индикатора после постановки и снятия игры с паузы. Влияние паузы не подтверждено. Все кейсы P1 выполнены в рамках текущего исследования, которое охватывает отдельные условия скрытности.

Подробные результаты и ограничения приведены в [итоговом отчёте](test-results/test-summary.md).

### Карта наблюдений

На карте показаны маршрут тестирования в Сквине и приблизительные позиции наблюдения. Точные расстояния не измерялись.

![Карта наблюдений](evidence/screenshots/KS-STEALTH-004/map.svg)

Подробное сравнение уровней скрытности и отдельных попыток приведено в [KS-STEALTH-004](test-results/KS-STEALTH-004.md).

### Сравнение дневных и ночных условий

![Сравнение освещения](evidence/screenshots/KS-STEALTH-005/map.svg)

Подробные наблюдения приведены в [KS-STEALTH-005](test-results/KS-STEALTH-005.md).

## Документация и доказательства

| Материал | Описание |
|---|---|
| [Тест-план](docs/test-plan.md) | Объём и методология тестирования |
| [Тест-кейсы](docs/test-cases.md) | 11 задокументированных тест-кейсов |
| [Итоговый отчёт](test-results/test-summary.md) | Результаты выполнения и основные выводы |
| [Тестовые данные](test-results/test-data.md) | Окружение и параметры персонажа |
| [Отчёты о тестировании](test-results/) | Подробные наблюдения и выводы |
| [Скриншоты](evidence/screenshots/) | Визуальные доказательства |
| [Видеозаписи](evidence/videos/) | Записи тестовых попыток |

## Вопросы исследования (исходный объём)

1. Что означают цвета индикатора и соответствуют ли они поведению NPC?
2. Как влияет уровень Stealth?
3. Как влияют расстояние, прямая видимость, препятствия и освещение?
4. Как влияют движение, экипировка, вес и травмы?
5. Возможно ли обнаружение по звуку? Как влияют движение, режим скрытности, двери и погода?

## Тестовое окружение

| Параметр | Значение |
|---|---|
| Игра | Kenshi |
| Платформа | Steam / PC |
| Версия игры | 1.0.68 |
| ОС | Windows 10 |
| Язык игры | Английский |
| Начальный Stealth | 1 |
| Сохранение | QA_Stealth_Baseline |
| Моды | Particle Fix; Reduce stones and some other foliage; Reduce Weather Effects; Transparent UI |
| Указанные версии модов (в порядке списка выше) | v3; v2; v1; v2 |
| Точные названия в Workshop и порядок загрузки | Ещё не проверены |

## Подход

Первоначальный тест-план включает шесть этапов:

1. **Базовое и исследовательское наблюдение** — фиксация текущего состояния игры и наблюдение за поведением в режиме скрытности
2. **Визуальное обнаружение** — проверка расстояния, навыка «Скрытность», освещения, линии видимости, укрытий и движения при контроле других переменных.
3. **Обнаружение по звуку** — проверка реакции NPC на движение/шум в контролируемых условиях, отдельно от визуального обнаружения.
4. **Снаряжение и состояние** — проверка веса переносимого груза, снаряжения и травм.
5. **Погода** — повторить выбранные сценарии при разных погодных условиях.
6. **Анализ и отчет** — обобщить наблюдения, ограничения, проблемы, которые удалось воспроизвести, и возможные последующие тесты.

Тесты P2 отложены. Некоторые переменные не удалось изолировать, а количество попыток в отдельных условиях было меньше запланированного. Эти ограничения описаны в отчётах.

Подробную информацию об объёме работ и методологии см. в файле [Тест-план](docs/test-plan.md), а тестовые случаи — в файле [Тест-кейсы](docs/test-cases.md)

## Важные правила проведения тестирования

Правила описывают запланированный подход. Отклонения зафиксированы в отчётах.

- Изменять по одной переменной за раз.
- В рамках одного сравнения использовать одного и того же игрового персонажа, NPC, локацию и условия тестирования.
- Фиксировать как индикатор скрытности, так и фактическое поведение NPC; не считать индикатор интерфейса единственным доказательством обнаружения.
- Сохранять резервную копию исходного файла сохранения. Использовать отдельную копию для FCS или редактирования файлов сохранения. Фиксировать все изменения.
- Записывать версию игры, включённые моды и порядок их загрузки, если он известен.

## Источники гипотез

Эти источники помогают формулировать гипотезы для тестирования. Они не заменяют тесты в игре. Вики-проект «Kenshi» поддерживается сообществом.

- [Stealth](https://kenshi.wiki/stealth) — описывает понятие «незаметности», показатели незаметности, а также факторы, влияющие на незаметность (укрытие, расстояние, освещение, вес и ранения).
- [Getting Started](https://kenshi.wiki/getting-started) — отмечает, что успех при скрытном передвижении может зависеть от освещения, навыков, снаряжения, передвижения, дальности обзора противника и линии видимости.
- [Changelog](https://kenshi.wiki/changelog) — содержит исторические сведения об изменениях, касающихся дальности зрения и слуха ИИ.
- [Loading Screen](https://kenshi.wiki/loading-screen) — содержит советы по игровому процессу, касающиеся погоды, видимости и дальности слышимости.

## Ограничения

- Точная формула обнаружения и внутренние значения восприятия NPC на данный момент неизвестны.
- Точные расстояния измерить не удалось. Позиции наблюдения определялись приблизительно по игровым ориентирам.
- Не удалось изолировать звуковое и визуальное обнаружение.
- Время суток и освещение проверялись вместе, как и расстояние и рельеф.
- Проверены только одна основная локация и один тип NPC.
- В текущей среде используются модификации, поэтому результаты могут не отражать ситуацию в игре без модификаций.
- Результаты описывают поведение в тестируемой сборке и условиях. Они могут не распространяться на всех NPC, фракции, биомы или игровые ситуации.
