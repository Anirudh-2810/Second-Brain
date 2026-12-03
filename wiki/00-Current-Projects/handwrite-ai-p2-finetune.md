---
date: "2026-12-03"
module: "handwrite-ai"
topic: "HandwriteAI Profile 2 finetune — library geometry, not style numbers, was the 'sloppy' cause"
tags: [handwrite-ai, handwriting, renderer, profile-2, finetune, glyph-metrics]
last_updated: "2026-12-03"
confidence: high
description: "2026-12-03 Profile 2 finetune: measured the reference scans vs the render, found the crop library — not the style numbers — was ragged (bb=1.0 for all 74 glyphs, sheet letters 13-34px), normalized every glyph to canonical heights, fitted per-band baselines as a line, added style-driven layout knobs and --target-h. pitch/body 3.70→3.40 vs reference 3.46, stroke/body 0.093→0.112 vs 0.108."
relations: {refines: "[[handwrite-ai-profile2]]", relates_to: "[[handwrite-ai-profile1]]"}
---

## For future agent

Profile 2 renders by pasting the owner's real ink crops, so its quality ceiling is the crop library, not the style JSON. This page records the 2026-12-03 finetune that proved it: measured geometry of the owner's reference scans, the exact library defects found, the canonical-height normalisation applied to all 74 crops, and the renderer knobs added (all defaulting to the old behaviour so Profile 1 is unchanged). Read this before touching `styles/profile_002.style` or re-harvesting glyphs — the numbers here are the target you are steering toward. Staleness caveat: the reference metrics come from the 2026-12-02 DocScanner scans in a temp folder (ephemeral); re-derive them with `_metrics.py` on a fresh scan if the handwriting changes.

---

## The complaint, and why eyeballing never fixed it

Owner: Profile 2 renders looked "sloppy asf" compared with their real writing (reference: two 2026-12-02 DocScanner scans + two clipboard images). Every previous pass had tuned *style numbers* — thickness, ligature percent, jitter — and the output stayed ragged.

So the render and the scans were measured with **one** function, `_metrics.py`, applied identically to both (`body` = 45%-of-peak ink band per line, `pitch` = median line distance, `stroke` = 2×median distance transform, plus slant). Ratios are what matter; absolute px do not survive a scale change.

| Measurement | Reference scans (median of 4 pages) | Profile 2 before (2026-12-02) | After finetune |
|---|---|---|---|
| pitch/body | **3.46** | 3.70 | **3.40** |
| stroke/body | **0.108** | 0.093 | **0.112** |

The ratio mismatch was small. The visible raggedness was not a ratio problem at all.

## Root cause — the glyph library was geometrically inconsistent

Audited all 74 crops (71 chars, one variant each, sheet-only pool from the 2026-10-15 photo). Two defects:

1. **`manifest.json` stored `bb = 1.0` for every glyph.** Non-descenders are fine (crops are tight to ink, so ink-bottom *is* the baseline). But `g j p q y f` pasted with the descender tip **on** the writing line, so their bodies floated up.
   - Cause: the 2026-10-16 harvest fitted a **flat** per-row baseline, but the sheet photo is rotated (slope ≈ −0.05…−0.15 px/px, resid sd 1–6px). The fit was rejected as "unstable" and `1.0` written instead.
2. **The sheet was written at wildly different letter sizes.** One global `_k` cannot fix that:

| char | body px | char | body px |
|---|---|---|---|
| `b` | 18 | `h` | 34 |
| `s` | 25 | `z` | 13 |
| `e` | 18 (11 wide) | `K`/`L`/`M` | 16–17 |
| `A`/`H` | 26–29 | `C` | 20 |

Every word came out with letters of different heights — that is what read as "sloppy".

## The fix (`_p2_finetune.py`, idempotent, restores from backup each run)

1. **Per-band baseline fitted as a line in x** (`bottom = slope·cx + intercept`) using only non-descender crops, least squares. Rotation is removed by construction.
2. **`bb` recomputed only for descenders** — `bb = (baseline(cx) − crop_top) / crop_h`, clipped `[0.45, 1.0]`. Values written: `g 0.56`, `p 0.64`, `q 0.77`, `y 0.55`, `j 0.68`, `f 0.51`, `,` 0.45.
   - `bb = 1.0` is *correct* for every tight, non-descending crop; do not "fix" it.
3. **Per-glyph height normalisation to canonical body heights**: x-height **17**, ascender **26**, cap **24**, digit **21**, dotted (`i j`) **24**. Scale clamped `[0.55, 2.2]`, applied with LANCZOS; manifest `metrics` rewritten (`bb` + `q = 0.62`).
   - Scale by **body** height (`bb·h`), never total crop height — the first attempt scaled by total height and crushed every descender to 0.55×.
4. Backup: `styles/_p2_backup_finetune_20261203/` (pristine crops + style). Re-running the script always normalises the pristine crops, so it cannot compound.

## Renderer changes (`inference.py`, `render_labeled`)

All new knobs are **style-driven with defaults identical to the old behaviour**, so any profile that does not set them renders as before — verified: Profile 1 still measures body 47 / pitch 156 / stroke 4.00 (ratio 3.32, unchanged).

| knob | default | Profile 2 | meaning |
|---|---|---|---|
| `line_pitch` | 2.8 | **1.80** | line height × `target_h` |
| `word_gap` | 0.75 | **0.58** | space advance × `target_h` |
| `tracking` | 1.0 | **0.98** | in-word advance multiplier |
| `join_gain` / `join_cap` | 2.8 / 0.80 | 8.0 / **0.30** | weld probability and its ceiling |
| `thick_boost` | 1.0 | **1.55** | pen weight on top of the measured thickness |
| `soft_edge` | False | **True** | alpha = thickness mask × ink-density ramp `(250−arr)/45` instead of a binary cut-out |
| `rot_jitter` | 1.0 | **1.6** | per-glyph lean sd |
| `scale_jitter` | 0.0 | **0.05** | per-glyph size sd |
| `ink_rgb` | None | **[30,40,105]** | stroke core colour (None = legacy blue tint) |
| `para_gap` | 1.0 | **0.55** | cost of a blank line × `line_h` |
| `fallback_scale` | 1.0 | **0.84** | printed-fallback glyph size |
| `shear_deg` | 0.0 | 0.0 | italic shear (unused: crops already carry ~10–13° of the writer's lean) |

Also in `render_labeled`:
- **Incremental pagination.** `y` now advances with `y_cur += line_h` and blank lines cost `line_h × para_gap` (the old `li`-grid made a blank line cost a full pitch). Margins scale with writing size: `y_top = max(70, 1.15·target_h)`, `y_bot = max(30, 0.55·line_h)` — at `target_h 94` tall cells reach ~90px above the baseline, and the flat 70px margin clipped line 1 against the canvas edge (ink spans started at row 0).
- **`f` descender shrink** to 0.60 when the tail exceeds 0.55 of the body — this hand's `f` loop is as deep as its ascender, so `of`/`difference` dropped a tail into the next line.
- **`convert.py --target-h`** (default 56) exposes writing size; 94 matches the reference's writing-to-page proportion.

## Results

- Sample: `outputs/_p2_test_finetune6.png` — body 50, pitch 170, stroke 5.60 → pitch/body **3.40** (target 3.46), stroke/body **0.112** (target 0.108).
- Full doc: `outputs/c_pointers_p2_v4-20261203-153033.pdf` + `-p1..p11.png`, 11 pages at 3500×1800, every page inked 3.6–6.8%, no clipping (ink rows 21–1557 of 1800).
- `join_cap 0.30` was the biggest readability win: at 0.55 the weld sweep fused letters into fake forms ("operator" → "operaton", "variable" → "variabde"). The owner's real hand is *semi*-joined, not fully welded.
- `fallback_scale 0.84` brought the printed `? & ( ) * . ; >` down to ink size; before, `_k` saturates at 3.0 and left the font fallback ~1.8× too tall next to ink letters.

## Limits that style tuning cannot fix

1. **Source resolution.** Sheet crops are 16–25px and get upscaled ~3–4× at `target_h 94` → chunky edges. Only a new high-res alphabet-sheet photo (A–Z a–z 0–9 + punctuation, natural size, unlined paper) resets this ceiling.
2. **Unenrolled punctuation**: `& ' ( ) * . ; > ?` still render from a printed font (`. ` and `/` were never on the sheet). They now sit at the right size but are not the owner's hand.
3. **Genuinely ambiguous crops**: the writer's `r` is the cursive "π" form and reads as `n` after a following vowel; `s` is tall and reads close to `t`. This matches the reference scans, so it is authenticity, not a render bug.
4. **`_k` saturation**: the global scale clamps at 3.0, so `target_h` above ~94 stops enlarging ink. Raise the clamp before pushing size further.

## Tooling added (all one-shot, in `E:\Brain\HandwriteAI`)

| script | purpose |
|---|---|
| `_metrics.py` | the measurement used for every comparison (scans **and** renders) |
| `_ref_metrics.py` | reference-scan variant with rule/shadow filtering |
| `_p2_finetune.py` | the geometry pass above (`--dry` to preview) |
| `_p2_bandfit.py` | per-band baseline least-squares fit + residual outliers |
| `_p2_contact_sheet.py` | every enrolled glyph on a shared baseline, 6× |
| `_p2_variants_sheet.py` | all candidate crops per character (cluster/enrolled/sheet) |
| `_p2_ruler.py`, `_p2_sheet_zoom.py` | 10%-grid ruler view; zoom on the original sheet photo |
| `_p2_test_render.py`, `_p2_punct_test.py` | fast single-page visual + metric loop |

**Open — HandwriteAI has no git repo of its own (verified 2026-12-03).** `E:\Brain` *is* a git repo, but it is the **legacy vault repo** (last commit 2026-09-27, same GitHub remote as the live vault): its 557 tracked files are the old vault-at-root layout, now all deleted in the worktree, while `HandwriteAI/`, `Second-Brain/` and every other project folder are untracked. So (a) the "dubious ownership" error is a symptom, not the problem, and `safe.directory` would only enable a repo that tracks none of this code; (b) **never run `git add -A` at `E:\Brain`** — it would stage the deletion of the entire vault in a history that shares the live remote. Real fix (owner decision): `git init` inside `E:\Brain\HandwriteAI`, or archive/remove the legacy `E:\Brain\.git`. See [[handwrite-ai-profile2]] for the rest of the build history.
