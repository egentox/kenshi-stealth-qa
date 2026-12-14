## KS-STEALTH-010 — Test detection by sound outside direct line of sight

## 1. Test execution

- **Date**: 2026-12-14
- **Status**: COMPLETED
- **Result**: INCONCLUSIVE
- **Stealth level**: 25
- **Save ID**: QA_Stealth_LVL_025
- **Environment**: [README](../README.md)
- **Test data**: [test-data.md](test-data.md)

## 2. Observations

| Attempt | Step | Player action | Eye color | Arrow count | NPC behavior | Evidence |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 1 | Sneaking | Blue | 0 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 1 | 2 | Walking | None | None | Guarding the gate | [Video evidence](#7-video-evidence) |
| 1 | 3 | Running | None | None | Spoke to the player character and approached for a bag check | [Video evidence](#7-video-evidence) |
| 1 | 4 | Fast running | None | None | Not captured | Not captured |
| 2 | 1 | Sneaking | Blue | 0 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 2 | 2 | Walking | None | None | Guarding the gate | [Video evidence](#7-video-evidence) |
| 2 | 3 | Running | None | None | Spoke to the player character and approached for a bag check | [Video evidence](#7-video-evidence) |
| 2 | 4 | Fast running | None | None | Not captured | Not captured |
| 3 | 1 | Sneaking | Blue | 0 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 3 | 2 | Walking | None | None | Guarding the gate | [Video evidence](#7-video-evidence) |
| 3 | 3 | Running | None | None | Guarding the gate | [Video evidence](#7-video-evidence) |
| 3 | 4 | Fast running | None | None | Spoke to the player character and approached for a bag check | [Video evidence](#7-video-evidence) |
| 4 | 1 | Sneaking | Blue | 0 | Guarding the gate | [Video evidence](#7-video-evidence) |
| 4 | 2 | Walking | None | None | Spoke to the player character and approached for a bag check | [Video evidence](#7-video-evidence)  |
| 4 | 3 | Running | None | None | Spoke to the player character | [Video evidence](#7-video-evidence) |
| 4 | 4 | Fast running | None | None | Not captured | Not captured |

## 3. Comparison table

| Player action | Observations | NPC reaction observed | No reaction observed | Not captured |
| :--- | :---: | :---: | :---: | :---: |
| Sneaking | 4 | 0 | 4 | 0 |
| Walking | 4 | 1 | 3 | 0 |
| Running | 4 | 3 | 1 | 0 |
| Fast running | 1 | 1 | 0 | 3 |

## 4. Notes

- Movement types were tested in sequence.
- Some attempts ended after the guards reacted to the player character.
- Further observations could be affected by the previous NPC reaction.
- The stealth indicator was not available when stealth mode was disabled.

## 5. Limitations

- Only four attempts were performed.
- Only one location and NPC type were tested.
- Only Stealth level 25 was tested.
- Exact distances to the guards were not measured.
- It was not possible to confirm that the line of sight was fully blocked.
- The effects of sound and visual detection were not tested separately.
- Movement types were not tested independently.
- The bag check mechanic may have affected NPC behavior.
- Only one observation was completed during sprinting.
- No stationary baseline was recorded.

## 6. Conclusion

- The results show a possible relationship between movement type and NPC behavior.
- No NPC reaction was observed while the player character was sneaking.
- NPC reactions were observed more often during running than walking.
- Running may produce more noise, but this hypothesis was not confirmed.
- The guards reacted by speaking to the player character or approaching for a bag check.
- It was not possible to confirm that sound was the cause of detection.

## 7. Video evidence

| Attempt | Video |
| :---: | :---: |
| 1 | [Attempt 1](../evidence/videos/KS-STEALTH-010/attempt%201.mp4) |
| 2 | [Attempt 2](../evidence/videos/KS-STEALTH-010/attempt%202.mp4) |
| 3 | [Attempt 3](../evidence/videos/KS-STEALTH-010/attempt%203.mp4) |
| 4 | [Attempt 4](../evidence/videos/KS-STEALTH-010/attempt%204.mp4) |