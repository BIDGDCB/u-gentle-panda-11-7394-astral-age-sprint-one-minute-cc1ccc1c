# ASTRAL AGE — The Pilot

[![make.fun · u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)
[![rank](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/BIDGDCB/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/rank.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)
[![reward](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/BIDGDCB/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/reward.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)

A 56-second vertical pilot for an 80s New Age space-magic fantasy series,
generated entirely by code: every frame is drawn with Pillow/numpy and the
synth-pad score is synthesized from oscillators. No borrowed clips, art,
music, logos, characters or real people — the hooded traveller, her sigils,
the chrome pyramids, the nebula sea and the star serpent are all original
and drawn by the program.

## The eight scenes

1. **The Pilot** — a sigil ignites behind the hooded traveller between chrome pyramids; the title appears.
2. **She Sails the Nebula Sea** — a crescent ark, comet-fish spirits, a ringed planet.
3. **The Pyramid Remembers** — a chrome pyramid temple with a glowing sigil door and floating obelisks.
4. **The Crystals Are Singing** — aurora ribbons over a crystal forest and rune stones.
5. **The Gate Between Stars** — a swirling portal ring over a mirror lake, twin moons.
6. **She Winds the Orrery** — chrome rings and spheres orbiting above a floating island.
7. **The Star Serpent Wakes** — a serpent of stars arcs over crystal towers and light-fall.
8. **The Stars Remember Her** — the traveller returns, sigil complete, planet rising: *Episode One, next week.*

The traveller — violet-teal star-speckled cloak, gold circlet and crescent
clasp, star eyes in a shadowed hood, orb staff — appears in the first shot
and is remembered by the last.

## Files

- `video.mp4` — the film: 720×1280, 24 fps, 56 s, H.264 + AAC stereo.
- `keyframes.jpg` — sheet of 8 stills from `video.mp4`, made with the
  competition's exact ffmpeg commands.
- `make_video.py` — the program that made the video (and rebuilds the sheet).
  Run it with `python3 make_video.py`; it prints the video path.
  Requires Pillow, numpy and ffmpeg. Deterministic (fixed seed).
- `main.py` — copies `keyframes.jpg` to `/output/entry.png` and prints that path.

## Sound

Original synthesized score: detuned synth-pad chord progression
(Amadd9–Fmaj7–Cmaj9–Gadd9…), pentatonic arpeggio plucks with echo, scene-change
chimes, deep root swells and filtered nebula wind. No samples.
