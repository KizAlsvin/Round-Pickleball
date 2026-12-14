# Kết nối Firebase cho bản GitHub Pages

Khi có Firebase, ai mở link GitHub cũng xem lịch và tỉ số trực tiếp. Người điều hành đăng nhập bằng Google để nhập điểm.

1. Vào https://console.firebase.google.com, bấm **Create a project** (tên tuỳ ý, có thể tắt Google Analytics).
2. **Build → Firestore Database → Create database**: chọn vị trí `asia-southeast1 (Singapore)`, chế độ **production**.
3. Tab **Rules** của Firestore: xoá hết, dán nội dung file `firestore.rules`, thay `EMAIL_CHU_CLB` bằng email Google của chủ CLB (chữ thường), bấm **Publish**.
4. **Build → Authentication → Get started → Sign-in method → Google → Enable**, chọn email hỗ trợ, **Save**.
5. **Authentication → Settings → Authorized domains → Add domain**: `kizalsvin.github.io`.
6. Bánh răng **Project settings → General → Your apps →** biểu tượng `</>` (Web), đặt tên, bấm **Register app**. Sao chép đoạn `firebaseConfig = {...}`.
7. Dán đoạn đó vào dòng `const FB_CONFIG=null;` trong `index.html` (thay `null`).

Sau đó chủ CLB mở link GitHub, vào **Thiết lập → Đăng nhập bằng Google**. Lần đầu đăng nhập, app tự ghi chủ CLB vào danh sách người điều hành; chủ CLB thêm email của người khác ở cùng chỗ đó.

Dữ liệu ở bản Claude và bản GitHub là hai nơi riêng.
