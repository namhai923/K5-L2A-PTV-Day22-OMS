# Báo cáo cá nhân Day 22 OMS

Hà Tiến Trịnh - 2A202603154 - nhóm PTV

## Phần việc phụ trách

Mình gán lượt 2 độc lập, không xem nhãn lượt 1: OMS cho wa08, wa11, wa13, wa15, wa17 và pose cho wa08, wa13, wa20. Xong thì mình bàn giao cho Hải so khớp.

## Đóng góp và kiểm chéo

Lượt 2 kiểm lại phần của Bắc (wa08 và pose) và của Phú (wa11, wa13, wa15, wa17). Lệch dưới 10 px thì bỏ qua. Có hai chỗ lệch đáng kể:

- wa13, túi S5: IoU 0.857. Mình chỉ khoanh phần túi sáng, còn lượt 1 khoanh đủ. Nhóm giữ lượt 1.
- wa08 S5, hai điểm vai: lệch 11 px và 34.5 px.

Ca mình xử lý: ở wa08, lượt 1 đặt vai ở cổ áo, còn mình đặt ở khớp vai. Nhóm chốt theo bản của mình. Đây là thay đổi duy nhất giữa before và after.

## Bằng chứng

- `qc/review_log.csv`: các dòng "Lượt 2" của wa13 và wa08
- `after/pose.xml`: wa08 S5, điểm 6 và 7
