# Báo cáo cá nhân Day 22 OMS

Trần Xuân Bắc - 2A202603132 - nhóm PTV

## Phần việc phụ trách

Mình gán lượt 1 OMS cho wa06–wa10 và vẽ pose cho wa08, wa09, wa13, wa20.

## Đóng góp và kiểm chéo

Phần OMS có 8 box. wa06 và wa07 chỉ có ghế trẻ trống. Ở wa10 mình gán hai item, một hộp ở S3 và một túi ở S5. Phần pose có 4 skeleton. Riêng wa09 tối, người còn bị mảng nắng che, nên mình ghi `UNCERTAIN_SCOPE`. Hai ảnh wa13 và wa20 là ảnh OMS của Phú, nên mình có so skeleton với box trẻ Phú đã gán để seat khớp nhau.

Ca mình xử lý: lượt 2 báo hai điểm vai ở wa08 S5 lệch 11 px và 34.5 px. Xem lại thì mình đã đặt vai ở mép cổ áo, còn lượt 2 đặt đúng khớp vai, nên nhóm chốt theo lượt 2. Điểm cổ chân ở wa08 S3 chỉ lệch 6.7 px nên giữ nguyên.

## Bằng chứng

- `after/oms.xml` (wa06–wa10), `after/pose.xml`
- `qc/review_log.csv`: các dòng pose lượt 2 của wa08, wa09 `open`
