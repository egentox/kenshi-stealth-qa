# Test Cases — Kenshi Stealth Mechanics

**Document version:** 0.1  
**Status:** Draft — all cases are NOT RUN  
**Related document:** [`test-plan.md`](test-plan.md)

## Case register

For each test case, repeat each condition at least five times during the first exploratory tests. Add a row per attempt in the [run log](../../test-results/test-summary.md). Use the [test plan](test-plan.md) for trial validity and status definitions. Do not combine results from different game versions or mod setups.

| Test Case ID | Title | Priority | Type | Status |
|---|---|---:|---|---|
| KS-STEALTH-001 | Record baseline stealth state | P1 | Baseline / exploratory | NOT RUN |
| KS-STEALTH-002 | Observe stealth eye indicator states | P1 | UI / functional | NOT RUN |
| KS-STEALTH-003 | Observe effect of distance on visual detection | P1 | Functional / exploratory | NOT RUN |
| KS-STEALTH-004 | Compare visual detection at different Stealth levels | P1 | Functional / comparative | NOT RUN |
| KS-STEALTH-005 | Observe effect of lighting on visual detection | P1 | Functional / comparative | NOT RUN |
| KS-STEALTH-006 | Observe effect of line of sight and obstacles | P1 | Functional / comparative | NOT RUN |
| KS-STEALTH-007 | Compare movement states while sneaking | P2 | Functional / comparative | NOT RUN |
| KS-STEALTH-008 | Observe effect of equipment and carried weight | P2 | Functional / comparative | NOT RUN |
| KS-STEALTH-009 | Observe effect of injuries on stealth | P2 | Functional / comparative | NOT RUN |
| KS-STEALTH-010 | Test detection by sound outside direct line of sight | P1 | Exploratory / AI behaviour | NOT RUN |
| KS-STEALTH-011 | Compare detection by sound in different weather / door conditions | P2 | Functional / comparative | NOT RUN |

---

## KS-STEALTH-001 — Record baseline stealth state

**Priority:** P1  
**Type:** Baseline / exploratory  
**Status:** NOT RUN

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
**Status:** NOT RUN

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

Record the order of indicator colours. Compare it with the reference: blue = unseen; yellow = in an NPC's line of sight but not yet seen; red = spotted. Check these meanings in the current build. Also record actual NPC behaviour.

### Record

Indicator colour/state, arrow direction, NPC behaviour, time between changes and evidence.

---

## KS-STEALTH-003 — Observe effect of distance on visual detection

**Priority:** P1  
**Type:** Functional / exploratory  
**Status:** NOT RUN

### Preconditions

- Use the same player character and the same NPC for the entire series.
- Fix lighting, weather, equipment, injuries, movement state and NPC facing direction as similar as possible.
- Establish a repeatable distance measurement method. If exact measurement is not available, use fixed landmarks and label distances as estimated.

### Steps

1. Position the player at the most distant repeatable test point with a clear line of sight to the NPC.
2. Activate stealth mode and record the indicator and NPC behaviour.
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
**Status:** NOT RUN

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
**Status:** NOT RUN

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
**Status:** NOT RUN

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

Check if the obstacle blocks visual detection and if the NPC still reacts. A reaction behind an obstacle does not automatically mean the NPC saw the player. Sound or AI behaviour may be the cause.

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
5. If testing armour and carried weight separately, run separate comparisons rather than changing both at the same time.

### Expected result / observation target

Check if the chosen equipment or weight changes stealth or detection. The community sources list weight and armour as factors. Test their effect in the current setup.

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
**Type:** Exploratory / AI behaviour  
**Status:** NOT RUN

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
6. Record any NPC turn, dialogue, alert, approach or other behaviour that follows the player action.

### Expected result / observation target

Check if NPCs react to player movement when they cannot see the player. Check if stealth mode or movement changes the result. Before linking a reaction to sound, check patrol timing and scripted behaviour as far as possible.

### Record

Line-of-sight setup, player action, stealth toggle, distance, door state, weather, NPC behaviour before/after action and evidence.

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
