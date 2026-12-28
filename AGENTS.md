# nso-3ds

Native Nintendo 3DS port of NEEDY STREAMER OVERLOAD (NEEDY GIRL OVERDOSE), forked from
[Tonbarbos/nso-ds](https://github.com/Tonbarbos/nso-ds), a Nintendo DS port written in C with BlocksDS.

**Status:** paused, because another native 3DS port already exists (see HANDOUT.md). The repository still holds the unmodified DS port; no 3DS code exists yet.
Current state, findings and next steps are in [HANDOUT.md](HANDOUT.md). Read it before starting work.

## Rules

1. **Native rendering, no scaling.** Draw for the real screens (top 400x240, bottom 320x240), one
   art pixel to one screen pixel. Never draw a 256x192 frame and stretch it: that blur is the reason
   this project exists.
2. **No game content in git.** Art, audio, text, video, decompiled code and anything generated from
   them stay out, including the setup's `_work` folder. Users build from their own Steam copy.
3. **No ready-made game builds.** A built 3DS file contains game content, like the DS ROM does.
4. **The DS port is the behaviour reference.** Timings, event order and conditions there were matched
   to the original game. Port them; do not guess new ones.
5. The original 3DS/2DS is the performance baseline, not the New 3DS.

## Layout

| Path | Contents |
|---|---|
| `ngo/source/main.c` | Almost the whole DS game: logic, drawing and input mixed, ~36,700 lines |
| `ngo/source/efeitos.c` | Screen effects (drug effects, noise, glitches), run on the CPU |
| `ngo/source/audio.c` | Music streaming, sound effects, audio filters |
| `ngo/source/fs.c` | File access and saves |
| `ngo/source/bank.c`, `blobs.c` | Loading animations, large images and videos |
| `ngo/source/*.h` | Mostly generated: sizes, counts and ids of generated data |
| `efeitos/` | DS test ROM for the screen effects |
| `ngo/licencas/` | Third-party licences |

The Python generators (`tools/`) are not here. They ship in the nso-ds release and are MIT too.
The repository does not compile by itself: `porori.h`, `twavg.h` and the generated `.c` files are missing.

Code, comments and file names inherited from the DS port are in Portuguese.

## Licence

- Port code: MIT. Keep `LICENSE` with "Copyright (c) 2026 tonbarbos"; add new copyright lines below it.
- Credit @alludrawz (button icons) and Fepulo (Brazilian Portuguese translation) if their work is used.
- Files with their own notice, and third-party parts, keep their own licences.
- The game belongs to its rights holders and is not covered.
