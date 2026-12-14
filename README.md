# Round robin Pickleball

Ứng dụng web (dùng trên điện thoại) xếp lịch round robin xoay vòng đồng đội cho CLB pickleball.

- 4–12 người, 1–3 sân, đánh đôi, 11 chạm là thắng
- Mỗi lượt ghép đồng đội mới, hạn chế gặp lại đối thủ, chia đều lượt nghỉ
- Chọn tổng số trận cả buổi, app xếp sẵn toàn bộ các lượt và chia đều số trận cho mọi người
- Đổi người hoặc số trận giữa buổi: "Xếp lại các lượt chưa đánh", giữ nguyên lượt đã có tỉ số
- Đếm điểm trực tiếp theo luật giao bóng (side-out): đọc điểm "điểm đội giao – điểm đội nhận – người giao", tự đổi ô, đổi người giao, đổi giao; có hoàn tác; người xem thấy điểm đang đếm
- Nhập tỉ số, tự tính bảng xếp hạng cá nhân (thắng → hiệu số → điểm ghi được)
- Người đến muộn / về sớm: bật tắt trong Thiết lập rồi xếp lại
- Sao chép lịch và bảng xếp hạng để gửi Zalo

Toàn bộ ứng dụng nằm trong `index.html`. Khi chạy dạng Claude artifact, dữ liệu dùng chung
qua capability `db` (chỉ chủ sở hữu và Editor được ghi, người xem chỉ đọc). Mở file trực tiếp
thì dữ liệu chỉ lưu trên máy đó.
