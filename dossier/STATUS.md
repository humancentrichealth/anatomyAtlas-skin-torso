# Asset status — skin_torso

Copyright (c) 2026 Timothy Charles Holborn. CC BY-NC-ND 4.0.

**Alleged state only. Do not claim more or less than this page.**

| Field | Value |
|---|---|
| id | `skin_torso` |
| system | integumentary |
| sex | common |
| catalog_status | `working_cad` |
| alleged | **teaching_cut** |
| visual_gate | **FAIL** |
| master_vibe | `master/production/organs/skin_torso.vibe` (35422 bytes) |
| working_dir | `working/skin_torso/` |
| working_10d_bytes | 20380864 |
| stills_present | true (native turnaround only; assumed views are stale) |
| teaching_cut | working/skin_torso/  
  stamp `20261202-123150-707502-44228-622246c6`  
  HMC SHA-256 `53edf7acd2314c6edcab95129e4c8b40cd0c54bf194f995814ad06624f70d6f8` |
| named_parts | epidermis, papillary dermis, reticular dermis, subcutis |
| recipe | sequential solid lofts of a torso-front slab (not hollow-shell union). Remesh 0.42–0.45, CC1, clay radius 6.5–7.9. Sagittal bisect fill_cap false on cutaway. Named burn/ulcer loft overlays on the cut assembly (not booleaned). Live wrap is epidermis only. |
| last_reviewed | 2026-12-02 |

## Welfare claim

Four named layers so a welfare conversation can point at burn depth (epidermis-only vs into dermis vs through subcutis) and at pressure-ulcer depth (stops at dermis vs through fat). Overlays exist in the cutaway `.10d` but are not claimed on a still this session.

## Evidence

Native produce turnaround `working/skin_torso/skin_torso_turnaround.png` shows a torso-front patch sandwich: skin-tone epidermis, pink papillary dermis, rose reticular dermis, yellow subcutis. Side panel is the teaching cut. Blueprint span 13.94 × 18.00 × 4.51 cm, 4 submeshes. A clinician can name the four layers on that still.

`synth preview` of `skin_torso.10d` / `_live.10d` / `_cutaway.10d` failed: 10d vertex count exceeds the selected loader profile (blueprint 1,131,588 verts / 377,196 tris). `front-view-assumed.png`, `side-view-assumed.png`, `three-quarter-view-assumed.png` are **stale 2026-09-11 envelope stills**, not this produce.

Cutaway `.10d` (10639104 bytes) carries sagittal halves plus `superficial_burn`, `partial_thickness_burn`, `full_thickness_burn`, `pressure_ulcer_dermis`, `pressure_ulcer_fat`. Those names are not alleged on a PNG.

First produce EXIT=1 E701 (CC >200k tris at remesh 0.28). Retry remesh 0.42–0.45 EXIT=0. Not promoted.

## Blockers

- Visual gate is FAIL. Preview loader cannot render the teaching `.10d`.
- Burn-depth and pressure-ulcer overlays are not on a native still.
- QualiaPortal `load_emf` remount hang is a kernel issue; do not coarsen CAD for it.
- Do not promote to distribution.

## Next delta

Native stills of `skin_torso_cutaway.10d` that show the five pathology overlays on the sandwich. Do not mint a `dermis` catalog id.

## History

- 2026-12-02 — Independent supervisor confirmed **teaching_cut** for four layers on `skin_torso_turnaround.png`. Burn/ulcer overlays not on any PNG. Assumed views stale. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — WP-R1-SKIN teaching CAD produced. Alleged **teaching_cut**. Visual gate **FAIL**. Vibe 35422 bytes. Working `.10d` 20380864 bytes. Stamp `20261202-123150-707502-44228-622246c6`.
- 2026-12-02 — Status log created. Alleged **block_in**. Visual gate **unreviewed**. Source vibe 4806 bytes. Working `.10d` 12288 bytes.
