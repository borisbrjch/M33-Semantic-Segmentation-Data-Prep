# Profiling results and findings

Companion to [IDD_DATA_PROFILING_REPORT.md](IDD_DATA_PROFILING_REPORT.md). This page collects
the per-dataset findings recorded while building the profiles. All numbers below come from the
profile and batch outputs in `outputs/`; nothing was recomputed for this document.

## BDD100K train (raster profile, 7,000 pairs)

From `outputs/profiles/bdd100k_seg/`:

- 7,000 valid image–mask pairs, 0 missing, 0 fatal, 0 unexpected mask values.
- Images containing each target class: traffic_light 3,293; rider 361; motorcycle 266;
  bicycle 447. Any target: 3,543 (50.6%); no target: 3,457.
- Targets per image: 0 → 3,457; 1 → 2,971; 2 → 339; 3 → 214; 4 → 19.
- Co-occurrence (images): TL∩rider 248, TL∩moto 143, TL∩bike 323, rider∩moto 137,
  rider∩bike 212, moto∩bike 32.
- Pixel count where present (p50): traffic_light 1,218; rider 1,011; motorcycle 1,468.5;
  bicycle 1,466. Max: traffic_light 664,591; rider 131,922; motorcycle 102,895;
  bicycle 296,129.

**Ground-truth mislabels found.** Outlier inspection showed sky/road/building regions labeled
`traffic_light` (up to 72% of image pixels) and a large background region labeled `bicycle`
(32%). A possible mislabel marks a pedestrian's legs as `bicycle`. These are counted as-is;
the profiler does not filter or correct annotations. Images with class ratio > 0.05
(diagnostic only, not a threshold): traffic_light 18, bicycle 13, motorcycle 8, rider 4.
Tiny presences (< 50 px): traffic_light 128, bicycle 14, motorcycle 9, rider 6.

## IDD train (annotation-level profile, 6,993 pairs)

From `outputs/profiles/idd/` and `outputs/candidates/idd/`:

- 6,993 valid image–annotation pairs, 0 missing, 0 fatal; one malformed target polygon
  (`polygon_too_few_points`, traffic light) excluded and recorded in `processing_errors.csv`.
- Images with target polygons: traffic_light 475; rider 6,012; motorcycle 6,189; bicycle 639.
  Any target: 6,334; without target: 659.
- Eligible target polygons: traffic_light 1,084; rider 28,001; motorcycle 31,994; bicycle 765.
- All eligible target polygons have `verified=0`, so verified-only discovery returns 0
  candidates. Counts are preserved separately, never silently discarded.
- Pixel metrics are unavailable by design (`pixel_metrics: null`): annotation-level discovery
  does not rasterize.

## Harmonization crosscheck

`outputs/harmonize_crosscheck/report.json` compares the production rasterizer against the
official IDD label conversion on 8 samples: native pixel IDs, Cityscapes train IDs and
production output all match exactly (0 differing pixels per sample). The generating script is
not part of this repository; the file is kept because the unit tests verify it
(`tests/test_harmonize.py::test_existing_official_crosscheck_evidence_is_preserved`).
