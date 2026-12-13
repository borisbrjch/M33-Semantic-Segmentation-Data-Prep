# Reproducing the IDD_B001 pilot (MINING-005)

This guide rebuilds the approved 40-sample IDD pilot batch and plans the next batch. Run every command from the repository root.

> In this repository `outputs/batches/<batch_id>/` contains **metadata only** (`manifest.csv`, `validation_report.csv`, `batch_summary.json`, `batch_config.yaml`, `class_mapping.yaml`). The pixel folders (`source/`, `native/`, `dataset/`, `previews/`) are not distributed (IDD EULA) and must be rebuilt from your own copy of the IDD archive; see [data/README.md](../data/README.md).

## 1. Approval gates

| Action | Status |
|---|---|
| `select`, `harmonize --dry-run`, `validate-batch` | allowed (read-only or writes only to a new selection dir) |
| `harmonize --execute` for **IDD_B001** (40 samples, seed 17) | approved (D-028) |
| `harmonize --execute` for **IDD_B002** (500 samples, seed 18, rare-class quota) | approved (D-032) |
| `harmonize --execute` for any other batch | **needs a new human approval** |
| QC approval, training use, M33 release, formal D-008 policy | **not approved** |
| IDD license clearance (non-commercial educational use) | **approved** (D-031) |

Every batch is written with `review_status=unreviewed`, `qc_approved=false`, `training_ready=false`.

## 2. Environment

```bash
git clone https://github.com/borisbrjch/M33-Semantic-Segmentation-Data-Prep.git
cd M33-Semantic-Segmentation-Data-Prep
PY=.venv/bin/python                      # any Python 3.10+ with numpy, Pillow, PyYAML
$PY -c 'import sys, numpy, PIL, yaml; print(sys.version.split()[0], numpy.__version__, PIL.__version__, yaml.__version__)'
$PY -m unittest discover -s tests        # expected: Ran 56 tests ... OK
```

## 3. Inputs

| Input | Path | SHA-256 |
|---|---|---|
| IDD archive (read-only) | `idd-segmentation.tar.gz` | `49c0085eadd86d53d5b7ae0bfa98e3584d49a725aa58a2895e7c594a07b40802` |
| Source config | `configs/sources/idd_segmentation.yaml` | `7e31f033484a84147f0222881262e32e51fe38a231b9f19d41d24686e0dcafd6` |
| Mapping v2 | `configs/mappings/idd_to_bdd100k19_v2.yaml` | `4ef4dab1e5f68dd2c564f2644a0f259f7049de47b78fb0f082e777b3ebc568a7` |
| IDD annotation profile | `outputs/profiles/idd/` | — |
| Eligible pool (6,334 rows) | `outputs/selections/idd_eligible/selected_candidate_manifest.csv` | `dd874d6c3d9df4ca99284c2b7fc8c52473113714d0d091248883452ada719c70` |
| Pilot selection (40 rows) | `outputs/selections/idd_inspection/selected_candidate_manifest.csv` | `31f7f23c34481ace82a6de016ccb7693c0c103942b3e48b35299a6ca7693ac56` |

Hashes were computed by the tool and are recorded in `outputs/batches/IDD_B001/batch_config.yaml` (pool hash: `subsample_note.json` of the batch-2 dry-run). Check with `shasum -a 256 <path>`. Hashing the 19.9 GB archive takes several minutes.

## 4. Pilot commands (IDD_B001)

### 4.1 Selection (already exists; verify it is reproducible)

```bash
$PY -m profiler select \
  --config configs/sources/idd_segmentation.yaml \
  --profile-dir outputs/profiles/idd \
  --out /tmp/idd_insp_check \
  --classes traffic_light rider motorcycle bicycle \
  --seed 17 --per-class-limit 10 --presence-basis eligible
cmp /tmp/idd_insp_check/selected_candidate_manifest.csv \
    outputs/selections/idd_inspection/selected_candidate_manifest.csv && echo SELECTION_BYTE_IDENTICAL
```

Do not add `--total-limit`: it is class-blind and can drop a whole class (D-027).

### 4.2 Dry-run (writes nothing)

```bash
$PY -m profiler harmonize \
  --config configs/sources/idd_segmentation.yaml \
  --manifest outputs/selections/idd_inspection/selected_candidate_manifest.csv \
  --mapping configs/mappings/idd_to_bdd100k19_v2.yaml \
  --batch-id IDD_B001 --dry-run
```

Expected: 40 planned samples, 80 archive members, 93,870,305 selected bytes (89.5 MiB), `sufficient: true`, no missing/unsafe members.

### 4.3 Execute (approved for IDD_B001 only)

The canonical batch already exists in `outputs/batches/IDD_B001`. To reproduce, write to a separate root:

```bash
$PY -m profiler harmonize \
  --config configs/sources/idd_segmentation.yaml \
  --manifest outputs/selections/idd_inspection/selected_candidate_manifest.csv \
  --mapping configs/mappings/idd_to_bdd100k19_v2.yaml \
  --batch-id IDD_B001 --out /tmp/idd_b001_repro --execute
```

Expected last line: `[done] batch=IDD_B001 valid=40 warning=0 invalid=0 harmonized=40 (unreviewed, not QC-approved)`. Runtime ≈ 1.5 min (sequential tar.gz scan).

### 4.4 Compare generated outputs

```bash
for f in manifest.csv validation_report.csv; do
  cmp /tmp/idd_b001_repro/IDD_B001/$f outputs/batches/IDD_B001/$f && echo "$f BYTE_IDENTICAL"
done
(cd /tmp/idd_b001_repro/IDD_B001 && shasum -a 256 dataset/*/*.png native/masks/*.png | shasum -a 256)
```

Expected pixel fingerprint: `aef31cd9b7a0b0b47e6ca52ceb5913ad64c40389593a226f3e791a832b1b0c01`.

## 5. Batch output

```text
outputs/batches/<batch_id>/
├── batch_config.yaml      # inputs + SHA-256, mapping version, review flags
├── batch_summary.json     # counts, distributions, target coverage, object survival, disk usage
├── class_mapping.yaml     # copy of the mapping used
├── manifest.csv           # one row per valid/warning sample (invalid rows excluded)
├── validation_report.csv  # one row per sample, including invalid
├── source/                # extracted original image + polygon JSON
├── native/masks/          # native-resolution BDD trainId masks
├── dataset/images/        # letterboxed RGB, 1280x720
├── dataset/masks/         # letterboxed trainId mask, 1280x720, mode L
└── previews/{samples,contact_sheets}/
```

IDD_B001 uses ~150 MB on disk (source 90 MB, dataset 39 MB, previews 14 MB).

### Data contract (`dataset/masks`)

| Property | Value |
|---|---|
| Size / mode | 1280x720, `L` (uint8) |
| Values | BDD100K trainIds 0–18, ignore 255 |
| Ignore sources | unmapped/ambiguous IDD labels, unlabeled pixels, letterbox padding |
| Resample | image BILINEAR, mask NEAREST; never creates new trainIds |
| Rasterization | file order, later polygons overwrite; `deleted` skipped; <3 points skipped; `draw=false` honored; `license plate` skipped (car pixels kept) |

### Validation statuses

- `valid`: all checks pass; row is in `manifest.csv`.
- `warning`: usable, row stays in `manifest.csv`; code recorded in the report.
- `invalid`: row is **excluded** from `manifest.csv` but kept in `validation_report.csv`; `batch_summary.json` counts it under `invalid_codes`.

IDD_B001 result: 40 valid / 0 warning / 0 invalid. Mask values seen: {0–8, 10–15, 17, 18, 255}. All target classes survived harmonization (0 samples lost).

## 6. IDD_B002 (500 samples, rare-class quota, D-032)

Approved by D-032 as one chain: quota selection → dry-run → execute → validate → report.

Selection used for IDD_B002:

```bash
$PY -m profiler subsample \
  --pool outputs/selections/idd_eligible/selected_candidate_manifest.csv \
  --exclude outputs/selections/idd_inspection/selected_candidate_manifest.csv \
  --n 500 --seed 18 \
  --min-per-class traffic_light=125 --min-per-class bicycle=125 \
  --out outputs/selections/idd_b002_quota
```

Expected: 40 excluded, 6,294 available; manifest SHA-256 `db90c5325e052437523812422e30b95068f2554fd5ab1373c8cbdcb19159c375`; images per class traffic_light 146 / rider 470 / motorcycle 483 / bicycle 144.

Historical, **not used for IDD_B002**: the class-blind draw below produced `outputs/selections/idd_b002/` (kept unchanged for comparison):

```bash
$PY - <<'EOF'
import csv, hashlib, json, random
from collections import Counter
from pathlib import Path
POOL = Path('outputs/selections/idd_eligible/selected_candidate_manifest.csv')
EXCLUDE = [Path('outputs/selections/idd_inspection/selected_candidate_manifest.csv')]
OUT_DIR = Path('outputs/selections/idd_b002')
N, SEED = 500, 18
out = OUT_DIR / 'selected_candidate_manifest.csv'
if out.exists():
    raise SystemExit(f'refusing to overwrite {out}')
rows = list(csv.DictReader(POOL.open(newline='', encoding='utf-8')))
done = set()
for p in EXCLUDE:
    done |= {r['item_id'] for r in csv.DictReader(p.open(newline='', encoding='utf-8'))}
pool = sorted((r for r in rows if r['item_id'] not in done), key=lambda r: r['item_id'])
if len(pool) < N:
    raise SystemExit(f'only {len(pool)} candidates remain; lower N')
random.Random(SEED).shuffle(pool)
pick = sorted(pool[:N], key=lambda r: r['item_id'])
OUT_DIR.mkdir(parents=True)
with out.open('w', newline='', encoding='utf-8') as f:
    w = csv.DictWriter(f, fieldnames=list(rows[0]))
    w.writeheader(); w.writerows(pick)
per_class = Counter(c for r in pick for c in r['matched_classes'].split(';') if c)
note = {'pool': str(POOL), 'pool_sha256': hashlib.sha256(POOL.read_bytes()).hexdigest(),
        'excluded_manifests': [str(p) for p in EXCLUDE], 'excluded_items': len(done),
        'n': N, 'subsample_seed': SEED, 'per_class_selected': dict(sorted(per_class.items())),
        'note': 'class-blind seeded subsample; not QC-approved'}
(OUT_DIR / 'subsample_note.json').write_text(json.dumps(note, indent=2) + '\n')
print(json.dumps(note, indent=2))
print('pool_after_exclusion', len(pool), 'overlap_with_excluded', len({r['item_id'] for r in pick} & done))
EOF
```

Verified in `/tmp`: pool after exclusion 6,294, overlap 0, per class bicycle 42 / motorcycle 492 / rider 471 / traffic_light 27.

**Class balance:** traffic_light (27) and bicycle (42) are thin because the draw is class-blind; this is why D-032 switched to the quota selection above. Compare both with `report --selection ...` ([USAGE.md](USAGE.md)).

Dry-run:

```bash
test ! -e outputs/batches/IDD_B002 || echo 'IDD_B002 exists: choose a new batch id'
$PY -m profiler harmonize \
  --config configs/sources/idd_segmentation.yaml \
  --manifest outputs/selections/idd_b002_quota/selected_candidate_manifest.csv \
  --mapping configs/mappings/idd_to_bdd100k19_v2.yaml \
  --batch-id IDD_B002 --dry-run
```

Expected (quota manifest): 1,000 members, 1,219,087,675 selected bytes (1,162.6 MiB), required 4,194,133,937 bytes, `sufficient: true`.

Then (approved by D-032): same command with `--execute`, then `validate-batch --batch-dir outputs/batches/IDD_B002`, then `report --batch-dir outputs/batches/IDD_B002`. Inspect failures in `validation_report.csv` and `invalid_codes` / `warning_codes` in `batch_summary.json`. To drop invalid samples, write a new manifest without them and use a **new batch id**; never reuse a batch id with a different manifest or mapping.

### Parameters you may change

`--batch-id`, `--out`, `N` / `SEED` / `OUT_DIR` in the script, `--no-previews` (saves time and ~10% disk), `--no-harmonize` (native masks only).

## 7. Limitations

- `subsample` quotas are minimums on annotation-level presence (`matched_classes`), not on visible pixels; check pixels with `report --batch-dir`.
- `harmonize` accepts polygon (IDD) sources and train rows only; target classes are fixed by the mapping (BDD100K 19).
- Mapping v2 `override_reason` for the non-drivable fallback cites D-027 by mistake; left unchanged so the mapping hash stays stable. Fix it in a v3 mapping.
- `verified` semantics in IDD are unconfirmed; all pilot polygons are `verified=0`.
- Previews are sanity checks, not QC.
