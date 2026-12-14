## KS-STEALTH-006 — Observe effect of line of sight and obstacles

## 1. Test execution

- **Date**: 2026-12-14
- **Status**: COMPLETED
- **Save ID**: QA_OBSTACLE
- **Stealth level**: 25
- **Environment**: [README](../README.md)
- **Test data**: [test-data.md](test-data.md)

## 2. Observations

| Attempt | Step | Obstacle type | Player action | Eye color | Arrow count | NPC behavior | Evidence |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 1 | Spawned rock | Stationary | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 1 | 2 | Spawned rock | Moving toward the spawned rock and staying behind it | Yellow->Red | 1-5 | Guarding the gate | [Video evidence](#6-video-evidence) |
| 1 | 3 | Natural rock | Moving behind the natural rock | Red | 1-5 | Guarding the gate | [Video evidence](#6-video-evidence) |
| 1 | 4 | Terrain | Moving downhill | Red->Blue | 1-5 | Guarding the gate | [Video evidence](#6-video-evidence) |
| 1 | 5 | Terrain | Moving downhill | Blue->Red->Blue | 1-5 | Guarding the gate | [Video evidence](#6-video-evidence) |
| 2 | 1 | Spawned rock | Stationary | Blue | 0 | — | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 2 | 2 | Spawned rock | Moving toward the spawned rock | Red->Blue | 1-5 | Guarding the gate | [Video evidence](#6-video-evidence) |
| 2 | 3 | Natural rock | Moving behind the natural rock | Red->Blue | 1-5 | Guarding the gate | [Video evidence](#6-video-evidence) |
| 2 | 4 | Terrain | Moving downhill | Red->Blue | 1-5 | Guarding the gate | [Video evidence](#6-video-evidence) |
| 2 | 5 | Terrain | Moving downhill | Blue->Red->Blue | 1-5 | Guarding the gate | [Video evidence](#6-video-evidence) |
| 3 | 1 | Spawned rock | Stationary | Blue | 0 | — | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 3 | 2 | Spawned rock | Moving toward the spawned rock | Red->Blue | 1-5 | Guarding the gate | [Video evidence](#6-video-evidence) |
| 3 | 3 | Natural rock | Moving behind the natural rock | Red->Blue | 1-5 | Guarding the gate | [Video evidence](#6-video-evidence) |
| 3 | 4 | Terrain | Moving downhill | Red->Blue | 1-5 | Guarding the gate | [Video evidence](#6-video-evidence) |
| 3 | 5 | Terrain | Moving downhill | Blue->Red->Blue | 1-5 | Guarding the gate | [Video evidence](#6-video-evidence) |

## 3. Notes

- Different types of obstacles were tested.
- At the start of attempts 2 and 3, the original rows did not record an NPC reaction. The dash marks that missing detail.
- Observation positions were not recorded because the main goal was to check detection behind obstacles.
- Both spawned and natural rocks were tested.
- No tested rock fully prevented detection.

## 4. Limitations

- Only three attempts were performed.
- Exact distances to the guards were not measured.
- Some obstacles were added using the world editor.
- The effects of terrain and distance were not tested separately.
- Only a limited number of obstacle types were tested.
- Each obstacle was not tested independently.

## 5. Conclusion

- The player character could still be detected behind the tested rocks.
- Detection was also observed while the player character was stationary behind a rock.
- The indicator returned to blue during downhill movement. It also briefly returned to red in the recorded downhill sequences.
- Distance and terrain changed together, so their separate effects remain unclear.
- Similar behavior was observed in all three attempts.

## 6. Video evidence

| Attempt | Video |
| :---: | :---: |
| 1 | [Attempt 1](../evidence/videos/KS-STEALTH-006/attempt%201.mp4) |
| 2 | [Attempt 2](../evidence/videos/KS-STEALTH-006/attempt%202.mp4) |
| 3 | [Attempt 3](../evidence/videos/KS-STEALTH-006/attempt%203.mp4) |