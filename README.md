# M33 Semantic Segmentation — Khai thác và Profiling dữ liệu ngoài

Công việc chuẩn bị data cho dự án M33 fine-tune semantic segmentation: profile các dataset
lái xe ngoài, tìm mẫu chứa các class ít xuất hiện, và harmonize về không gian nhãn BDD100K-19
dùng cho training.

> **Trạng thái:** profiling và hai batch pilot đã hoàn thành. Các batch vẫn ở trạng thái
> unreviewed, chưa được duyệt cho training hay release. Repository này **không** cài đặt phần
> QC dữ liệu.

## 1. Mục tiêu và phạm vi

Tập training đích là BDD100K semantic segmentation. Bốn class sau đây hiếm trong BDD100K và là
mục tiêu khai thác:

| Class | BDD100K train ID |
|---|---:|
| traffic_light | 6 |
| rider | 12 |
| motorcycle | 17 |
| bicycle | 18 |

Trong phạm vi: inspection archive, khám phá taxonomy, profiling class theo từng ảnh, selection
candidate, selective extraction, harmonize IDD → BDD100K-19 (rasterize + letterbox về
1280×720), báo cáo batch.

Ngoài phạm vi: model training/inference, sửa annotation tự động, QC và phê duyệt dữ liệu,
release dataset.

## 2. Nguồn dữ liệu

| Dataset | Định dạng annotation | Vai trò | Có trong repo? |
|---|---|---|---|
| BDD100K semantic segmentation | mask PNG indexed (train IDs) | taxonomy đích, profile tham chiếu | Không — không phân phối dữ liệu thô |
| IDD Segmentation (India Driving Dataset) | polygon JSON kiểu Cityscapes | nguồn khai thác | Không — EULA cấm phân phối |

Chỉ kèm metadata: profile (CSV/JSON), selection manifest, batch manifest, checksum và báo cáo.
Không có ảnh, mask hay preview nào được đóng gói.

IDD được dùng theo *Indian Driving Dataset Research Use License* (non-commercial, cấm phân
phối, bắt buộc trích dẫn). Các ràng buộc và câu hỏi mở được ghi trong
[docs/DECISION_LOG.md](docs/DECISION_LOG.md) (D-029 đến D-031); bản license đã ẩn danh hoá nằm
ở [docs/licenses/IDD_LICENSE.txt](docs/licenses/IDD_LICENSE.txt).

Trích dẫn: G. Varma et al., *IDD: A Dataset for Exploring Problems of Autonomous Navigation in
Unconstrained Environments*, WACV 2019.

## 3. Phương pháp

```text
archive (read-only, streamed)
  → profile      hiện diện class theo từng ảnh (raster: đếm pixel; polygon: cấp annotation)
  → select       candidate manifest theo class, seed cố định (không quét lại annotation)
  → subsample    bốc mẫu có seed với quota tối thiểu theo class
  → harmonize    trích đúng member đã chọn, rasterize polygon, map IDD → BDD100K-19,
                 letterbox về 1280×720 (pad ảnh 0, pad mask 255)
  → report       bảng class/pixel/co-occurrence tính lại từ batch metadata
```

Quy tắc thiết kế chính (chi tiết trong [docs/DECISION_LOG.md](docs/DECISION_LOG.md)):

- Chỉ dùng ground-truth annotation; model confidence không bao giờ được dùng làm tín hiệu nhãn.
- Archive nguồn không bao giờ bị sửa; extraction mặc định là dry-run.
- Mỗi dataset có cấu hình taxonomy riêng; không đoán class mapping.
- Mỗi output ghi lại member path nguồn, split, seed và SHA-256 của input.
- Chỉ xử lý split `train`; các split evaluation bị chặn.

## 4. Cấu trúc repository

```text
.
├── profiler/          Python package và CLI (python -m profiler <command>)
├── configs/           cấu hình nguồn và mapping class
├── outputs/
│   ├── inventory/     inventory archive và báo cáo taxonomy
│   ├── profiles/      profile theo từng ảnh cho BDD100K và IDD
│   ├── candidates/    discovery candidate IDD
│   ├── selections/    selection manifest và subsample manifest
│   ├── extractions/   báo cáo extraction dry-run
│   ├── batches/       chỉ metadata IDD_B001 / IDD_B002 (manifest, validation, config)
│   ├── reports/       báo cáo phân bố class
│   └── harmonize_crosscheck/  bằng chứng so sánh rasterization (8 mẫu)
├── tests/             unit test profiling và harmonization
├── docs/              hướng dẫn sử dụng, tái lập, decision log, báo cáo profiling
└── requirements.txt
```

## 5. Cài đặt

Python 3.10+ (đã kiểm chứng với 3.12).

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install "matplotlib>=3.7"   # optional: vẽ chart PNG cho báo cáo
```

Dữ liệu thô không kèm trong repo. Để chạy lại các bước đọc archive, đặt bản copy của bạn vào
đây (đường dẫn được resolve tương đối với `configs/sources/`):

| File | Vị trí | Dùng cho |
|---|---|---|
| `idd-segmentation.tar.gz` | thư mục gốc repository | `profile`, `select`, `harmonize` cho IDD |
| `archive.zip` (BDD100K) | `data/archive.zip` | `profile` cho BDD |

SHA-256 kỳ vọng của archive IDD có trong [docs/REPRODUCE.md](docs/REPRODUCE.md).

## 6. Chạy và tái lập

Mọi lệnh chạy từ thư mục gốc repository. Mọi subcommand đều có `--help`.

**Không cần dataset** — chạy test và tạo lại báo cáo từ metadata đi kèm:

```bash
python -m unittest discover -s tests

python -m profiler report --batch-dir outputs/batches/IDD_B001 --out /tmp/rep_B001
cmp /tmp/rep_B001/target_class_stats.csv outputs/reports/IDD_B001/target_class_stats.csv && echo identical

python -m profiler subsample \
  --pool outputs/selections/idd_eligible/selected_candidate_manifest.csv \
  --exclude outputs/selections/idd_inspection/selected_candidate_manifest.csv \
  --n 500 --seed 18 --min-per-class traffic_light=125 --min-per-class bicycle=125 \
  --out /tmp/quota
cmp /tmp/quota/selected_candidate_manifest.csv \
    outputs/selections/idd_b002_quota/selected_candidate_manifest.csv && echo identical
```

**Có archive IDD** — tái lập selection IDD_B001:

```bash
python -m profiler select --config configs/sources/idd_segmentation.yaml \
  --profile-dir outputs/profiles/idd --out /tmp/insp \
  --classes traffic_light rider motorcycle bicycle \
  --seed 17 --per-class-limit 10 --presence-basis eligible
cmp /tmp/insp/selected_candidate_manifest.csv \
    outputs/selections/idd_inspection/selected_candidate_manifest.csv && echo identical
```

Việc dựng lại pixel batch (`harmonize --execute`) cần archive và được hướng dẫn từng bước
trong [docs/REPRODUCE.md](docs/REPRODUCE.md). Tham chiếu đầy đủ các lệnh nằm ở
[docs/USAGE.md](docs/USAGE.md).

## 7. Kết quả chính

Bản phân tích đầy đủ: [docs/IDD_DATA_PROFILING_REPORT.md](docs/IDD_DATA_PROFILING_REPORT.md).

Pool eligible IDD `train` (cấp annotation, 6,334 ảnh chứa ít nhất một class target):

| Class | Số ảnh | Tỉ lệ ảnh |
|---|---:|---:|
| traffic_light | 475 | 7.5% |
| rider | 6,012 | 94.9% |
| motorcycle | 6,189 | 97.7% |
| bicycle | 639 | 10.1% |

Batch pilot (output mask đã harmonize):

| Batch | Số mẫu | Trạng thái | traffic_light | rider | motorcycle | bicycle |
|---|---:|---|---:|---:|---:|---:|
| IDD_B001 | 40 | 40 valid | 10 | 38 | 38 | 11 |
| IDD_B002 | 500 | 496 valid, 4 warning | 145 | 470 | 483 | 141 |

IDD_B002 dùng bốc mẫu theo quota (≥125 ảnh cho mỗi class traffic_light và bicycle, D-032) vì
cách bốc class-blind 500 mẫu chỉ cho 27 và 42. Trong cả hai batch không có object target nào
bị mất khi resize, trừ 4 object motorcycle ở IDD_B002.

Báo cáo: [IDD_B001](outputs/reports/IDD_B001/REPORT.md),
[IDD_B002](outputs/reports/IDD_B002/REPORT.md),
[so sánh selection](outputs/reports/selections_idd_b002_compare/REPORT.md).

## Trạng thái validation và giới hạn

Các field `valid` / `warning` / `invalid` trong batch output chỉ mô tả technical check của
pipeline harmonize. Chúng không phải đánh giá QC đầy đủ, không phải phê duyệt batch hay quyết
định training-readiness. Batch manifest vẫn giữ `review_status=unreviewed`, `qc_approved=false`,
`training_ready=false`; repository này không chứa QC implementation hay QC evidence nào.

Các giới hạn đã biết:

- Ý nghĩa field `verified` của polygon IDD không được tài liệu chính thức xác nhận; selection
  chỉ dùng nó làm evidence.
- `configs/sources/idd_segmentation.yaml` vẫn ghi `license.status: unresolved`; field này đã lỗi
  thời (D-030 là bản có hiệu lực) nhưng giữ nguyên vì hash của nó được pin trong batch config.
- Các câu hỏi mở về license (nguồn gốc archive, dùng chung nhiều người) còn tồn tại (D-030).
- Bằng chứng screenshot được tham chiếu trong D-029/D-030 (`docs/licenses/evidence/`) không
  được kèm theo.
- Nếu thiếu archive IDD, `select` báo lỗi gây hiểu nhầm "format is blocked" thay vì
  "archive not found" (do fallback trong `profiler/selection.py::_cfg`).
- Phân tích domain gap, domain adaptation và fine-tuning chưa thực hiện.

## Về việc dùng AI

Một phần code và tài liệu được tạo với sự hỗ trợ của AI coding assistant dưới định hướng của
con người. Các quyết định được đánh dấu là owner approval trong decision log do project owner
đưa ra.
