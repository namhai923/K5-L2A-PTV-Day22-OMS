# Báo cáo cá nhân Day 22 OMS

Kiều Quang Trường - 2A202603205 - nhóm PTV

## Phần việc phụ trách

Mình gán lượt 1 OMS cho wa01–wa05 (không có prelabel, gán từ đầu) và vẽ pose cho wa01, wa03, wa04, wa05.

## Đóng góp và kiểm chéo

Phần OMS có 8 box. Hai ảnh wa04 và wa05 có trẻ ngồi trên ghế trẻ, nên mình bật `can_review` cho box trẻ. Ảnh wa05 tối quá, belt để `unknown`. Phần pose có 3 skeleton: wa01 S3, wa03 S5, wa04 S3. Mình có so seat của skeleton với box OMS cùng ảnh để chắc là khớp nhau.

Ca mình xử lý: ở wa03, người S3 cúi về trước, mặt bị tóc che, chỉ thấy khoảng 4 điểm (chưa đủ 6). Mình không vẽ skeleton cho người này, ghi `UNCERTAIN_SCOPE` và vẫn giữ box OMS. Ảnh wa05 cũng không vẽ được vì quá tối. Ca này mình đã chuyển reviewer và vẫn đang `open`.

## Bằng chứng

- `after/oms.xml` (wa01–wa05), `after/pose.xml`
- `qc/review_log.csv`: wa04 R_PENDING `confirmed`, wa05 `open`, pose wa03
