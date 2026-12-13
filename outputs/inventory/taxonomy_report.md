# MINING-001 Taxonomy Report

**Task:** External Dataset Inventory and Taxonomy Discovery  
**Workspace:** `data_profiler/`  
**Date:** 2026-12-09  
**Target classes:** `traffic light`, `rider`, `motorcycle`, `bicycle`  
**BDD100K downstream reference IDs:** 6, 12, 17, 18 respectively.

## Scope and evidence

Inspected without modifying source archives:

- `../archive.zip` and extracted `../archive/`
- `idd-segmentation.tar.gz`
- `../M33_B01_for_QC.zip`

The BDD and IDD archives were inspected by member listing and representative metadata/annotation reads. The IDD tar was streamed in full for member and JSON taxonomy inventory; it was not extracted because only approximately 15 GiB was free and the uncompressed payload is approximately 23.10 GB.

`M33_B01_for_QC.zip` is an internal, derived BDD100K batch, not an external source. It is recorded for traceability and excluded from source discovery.

## Source findings

### BDD100K Semantic Segmentation

**Identity evidence:** archive members include `bdd100k_seg/bdd100k/seg/`, 7,000 train labels, 1,000 val labels, 2,000 test images, and BDD label JSON files. The extracted tree matches this structure.

- Splits: `train`, `val`; `test` has images only.
- Images: `bdd100k_seg/bdd100k/seg/images/{train,val,test}/*.jpg`.
- Masks: `labels/{train,val}/*_train_id.png` and `color_labels/{train,val}/*_train_color.png`.
- Pairing: identical stem, with `_train_id`/`_train_color` suffix for masks. Train and val pairing was verified: 7,000/7,000 and 1,000/1,000.
- Encoding: grayscale 8-bit PNG, mode `L`, 1280×720. Sampled values include class IDs 0–18 where present and ignore value 255. Color labels are RGB/RGBA; sampled IDs map to the expected Cityscapes-style colors.
- Taxonomy evidence: project specification states downstream BDD IDs; `M33_B01_for_QC.zip` contains `B01_stats/class_stats.csv` with the same 0–18 class table; sampled masks confirm the numeric values. No official taxonomy file was found inside the archive.
- License: no license document is included in the archive. The derived M33 manifest records a BDD100K license URL and non-commercial research wording, but this was not independently verified during this task.
- Deterministic filtering: **suitable** for direct pixel-value filtering on `train` masks. Val/test use requires explicit approval and must not be mixed into training.

### IDD Segmentation

**Identity evidence:** archive root is `IDD_Segmentation/`; members contain `leftImg8bit` and `gtFine`; polygon JSON objects contain IDD labels and image dimensions. No dataset version/license file is present.

- Splits: `train` 6,993 image/JSON pairs; `val` 981 pairs; `test` 2,029 images with no ground-truth JSON.
- Sequences: 120 train, 22 val, 40 test.
- Images: `leftImg8bit/{split}/{sequence}/{stem}_leftImg8bit.png`.
- Annotations: `gtFine/{train,val}/{sequence}/{stem}_gtFine_polygons.json`.
- Pairing: exact stem pairing verified for all train and val items; no test annotations.
- Format: Cityscapes-style polygon JSON with `imgWidth`, `imgHeight`, and `objects[].polygon`. Polygon JSON has no raster mask or numeric class-ID table.
- Dimensions: observed 1920×1080, 1280×964, 1280×720, 1280×600, and 1296×1032.
- Flags: all target polygons use `verified=0`; 141 polygons in the complete annotation set have `deleted=1` and `draw=false`. Target deleted counts are bicycle 2, motorcycle 5, rider 5, traffic light 0. Future rasterization must exclude deleted polygons.
- Deterministic filtering: **suitable after a defined polygon rasterization step**, not directly mask-filterable. Overlap ordering, polygon boundary rasterization, and handling of fallback/background labels must be specified before extraction.
- License: unresolved; no license file was found in the archive. Update 2026-12-10 (D-029): official terms are login-gated at `https://idd.insaan.iiit.ac.in/dataset/license/1/`; still unresolved. See `docs/DATASET_LICENSES.md`. Update 2026-12-10 (D-030): **verified** — Indian Driving Dataset Research Use License (EULA, marked Temporary); non-commercial only, no distribution of the dataset or modified versions, attribution required. Owner confirmed a non-commercial educational project; license use approved (D-031).

## Verified target mappings

| Source | Source class name | Source ID/encoding | Target class | BDD reference train ID | Status | Evidence | Ambiguity/limitation |
|---|---|---|---|---:|---|---|---|
| BDD100K Segmentation | traffic light | pixel value 6 in `*_train_id.png` | traffic light | 6 | verified | project specification, B01 class stats, sampled L-mode masks | official taxonomy file/license not bundled |
| BDD100K Segmentation | rider | pixel value 12 | rider | 12 | verified | same evidence; sampled mask domain | official taxonomy file/license not bundled |
| BDD100K Segmentation | motorcycle | pixel value 17 | motorcycle | 17 | verified | same evidence; sampled mask domain | official taxonomy file/license not bundled |
| BDD100K Segmentation | bicycle | pixel value 18 | bicycle | 18 | verified | same evidence; sampled mask domain | official taxonomy file/license not bundled |
| IDD Segmentation | traffic light | polygon `label` string; numeric ID not supplied | traffic light | 6 | verified by name; numeric ID unresolved | streamed `gtFine_polygons.json` vocabulary; 1,238 polygons | no numeric source-ID table in archive |
| IDD Segmentation | rider | polygon `label` string; numeric ID not supplied | rider | 12 | verified by name; numeric ID unresolved | streamed JSON vocabulary; 32,080 polygons | semantic boundary/occlusion follows IDD polygons; no numeric ID |
| IDD Segmentation | motorcycle | polygon `label` string; numeric ID not supplied | motorcycle | 17 | verified by name; numeric ID unresolved | streamed JSON vocabulary; 35,871 polygons | no numeric source-ID table in archive |
| IDD Segmentation | bicycle | polygon `label` string; numeric ID not supplied | bicycle | 18 | verified by name; numeric ID unresolved | streamed JSON vocabulary; 831 polygons | no numeric source-ID table in archive |
| M33 B01 internal | traffic light | pixel value 6 | traffic light | 6 | verified but excluded | B01 README/class stats and mask contract | derived/internal, not an external source |
| M33 B01 internal | rider | pixel value 12 | rider | 12 | verified but excluded | same | derived/internal, not an external source |
| M33 B01 internal | motorcycle | pixel value 17 | motorcycle | 17 | verified but excluded | same | derived/internal, not an external source |
| M33 B01 internal | bicycle | pixel value 18 | bicycle | 18 | verified but excluded | same | derived/internal, not an external source |

## Other observations

The BDD detection JSONs contain box annotations for `traffic light`, `rider`, and `motor`, and `bike`, but they are not semantic segmentation masks. Their labels must not be used as pixel masks. The BDD archive's segmentation image names overlap its 100k image tree only partially (4,260/10,000 in the extracted workspace), so pairing must use the segmentation directory's own stems.

## Completion assessment

- Available external segmentation sources: **BDD100K Segmentation** and **IDD Segmentation**.
- Sources containing all four target classes: **both**.
- Direct deterministic class filtering: **BDD yes; IDD no until polygon rasterization policy is implemented**.
- Verified mappings: BDD numeric mask IDs; IDD label names only.
- Main blockers: IDD license and numeric taxonomy metadata; limited disk space; approval required for any val/test use.
- Not performed: full extraction, full pixel profiling, candidate selection, mask remapping, candidate export, and final QC.

## Recommended next steps

1. Obtain/verify the official IDD license and label taxonomy source before processing.
2. Obtain/verify BDD100K license terms for derived data.
3. Extract only IDD `gtFine` JSON files into an isolated source directory if approved; do not extract the full archive on the current disk.
4. Define and test deterministic polygon rasterization, overlap precedence, and output provenance before profiling IDD.
5. Profile only approved training splits first; keep val/test isolated.
