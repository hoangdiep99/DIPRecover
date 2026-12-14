## 📸 Bản Cập Nhật DIPRecover Pro v4.6.2 — Sửa Lỗi Xem Trước Ảnh RAW & Nhận Diện Thư Mục Máy Ảnh

Phiên bản **v4.6.2** tập trung khắc phục triệt để lỗi không hiển thị ảnh xem trước cho tệp **RAW** khi dùng **Show Files**, đồng thời cải thiện bộ đếm kết quả và nhận diện hồ sơ máy ảnh:

### 🔧 Cải Tiến & Sửa Lỗi trong v4.6.2:
1. **🖼️ Xem Trước Ảnh Nhúng Bên Trong File RAW (`.NEF`, `.CR3`, `.CR2`, `.ARW`, `.RAF`, `.DNG`, `.RW2`, `.ORF`)**:
   - Hỗ trợ tự động giải mã & hiển thị ảnh JPEG nhúng ngay cả khi mở qua **Show Files (Mở nhanh tệp)** hoặc tệp bị phân mảnh nhiều đoạn trên thẻ nhớ.
   - Áp dụng đồng bộ cho cả lưới **Thumbnail** và khung **Xem trước & Kiểm định** bên phải thay vì hiện hex thô (`HEADER SECTOR THÔ`) hoặc icon cam.
   - Bổ sung fallback giải mã qua `Pillow` cho ảnh TIFF/WebP/RAW đặc biệt.

2. **📊 Sửa Hiển Thị Số Lượng Tệp Khi Hoàn Tất Show Files**:
   - Đảm bảo xả toàn bộ hàng đợi `_pending_queue` khi quét xong để banner trạng thái hiển thị đúng tổng số tệp thực tế trên thẻ (khớp hoàn toàn với 4 thẻ thống kê và lưới kết quả).

3. **📷 Nhận Diện Hãng Máy Ảnh Chính Xác Hơn Trong Smart Card Check**:
   - Ngoài tên thư mục chuẩn (`100CANON`, `100_FUJI`, `100MSDCF`...), nay nhận diện thêm từ **tên nhãn thẻ nhớ / ổ đĩa** (ví dụ `NIKON Z5_2`) và **đuôi tệp ảnh RAW thực tế** trong các thư mục đổi tên tùy biến của nhiếp ảnh gia (ví dụ `DCIM/114DIP__/DIP_8648.NEF`).

---

### 📦 Tệp Cài Đặt Chính Thức v4.6.2:
- **Windows 10 / 11 Setup (64-bit)**: `DIPRecover-Setup-v4.6.2.exe`
- **Windows Portable (Chạy từ USB)**: `DIPRecover-Portable-Win64.zip`
- **macOS Apple Silicon (M1–M4)**: `DIPRecover-macOS-arm64.dmg`
- **macOS Intel (x86_64)**: `DIPRecover-macOS-x86_64.dmg`
