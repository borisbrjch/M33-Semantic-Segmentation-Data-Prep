# Decision Log

> Historical decision record copied from the working repository (sanitized: local paths and account names removed).
> Some entries reference internal working files that are not part of this repository, e.g. `docs/licenses/IDD_LICENSE_NOTES.md`
> and license screenshots; their technical content is summarized in [DATASET_LICENSES.md](DATASET_LICENSES.md).
> Decisions D-001..D-026 are design decisions; D-027, D-028, D-031 and D-032 are owner approvals.

## 2026-12-09 — MINING-001

### D-001 — Treat BDD100K segmentation as a reference source

`archive.zip` contains the BDD100K semantic segmentation release and is the downstream base dataset. Its train masks are directly filterable by verified pixel values. The project-defined BDD train IDs remain reference IDs, not assumptions for other datasets.

### D-002 — Exclude M33 B01 from external source discovery

`M33_B01_for_QC.zip` is an internal derived copy-paste QC batch built from BDD100K. It is recorded in inventory but must not be counted as an independent external dataset or source of new taxonomy evidence.

### D-003 — Do not fully extract IDD on current disk

IDD has approximately 23.10 GB uncompressed while only approximately 15 GiB was available. Full extraction would exceed available capacity. Future processing should use selective safe extraction of approved annotation members or a larger workspace.

### D-004 — IDD mappings are name-verified, numeric-ID unresolved

IDD polygon JSONs contain `objects[].label` strings for all four target classes but no numeric taxonomy table. The mappings are recorded by exact source label name. No numeric source ID is invented.

### D-005 — Exclude deleted IDD polygons in future processing

All 141 objects with `deleted=1` also have `draw=false`. Future rasterization configuration excludes these objects. The policy still requires an explicit overlap/rasterization rule before profiling.

### D-006 — Keep evaluation splits gated

BDD val/test and IDD val/test are not candidates for training-oriented mining without explicit approval. IDD test has no annotations and cannot support ground-truth class filtering.

### D-007 — License remains a blocker

No license document was found inside either external archive. BDD license wording in the internal derived manifest is not treated as independently verified. IDD licensing is entirely unresolved from local evidence.

Status 2026-12-10 (IDD part): **OPEN** — official IDD terms are login-gated; see D-029.

Status 2026-12-10 (update, IDD part): **RESOLVED — license verified** (IDD Research Use License captured from login-gated page screenshots). Usage is conditional; constraints and open questions in D-030. BDD part unchanged.

Status 2026-12-10 (final, IDD part): **CLOSED** — license use approved by project owner for non-commercial educational use; see D-031.

## 2026-12-09 — MINING-002

### D-008 — IDD profiling blocked pending rasterization policy

D-005 and the IDD config require an explicit polygon rasterization and overlap-precedence rule before profiling. No rule is approved, so the profiler rejects `cityscapes_polygon_json` and IDD was not profiled or extracted. Needs human decision: draw order (file order vs. class priority), boundary inclusion, handling of `verified=0`, and selective `gtFine` extraction.

### D-009 — Config paths are relative to the config file

Paths in source YAMLs resolve from the YAML's directory for location-independent CLI use. BDD `archive`/`extracted_root` were corrected from `../../` to `../../../` accordingly (previous values pointed to a nonexistent location under this rule). IDD config was not changed.

### D-010 — Presence and ratio definitions

Presence = ≥1 pixel with the mapped value; no threshold. Ratio denominator = width×height including ignore pixels; `valid_pixels` is recorded separately so other denominators can be derived later.

### D-011 — Ground-truth anomalies recorded, not filtered

BDD train contains gross mislabels (large non-target regions labeled as traffic light or bicycle). Per scope, they remain in the profile as counted. Handling (exclusion list, ratio caps, manual review) is a human decision for the selection step.

### D-012 — Invalid pairs excluded, warnings kept

Unreadable, mode/shape/size-mismatched pairs are excluded from statistics and logged as `fatal`; masks with unexpected values are profiled and flagged `warning`. None occurred in BDD train.

## 2026-12-09 — MINING-002 IDD Annotation Discovery

### D-013 — Annotation-level discovery does not require rasterization

D-008 remains a blocker for IDD pixel-level profiling and mask generation. It does not block annotation-level targeted class discovery because exact source label names and structurally valid polygons can be counted without deciding rasterization, overlap precedence, or visible pixels.

### D-014 — IDD archive is streamed directly

The available IDD source is `idd-segmentation.tar.gz`, not a ZIP. The implementation uses a read-only streaming `tarfile` adapter (and supports ZIP when supplied) because no IDD ZIP exists locally. No source member is extracted during the full annotation profile.

### D-015 — Polygon presence definition

IDD annotation presence means at least one exact target-label object that is not `deleted=1`, not `draw=false`, and has a structurally valid polygon. `verified=0` remains eligible and is counted separately. This is not a visible-pixel guarantee.

### D-016 — Geometric area is non-pixel metadata

The profile may report shoelace geometric area in source coordinate units before overlap resolution. It is explicitly not visible pixel area and is not used as a selection threshold.

### D-017 — Evaluation splits remain excluded

Only IDD train was profiled. Val/test remain gated under D-006. Deleted/draw-false counts seen in the earlier archive-wide taxonomy inventory were not treated as train counts.

### D-018 — Discovery candidates are not approved data

`outputs/candidates/idd/*.csv` contains provenance-preserving, unreviewed discovery rows only. `qc_approved=false` is recorded. These files are not final selection, training export, M33 release, or QC approval.

### D-019 — License remains unresolved

The annotation-level scan does not change D-007. No license document was found in the local IDD archive; use, export, and release remain subject to license verification.

Status 2026-12-10: **OPEN** — see D-029.

Status 2026-12-10 (update): **RESOLVED — license verified**; use, export and release are now governed by the EULA constraints in D-030 (no distribution of IDD data or modified versions).

Status 2026-12-10 (final): **CLOSED** — see D-031.

## 2026-12-09 — MINING-003/004

### D-020 — Selection is profile-driven

Candidate selection reads existing profile CSVs and never rescans the full annotation archive. This keeps selection reproducible and separates profiling evidence from human-controlled selection criteria.

### D-021 — IDD selection uses verified polygon presence

For IDD, selector presence is `*_present_verified_only`, not eligible-polygon presence. Because all IDD train target polygons currently have `verified=0`, the verified-only candidate set is empty. The selector does not silently relax this requirement.

### D-022 — Selection is train-only

The selection CLI rejects any split other than `train`. Evaluation splits remain gated by D-006 and were not selected.

### D-023 — Extraction is approval-gated

`extract` defaults to a capacity/safety dry-run. It writes only the dry-run report unless `--execute` is explicitly supplied. The current task stopped after dry-run; no selected image or annotation files were written.

### D-024 — Archive immutability and collision policy

Original archives are read-only. Extraction writes each unique selected member once, rejects unsafe paths and ambiguous suffix matches, refuses insufficient capacity, skips matching-size files on resume, and does not overwrite mismatched existing files.

### D-025 — Candidate files are not training releases

Selection manifests and dry-run reports preserve provenance but remain unreviewed and `qc_approved=false`. They are not final candidate export, QC approval, M33 training data, or dataset release. License and IDD rasterization blockers remain unresolved.

### D-026 — Polygon selection requires an explicit presence basis (refines D-021)

Polygon (IDD) selection must pass `--presence-basis eligible|verified_only`; there is no default. `verified_only` keeps the D-021 behavior (`<class>_present_verified_only`, manifest `presence_basis=verified_polygon`). `eligible` uses `<class>_present` (`eligible_polygon`) and includes `verified=0` and unknown polygons. Raster sources reject the flag, and BDD output is unchanged.

Polygon manifests record `verification_status` and per-class verified/unverified/unknown counts so the basis stays auditable per row. Selection refuses profiles whose presence columns disagree with their count columns.

Rationale: current IDD train has zero `verified=1` target polygons, and official documentation does not confirm what `verified` means. The basis must be an explicit, recorded choice. Choosing `eligible` is not QC approval: candidates remain `unreviewed` and `qc_approved=false`. Whether unverified IDD candidates may be extracted or used still needs a human decision.

### D-027 — IDD eligible-polygon discovery approved; `--total-limit` stays class-blind

Human approval (2026-12-09): IDD train candidate discovery with `--presence-basis eligible` and extraction dry-runs, including sequential tar.gz scans. The approval covers candidates with `verified=0` or unknown polygons. It is **not** annotation-quality approval, training approval, or license clearance. Actual extraction still needs separate approval.

Finding: the earlier 8-sample selection (seed 42, `--per-class-limit 3 --total-limit 8`) had no traffic_light even though 475 train images contain it. With per-class limit 3 the union held 12 samples, 3 of them traffic_light. The class-blind seeded `--total-limit` then kept 8 of 12 and dropped all 3; for a uniform cap that happens with probability 9/495 ≈ 1.8%. Cause: total-limit behavior, not scarcity or a bug. The algorithm is unchanged. Coverage batches use `--per-class-limit` without `--total-limit`.

Inspection batch: `--per-class-limit 10`, seed 17, no total limit. 40 unique samples; every class has ≥10 samples; no shortfall.

### D-028 — IDD_B001 pilot extraction and harmonization approved (MINING-005)

Human approval (2026-12-09): actual extraction and harmonization of the 40-sample `IDD_B001` batch (`outputs/selections/idd_inspection/`, seed 17, `--per-class-limit 10`, eligible basis), plus unit tests, the `harmonize` / `validate-batch` CLI, validation, previews and documentation. Not approved: any other batch (each needs its own approval), QC approval, training use, license clearance, M33 release, and a general IDD rasterization policy (D-008 stays open beyond this pilot).

Implementation choices for the pilot:

- Mapping `idd_to_bdd100k19@v2` (`bdd_train_id == official csTrainId` unless overridden); unmapped/ambiguous labels → ignore 255.
- Rasterization: file order, later polygons overwrite; `deleted` skipped; <3 points skipped; `draw=false` honored; `license plate` skipped so car pixels stay (strict-official crosscheck mode accounts for this).
- Resize: letterbox fit inside 1280x720; image BILINEAR, mask NEAREST; pad image 0, pad mask 255; harmonization must never create new trainIds.
- Output: `outputs/batches/<batch_id>/` with `batch_config.yaml` (input SHA-256s), `manifest.csv` (invalid excluded), `validation_report.csv` (all rows), `batch_summary.json`, previews. Every batch is `unreviewed`, `qc_approved=false`, `training_ready=false`.
- Batch ids are never reused with a different manifest or mapping.

Known defect left in place: mapping v2 `override_reason` for the non-drivable fallback cites D-027 by mistake. Not edited, to keep the mapping hash recorded in `IDD_B001/batch_config.yaml` stable; fix in a v3 mapping.

## 2026-12-10 — LICENSE-001 (IDD license verification)

### D-029 — IDD Segmentation license is login-gated; D-007 and D-019 stay open

Evidence (unauthenticated HTTPS GET, 2026-12-10T09:40:12Z; snapshots and SHA-256s in `docs/licenses/evidence/2026-12-10/`):

- `https://indiadrivingdata.org/`: public portal, no license text. Its "License" button navigates (via `script.js`) to `https://idd.insaan.iiit.ac.in/dataset/license/1/`; downloads require login.
- `https://idd.insaan.iiit.ac.in/dataset/license/1/` and `/dataset/download/` redirect to `/accounts/login/`, which states "License will be displayed before downloading a dataset."
- `https://idd.insaan.iiit.ac.in/` and `/dataset/details/`: no license text. Details page split counts (10,003 images, 182 sequences; 6,993/981/2,029) match the local archive, so the variant is IDD Segmentation.

Decision: no official license text was retrieved, so license name/version, permitted uses (profiling, derivatives, training) and redistribution terms remain **unverified**. `docs/licenses/IDD_LICENSE.txt` was not created. D-007 (IDD part) and D-019 remain **OPEN**. Allowed use stays limited to D-027/D-028 local pilots; no redistribution or release of IDD-derived data. The only official attribution evidence is the citation the portal lists for IDD Segmentation (Varma et al., WACV 2019, doi:10.1109/WACV.2019.00190); whether the license mandates it is unverified.

The agent did not log in, create an account or accept terms. `configs/sources/idd_segmentation.yaml` was not edited because its SHA-256 is recorded in `IDD_B001/batch_config.yaml`; its `license.status: unresolved` remains correct.

Human action required: an authorized person logs in, saves the verbatim IDD Segmentation license (text + screenshot, URL, license ID, date) to `docs/licenses/IDD_LICENSE.txt`, and a human owner decides on closing D-007/D-019. Details: `docs/licenses/IDD_LICENSE_NOTES.md`.

Status 2026-12-10 (update): superseded by D-030 — license text obtained via human-provided screenshots.

### D-030 — IDD Segmentation license verified from screenshots; usage constrained by EULA

Resolved on explicit human instruction (2026-12-10: screenshots provided, "resolve license IDD").

Evidence: four screenshots of `https://idd.insaan.iiit.ac.in/dataset/license/1/` and `/dataset/download/` taken 2026-12-10 16:47:42–16:48:05 (device local time) while logged in as portal user [redacted]; SHA-256s in `docs/licenses/evidence/SCREENSHOTS_SHA256SUMS.txt`. Transcript: `docs/licenses/IDD_LICENSE.txt` (not yet proof-read). Page title "IDD Segmentation (IDD 20k Part I) ▸ Dataset Download" ties license ID 1 to this dataset; the download page lists "IDD Segmentation (IDD 20k Part I) (18.5 GB)".

License: "Indian Driving Dataset Research Use License", shown as "End-User License Agreement (Temporary)"; no version number.

Constraints adopted for this project:

- Non-commercial use only (preamble; clauses 3, 4). Commercial use of the dataset or any derivative work is prohibited.
- License applies only if the dataset was obtained directly from IDD (preamble).
- No distribution of the dataset or modified versions (clause 2). IDD_B001 images, harmonized masks, crops, previews and contact sheets are treated as modified versions: local use only, never part of a distributed M33 dataset or release.
- Abstract derivatives (trained models, annotations not containing IDD data) may be distributed only if the dataset cannot be recovered from them, and only non-commercially (clauses 2, 3).
- Attribution to IDD is required in any work using it (clause 1); preferred citation Varma et al., WACV 2019.
- Papers may reproduce only a minimal portion, with no faces or license plates (clause 5). No face/vehicle identification (clause 6). All other rights reserved (clause 7).

Verification is not QC approval and does not approve new batches, training, merging or release. Scope stays at D-027/D-028 until the open questions are answered.

Open questions (human): (Q1) Is M33 non-commercial? If not, IDD cannot be used at all, including the pilot. (Q2) Provenance of the local `idd-segmentation.tar.gz`: who downloaded it, under which account, when — the screenshots show a token generated about 4 minutes before 16:47:42 on 2026-12-10, after the archive was already in use (2026-12-09), so they prove acceptance today, not at download time. (Q3) Does acceptance by [redacted account] cover other people using the local copy (e.g. other team members), or must each user accept with their own account? Sharing the archive between people may itself be distribution. (Q4) The EULA is marked "Temporary"; re-check terms before any training or release decision. (Q5) Proof-read the transcript against the screenshots.

`configs/sources/idd_segmentation.yaml` (`license.status: unresolved`) is left unedited because its SHA-256 is pinned in `IDD_B001/batch_config.yaml`; that field is now stale and D-030 is authoritative. Changing it needs a separately approved config revision.

Status 2026-12-10 (update): Q1 answered by project owner; license use approved — see D-031.

### D-031 — IDD license use approved for non-commercial educational use

Human approval (project owner, 2026-12-10): this is a learning/educational project, not commercial; any commercial use would require purchasing a separate license. Owner instruction: "Approve".

- D-030 Q1 answered: non-commercial educational use, inside the EULA scope.
- License clearance **approved** for IDD Segmentation (IDD 20k Part I) under the Indian Driving Dataset Research Use License, for non-commercial educational use: profiling, preprocessing, taxonomy mapping, resizing, mask conversion and, where the project scope allows it, non-commercial training/fine-tuning.
- Commercial use is out of scope and requires a separate commercial license from IDD (owner acknowledged).
- Q2/Q3 (archive provenance, licensee scope): accepted by the owner as non-blocking for educational use. Recommendation, not a gate: each person working with the data accepts the EULA with their own IDD account. Q4 (temporary EULA) and Q5 (proof-read transcript) are non-blocking follow-ups.
- EULA terms remain binding because they are the license itself: no distribution of IDD data or modified versions (IDD_B001 images, harmonized masks and previews stay local), cite IDD (Varma et al., WACV 2019), no faces/license plates in published images, no face/vehicle identification.
- D-007 (IDD part) and D-019: **CLOSED**. License is no longer a blocker for IDD work.
- Unchanged: per-batch execution approvals (e.g. IDD_B002), the general D-008 rasterization policy, the D-006 val/test gate and QC approval remain separate workflow decisions, not license gates.
- Not edited: `configs/sources/idd_segmentation.yaml` and `outputs/batches/IDD_B001/batch_summary.json` still say license unresolved; both are hash-pinned/immutable pilot provenance. D-031 is authoritative; refresh the config in its next approved revision.

### D-032 — IDD_B002 uses rare-class minimum quotas; execution approved as one chain

Human approval (project owner, 2026-12-10, option 1 of the B002 plan): use the recommended quota, plus a report for class-ratio / pixel-per-class visualization.

- Selection: `profiler subsample` over `outputs/selections/idd_eligible/selected_candidate_manifest.csv` (6,334 eligible train rows), excluding the IDD_B001 manifest (`idd_inspection`, 40 rows) → 6,294 available; `--n 500 --seed 18 --min-per-class traffic_light=125 --min-per-class bicycle=125`. Rarest class first; remaining slots by seeded shuffle.
- Output: `outputs/selections/idd_b002_quota/` (manifest SHA-256 `db90c5325e052437523812422e30b95068f2554fd5ab1373c8cbdcb19159c375`, provenance in `subsample_note.json`). Annotation-level images: traffic_light 146, rider 470, motorcycle 483, bicycle 144 (class-blind B002 had 27 / 471 / 492 / 42).
- Accepted trade-off: B002 class distribution intentionally differs from IDD; it is not a representative sample of IDD.
- The class-blind `outputs/selections/idd_b002/` (created 16:33, hash `dbcf7797…af5fc2`) is kept unchanged and **not** used for IDD_B002.
- Approved chain: quota selection → harmonize dry-run → `harmonize --execute` for `IDD_B002` → `validate-batch` → `report`. Dry-run passed (500 samples, 1,000 members, 0 missing/unsafe, 4.19 GB required / 48.9 GB free).
- Quotas 125/125 are mining choices, not release criteria. IDD_B002 outputs stay `unreviewed`, `qc_approved=false`, `training_ready=false`; no QC or release approval is implied.
