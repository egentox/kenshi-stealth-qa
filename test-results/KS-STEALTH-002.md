## KS-STEALTH-002 - Observe stealth eye indicator states

## 1. Test execution

- **Date**: 2026-12-07
- **Status**: COMPLETED
- **Save ID**: QA_Stealth_LVL_001
- **Environment**: [README](../README.md)
- **Test data**: [test-data.md](test-data.md)

## 2. Observations

| Attempt | Step | Player action | Position | Eye color | Arrow count | NPC behavior | Evidence |
|---------|------|---------------|----------|------------|-------------|---------------|----------|
| 1 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 1 | 2 | Moving toward the guards | A | Yellow | 2 | Guarding the gate | [Position A](../evidence/screenshots/KS-STEALTH-002/KS-STEALTH-002_yellow_indicator_overview.jpg) |
| 1 | 3 | Moving toward the guards | B | Red | 2 | Guarding the gate | [Position B](../evidence/screenshots/KS-STEALTH-002/KS-STEALTH-002_red_indicator_overview.jpg) |
| 1 | 4 | Moving toward the guards | C | Red | 5 | Guarding the gate | [Position C](../evidence/screenshots/KS-STEALTH-002/KS-STEALTH-002_red_indicator_5_arrows_overview.jpg) |
| 1 | 5 | Moving away from the guards | D | Blue | 0 | Guarding the gate | [Position D](../evidence/screenshots/KS-STEALTH-002/KS-STEALTH-002_blue_indicator_overview.jpg) |
| 2 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | No separate start screenshot |
| 2 | 2 | Moving toward the guards | A | Yellow | 4 | Guarding the gate | [Position A](../evidence/screenshots/KS-STEALTH-002/KS-STEALTH-002_2_yellow_indicator_overview.jpg) |
| 2 | 3 | Moving toward the guards | B | Red | 4 | Guarding the gate | Not captured |
| 2 | 4 | Moving toward the guards | C | Red | 5 | Guarding the gate | Not captured |
| 2 | 5 | Moving away from the guards | D | Blue | 0 | Guarding the gate | [Position D reference from attempt 1](../evidence/screenshots/KS-STEALTH-002/KS-STEALTH-002_blue_indicator_overview.jpg) |
| 3 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | No separate start screenshot |
| 3 | 2 | Moving toward the guards | A | Yellow | 2 | Guarding the gate | Not captured |
| 3 | 3 | Moving toward the guards | B | Red | 2 | Guarding the gate | Not captured |
| 3 | 4 | Moving toward the guards | C | Red | 5 | Guarding the gate | Not captured |
| 3 | 5 | Moving away from the guards | D | Blue | 0 | Guarding the gate | Not captured |

## 3. Notes

- The indicator colors matched across all three attempts.
- The arrow count differed in Attempt 2 at positions A and B.
- Overview screenshots from Attempt 1 are used as position references for subsequent attempts.
- During Attempt 3, the eye indicator sometimes changed briefly after unpausing the game, even when the player character was moving toward the guards. The change lasted approximately one second. This behavior was not observed in Attempts 1 and 2.
- The cause of this behavior has not been confirmed.

## 4. Conclusion

- All three stealth indicator colors were observed
- The indicator colors at the observation positions matched across all three attempts
- The arrow count differed in Attempt 2 at positions A and B
- The eye indicator changed from blue to yellow and then to red as the player character approached the guards
- No visible changes in NPC behavior were observed
- Further testing is required to understand the factors affecting the arrow count and indicator transitions