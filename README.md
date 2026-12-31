# 🕵️ Đạo Chích Đại Hiệp (Stealth Thief Game)

Ứng dụng game mini giải trí trên Android được thực hiện theo phương pháp **Vibe Coding** cùng AI (sử dụng Google AI Studio sinh mã nguồn và biên dịch bằng Android Studio).

## 📖 Giới thiệu & Ý tưởng
**Đạo Chích Đại Hiệp** lấy bối cảnh phố đêm Việt Nam huyền bí nhưng hài hước với tone màu đêm xanh thẫm pha ánh đèn đường vàng ấm áp. Người chơi sẽ vào vai một "đạo chích" thử thách sự khéo léo qua 3 chế độ chơi độc đáo với hệ thống **thanh cảnh giác**, **3 lượt bị phát hiện** và **bộ danh hiệu phong phú** (bao gồm cả danh hiệu ẩn).

## 🎮 Các chế độ chơi & Tính năng chính
1. **Độ khó "18" — Chế độ Móc Túi**
   - Đi trên con đường đông người, khéo léo lấy các món đồ có giá trị trong túi người đi đường mà không bị phát hiện.
   - Mục tiêu lựa chọn: **6 / 9 / 12** món đồ.
   - Chướng ngại bất lợi: Người đi đường quay đầu, đèn pin quét, rào chắn bất ngờ.

2. **Độ khó "36" — Chế độ Trộm Dép**
   - Bản đồ lưới **6x6** gồm **36 ngôi nhà** mang tên thơ mộng, đậm chất đời thường Việt Nam.
   - Tone màu đêm xanh thẫm kết hợp ánh đèn đường vàng ấm áp.
   - Âm thanh tổng hợp trực tiếp bằng **Web Audio API** (tiếng bước chân, tiếng chó sủa, tiếng nhặt dép, còi báo động).
   - Mục tiêu lựa chọn: **9 / 12 / 18** đôi dép.
   - **Danh hiệu ẩn (Easter Egg):** Mở khóa *"Thanh Hóa mảnh đất anh hùng, 12 đôi dép mất cùng một đêm"* khi hoàn thành cả 3 mục tiêu (lưu bằng `localStorage`).

3. **Độ khó "Asian" — Chế độ Tổng Hợp**
   - Bản đồ lưới **5x5** đặc biệt: **1x5** con đường ở giữa để móc túi và **4x5** căn nhà hai bên đường để trộm dép.
   - Mục tiêu lựa chọn (vật móc được / dép trộm được): **3/6**, **6/12**, **9/18**.

4. **Cơ chế chung**
   - Thanh cảnh giác tăng nhẹ sau mỗi lần thực hiện thành công và tăng mạnh sau mỗi lần bị phát hiện.
   - Tối đa **3 lần bị phát hiện** là thua cuộc.
   - Hệ thống danh hiệu hài hước cho cả khi chiến thắng lẫn khi thất bại.

## 🛠️ Công nghệ sử dụng
- **Ngôn ngữ & Nền tảng:** Kotlin, Android WebView (Android Studio)
- **Giao diện & Logic game:** HTML5, CSS3, JavaScript (Responsive cho cả điện thoại và máy tính)
- **Âm thanh:** Web Audio API (tổng hợp trực tiếp, không dùng file âm thanh ngoài)
- **Lưu trữ tiến độ:** `localStorage` (bật `domStorageEnabled` trên WebView)

## 🚀 Hướng dẫn cài đặt & Chạy thử
1. Clone repository này về máy:
   ```bash
   git clone https://github.com/[TEN-USER-GITHUB]/[TEN-REPO].git
   ```
2. Mở dự án bằng **Android Studio**.
3. Chờ Gradle đồng bộ (Sync) hoàn tất.
4. Chọn **Build > Build Bundle(s) / APK(s) > Build APK(s)** hoặc nhấn nút **Run** để chạy trực tiếp trên máy ảo (Android Emulator) hoặc điện thoại Android thật (đã bật *USB debugging*).

## 📂 Cấu trúc thư mục
```text
ten-repo/
├── app/                   # Mã nguồn ứng dụng Android (Kotlin + WebView + assets)
├── README.md              # Giới thiệu dự án và tác giả
├── nhatky.md              # Nhật ký quá trình thực hiện bài tập
└── images/                # Thư mục chứa ảnh chụp màn hình minh họa
```

## 👨‍💻 Thông tin tác giả
- **Họ và tên:** [Điền họ và tên sinh viên]
- **Mã sinh viên:** [Điền MSSV]
- **Lớp:** [Điền tên lớp]