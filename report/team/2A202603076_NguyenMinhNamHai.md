# Báo cáo cá nhân Day 22 OMS

Nguyễn Minh Nam Hải - 2A202603076 - nhóm PTV (reviewer)

## Phần việc phụ trách

Mình làm seat map, review cả 20 ảnh, điền phiếu QC, chạy script và quyết định bàn giao.

## Đóng góp và kiểm chéo

Seat map `zoe_rear_v1`: S3 bên trái ảnh, S5 bên phải, ghế xác định theo hông. Mình kiểm SHA-256 của gói ảnh, export từ CVAT (40 box, 7 skeleton) rồi chạy check. Before và after đều 0 ERROR, 8 REVIEW. Trong 8 ca trẻ có `can_review`, mình xác nhận 7 ca, còn lại wa05 vẫn mở. Mình cũng so lượt 1 với lượt 2 và chốt từng chỗ lệch.

Ca mình xử lý: wa14 có hai box cho cùng một người ở S3. Mình xóa box lệch, giữ một box, belt `not_fastened`.

Quyết định bàn giao là **Hold**. Schema đã sạch, nhưng wa05, wa09, wa16 vẫn chưa chắc. Ba ảnh này cần xác nhận lại trong CVAT rồi mới release.

## Bằng chứng

- `qc/qc_form.csv` (8/8 `yes`), `qc/review_log.csv`
- `after/oms.xml`, `after/pose.xml`
- [Báo cáo nhóm](group_report.md), [TEAM.md](../../TEAM.md)
