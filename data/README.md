# data/ — raw dataset workspace (not committed)

This directory is for locally obtained copies of the source datasets. Nothing in it is part of
the repository (see `.gitignore`). The datasets themselves are never redistributed.

## Layout expected by the source configs

Paths are resolved relative to `configs/sources/`, so from the repository root:

```text
data/
├── archive.zip                                  # BDD100K semantic segmentation archive
└── archive/                                     # BDD extraction root (created by you)
    └── bdd100k_seg/bdd100k/seg/
        ├── images/{train,val,test}/
        └── labels/{train,val}/*_train_id.png
idd-segmentation.tar.gz                          # IDD archive — repository root, NOT data/
```

| File | Location | SHA-256 (expected) | Used by |
|---|---|---|---|
| `archive.zip` | `data/archive.zip` | not recorded — verify against the official BDD100K download | BDD `profile`, `select`, `extract` |
| `idd-segmentation.tar.gz` | repository root | `49c0085eadd86d53d5b7ae0bfa98e3584d49a725aa58a2895e7c594a07b40802` | IDD `profile`, `select`, `extract`, `harmonize` |

Notes:

- The IDD archive path is fixed at the repository root because
  `configs/sources/idd_segmentation.yaml` is byte-frozen: its SHA-256 is recorded in
  `outputs/batches/IDD_B00*/batch_config.yaml`, and changing it would break the recorded
  provenance.
- `archive.zip` may be left in place and read directly (the BDD profiler streams members), or
  extracted under `data/archive/` if you prefer `extracted_root`-based access.
- Obtaining IDD requires your own account at <https://idd.insaan.iiit.ac.in/>; each user accepts
  the EULA personally. See [docs/DECISION_LOG.md](../docs/DECISION_LOG.md) (D-030/D-031) for the
  license constraints: non-commercial use, no redistribution of the dataset or modified
  versions, attribution required.
- Verify the IDD archive before running long jobs:
  `shasum -a 256 idd-segmentation.tar.gz` (takes several minutes for ~19.9 GB).
