# Dataset Mining Toolkit — Usage & Operations Guide

Workspace and reusable toolkit for discovering, validating, profiling, and extracting semantic-segmentation samples from external datasets for the M33 project.

This file contains the full operations guide: every command, its outputs, resume behavior, and troubleshooting. For a project overview (purpose, pipeline, current results, docs map) see [README.md](../README.md).

This project is designed to be operated by a human from the command line.

Project status: see [README.md](../README.md).

Sources:

- **BDD100K Semantic Segmentation**: indexed PNG masks, deterministic pixel-ID filtering. Supported by the profiler.
- **IDD Segmentation**: Cityscapes-style polygon JSON. Annotation-level discovery is supported without rasterization. Mask generation is approved only for the `IDD_B001` pilot (D-028); IDD pixel-level profiling and a general rasterization/overlap policy remain blocked (D-008).

## Directory layout

See the repository structure in [README.md](../README.md). Raw dataset archives are not part of the repository; see [data/README.md](../data/README.md).

## Prerequisites

- macOS/Linux shell, Python 3.10+
- Python packages in `requirements.txt`: `numpy`, `Pillow`, `PyYAML`

Setup (once):

```bash
git clone https://github.com/borisbrjch/M33-Semantic-Segmentation-Data-Prep.git
cd M33-Semantic-Segmentation-Data-Prep
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

Any interpreter with these packages works. Examples below use `PY=.venv/bin/python`; set `PY` to your interpreter.

All commands run from the repository root.

## Profiler (MINING-002)

### Profiling modes

The CLI selects the mode from the source config:

- `raster_pixel`: indexed PNG masks. Counts pixels and ratios. Used by BDD100K.
- `polygon_annotation`: polygon JSON annotations. Counts eligible polygons and geometric area before overlap resolution; **never calculates pixel metrics**. Used by IDD.

For raster masks, each image–mask pair loads **one mask at a time**. For polygon sources, annotation JSON members are streamed directly from ZIP/tar(.gz) without extraction. Both modes record target presence, co-occurrence, pairing status, errors, and per-split statistics.

- Presence rule: a class is present if **≥ 1 mask pixel** equals its mapped value. No threshold is applied.
- Ratio denominator: `width × height` (ignore pixels included). `valid_pixels` (non-ignore) is also recorded.
- Ground truth only; masks are never remapped, resized, or modified.
- Paths in outputs are relative to the config's `extracted_root`; source split is preserved.

### BDD raster profile

```bash
PY=.venv/bin/python
C=configs/sources/bdd100k_segmentation.yaml

$PY -m profiler --help
$PY -m profiler profile --help

# 1. Dry run: discover and pair files, write nothing
$PY -m profiler profile --config $C --dry-run

# 2. Small subset test in a separate output folder
$PY -m profiler profile --config $C --out outputs/profiles/_subset_bdd100k_seg --limit 200

# 3. Full scan of policy.profile_splits (train) -> outputs/profiles/bdd100k_seg
$PY -m profiler profile --config $C

# 4. Visual verification previews
$PY -m profiler preview --config $C
```

Options: `--splits` (default `policy.profile_splits`), `--out`, `--limit N` (process at most N pending pairs, then stop), `--progress-every`, `--allow-eval-splits` (needed for val/test; requires human approval, D-006).

Exit codes: `0` success, `1` preview recount mismatch, `2` input/config/resume error.

### IDD annotation-level profile

IDD is read directly from `idd-segmentation.tar.gz`; no RGB images or annotations are extracted during the full scan. The archive is streamed once per command, so a full profile takes approximately one minute on the verified machine.

```bash
PY=.venv/bin/python
C=configs/sources/idd_segmentation.yaml

# inventory and pairing only; writes nothing
$PY -m profiler profile --config $C --dry-run

# representative subset; use a separate output directory
$PY -m profiler profile --config $C --out outputs/profiles/_subset_idd --limit 200

# full train annotation profile
$PY -m profiler profile --config $C --out outputs/profiles/idd

# print summary statistics
$PY -m profiler summary --config $C --profile-dir outputs/profiles/idd

# polygon-outline previews; reads only selected RGB members
$PY -m profiler preview --config $C --profile-dir outputs/profiles/idd

# all images with at least one target polygon; discovery only
$PY -m profiler candidates --config $C --profile-dir outputs/profiles/idd

# stricter discovery filters; no pixel threshold is implied
$PY -m profiler candidates --config $C --profile-dir outputs/profiles/idd \
  --classes traffic_light rider motorcycle bicycle --match all \
  --out outputs/candidates/idd/all_four.csv

# verified=1 only; current IDD train result is expected to be empty
$PY -m profiler candidates --config $C --profile-dir outputs/profiles/idd \
  --verified-only --out outputs/candidates/idd/verified_only.csv
```

IDD outputs use `profiling_mode=polygon_annotation` and `presence_basis=eligible_polygon`. They do not contain pixel counts or pixel ratios. Eligible means exact source label match, not deleted, drawable, and structurally valid polygon. `verified=0` remains eligible and is counted separately.

- `dataset_profile.csv`: one row per valid image-annotation pair, with target polygon counts, verified/unverified counts, deleted/non-drawable/invalid counts, and geometric area before overlap.
- `dataset_summary.json`: pairing, presence, co-occurrence, polygon, verification, exclusion, error, and label-vocabulary statistics; `pixel_metrics` is `null` with a D-008 reason.
- `processing_errors.csv`: malformed/degenerate polygons, missing pairs, unreadable annotations, unsafe members, and warnings.
- `outputs/candidates/idd/discovery_candidates.csv`: unreviewed discovery rows with provenance and `qc_approved=false`.
- `previews/<class>/`: original image with target polygon outlines; `preview_manifest.json` confirms polygon recount and image-size checks.

The candidate file is not a training export, QC approval, mask remap, or M33 release.

### Outputs (`outputs/profiles/<source_id|output_id>/`)

| File | Content |
|---|---|
| `dataset_profile.csv` | one row per valid pair: split, stem, relative paths, size, ignore/valid pixels, `<class>_pixels`, `<class>_ratio`, `<class>_present`, `targets_present`, `unexpected_values`, `status` |
| `dataset_summary.json` | totals, valid pairs, per-class image counts, any-target count, co-occurrence matrix, class combinations, pixel count/ratio distributions (min/p5/p25/p50/p75/p95/max/mean over images where present), error counts, `by_split`, `complete` flag, config hash |
| `processing_errors.csv` | missing pairs and per-item errors with `code` and `severity` (`fatal` = pair excluded, `warning` = profiled but flagged, `pair` = missing counterpart) |
| `previews/` | `<class>__sheet.png` + per-example panels (image with red class overlay and yellow bounding box \| binary class mask), `preview_manifest.csv` with re-counted pixels |
| `_work/` | resume state (`state.json`, append-only `rows.csv`, `errors.csv`). Do not edit. |

Error codes: `unreadable_mask`, `unreadable_image`, `mask_mode_mismatch`, `mask_shape_mismatch`, `size_mismatch` (fatal); `unexpected_values` (warning: mask contains values outside `mask.allowed_values`); `missing_mask`, `missing_image`.

### Verify a run

```bash
$PY - <<'PY'
import json
s = json.load(open('outputs/profiles/bdd100k_seg/dataset_summary.json'))
o = s['overall']
print('complete', s['complete'], 'valid', o['valid_pairs_profiled'], 'pending', o['pending'], 'errors', s['error_counts_by_code'])
print(o['images_with_class'], 'any', o['images_with_any_target'])
PY
```

The final CLI line must show `pending=0 complete=True`, and `preview` must print `all pixel recounts match`.

### Resume and reruns

- Interrupted runs (Ctrl-C, crash, `--limit`): rerun the same command; completed items are skipped. A half-written last line is repaired automatically.
- Rerunning a completed profile is a no-op and rewrites identical outputs.
- Fatal-error items are not retried. To retry them, use a new `--out`.
- If the config file changes, resume is refused (`ResumeError`) because results would be mixed. Use a new `--out` or move the old output directory aside.

### Tests

```bash
$PY -m unittest discover -s tests -v   # 56 tests
```

The tests cover both modes: pixel counts, ratios, ignore pixels, presence, co-occurrence, missing pairs, unreadable masks, size mismatch, unexpected values, archive streaming, polygon structure validation, deleted/draw filtering, verified/unverified counts, geometric area, resume/idempotence, partial-line repair, config-change guard, eval-split gate, dry run, candidate filters, and preview recounts.

## Candidate selection and selective extraction (MINING-003/004)

Selection consumes existing `dataset_profile.csv`; it does **not** rescan annotations. Extraction reads only the selected image/annotation members from the immutable source archive. It supports the current local IDD `tar.gz` as well as ZIP archives; it never fully extracts the archive.

### Selection commands

```bash
PY=.venv/bin/python

# List target classes supported by the toolkit
$PY - <<'PY'
from profiler.selection import TARGETS
print('\n'.join(TARGETS))
PY

# BDD: select ANY traffic_light or rider, reproducibly, max 3 per class and 5 total
$PY -m profiler select \
  --config configs/sources/bdd100k_segmentation.yaml \
  --profile-dir outputs/profiles/bdd100k_seg \
  --out outputs/selections/bdd_sample \
  --classes traffic_light rider --match any \
  --seed 42 --per-class-limit 3 --total-limit 5

# BDD: select samples containing ALL four classes
$PY -m profiler select \
  --config configs/sources/bdd100k_segmentation.yaml \
  --profile-dir outputs/profiles/bdd100k_seg \
  --out outputs/selections/bdd_all_four \
  --classes traffic_light rider motorcycle bicycle --match all \
  --seed 42 --total-limit 100

# IDD: --presence-basis is required for polygon sources (D-026).
# verified_only = verified=1 polygons only; current train result is intentionally 0
$PY -m profiler select \
  --config configs/sources/idd_segmentation.yaml \
  --profile-dir outputs/profiles/idd \
  --out outputs/selections/idd_verified \
  --classes traffic_light rider motorcycle bicycle --match any \
  --seed 17 --presence-basis verified_only

# IDD: any eligible polygon (verified=1, 0 or unknown). Candidates stay unreviewed;
# per-row verification evidence is written to the manifest. Use a separate --out.
$PY -m profiler select \
  --config configs/sources/idd_segmentation.yaml \
  --profile-dir outputs/profiles/idd \
  --out outputs/selections/idd_eligible \
  --classes traffic_light rider motorcycle bicycle --match any \
  --seed 17 --presence-basis eligible
```

Selection rules:

- Only `train` is accepted; val/test selection is rejected.
- BDD uses `<class>_present` from the raster profile.
- Polygon sources (IDD) require `--presence-basis`; omitting it is an error (exit 2). Raster sources (BDD) reject the flag.
- `--match any` selects rows matching at least one requested class; `--match all` requires every requested class.
- `--per-class-limit` samples independently per class, then deduplicates sample IDs.
- `--total-limit` applies a second deterministic seeded sample to the deduplicated union.
- Output includes one deduplicated `selected_candidate_manifest.csv`, one CSV per requested class, and `selection_summary.json`.
- Candidates remain `review_status=unreviewed` and `qc_approved=false`.

Polygon presence basis:

| `--presence-basis` | Profile column used | Manifest `presence_basis` | Polygons included |
|---|---|---|---|
| `verified_only` | `<class>_present_verified_only` | `verified_polygon` | `verified=1` only |
| `eligible` | `<class>_present` | `eligible_polygon` | `verified=1`, `0`, and unknown |

Polygon manifests add `verification_status` (`verified`, `unverified`, `unknown`, or `mixed`, computed over the matched classes only) and `<class>_polygons`, `<class>_verified`, `<class>_unverified`, `<class>_verified_unknown` for all four targets. Raster manifest columns are unchanged.

`selection_summary.json` adds `presence_basis_option`, `presence_column`, `per_class_selected`, `cooccurrence_selected`, and `matched_class_count_histogram`; polygon sources also get `verification_status_counts`, `polygon_sums_selected`, and `verified_semantics`.

Selection fails when a presence column disagrees with its count column (for example `_present_verified_only=1` with `_verified=0`) or when required count columns are missing. This means the profile is stale or was edited; re-profile instead of editing the CSV.

The meaning of IDD `verified` is not confirmed by official documentation. `verification_status` is evidence for reviewers, not a QC result.

Current IDD train profile (all four classes, seed 42, `--per-class-limit 3 --total-limit 8`): `verified_only` gives 0 eligible rows; `eligible` gives 6,334 eligible rows, 8 selected, all `unverified`.

### IDD eligible candidates (approved discovery, D-027)

Approved scope: discovery and local inspection of IDD train candidates whose target polygons are `verified=0` or unknown. This is **not** annotation-quality approval, training approval, or license clearance.

```bash
PY=.venv/bin/python   # any interpreter with requirements.txt installed

# 1. Full IDD eligible selection: train, ANY of the 4 classes, no limits
$PY -m profiler select \
  --config configs/sources/idd_segmentation.yaml \
  --profile-dir outputs/profiles/idd \
  --out outputs/selections/idd_eligible \
  --classes traffic_light rider motorcycle bicycle --match any \
  --seed 17 --presence-basis eligible

# 2. Per-class selection: one class per run, each into its own --out
#    (the full run above also writes <class>_candidates.csv for every class)
$PY -m profiler select \
  --config configs/sources/idd_segmentation.yaml \
  --profile-dir outputs/profiles/idd \
  --out outputs/selections/idd_traffic_light \
  --classes traffic_light \
  --seed 17 --presence-basis eligible

# 3. Inspection batch: up to 10 per class, deduplicated, deterministic
$PY -m profiler select \
  --config configs/sources/idd_segmentation.yaml \
  --profile-dir outputs/profiles/idd \
  --out outputs/selections/idd_inspection \
  --classes traffic_light rider motorcycle bicycle --match any \
  --seed 17 --per-class-limit 10 --presence-basis eligible

# 4. Extraction dry-runs (sequential read-only scan of the 19.9 GB tar.gz, ~1 min each; writes only extraction_dry_run.json)
$PY -m profiler extract \
  --config configs/sources/idd_segmentation.yaml \
  --manifest outputs/selections/idd_eligible/selected_candidate_manifest.csv \
  --out outputs/extractions/idd_eligible \
  --dry-run

$PY -m profiler extract \
  --config configs/sources/idd_segmentation.yaml \
  --manifest outputs/selections/idd_inspection/selected_candidate_manifest.csv \
  --out outputs/extractions/idd_inspection \
  --dry-run
```

Actual extraction — run **only after human approval**. Start with the inspection batch (~90 MiB); the full set needs ~14.3 GiB:

```bash
$PY -m profiler extract \
  --config configs/sources/idd_segmentation.yaml \
  --manifest outputs/selections/idd_inspection/selected_candidate_manifest.csv \
  --out outputs/extractions/idd_inspection \
  --execute

$PY -m profiler extract \
  --config configs/sources/idd_segmentation.yaml \
  --manifest outputs/selections/idd_eligible/selected_candidate_manifest.csv \
  --out outputs/extractions/idd_eligible \
  --execute
```

`--execute` re-runs the dry-run checks first and scans the archive up to three times (checks, member resolution, extraction). Rerunning the same command resumes; matching-size files are skipped.

Notes:

- `select` overwrites files in its `--out`. Use a new `--out` for any changed parameters.
- `--per-class-limit N` guarantees at least `min(N, available)` samples containing each class. `--total-limit` applies a class-blind seeded cap afterwards and can drop a rare class entirely (D-027). Do not combine `--total-limit` with a coverage requirement.

Results on 2026-12-09 (train, `eligible`):

| Item | Full `idd_eligible` | `idd_inspection` |
|---|---:|---:|
| Unique candidates (image–annotation pairs) | 6,334 | 40 |
| Containing traffic_light / rider / motorcycle / bicycle | 475 / 6,012 / 6,189 / 639 | 10 / 38 / 38 / 11 |
| `verification_status` | 6,334 unverified | 40 unverified |
| Image bytes | 13,408,719,841 | 82,021,116 |
| Annotation bytes | 1,904,046,578 | 11,849,189 |
| Total required | 15,312,766,419 (14.26 GiB) | 93,870,305 (89.5 MiB) |
| Missing / unsafe / collisions / resumable | 0 / 0 / 0 / 0 | 0 / 0 / 0 / 0 |

### Extraction dry-run (required before approval)

```bash
# This writes only extraction_dry_run.json; it does not write selected dataset files.
$PY -m profiler extract \
  --config configs/sources/bdd100k_segmentation.yaml \
  --manifest outputs/selections/bdd_sample/selected_candidate_manifest.csv \
  --out outputs/extractions/bdd_sample \
  --dry-run
```

The report includes:

- Unique selected samples
- Unique image and annotation file counts
- Exact sum of archive member uncompressed sizes
- Available disk space
- Estimated remaining space
- Missing/unsafe members
- `collisions`: `existing_size_mismatch` (a file already exists at the output path with a different size), `kind_conflict` (the same member is listed as both image and annotation), `case_conflict` (paths differ only by letter case and would collide on case-insensitive filesystems such as the macOS default)
- `resumable_existing`: existing output files with matching size (skipped by `--execute`)
- `presence_basis` and `verification_status_counts` copied from the manifest
- `sufficient` capacity decision

`--execute` writes nothing if any collision is reported. `extract` exits 2 when capacity is insufficient or any missing/unsafe member or collision is found.

The verified BDD sample dry-run produced 5 unique samples, 5 images, 5 annotations, 874,277 selected uncompressed bytes, and sufficient capacity. The original archive was not changed.

### Execute extraction — human approval required

Do not run this command until the dry-run report has been reviewed and extraction is approved:

```bash
$PY -m profiler extract \
  --config configs/sources/bdd100k_segmentation.yaml \
  --manifest outputs/selections/bdd_sample/selected_candidate_manifest.csv \
  --out outputs/extractions/bdd_sample \
  --execute
```

Without `--execute`, the command is a dry-run. `--execute` is the only flag that permits writing extracted files. The tool refuses execution when capacity is insufficient, members are missing/unsafe, or archive member suffix resolution is ambiguous.

Extracted layout:

```text
outputs/extractions/<name>/
├── extracted/images/<archive-relative-member-path>
├── extracted/annotations/<archive-relative-member-path>
├── extraction_dry_run.json
└── processing_errors.csv
```

Each unique archive member is written once even when a sample matches multiple classes. Source member paths, split, item ID, selection seed, and matched classes remain in the selected manifest.

### Resume and verify extraction

Rerun the same approved command after interruption:

```bash
$PY -m profiler extract \
  --config configs/sources/bdd100k_segmentation.yaml \
  --manifest outputs/selections/bdd_sample/selected_candidate_manifest.csv \
  --out outputs/extractions/bdd_sample \
  --execute
```

Existing files with matching sizes are counted as `resumed_skips`; mismatched existing files are reported as collisions and are not overwritten. Verify without modifying the source archive:

```bash
$PY - <<'PY'
import csv, json
from pathlib import Path
root = Path('outputs/extractions/bdd_sample')
r = json.loads((root/'extraction_dry_run.json').read_text())
assert r.get('errors', []) == [], r
assert r['extracted_files'] + r['resumed_skips'] == r['image_files'] + r['annotation_files']
assert (root/'processing_errors.csv').exists()
print('extraction_verified', r['extracted_files'], 'new_files', r['resumed_skips'], 'resumed_files')
PY
```

No extracted files are released into M33 by this tool. License verification, QC approval, annotation correction, rasterization, remapping, and final dataset release remain separate human decisions.


Paths inside a source YAML (`archive`, `extracted_root`) are **relative to the YAML file's directory**. Split paths are relative to `extracted_root`.

### BDD100K — `configs/sources/bdd100k_segmentation.yaml`

- Masks `labels/<split>/<stem>_train_id.png`, images `images/<split>/<stem>.jpg`
- Mask contract: mode `L`, 1280×720, ignore `255`, allowed values 0–18 and 255
- Targets: `traffic_light: 6`, `rider: 12`, `motorcycle: 17`, `bicycle: 18`
- `policy.profile_splits: [train]`; val/test gated

### IDD — `configs/sources/idd_segmentation.yaml`

- Label strings, no verified numeric IDs; exact source names are used.
- `deleted: 1` and `draw: false` objects are excluded from eligible-polygon presence; exclusion counts are retained.
- Format `cityscapes_polygon_json` uses `polygon_annotation` mode only. It does not rasterize or calculate visible pixel metrics.
- Mask generation is approved only for the `IDD_B001` pilot (D-028). Pixel-level profiling and a general rasterization/overlap policy remain blocked (D-008).
- Do not fully extract on a disk with less than ~23.1 GB free plus working space.

### Add a new dataset

1. Verify taxonomy and record evidence in `outputs/inventory/taxonomy_report.md`.
2. For raster masks, copy `bdd100k_segmentation.yaml` and set `source_id`, `extracted_root`, `splits`, `pairing`, `mask`, `target_mapping`, `policy`.
3. For polygon JSON, copy `idd_segmentation.yaml` and set archive member prefixes, annotation fields, source-label mappings, and `policy.profile_splits`.
4. Supported modes are `indexed_png` → `raster_pixel` and `cityscapes_polygon_json` → `polygon_annotation`. Other formats require a new adapter plus tests.
5. Run `--dry-run`, then a `--limit` subset in a separate output directory, then the full scan, `summary`, and `preview`.

### Change target classes or output location

- Targets: edit `target_mapping` (class name → mask pixel value 0–255). Use a new `--out`; the old work state is refused because the config hash changed.
- Output: `--out <dir>` for `profile`; `--profile-dir <dir>` (and optional `--out`) for `preview`.
- Selection thresholds: none are implemented. Thresholds require human approval and belong to the future selection step.

## Reproduce MINING-001 inspection

```bash
df -h .
unzip -Z1 ../archive.zip | less
tar -tzf idd-segmentation.tar.gz | less
test -s outputs/inventory/source_inventory.csv && test -s outputs/inventory/taxonomy_report.md && echo ok
```

## Safe extraction guidance

1. Check disk space. 2. Inspect members. 3. Extract into an isolated source-specific directory. 4. Reject absolute paths and `..`. 5. Never extract over an existing source directory without a human decision. 6. Keep archives unchanged. For IDD on the current machine, prefer selective extraction of approved `gtFine` members.

## Troubleshooting

| Symptom | Cause / action |
|---|---|
| `ModuleNotFoundError: yaml` | Interpreter lacks deps; `pip install -r requirements.txt` or use the venv. |
| `error: directory not found` | `extracted_root` is wrong. It is resolved relative to the YAML file, not the shell directory. |
| `format 'cityscapes_polygon_json' is blocked` | The raster path intentionally blocks polygon configs. Use the unified `profile` command for IDD annotation-level discovery; pixel rasterization remains blocked. |
| `splits [...] require human approval` | val/test requested. Pass `--allow-eval-splits` only after approval. |
| `ResumeError: ... different config_hash` | Config changed since the run started. Use a new `--out`. |
| `complete=False` | `--limit` was used or the run was interrupted. Rerun the same command. |
| Many `unexpected_values` warnings | Mask encoding differs from `mask.allowed_values`. Check taxonomy before trusting counts. |
| `No space left on device` | Never delete source archives automatically. Check `df -h .` and use a larger disk or selective extraction. |
| `polygon sources require an explicit --presence-basis` | For IDD, choose `--presence-basis verified_only` or `eligible` (D-026). |
| `--presence-basis is only valid for polygon sources` | Remove the flag for BDD/raster configs. |
| `... disagrees with ...; profile is inconsistent` | The profile CSV is stale or edited. Re-run `profile` into a new `--out`. |
| `output collision(s) found by dry-run` | Inspect `collisions` in `extraction_dry_run.json`; use a new `--out` or resolve manually. Files are never overwritten. |

## Harmonized pilot batch (MINING-005)

Approved scope (D-028): actual extraction and harmonization of the 40-sample `IDD_B001` batch only. Any other batch needs its own approval. Full commands, hashes, data contract and the IDD_B002 plan: [REPRODUCE.md](REPRODUCE.md).

```bash
# dry-run (default; writes nothing)
$PY -m profiler harmonize \
  --config configs/sources/idd_segmentation.yaml \
  --manifest outputs/selections/idd_inspection/selected_candidate_manifest.csv \
  --mapping configs/mappings/idd_to_bdd100k19_v2.yaml \
  --batch-id IDD_B001 --dry-run
# execute (approved for IDD_B001 only): same command with --execute
$PY -m profiler validate-batch --batch-dir outputs/batches/IDD_B001   # exit 1 if any sample is invalid
```

Pipeline: extract pair from the archive → rasterize polygons to a native BDD trainId mask (mapping v2; later polygons overwrite; ignore 255) → letterbox image (BILINEAR) and mask (NEAREST) to 1280x720 → validate → previews. Outputs are `unreviewed`, `qc_approved=false`, `training_ready=false`.

## Quota subsample and class-distribution reports (D-032)

### `subsample`: seeded, quota-aware draw from an existing selection

Reads an existing `selected_candidate_manifest.csv` (no annotation rescan), removes items listed in `--exclude` manifests, fills each `--min-per-class` quota rarest-class-first, then fills the remaining slots with a seeded shuffle. Train rows only. Refuses a non-empty `--out`.

```bash
$PY -m profiler subsample \
  --pool outputs/selections/idd_eligible/selected_candidate_manifest.csv \
  --exclude outputs/selections/idd_inspection/selected_candidate_manifest.csv \
  --n 500 --seed 18 \
  --min-per-class traffic_light=125 --min-per-class bicycle=125 \
  --out outputs/selections/idd_b002_quota
```

Outputs: `selected_candidate_manifest.csv` (same columns as the pool) and `subsample_note.json` (pool path/hash, excluded manifests/hashes, seed, quota order, per-step counts, class counts in pool vs selection, manifest hash). Same inputs + seed → byte-identical manifest. Quotas count annotation-level presence (`matched_classes`), not visible pixels, and they deliberately skew the class distribution away from the source. Errors (exit 2): unknown class, infeasible quota, quotas that cannot fit in `--n`, `--n` larger than the pool, non-train rows, duplicate `item_id`, non-empty `--out`.

### `report`: read-only class ratios and pixels per class

```bash
# pixel-level, from a harmonized batch (reads validation_report.csv + batch_summary.json only)
$PY -m profiler report --batch-dir outputs/batches/IDD_B001
# annotation-level comparison of selections (LABEL=PATH, repeatable)
$PY -m profiler report \
  --selection pool=outputs/selections/idd_eligible/selected_candidate_manifest.csv \
  --selection b002_classblind=outputs/selections/idd_b002/selected_candidate_manifest.csv \
  --selection b002_quota=outputs/selections/idd_b002_quota/selected_candidate_manifest.csv \
  --out outputs/reports/selections_idd_b002_compare
```

Default output: `outputs/reports/<batch_id>/` (never inside the batch dir). Batch mode writes `class_pixel_stats.csv` (19 classes: presence rate, pixel share of labeled output, share of image area excluding letterbox padding, mean/median pixels per present sample, native pixels), `target_class_stats.csv` (intended vs present, object survival), `target_cooccurrence.csv`, `report_summary.json`, `REPORT.md` and 4 PNG charts. Selection mode writes `selection_class_table.csv`, `selection_cooccurrence.csv`, `report_summary.json`, `REPORT.md`, one chart.

- Only `valid` and `warning` rows are counted; `invalid` rows are excluded and counted in `status_counts`.
- Consistency checks (exit 1 on any mismatch): derived output ignore pixels vs `final_ignore_pixel_ratio`, padding vs `padding_ratio` (±1 px), non-negative in-image ignore, status counts vs `batch_summary.json`. Native-mask ratio checks are reported separately as informational.
- `train_id` comes from column order and is verified against the BDD100K 19-class order; otherwise the report stops.
- Charts need `matplotlib` (optional, see `requirements.txt`); without it they are skipped with a warning. `--no-charts` skips them.
- A non-empty `--out` is refused unless `--overwrite`; overwrite replaces only known report file names.

## Known limitations

- Raster mode supports `indexed_png`; polygon mode supports annotation-level discovery only.
- IDD polygon presence means ≥1 eligible structurally valid polygon, not visible pixels.
- IDD geometric area is pre-overlap shoelace area, not visible pixel area.
- Ground-truth annotation errors are counted as-is (BDD contains gross mislabels; see [RESULTS.md](RESULTS.md)).
- Discovery candidates are not QC-approved training samples.
- IDD `verified` semantics are unconfirmed. All current IDD train target polygons have `verified=0`, so `eligible` selection yields only unverified candidates.
- Previews are sanity checks of annotation interpretation, not QC.
- Reports are descriptive statistics, not QC. Selection reports are annotation-level (polygon presence), not pixels.

## Scope boundaries

This toolkit does **not** perform model training/inference, annotation correction, final QC approval, final selection thresholds, mask remapping, candidate export, or dataset release.
