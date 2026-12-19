# Round robin Pickleball

Ứng dụng web (dùng trên điện thoại) xếp lịch round robin xoay vòng đồng đội cho CLB pickleball.

- Đánh đôi (4–12 người, xoay vòng đồng đội) hoặc đánh đơn (từ 2 người, xoay vòng đối thủ), 1–3 sân, 11 chạm là thắng
- Đổi người bằng tay ở các trận chưa đánh (nút "Đổi người" ở mỗi lượt), có cảnh báo khi bị lặp cặp
- Mỗi lượt ghép đồng đội mới, hạn chế gặp lại đối thủ, chia đều lượt nghỉ
- Chọn tổng số trận cả buổi hoặc số trận tối đa mỗi người (hai ô tự tính theo nhau), app xếp sẵn toàn bộ các lượt và chia đều số trận cho mọi người
- Đổi người hoặc số trận giữa buổi: "Xếp lại các lượt chưa đánh", giữ nguyên lượt đã có tỉ số
- Nhập tỉ số; bảng xếp hạng chọn tiêu chí: số trận thắng, tỉ lệ thắng hoặc hiệu số; người bằng nhau chung hạng
- Người đến muộn / về sớm: bật tắt trong Thiết lập rồi xếp lại
- Chia tiền theo thứ hạng: nhập tiền sân, nước, banh…; mặc định 4 người cuối bảng trả 10-20-30-40%, người xếp trên trả 0%; tự gõ tỉ lệ kiểu "0-10-20-30-40", app nhớ theo số người cho các buổi sau
- Lịch sử: danh sách các buổi (tổng bill, người nhất), tổng từng người qua các buổi (số buổi, trận, thắng, tổng tiền), lọc theo tháng, xoá buổi
- Nút "Kết thúc" để chốt buổi, rồi "Tạo buổi mới" với sẵn danh sách người và số sân của buổi trước; có thể mở lại buổi đã kết thúc
- Chia tiền: người đồng hạng chia đều tổng % các hạng đó; tick "đã trả" từng người, lịch sử hiện ai còn nợ
- Thống kê vui: đóng tiền nhiều nhất, thua nhiều nhất, thắng nhiều nhất, tỉ lệ thắng cao nhất, cặp đôi ăn ý nhất
- Tạo ảnh kết quả từng buổi (xếp hạng, số tiền từng người và tỉ số từng trận) và ảnh tổng kết tháng để gửi Zalo
- Khi nhập tỉ số, đội thắng được tô sáng ngay
- Sao chép lịch và bảng xếp hạng để gửi Zalo

Toàn bộ ứng dụng nằm trong `index.html`. Khi chạy dạng Claude artifact, dữ liệu dùng chung
qua capability `db` (chỉ chủ sở hữu và Editor được ghi, người xem chỉ đọc). Mở file trực tiếp
thì dữ liệu chỉ lưu trên máy đó.
