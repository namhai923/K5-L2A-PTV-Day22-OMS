# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

- Ca sáng, gói `class-a-student`: 20 ảnh `d22_wa01`–`d22_wa20`, đã kiểm SHA-256.
- Seat map `zoe_rear_v1`: S3 trái ảnh, S4 giữa, S5 phải ảnh; S1, S2 không có. Ghế xác định theo hông. Bộ ảnh chỉ dùng S3, S5.
- SVIRO, CC BY-NC-SA 4.0, chỉ dùng học tập. Không commit JPEG.

## Before/after và ca khó

**Lượt 1** (Trường w01–w05, Bắc w06–w10, Phú w11–w20): 40 box, 7 skeleton; checker 0 ERROR, 8 REVIEW (box trẻ có `can_review`). Ngoài 3 ERROR của prelabel, đã sửa thêm: thiếu trẻ trong ghế trẻ (wa13, wa17, wa18), đồ vật gán thành người (wa12, wa19), trẻ gán adult (wa15), person `b1` sai ghế S1 (wa11), box trùng (wa14).

**Lượt 2** (Trịnh: OMS w08, w11, w13, w15, w17; pose w08, w13, w20). Bất đồng:

- wa13 item S5: IoU 0.857, lượt 2 bỏ sót phần túi trong bóng tối → giữ lượt 1.
- wa08 S5 điểm 6, 7 (vai): lệch 11 và 34.5 px, lượt 1 đặt ở cổ áo → chốt lượt 2.
- Các lệch còn lại dưới 10 px → giữ lượt 1.

**After:** chỉ sửa 2 điểm pose ở wa08; before và after đều 0 ERROR, 8 REVIEW.

**Ca khó còn mở:**

- wa05, wa16: nôi rất tối, chưa chắc có trẻ. wa09: chưa rõ S3 có người.
- Pose `UNCERTAIN_SCOPE`, không vẽ skeleton: wa03 S3 (mặt bị che, ~4 điểm visible), wa05 S3 và wa09 S5 (quá tối, không có mốc đầu).

## QC và quyết định bàn giao

Phiếu QC: [`qc/qc_form.csv`](../../qc/qc_form.csv) (8/8 `yes`). Review log: [`qc/review_log.csv`](../../qc/review_log.csv).

**Hold.** Schema sạch, nhưng wa05, wa09, wa16 còn `open`. Release khi reviewer xác nhận ba ảnh này trong CVAT.

## Phân công và lệnh chạy lại

Phân công: [TEAM.md](../../TEAM.md). Hải review, Trịnh gán lượt 2, Phú, Bắc, Trường gán lượt 1.

```text
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
