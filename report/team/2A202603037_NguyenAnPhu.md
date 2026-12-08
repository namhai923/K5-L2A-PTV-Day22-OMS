# Báo cáo cá nhân Day 22 OMS

Nguyễn An Phú - 2A202603037 - nhóm PTV

## Phần việc phụ trách

Mình sửa OMS lượt 1 cho wa11–wa20. Cả 10 ảnh này đều có prelabel nhiễu.

## Đóng góp và kiểm chéo

Đầu tiên mình sửa 3 lỗi checker: wa11 gán sai ghế S1 (đổi thành S3), wa12 và wa19 thiếu belt. Ngoài ra còn mấy lỗi checker không bắt được:

- Thiếu trẻ trong ghế trẻ ở wa13, wa17, wa18, và thiếu người S5 ở wa11.
- Đồ vật bị gán thành người: thùng carton ở wa12, ba lô ở wa19.
- Trẻ bị gán adult ở wa15, kèm thiếu child_seat S5.
- Box trùng ở wa14.

Sau khi sửa còn 24 box, 0 ERROR. Lượt 2 của Trịnh có kiểm lại wa11, wa13, wa15, wa17.

Ca mình xử lý: ở wa13, box túi S5 của lượt 2 ngắn hơn của mình (IoU 0.857). Phóng to lên thì thân túi vẫn kéo dài vào chỗ tối, còn lượt 2 chỉ khoanh phần sáng. Nhóm giữ box của mình. Ảnh wa16 thì vẫn chưa chắc trong nôi có trẻ hay không, đang để `open`.

## Bằng chứng

- `after/oms.xml` (wa11–wa20)
- `qc/review_log.csv`: các dòng `fixed` từ wa11 đến wa19, lượt 2 của wa13, wa16 `open`
