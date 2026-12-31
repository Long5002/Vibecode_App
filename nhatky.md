# 📓 Nhật Ký Thực Hiện Bài Tập: Vibe Coding Ứng Dụng Android

- **Tên sản phẩm:** Đạo Chích Đại Hiệp (Stealth Thief Game)
- **Họ và tên:** [Điền họ và tên sinh viên]
- **Mã sinh viên:** [Điền MSSV]
- **Lớp:** [Điền tên lớp]

---

## Bước 1. Xây dựng ý tưởng và tinh chỉnh Prompt

### 1.1. Ý tưởng ban đầu
Ban đầu tôi muốn làm một game giải trí đơn giản trên điện thoại Android. Sau khi trao đổi với AI, tôi quyết định đổi sang một đề tài sáng tạo và hài hước hơn: **Game làm kẻ trộm ("Đạo Chích Đại Hiệp")** gồm 3 độ khó:
- **"18" (Móc túi):** Lấy đồ có giá trị của người đi đường, mục tiêu 6/9/12, có yếu tố bất lợi.
- **"36" (Trộm dép):** Bản đồ lưới 6x6 gồm 36 ngôi nhà mang tên đời thường Việt Nam, tone đêm xanh thẫm và đèn đường vàng ấm áp, âm thanh tổng hợp bằng Web Audio API, mục tiêu 9/12/18 và có danh hiệu ẩn khi hoàn thành cả 3 mốc.
- **"Asian" (Tổng hợp):** Bản đồ 5x5 gồm 1x5 con đường ở giữa để móc túi và 4x5 căn nhà hai bên đường để trộm dép, mục tiêu 3/6, 6/12, 9/18.

Cơ chế chung cho cả 3 chế độ là thanh cảnh giác tăng dần và giới hạn 3 lần bị phát hiện là thua, kèm hệ thống danh hiệu khi thắng/thua.

### 1.2. Quá trình trao đổi với AI & Prompt cuối cùng
Tôi sử dụng công cụ AI để tinh chỉnh lại các yêu cầu về mặt kỹ thuật: chọn giải pháp bọc game HTML5/CSS/JS trong **Android WebView (Kotlin)** để vừa dùng được Web Audio API, vừa tương thích tốt trên cả điện thoại lẫn máy tính và dễ biên dịch bằng Android Studio.

<img src="images/01-y-tuong-prompt.png" width="600" alt="Xây dựng ý tưởng và prompt cùng AI">

> **Ghi chú:** Bạn có thể dán lại toàn bộ nội dung prompt cuối cùng dùng cho Google AI Studio vào dưới đây nếu muốn nhật ký chi tiết hơn.

---

## Bước 2. Sinh mã nguồn bằng Google AI Studio & Push lên GitHub

### 2.1. Sinh mã nguồn trên Google AI Studio
Dán prompt hoàn chỉnh vào **Google AI Studio** (`aistudio.google.com`) để AI sinh toàn bộ mã nguồn ứng dụng Android (Kotlin + `MainActivity.kt` + `assets/index.html`) cùng file `README.md`.

<img src="images/02-aistudio-sinh-code.png" width="600" alt="Google AI Studio sinh mã nguồn">

### 2.2. Đẩy mã nguồn lên GitHub
Tạo một repository ở chế độ **Public** trên GitHub và push mã nguồn dự án, file `README.md`, `nhatky.md` cùng thư mục `images/`.

<img src="images/03-push-github.png" width="600" alt="Push mã nguồn lên GitHub">

---

## Bước 3. Biên dịch ứng dụng bằng Android Studio

1. Pull (clone) mã nguồn từ GitHub về máy tính.
2. Mở dự án bằng **Android Studio**, chờ đồng bộ Gradle.
3. Tiến hành biên dịch ứng dụng ra file APK (hoặc sửa các lỗi phát sinh nếu có).

<img src="images/04-android-studio-build.png" width="600" alt="Biên dịch ứng dụng bằng Android Studio">

---

## Bước 4. Chạy thử ứng dụng trên thiết bị thật / máy ảo

Cài đặt và chạy thử ứng dụng trên điện thoại Android thật (bật *USB debugging*) hoặc trên trình giả lập (Android Emulator). Kiểm tra các tính năng:
- [x] Trang chủ hiển thị rõ ràng 3 độ khó **"18"**, **"36"**, **"Asian"**.
- [x] Âm thanh Web Audio API hoạt động tốt.
- [x] Cơ chế thanh cảnh giác và 3 lượt bị phát hiện hoạt động đúng luật.
- [x] Hiển thị danh hiệu khi thắng/thua và lưu tiến độ bằng `localStorage`.

<img src="images/05-app-chay-tren-dien-thoai.png" width="350" alt="Ứng dụng chạy trên điện thoại Android">

---

## Tổng kết
- **Kết quả đạt được:** Hoàn thành ứng dụng **Đạo Chích Đại Hiệp** chạy mượt trên Android.
- **Khó khăn gặp phải & cách khắc phục:** [Ghi ngắn gọn nếu bạn gặp lỗi nhỏ lúc build Gradle hoặc bật WebView, nếu không thì ghi: Không có lỗi nghiêm trọng / Đã xử lý nhanh bằng cách hỏi lại AI].