## KS-STEALTH-005 — Observe effect of lighting on visual detection

## 1. Test execution

- **Date**: 2026-12-14
- **Status**: COMPLETED
- **Save ID**: QA_NIGHT
- **Stealth level**: 25 Level
- **Environment**: [README](../README.md)
- **Test data**: [test-data.md](test-data.md)
- **Data source**: [KS-STEALTH-004](KS-STEALTH-004.md)

## 2. Observations

| Attempt | Step | Time of day | Player action | Position | Eye color | Arrow count | NPC behavior | Evidence |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 1 | Daytime | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 1 | 2 | Daytime | Moving toward the guards | C | Yellow | 2 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 1 | 3 | Daytime | Moving toward the guards | E | Red | 2 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 1 | 4 | Daytime | Moving away from the guards | G | Blue | 0 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 2 | 1 | Daytime | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 2 | 2 | Daytime | Moving toward the guards | B | Yellow | 3 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 2 | 3 | Daytime | Moving toward the guards | E | Red | 3 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 2 | 4 | Daytime | Moving away from the guards | D | Blue | 0 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 3 | 1 | Daytime | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 3 | 2 | Daytime | Moving toward the guards | E | Yellow | 1 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 3 | 3 | Daytime | Moving toward the guards | E | Red | 1 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 3 | 4 | Daytime | Moving away from the guards | G | Blue | 0 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 4 | 1 | Nighttime | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 4 | 2 | Nighttime | Moving toward the guards | N | Yellow | 5 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 4 | 3 | Nighttime | Moving toward the guards | N | Red | 5 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 4 | 4 | Nighttime | Moving away from the guards | M | Blue | 0 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 5 | 1 | Nighttime | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 5 | 2 | Nighttime | Moving toward the guards | N | Yellow | 5 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 5 | 3 | Nighttime | Moving toward the guards | N | Red | 5 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 5 | 4 | Nighttime | Moving away from the guards | M | Blue | 0 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 6 | 1 | Nighttime | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 6 | 2 | Nighttime | Moving toward the guards | N | Yellow | 5 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 6 | 3 | Nighttime | Moving toward the guards | N | Red | 5 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 6 | 4 | Nighttime | Moving away from the guards | O | Blue | 0 | Guarding the gate | [Video evidence](#7-video-evidence) |

## 3. Notes

- Daytime results were taken from Attempts 4–6 of KS-STEALTH-004 at Stealth level 25.
- New observation points (M, N and O) were added during nighttime testing.
- Both yellow and red indicators were observed at position N in all three nighttime attempts.

## 4. Limitations

- Only Stealth level 25 was tested.
- Only three attempts were performed under each condition.
- Observation positions are approximate.
- Only one location and NPC type were tested.
- The effects of lighting and time of day were not tested separately.
- Artificial light sources were not tested separately.

## 5. Conclusion

- At night, the player character could move much closer to the guards than during the day.
- The yellow and red states were recorded in the same approximate area near the gate stairs in all three nighttime attempts.
- At Stealth level 25, the player character could move closer to the guards at night than at Stealth level 100 during the day in KS-STEALTH-004.
- No visible changes in the guards' behavior were observed.

## 6. Reference map

![Reference map](../evidence/screenshots/KS-STEALTH-005/map.svg)

## 7. Video evidence

| Attempt | Video |
| :---: | :---: |
| 1 | [Attempt 1](../evidence/videos/KS-STEALTH-004/LEVEL%2025/attempt%204.mp4) |
| 2 | [Attempt 2](../evidence/videos/KS-STEALTH-004/LEVEL%2025/attempt%205.mp4) |
| 3 | [Attempt 3](../evidence/videos/KS-STEALTH-004/LEVEL%2025/attempt%206.mp4) |
| 4 | [Attempt 4](../evidence/videos/KS-STEALTH-005/attempt%201.mp4) |
| 5 | [Attempt 5](../evidence/videos/KS-STEALTH-005/attempt%202.mp4) |
| 6 | [Attempt 6](../evidence/videos/KS-STEALTH-005/attempt%203.mp4) |