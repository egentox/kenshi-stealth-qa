## KS-STEALTH-004 — Compare visual detection at different Stealth levels

## 1. Test execution

- **Date**: 2026-12-07
- **Status**: COMPLETED
- **Environment**: [README](../README.md)
- **Test data**: [test-data.md](test-data.md)
- **Data source**: [KS-STEALTH-002](KS-STEALTH-002.md)

## 2. Test conditions

- **Location**: Squin
- **NPC type**: Guards
- **NPC faction**: Shek Kingdom
- **Number of NPCs**: 5
- **Weather**: Dust storm
- **Lighting**: Daylight
- **Equipment**: Iron Club, Rag Loincloth
- **Encumbrance**: 0%
- **Health and injuries**: None
- **Game speed**: 1x (Normal)
- **Stealth mode**: Enabled

## 3. Methodology

- Three attempts are planned for each Stealth level
- Existing observations from KS-STEALTH-002 are reused for Stealth level 1
- The same movement route and observation positions are used for each Stealth level
- New indicator transition positions are recorded when observed
- Additional attempts may be performed if inconsistent results are observed

## 4. Observations

### Stealth level 1

Observations are reused from
[KS-STEALTH-002](KS-STEALTH-002.md).

No additional attempts were performed for this level.

### Stealth level 25

| Attempt | Step | Player action | Position | Eye color | Arrow count | NPC behavior | Evidence |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 1 | 2 | Moving toward the guards | E | Yellow | 1 | Guarding the gate | [E position](../evidence/screenshots/KS-STEALTH-004/LEVEL%2025/1-KS-STEALTH-004_yellow_indicator_overview.jpg) |
| 1 | 3 | Moving toward the guards | F | Red | 1 | Guarding the gate | [F position](../evidence/screenshots/KS-STEALTH-004/LEVEL%2025/1-KS-STEALTH-004_red_indicator_overview.jpg) |
| 1 | 4 | Moving away from the guards | G | Blue | 0 | Guarding the gate | [G position](../evidence/screenshots/KS-STEALTH-004/LEVEL%2025/1-KS-STEALTH-004_blue_indicator_overview.jpg) |
| 2 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 2 | 2 | Moving toward the guards | E | Yellow | 2 | Guarding the gate | [E position](../evidence/screenshots/KS-STEALTH-004/LEVEL%2025/2-KS-STEALTH-004_yellow_indicator_overview.jpg) | 
| 2 | 3 | Moving toward the guards | F | Red | 2 | Guarding the gate | [F position](../evidence/screenshots/KS-STEALTH-004/LEVEL%2025/2-KS-STEALTH-004_red_indicator_overview.jpg) | 
| 2 | 4 | Moving away from the guards | G | Blue | 0 | Guarding the gate | Screenshot unavailable |
| 3 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 3 | 2 | Moving toward the guards | E | Yellow | 2 | Guarding the gate | Not captured |
| 3 | 3 | Moving toward the guards | F | Red | 2 | Guarding the gate | Not captured |
| 3 | 4 | Moving away from the guards | G | Blue | 0 | Guarding the gate | Not captured |
| 4 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 4 | 2 | Moving toward the guards | C | Yellow | 2 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 4 | 3 | Moving toward the guards | E | Red | 2 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 4 | 4 | Moving away from the guards | G | Blue | 0 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 5 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 5 | 2 | Moving toward the guards | B | Yellow | 3 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 5 | 3 | Moving toward the guards | E | Red | 3 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 5 | 4 | Moving away from the guards | D | Blue | 0 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 6 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 6 | 2 | Moving toward the guards | E | Yellow | 1 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 6 | 3 | Moving toward the guards | E | Red | 1 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 6 | 4 | Moving away from the guards | G | Blue | 0 | Guarding the gate | [Video evidence](#9-video-evidence) |

### Stealth level 50

| Attempt | Step | Player action | Position | Eye color | Arrow count | NPC behavior | Evidence |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 1 | 2 | Moving toward the guards | F | Yellow | 3 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 1 | 3 | Moving toward the guards | I | Red | ~4 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 1 | 4 | Moving away from the guards | B | Blue | 0 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 2 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 2 | 2 | Moving toward the guards | F | Yellow | 4 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 2 | 3 | Moving toward the guards | I | Red | 4 | Guarding the gate| [Video evidence](#9-video-evidence) |
| 2 | 4 | Moving away from the guards | B | Blue | 0 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 3 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 3 | 2 | Moving toward the guards | F | Yellow | 4 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 3 | 3 | Moving toward the guards | H | Red | 5 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 3 | 4 | Moving away from the guards | B | Blue | 0 | Guarding the gate | [Video evidence](#9-video-evidence) |

### Stealth level 75

| Attempt | Step | Player action | Position | Eye color | Arrow count | NPC behavior | Evidence |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 1 | 2 | Moving toward the guards | F | Yellow | 2 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 1 | 3 | Moving toward the guards | H | Red | 4 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 1 | 4 | Moving away from the guards | G | Blue | 0 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 2 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 2 | 2 | Moving toward the guards | I | Yellow | 2 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 2 | 3 | Moving toward the guards | H-J | Red | 4 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 2 | 4 | Moving away from the guards | G | Blue | 0 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 3 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 3 | 2 | Moving toward the guards | F | Yellow | 4 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 3 | 3 | Moving toward the guards | J | Red | 5 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 3 | 4 | Moving away from the guards | G | Blue | 0 | Guarding the gate | [Video evidence](#9-video-evidence) |

### Stealth level 100

| Attempt | Step | Player action | Position | Eye color | Arrow count | NPC behavior | Evidence |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 1 | 2 | Moving toward the guards | I-H | Yellow | 1 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 1 | 3 | Moving toward the guards | K | Red | 2 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 1 | 4 | Moving away from the guards | A | Blue| 3 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 2 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 2 | 2 |Moving toward the guards| J-K | Yellow | 2 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 2 | 3 |Moving toward the guards| L | Red | 3 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 2 | 4 |Moving away from the guards| A | Blue | 0 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 3 | 1 | Stationary | Start | Blue | 0 | Guarding the gate | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 3 | 2 | Moving toward the guards | J | Yellow | 4 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 3 | 3 | Moving toward the guards | L | Red | 5 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 3 | 4 | Moving away from the guards | G | Blue | 0 | Guarding the gate | [Video evidence](#9-video-evidence) |

### Stealth level 1 — without pauses

| Attempt | Step | Player action | Position | Eye color | Arrow count | NPC behavior | Evidence |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 1 | Stationary | Start | Blue | 0 | — | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 1 | 2 | Moving toward the guards | A | Yellow | 1 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 1 | 3 | Moving toward the guards | A | Red | 1 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 1 | 4 | Moving away from the guards | D | Blue | 0 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 2 | 1 | Stationary | Start | Blue | 0 | — | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 2 | 2 | Moving toward the guards | A | Yellow | 1 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 2 | 3 | Moving toward the guards | B | Red | 1 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 2 | 4 | Moving away from the guards | D | Blue | 0 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 3 | 1 | Stationary | Start | Blue | 0 | — | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 3 | 2 | Moving toward the guards | A | Yellow | 1 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 3 | 3 | Moving toward the guards | A | Red | 1 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 3 | 4 | Moving away from the guards | D | Blue | 0 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 4 | 1 | Stationary | Start | Blue | 0 | — | [Start position](../evidence/screenshots/KS-STEALTH-001/KS-STEALTH-001_start_position.jpg) |
| 4 | 2 | Moving toward the guards | A | Yellow | 1 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 4 | 3 | Moving toward the guards | A | Red | 1 | Guarding the gate | [Video evidence](#9-video-evidence) |
| 4 | 4 | Moving away from the guards | D | Blue | 0 | Guarding the gate | [Video evidence](#9-video-evidence) |

## 5. Comparative results

### Summary table

| Stealth level | Observation method | Yellow positions | Red positions | Return to blue positions |
|:---:|:---:|:---:|:---:|:---:|
| 1 | Screenshots (KS-STEALTH-002) | A | B, C | D |
| 1 | Video without pauses | A | A, B | D |
| 25 | Screenshots | E | F | G |
| 25 | Video | B, C, E | E | D, G |
| 50 | Video | F | I, H | B |
| 75 | Video | F, I | H, H–J, J | G |
| 100 | Video | I–H, J–K, J | K, L | A (attempts 1–2); G is disputed in attempt 3 |

Positions are approximate and were estimated using
environmental landmarks and recorded gameplay evidence.

### Reference map

![Reference map](../evidence/screenshots/KS-STEALTH-004/map.svg)

### Detection comparison

![Schema](../evidence/screenshots/KS-STEALTH-004/schema.svg)

## 6. Notes

- Unexpected stealth indicator behavior was observed during Attempt 3 at Stealth level 25. After pausing and unpausing the game, the indicator immediately changed from yellow to red.
- The following attempts were recorded on video to reduce the possible effect of pausing.
- A separate test case is needed to check how pausing affects the stealth indicator.
- The effect of pausing has not been confirmed.
- At Stealth 100, attempt 3, the table records blue at G. In the video, the eye turns yellow on retreat at about 26.5 s and stays yellow through the end of the clip. This difference remains unresolved.

## 7. Limitations

- Observation points represent approximate areas, not exact positions.
- The positions were estimated using environmental landmarks, screenshots and videos.
- Exact distances could not be measured.
- Only a few attempts were performed at each Stealth level.
- Pausing the game may have affected some results.
- Only one location, NPC type and faction were tested. The results may be different in other locations or with other NPCs.
- Only one weather and lighting condition was tested. The results may be different under other conditions.
- The same equipment and encumbrance level were used in all attempts.

## 8. Conclusion

- The results show a relationship between the Stealth level and detection positions.
- At higher Stealth levels, the player character could generally move closer to the guards before the indicator changed to yellow or red.
- Detection positions were different between attempts. Some positions overlapped at different Stealth levels.
- No clear relationship was found between the Stealth level and the positions where the indicator returned to blue.
- At Stealth level 100, the player character could move closer to the guards than at level 75 in some attempts. However, this advantage was not observed in every attempt.

## 9. Video evidence

| LVL | Attempt | Video |
| :---: | :---: | :---: |
| 1 | 1 | [Attempt 1](../evidence/videos/KS-STEALTH-004/LEVEL%201/attempt%201.mp4) |
| 1 | 2 | [Attempt 2](../evidence/videos/KS-STEALTH-004/LEVEL%201/attempt%202.mp4) |
| 1 | 3 | [Attempt 3](../evidence/videos/KS-STEALTH-004/LEVEL%201/attempt%203.mp4) |
| 1 | 4 | [Attempt 4](../evidence/videos/KS-STEALTH-004/LEVEL%201/attempt%204.mp4) |
| 25 | 4 | [Attempt 4](../evidence/videos/KS-STEALTH-004/LEVEL%2025/attempt%204.mp4) |
| 25 | 5 | [Attempt 5](../evidence/videos/KS-STEALTH-004/LEVEL%2025/attempt%205.mp4) |
| 25 | 6 | [Attempt 6](../evidence/videos/KS-STEALTH-004/LEVEL%2025/attempt%206.mp4) |
| 50 | 1 | [Attempt 1](../evidence/videos/KS-STEALTH-004/LEVEL%2050/attempt%201.mp4) |
| 50 | 2 | [Attempt 2](../evidence/videos/KS-STEALTH-004/LEVEL%2050/attempt%202.mp4) |
| 50 | 3 | [Attempt 3](../evidence/videos/KS-STEALTH-004/LEVEL%2050/attempt%203.mp4) |
| 75 | 1 | [Attempt 1](../evidence/videos/KS-STEALTH-004/LEVEL%2075/attempt%201.mp4) |
| 75 | 2 | [Attempt 2](../evidence/videos/KS-STEALTH-004/LEVEL%2075/attempt%202.mp4) |
| 75 | 3 | [Attempt 3](../evidence/videos/KS-STEALTH-004/LEVEL%2075/attempt%203.mp4) |
| 100 | 1 | [Attempt 1](../evidence/videos/KS-STEALTH-004/LEVEL%20100/attempt%201.mp4) |
| 100 | 2 | [Attempt 2](../evidence/videos/KS-STEALTH-004/LEVEL%20100/attempt%202.mp4) |
| 100 | 3 | [Attempt 3](../evidence/videos/KS-STEALTH-004/LEVEL%20100/attempt%203.mp4) |