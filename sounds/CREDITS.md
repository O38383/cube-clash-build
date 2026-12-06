# Cube Clash: sound credits

Everything in this folder can be used commercially and redistributed inside the game. No attribution is required.

## Sampled sounds: `sfx.ogg` / `sfx.mp3`

These two files hold the same sprite sheet in two formats: mono, 32 kHz, about 17.2 s. Ogg Vorbis is q3 (about 84 KB). MP3 is 64 kbps (about 139 KB). The game picks one format at runtime. The clip offsets live in `src/audio.js` (`SHEET`).

All source clips come from **Kenney** (https://kenney.nl). Kenney releases them under **Creative Commons Zero (CC0 1.0)**: https://creativecommons.org/publicdomain/zero/1.0/

The license was checked on 2026-12-05 in two places:

- the `License.txt` inside each downloaded zip: "License: (Creative Commons Zero, CC0) ... free to use in personal, educational and commercial projects"
- the "CC0 License" link on each asset page

Crediting Kenney is optional. We do it anyway.

**Edits applied to every clip:**

- downmix to mono and resample to 32 kHz
- trim leading silence below -48 dB and cut to a maximum length
- trim the trailing tail below -54 dB, then add a 20 ms fade-out and a 0.75 ms de-click fade-in
- peak-normalize to -1 dBFS
- place in the sheet with 120 ms of silence between clips

| Sheet key (variants) | Source files | Pack (source URL) | Extra edits |
|---|---|---|---|
| step_stone (4) | footstep_concrete_000-003.ogg | Impact Sounds 1.0, https://kenney.nl/assets/impact-sounds | max 0.25 s |
| step_grass (4) | footstep_grass_000-003.ogg | Impact Sounds | max 0.32 s |
| step_snow (4) (also used for sand at 0.8x rate + low-pass) | footstep_snow_000-003.ogg | Impact Sounds | max 0.30 s |
| step_wood (4) | footstep_wood_000-003.ogg | Impact Sounds | max 0.25 s |
| step_metal (4) | footstep_concrete_000-003.ogg + impactMetal_light_000-003.ogg | Impact Sounds | layered mix (metal at 0.35 gain), max 0.28 s |
| land (2) | impactSoft_medium_000-001.ogg | Impact Sounds | max 0.22 s |
| rl_shell | impactMetal_light_004.ogg | Impact Sounds | max 0.20 s |
| pk_armor | impactPlate_medium_000.ogg | Impact Sounds | max 0.38 s |
| hurt (3) | impactPunch_medium_000-002.ogg | Impact Sounds | max 0.30 s |
| armor_break | impactGlass_light_000.ogg | Impact Sounds | max 0.40 s |
| jump (2) | cloth1.ogg, cloth2.ogg | RPG Audio, https://kenney.nl/assets/rpg-audio | max 0.30 s |
| rl_out | metalLatch.ogg | RPG Audio | max 0.30 s |
| rl_in | metalClick.ogg | RPG Audio | max 0.30 s |
| rl_rack | beltHandle1.ogg | RPG Audio | max 0.32 s |
| equip | clothBelt.ogg | RPG Audio | max 0.40 s |
| pk_medkit | handleSmallLeather.ogg | RPG Audio | max 0.40 s |
| pk_ammo | handleCoins.ogg | RPG Audio | max 0.45 s |
| boom_a | explosionCrunch_000.ogg | Sci-fi Sounds, https://kenney.nl/assets/sci-fi-sounds | max 0.80 s |
| boom_b | lowFrequency_explosion_000.ogg | Sci-fi Sounds | max 1.60 s |
| ui_hover | rollover2.ogg | UI Audio, https://kenney.nl/assets/ui-audio | max 0.12 s |
| ui_click | click1.ogg | UI Audio | max 0.14 s |
| ui_select | select_001.ogg | Interface Sounds, https://kenney.nl/assets/interface-sounds | max 0.20 s |
| ui_back | back_001.ogg | Interface Sounds | max 0.20 s |
| ui_tab | switch_002.ogg | Interface Sounds | max 0.20 s |
| ui_play | confirmation_001.ogg | Interface Sounds | max 0.55 s |
| ui_deny | error_001.ogg | Interface Sounds | max 0.30 s |
| ui_toggle | toggle_001.ogg | Interface Sounds | max 0.20 s |

Author of every pack: Kenney Vleugels (Kenney, www.kenney.nl). License: CC0 1.0.

## Procedural sounds (no source files, no third-party rights)

`src/audio.js` synthesizes these at runtime from code written for this project:

- gunshots for each weapon
- hitmarker ticks: body, headshot, armor, kill
- dry-fire click and heal tick
- stingers: round start, victory, defeat, countdown, go, round won and lost, first blood, kill streaks, toast, level up, unlock
- the menu and match music loops
- per-map ambience

Each sampled sound above also has a synth fallback, which plays when the sheet cannot load (for example under file://).
