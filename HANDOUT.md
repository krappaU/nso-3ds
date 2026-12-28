# Handout: 3DS port planning

Written 2026-12-28, against commit `3de1b96` (identical to nso-ds at that time).
Planning only: nothing was compiled, and the game's own files were not available.
Items marked **(check)** are inferred from code or file names and still need confirming.

## Status: paused (2026-12-28)

A native 3DS port already exists: [Mirezepam/needy-girl-overdose-3ds-rom](https://github.com/Mirezepam/needy-girl-overdose-3ds-rom).
Try it before doing any work here. It was reviewed at commit `86e1fa6` by reading the code and
screenshots only; it was not built or run.

- **Rendering:** native 400x240 / 320x240, room at 1:1 (348x227), nearest-pixel sprites. Video is smoothed.
- **Approach:** C engine with citro2d, plus the game's C# translated to Lua by a tool.
- **Gaps:** shader effects are simple overlays and slow fades switch off at once; Spanish, English and
  Japanese only; no measured speed for the original 3DS found.
- **Licence:** none, so publishing a modified version needs the author's permission. Its git history still
  contains translated game code, which a fork would copy.
- **Builds:** use the "engine only" ones with data from your own Steam copy. The "full" ones contain game content.

Next steps:

1. Test the engine-only build on a real console: sharpness, speed, one full ending.
2. If it is good, ask the author for a licence and contribute there. Better effects are the clearest gap;
   the MIT-licensed `ngo/source/efeitos.c` could help.
3. Resume the plan below only if that port disappoints or permission is refused.

## Decisions

- Native rendering at 400x240 / 320x240. No stretched 256x192 image, not even as an option.
- Work continues in a session on the computer that has the game files.
- No emulation layer for the DS graphics hardware. An earlier idea was to keep `main.c` whole on top of
  a fake `nds.h`; that can only produce 256x192 frames, so it was dropped.

## What can be reused

Function-level count of `main.c` (rough, by pattern matching; includes test and diagnostic code):

| Functions that... | Lines | Share |
|---|---|---|
| draw, or touch palettes or DS hardware directly | ~19,700 | 63% |
| only call functions that draw | ~5,300 | 17% |
| do no drawing | ~6,300 | 20% |

The first group is not all waste: many of those functions mix game logic with drawing.
`main()` alone is ~4,900 lines, including the main loop.

| Part | Verdict |
|---|---|
| Stats, day flow, event conditions, ending triggers | Reuse, after separating from drawing |
| Scripts and text (events, JINE, posts, streams, 12 languages) | Reuse the generated tables; line breaks and widths change |
| Animation and event timings | Reuse; both consoles run at about 60 Hz |
| Game file extraction (Unity assets, tables, audio) | Reuse |
| Art generators | Rework: 40 of 85 `mk*.py` mention 256 or 192, 50 resize images |
| Save format, file loading | Reuse with new paths and no cartridge save chip |
| Audio filters | Reuse the maths, replace the output |
| Screen effects | Reuse the formulas, rewrite how they are drawn |
| Screen layouts, windows, text drawing, touch areas | Rewrite |
| Palettes, sprites, VRAM banks, blending registers | Drop, replace with a new renderer |
| 3D scenes (8 `glBegin` blocks) | Rewrite with citro3d |

## Why native art should work

- The generators say the game's icons are pixel art stored at double size
  (`reduz.py`: "os arquivos do jogo sao pixel art no dobro"). Halving with NEAREST gives the exact art.
- The room background is named `bg_stream_696x454`; sibling files are `348x227`. At 348x227 the room
  would fit the 400x240 top screen 1:1. The DS port had to shrink it. The existing 3DS port uses this size.
- 518x390 art halves to 259x195 and would also fit either screen. **(check)**
- The transformation frames are 360x270 in the game: too tall for 240, so crop or reduce. **(check)**
- The full desktop is 1920x1080, so it does not fit. Its windows need a new layout on two screens.
- Some art is not pixel art (photos, video). Reduce it once, offline, straight to its final size.

Never reuse the DS-sized output (`nitrofs/`) as a source for 3DS art. Start from the extracted originals.

## Technical notes

- **GPU:** the 3DS GPU (PICA200) has no palette textures and no programmable pixel shaders. Palette tricks
  need tinting, texture combiners or CPU conversion.
- **Colours:** DS colours are BGR with the alpha bit on top; the 3DS uses a different order. Convert them.
- **Effects:** `efeitos.c` takes a source region in the original 1920x1080 frame (`ef_regiao_t`), so the maths
  is not tied to DS size. Try displaced vertex grids first; CPU effects are the likeliest slow spot.
- **No per-scanline tricks** were found in the game code. Only the `efeitos/` test ROM uses HBlank DMA.
- **Audio:** use `ndsp`. It needs the user's own DSP firmware dump; without it, run silently, do not crash.
- **Files:** the DS port opens files by bare name from NitroFS and saves through `fat:` or `sd:`. All of it
  goes through `fs.c`.
- **Notice:** `efeitos.c` says its noise is based on Ashima's "snoise" (MIT). If it was adapted from that code,
  add the Ashima Arts copyright notice to `ngo/licencas/`.
- **Text:** some lines in `main.c` look like original game dialogue (around 2760 and 10486). Load them from the
  user's copy instead of carrying them into new code.

## Plan

1. **Toolchain.** Install devkitARM, libctru, citro2d and citro3d. Test app: a pixel-exact pattern on both
   screens plus touch. *Done when it is sharp on a real console.*
2. **Art check.** Extract the originals and confirm every **(check)** item above. *Done when there is a
   table of native sizes and a layout sketch for each main screen.*
3. **One real screen.** Room and Ame on top, desktop below, with the new renderer and reworked generators.
   Measure speed on an original 3DS if possible. *Done when it is sharp and runs at 60 fps.*
4. **Core game.** Pull the logic out of `main.c` in pieces; build the day loop, JINE, posts, streams, saves
   and audio. *Done when one normal ending can be played through.*
5. **Everything else.** Remaining events, effects, videos, 3D scenes and all 26 endings, compared with the DS port.
6. **Setup tool.** Users build the 3DS version from their own Steam copy.

Stage 3 is the decision point: it shows whether native art, the renderer and the speed all hold up.

## First steps in the next session

1. Download the nso-ds setup from its releases page and run it, keeping the project folder:
   - Windows: `.\NGO_DS_setup.exe setup --manter`
   - Linux: `./NGO_DS_setup.sh --manter`
2. Keep the resulting `_work` folder **outside** this repository. It contains game content.
3. Keep the built DS ROM as the behaviour reference, played in melonDS.
4. Start with stages 1 and 2.

## Open questions

- Original or New 3DS for testing?
- Top screen: show more of the room than the game does, or fill the sides with a border?
- Which languages for the first version?
