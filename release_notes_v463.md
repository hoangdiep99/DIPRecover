## ⏱️ Bản Cập Nhật DIPRecover Pro v4.6.3 — Đo Tốc Độ Quét Thực Tế & Đếm Ngược ETA Từng Giây

Phiên bản **v4.6.3** khắc phục tình trạng tốc độ quét hiển thị vống (hàng GB/s) và nâng cấp bộ đếm ngược thời gian hoàn tất quét theo dung lượng thực tế:

### 🔧 Cải Tiến Trong v4.6.3:
1. **⚡ Đo Tốc Độ Đọc Thực Tế Theo Cửa Sổ Trượt 3 Giây (Rolling Window + EMA)**:
   - Tách riêng **tốc độ đọc đĩa thực tế (`actual_io_bytes`)** với các đoạn nhảy qua thân tệp lớn / vùng tệp sống bỏ qua, không còn bị cộng dồn từ đầu phiên khiến tốc độ nhảy lên mức ảo (`2.5 GB/s` trên thẻ SD).
   - Phản ánh sát tốc độ đọc thực tế của thẻ nhớ / đầu đọc / ổ cứng theo từng thời điểm.

2. **⏳ Ước Lượng Thời Gian Còn Lại & Bộ Đếm Ngược Từng Giây Trực Quan**:
   - Tính thời gian hoàn tất dự kiến trực tiếp từ **dung lượng còn lại ÷ tốc độ quét thực tế**.
   - Bổ sung bộ đếm ngược 1 giây (`QTimer`) giúp đồng hồ `Còn khoảng` đếm lùi mượt mà từng giây (hỗ trợ cả định dạng giờ/phút/giây `1h 02p 05s` khi quét ổ lớn).

---

### 📦 Tệp Cài Đặt Chính Thức v4.6.3:
- **Windows 10 / 11 Setup (64-bit)**: `DIPRecover-Setup-v4.6.3.exe`
- **Windows Portable (Chạy từ USB)**: `DIPRecover-Portable-Win64.zip`
- **macOS Apple Silicon (M1–M4)**: `DIPRecover-macOS-arm64.dmg`
- **macOS Intel (x86_64)**: `DIPRecover-macOS-x86_64.dmg`
