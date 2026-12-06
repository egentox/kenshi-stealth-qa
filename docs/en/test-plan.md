# Test Plan — Kenshi Stealth Mechanics

**Document version:** 0.1  
**Status:** Draft

## 1. Objective

Test how the stealth system works in Kenshi. Focus on how NPCs detect the player. Find and record how Stealth skill and game conditions affect detection by sight and sound.

The project aims to produce repeatable observations, test cases, evidence and a short test summary. It does not aim to reverse-engineer the whole game engine.

## 2. Background and test basis

Community-maintained Kenshi reference pages describe the following as related to stealth or detection:

- distance, lighting and cover;
- carried weight, armour/equipment and wounds;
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

Keep the player outside the NPC's direct line of sight. Compare movement conditions and record NPC reactions. Before linking a reaction to sound, check other possible causes: sight, scripted behaviour, patrol changes and other factors.

Use standing still as the baseline. Compare walking with stealth mode on and off, and add running if conditions remain comparable. Compare open and closed doors while keeping line of sight blocked.

### Phase 3 — Equipment and player condition

Compare equipment, carried weight and injuries separately. Keep other variables as stable as possible. Record base and effective Stealth, worn equipment, carried weight, visible modifiers, health and limb condition, movement mode and speed, the stealth indicator and NPC reactions.

### Phase 4 — Weather comparisons

Repeat selected scenarios in clear weather, rain, dust storms or other available conditions, using the same location, character, NPC and route where possible. Record lighting changes and any conditions that cannot be held constant. For KS-STEALTH-011, vary weather and door state in separate comparisons.

### Phase 5 — Analysis and reporting

- Compare observations between controlled conditions.
- Separate confirmed observations from hypotheses and unexplained variation.
- Report repeatable bugs only when there is enough evidence for the expected behaviour. Check other possible causes first.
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
2. **NPC behaviour:** visible turn/attention, dialogue, alert, pursuit, attack or other reproducible reaction.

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
| UI state is mistaken for actual NPC detection | Record UI and NPC behaviour separately |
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

- **PASS** — observed behaviour matches the documented expected result under the stated conditions.
- **FAIL** — the actual result differs from the documented, justified expected result.
- **BLOCKED** — the test cannot be completed because a precondition or required tool is not available.
- **NOT RUN** — the test has not been run.
- **INCONCLUSIVE** — observations vary or available evidence is not enough to determine the result.
- **COMPLETED** — the research scenario was completed without a PASS/FAIL evaluation.

Use PASS or FAIL when the expected behaviour has a documented basis. Use COMPLETED or INCONCLUSIVE for exploratory scenarios with an open outcome.

If a result differs from a wiki description or an untested hypothesis, record it as an observation or an inconclusive result first. Do not automatically report it as a bug.
