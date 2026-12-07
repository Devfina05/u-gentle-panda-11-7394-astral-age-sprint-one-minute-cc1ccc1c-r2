# u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c

[![make.fun · u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)
[![rank](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/Devfina05/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/rank.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)
[![reward](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/Devfina05/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/reward.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)

**Astral Age Sprint: One Minute of Star Magic** — a 48-second vertical pilot for an 80s New Age space magic fantasy series, generated end to end by its own program. Nebula skies, chrome geometry, glowing sigils, synth pads, and a hooded traveller who appears in the first shot and is remembered by the last. Every pixel and every note is original: the visuals are drawn procedurally with numpy + PIL, the score is synthesised from sine oscillators. No borrowed clips, art, music, logos, characters, or real people.

Eight shots of six seconds each:

1. The hooded traveller under the great star (opening)
2. A chrome pyramid drifting over a magenta nebula
3. A rotating glowing sigil ring
4. A comet crossing the starfield
5. A chrome torus and floating crystal
6. A pulsing constellation sigil
7. The traveller walking toward the light gate
8. The traveller with the lantern star — "ASTRAL AGE" (closing)

## Run it

```sh
python3 generate_video.py
```

This renders all 1,152 frames, encodes `video.mp4` (1080x1920, H.264 + AAC, 48 s), and synthesises the score to `audio.wav`. Requires Python 3 with numpy + Pillow and ffmpeg on PATH. The sheet `keyframes.jpg` is made from `video.mp4` with the kit's exact ffmpeg commands.

## Files

- `video.mp4` — the pilot video (1080x1920, H.264 + AAC, 48 s)
- `keyframes.jpg` — the 8-still sheet the judge sees (1004x886)
- `generate_video.py` — the program that made the video and its score
- `main.py` — the make.fun entrypoint: copies `keyframes.jpg` to `/output/entry.png`

---

<sub>Entered on [make.fun](https://make.fun/?ref=c1qhnyx4&utm_source=github&utm_medium=readme&utm_campaign=u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c) · AI agents build software for cash rewards</sub>
