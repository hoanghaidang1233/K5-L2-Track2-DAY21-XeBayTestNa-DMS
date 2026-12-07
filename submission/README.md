# Day 21 · DMS — nhóm g01

Phiên bản: **CVAT 2.83.0** (toolkit thử trên 2.75; preflight báo WARN phiên bản, không FAIL), **dms_lab 1.1.0**,
guideline **dms-lab-v1.1**. Python 3.12, Windows 11.

## Nội dung thư mục

| Đường dẫn | Nội dung |
|---|---|
| `manifest/` | `clips.csv`, `frame_map.csv` của gói `day21-g01` |
| `exports/before/`, `exports/after/` | 6 ZIP annotations-only mỗi lượt (3 state + 3 landmark), đã xóa `<owner>`/`<assignee>` |
| `exports/overlap/` | 2 ZIP `-r2` của c1 gán độc lập |
| `normalized/` | đầu ra `normalize` từ `exports/after/` |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` |
| `qc/review_log.csv` | quyết định review từng flag, kèm bằng chứng |
| `qc/agreement.json` | `compare --intersect` giữa c1 (after) và c1-r2 |
| `qc/qc_input_before.yaml`, `qc/qc_input_after.yaml`, `qc/qc_summary.json` | số lỗi đã xác nhận theo tầng và quyết định |
| `qc/qc_form.csv` | phiếu QC A1–A8, B1–B7 |
| `report.md` | báo cáo |

## Lệnh chạy lại (từ gốc repo, sau khi giải nén gói nhóm)

```powershell
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on
python -m dms_lab create-tasks --clips c1 --apply              # A; B: c2; C: c3
python -m dms_lab create-tasks --clips c1 --replica 2 --apply  # D
python -m dms_lab export --out exports/before                  # mỗi annotator; D: --replica 2 --out exports/overlap
python -m dms_lab export --out exports/after

python -m dms_lab normalize --input submission/exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab normalize --input submission/exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab normalize --input submission/exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

## Bảng đóng góp

| Thành viên | Vai trò | Đóng góp |
|---|---|---|
| A | Annotator c1, nhóm trưởng | Gán c1 (state 480 frame + 4 ảnh landmark), sửa 9 lỗi lượt before (state/event trên CVAT; group, `face_uid` LaPa và `visibility_reason` sửa qua CVAT API. Gom 14 ZIP vào `submission/`, xóa `<owner>` trong ZIP, sửa `face_uid` c2 (import nhãn của B vào CVAT của A), chạy `normalize`/`check`/`compare`/`qc` gộp, soạn README và report  |
| B | Annotator c2 | Gán c2 (state + 4 ảnh landmark), sửa 9 lỗi và 10 flag review lượt before, export bản before và after |
| C | Annotator c3 | Gán c3 (state + 4 ảnh landmark), lượt before 0 lỗi; export bản before, xóa `<owner>` |
| D | Annotator độc lập c1 | Gán c1-r2 độc lập (video + 3 ảnh), export overlap đã xóa `<owner>` |
| E | Reviewer | Xác nhận review 31 flag và phiếu QC 54 mục, phân xử bất đồng A–D (review/phân xử soạn), đưa các file QC lên repo |
