# VLSC Smart Camera — Lab 8b

Ứng dụng Android chụp ảnh bằng CameraX, nén và chuyển đổi ảnh sang định dạng Base64 để gửi kèm câu hỏi tới Google Gemini Multimodal API (`gemini-2.5-flash`) trả về kết quả phân tích nội dung hình ảnh.

- **Sinh viên thực hiện**: MSSV `2500114656`
- **GitHub Repository**: [https://github.com/Adui99/VLSC_Android_Mobile_Lab8b_Smart_Camera](https://github.com/Adui99/VLSC_Android_Mobile_Lab8b_Smart_Camera)

---

## 🚀 Cài đặt & Cấu hình

1. **Lấy khóa API**:
   - Truy cập [https://aistudio.google.com](https://aistudio.google.com) và tạo khóa Gemini API.

2. **Cấu hình `local.properties`**:
   - Mở tệp `local.properties` ở thư mục gốc project (không commit tệp này):
     ```properties
     GEMINI_API_KEY=KHOA_CUA_BAN
     GEMINI_MODEL=gemini-2.5-flash
     ```

3. **Thực thi ứng dụng**:
   - Chọn **Build → Rebuild Project** trên Android Studio.
   - Chạy ứng dụng trên thiết bị Android thật hoặc máy ảo có hỗ trợ Camera.

---

## 📷 Ảnh chụp màn hình

![Màn hình chính](screenshots/main.png)  
![Kết quả Gemini](screenshots/result.png)

---

## ⚠️ Giới hạn đã biết

- Cần kết nối Internet ổn định để gửi request REST tới Gemini API.
- Ảnh thu nhỏ tối đa `1024px` để tối ưu dung lượng và tránh lỗi payload lớn (HTTP 400).
- Độ chính xác đọc chữ nhỏ hoặc chi tiết phức tạp phụ thuộc vào chất lượng ảnh sau khi thu nhỏ.
