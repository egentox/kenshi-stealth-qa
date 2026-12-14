# Kenshi — Stealth Test Summary

## 1. Overview

- **Status**: COMPLETED
- **Start date**: 2026-12-07
- **End date**: 2026-12-14
- **Environment**: [README](../README.md)

All P1 test cases were completed.

## 2. Test execution summary

| Status | Count |
|:---|---:|
| Total test cases | 11 |
| NOT RUN | 4 |
| COMPLETED | 7 |
| P1 execution | 7/7 (100%) |
| Overall execution | 7/11 (63.6%) |
| Confirmed defects | 0 |
| PASS | 0 |
| FAIL | 0 |
| BLOCKED | 0 |

One completed test case (KS-STEALTH-010) has an inconclusive result.

## 3. Test results

| Test ID | Status | Key findings |
|---|---|---|
| [KS-STEALTH-001](KS-STEALTH-001.md) | COMPLETED | Baseline conditions recorded. Blue stealth indicator. No visible NPC reaction. |
| [KS-STEALTH-002](KS-STEALTH-002.md) | COMPLETED | Blue, yellow and red indicator states were observed. Indicator states changed during movement. |
| [KS-STEALTH-003](KS-STEALTH-003.md) | COMPLETED | The indicator changed as the player character moved closer to or away from the guards. |
| [KS-STEALTH-004](KS-STEALTH-004.md) | COMPLETED | Higher Stealth levels generally allowed the player character to move closer to the guards before detection. |
| [KS-STEALTH-005](KS-STEALTH-005.md) | COMPLETED | The player character could move much closer to the guards at night than during the day. |
| [KS-STEALTH-006](KS-STEALTH-006.md) | COMPLETED | Red was recorded near or behind rocks. The indicator returned to blue during downhill movement. |
| KS-STEALTH-007 | NOT RUN | Movement states. Postponed. |
| KS-STEALTH-008 | NOT RUN | Equipment and carried weight. Postponed. |
| KS-STEALTH-009 | NOT RUN | Injuries. Postponed. |
| [KS-STEALTH-010](KS-STEALTH-010.md) | COMPLETED | NPC reactions were observed more often during running than walking. Sound as the cause of detection was not confirmed. |
| KS-STEALTH-011 | NOT RUN | Detection by sound in different weather and door conditions. Postponed. |

## 4. Key findings

- Higher Stealth levels generally allowed the player character to move closer to the guards before detection.
- Detection positions could be different between attempts under similar conditions.
- At Stealth level 25, the player character could move closer to the guards at night than at Stealth level 100 during the day.
- The tested rocks did not fully prevent detection.
- The effects of distance and terrain were not tested separately.
- NPC reactions were observed more often during running than walking.
- The effect of sound on detection was not confirmed.
- Changes in the stealth indicator were not always accompanied by a visible NPC reaction.

## 5. Defects found

No confirmed defects were identified during this research.

### Observed anomalies

- The stealth indicator sometimes changed immediately after pausing and unpausing the game.
- Different indicator states and arrow counts were observed at similar positions under similar conditions.

Further testing is required to understand the causes of these observations.

These observations are not classified as confirmed defects.

## 6. Limitations

- Only one main test location was used.
- Only one NPC type and faction were tested.
- A limited number of attempts were performed.
- Exact distances could not be measured.
- Observation positions were approximate.
- Some character parameters were changed using the game editor.
- The effect of pausing on the indicator was not confirmed.
- Not all tested factors could be isolated.
- Some observations were not captured.
- The effects of lighting and time of day were not tested separately.
- The effects of sound and visual detection were not tested separately.
- Four P2 test cases were not performed because of time limitations.

## 7. Conclusion

All seven P1 cases were completed within the current scope. Four P2 cases were not run. The observations describe the tested conditions in Squin. Sound-based detection remains unconfirmed, and zero defects were confirmed.