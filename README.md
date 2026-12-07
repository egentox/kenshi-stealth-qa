# English

**English** | [Русский](#russian)

# Kenshi Stealth Mechanics - QA Study

**Project type:** Personal QA / exploratory testing case study
**Status:** Documentation draft · 11 cases NOT RUN
**Version:** 0.1
**Platform:** PC / Steam

## Overview

This project tests how the stealth system works in **Kenshi**. The goal is to find out what affects NPC detection. It also checks how the stealth indicator relates to NPC behaviour and how NPCs detect the player by sight or sound.

This personal QA project is designed to collect reproducible test evidence. I do not have access to the game source code or the internal detection formula.

## Research questions

1. What do the stealth eye indicator states mean? Do they match NPC behaviour?
2. How does the player's Stealth skill affect detection?
3. How do distance, line of sight, cover and lighting affect visual detection?
4. How do movement, equipment, carried weight and injuries affect the chance of being detected?
5. Can NPCs detect a character through sound, and how do stealth mode, movement, doors and weather affect this?

## Current test environment

| Item | Current information |
|---|---|
| Game | Kenshi |
| Store / platform | Steam / PC |
| Installed game version | 1.0.68 |
| Operating system | Windows 10 |
| Game language | English |
| Current character Stealth | 1 |
| Baseline save | QA_Stealth_Baseline |
| Mods | Particle Fix; Reduce stones and some other foliage; Reduce Weather Effects; Transparent UI |
| Reported mod versions (in the order listed above) | v3; v2; v1; v2 |
| Exact Workshop titles and load order | Not yet verified |

## Test approach

The tests have six stages:

1. **Baseline and exploratory observation** - capture the current game state and observe stealth behaviour
2. **Visual detection** - test distance, Stealth skill, lighting, line of sight, cover and movement while controlling other variables.
3. **Detection by sound** — test whether NPCs react to movement/noise under controlled conditions, separately from visual detection.
4. **Equipment and condition** — test carried weight, equipment and injuries.
5. **Weather** — repeat selected scenarios under different weather conditions.
6. **Analysis and report** — summarize observations, limitations, reproducible issues and possible follow-up tests.

See [`test-plan.md`](docs/test-plan.md) for the detailed scope and methodology and [`test-cases.md`](docs/test-cases.md) for the test cases.

## Evidence and results

- [Test status and planned run log](test-results/test-summary.md).
- Planned evidence paths: `evidence/screenshots/` and `evidence/videos/`. No evidence has been added yet.

## Important testing rules

- Change one variable at a time.
- Keep the same player character, NPC, location and test conditions within a comparison.
- Record both the stealth indicator and the NPC's actual behavious; do not treat the UI indicator as the only proof of detection.
- Keep a backup of the original save. Use a separate copy for FCS or save editing. Record all changes.
- Record game version, enabled mods and load order for every test run.

## Initial reference material

These sources help create test hypotheses. They do not replace tests in the game. The Kenshi Wiki is maintained by the community.

- [Kenshi Wiki — Stealth](https://kenshi.wiki/stealth) — describes Stealth, stealth indicators and factors listed as affecting stealth (cover, distance, light, weight and wounds).
- [Kenshi Wiki — Getting Started](https://kenshi.wiki/getting-started) — notes that stealth success can depend on light, skills, equipment, movement, enemy vision range and line of sight.
- [Kenshi Wiki — Changelog](https://kenshi.wiki/changelog) — includes historical patch notes about AI vision ranges and hearing.
- [Kenshi Wiki — Loading Screen](https://kenshi.wiki/loading-screen) — includes gameplay tips about weather, visibility and hearing range.

Treat the mechanics in these sources as **test hypotheses or reference expectations** until tests confirm them in the current environment.

## Project limitations

- The exact detection formula and internal NPC perception values are not currently known.
- The distance measurement method is not ready yet. Early tests may use fixed points in the game world until a more accurate method is available.
- The current environment contains mods, so results may not represent an unmodded game.
- Results will describe behaviour in the tested build and conditions. They may not apply to every NPC, faction, biome or game situation.

# Russian

[English](#english) | **Русский**

# Kenshi — исследование механики скрытности (QA)

**Тип проекта:** личный QA-проект, исследовательское тестирование  
**Статус:** черновик документации · 11 кейсов в статусе NOT RUN
**Версия:** 0.1  
**Платформа:** PC / Steam

## Описание

В рамках этого проекта проверяется, как работает система скрытности в игре **Kenshi**. Цель проекта — выяснить, какие факторы влияют на обнаружение игрового персонажа со стороны NPC. Кроме того, в ходе проекта проверяется, как индикатор скрытности соотносится с поведением NPC, а также как NPC обнаруживают игрока по зрительным или звуковым признакам.

Это личный QA-проект по сбору воспроизводимых результатов тестирования. У меня нет доступа к исходному коду игры или к внутренней формуле обнаружения.

## Вопросы исследования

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

1. **Базовое и исследовательское наблюдение** — фиксация текущего состояния игры и наблюдение за поведением в режиме скрытности
2. **Визуальное обнаружение** — проверка расстояния, навыка «Скрытность», освещения, линии видимости, укрытий и движения при контроле других переменных.
3. **Обнаружение по звуку** — проверка реакции NPC на движение/шум в контролируемых условиях, отдельно от визуального обнаружения.
4. **Снаряжение и состояние** — проверка веса переносимого груза, снаряжения и травм.
5. **Погода** — повторить выбранные сценарии при разных погодных условиях.
6. **Анализ и отчет** — обобщить наблюдения, ограничения, проблемы, которые удалось воспроизвести, и возможные последующие тесты.

Подробную информацию об объёме работ и методологии см. в файле [Тест-план](docs/test-plan.md), а тестовые случаи — в файле [Тест-кейсы](docs/test-cases.md)

## Результаты и доказательства

- [Статус тестирования и журнал попыток](test-results/test-summary.md).
- Пути для будущих материалов: `evidence/screenshots/` и `evidence/videos/`. Материалы ещё не добавлены.

## Важные правила проведения тестирования

- Изменять по одной переменной за раз.
- В рамках одного сравнения использовать одного и того же игрового персонажа, NPC, локацию и условия тестирования.
- Фиксировать как индикатор скрытности, так и фактическое поведение NPC; не считать индикатор интерфейса единственным доказательством обнаружения.
- Сохранять резервную копию исходного файла сохранения. Использовать отдельную копию для FCS или редактирования файлов сохранения. Фиксировать все изменения.
- Записывать версию игры, включенные моды и порядок их загрузки для каждого тестового прогона.

## Источники гипотез

Эти источники помогают формулировать гипотезы для тестирования. Они не заменяют тесты в игре. Вики-проект «Kenshi» поддерживается сообществом.

- [Stealth](https://kenshi.wiki/stealth) — описывает понятие «незаметности», показатели незаметности, а также факторы, влияющие на незаметность (укрытие, расстояние, освещение, вес и ранения).
- [Getting Started](https://kenshi.wiki/getting-started) — отмечает, что успех при скрытном передвижении может зависеть от освещения, навыков, снаряжения, передвижения, дальности обзора противника и линии видимости.
- [Changelog](https://kenshi.wiki/changelog) — содержит исторические сведения об изменениях, касающихся дальности зрения и слуха ИИ.
- [Loading Screen](https://kenshi.wiki/loading-screen) — содержит советы по игровому процессу, касающиеся погоды, видимости и дальности слышимости.

## Ограничения

- Точная формула обнаружения и внутренние значения восприятия NPC на данный момент неизвестны.
- Метод измерения расстояния ещё не готов. В ходе ранних тестов могут использоваться фиксированные точки в игровом мире до тех пор, пока не появится более точный метод.
- В текущей среде используются модификации, поэтому результаты могут не отражать ситуацию в игре без модификаций.
- Результаты будут описывать поведение в тестируемой сборке и условиях. Они могут не распространяться на всех NPC, фракции, биомы или игровые ситуации.
