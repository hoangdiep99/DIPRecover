## ⚡ Bản Nâng Cấp DIPRecover Pro v4.6.0 — Mở Nhanh Tệp (Show Files như R-Studio) & Chọn Thư Mục Lưu Sau Khi Bấm Khôi Phục

Phiên bản **v4.6.0** bổ sung quy trình làm việc cực nhanh cho thẻ nhớ bị rút nóng / lỗi Explorer không mở được và giúp thao tác lưu tệp linh hoạt hơn:

### 🌟 Tính Năng Mới Nổi Bật trong v4.6.0:
1. **⚡ Mở Nhanh Tệp (Show Files — 1–3 Giây)**:
   - Đọc trực tiếp bảng hệ thống tệp `FAT32`, `exFAT` và `NTFS ($MFT)` ở cấp sector thô (tự dò cả phân vùng MBR/GPT khi chọn `PhysicalDrive`), **không cần chờ chạy Deep Scan toàn thẻ**.
   - Hiển thị đầy đủ **cả tệp đang còn nguyên trong thẻ (kể cả khi Windows Explorer báo lỗi không mở được thẻ / báo format nhẹ)** lẫn **tệp đã xóa** (kể cả tệp nằm trong thư mục đã xóa trên FAT32/exFAT), giữ nguyên tên gốc & cấu trúc thư mục (`DCIM/100_FUJI`...).
   - Bổ sung **Cây Thư Mục bên trái (R-Studio View)**: Cho phép bấm lọc ngay theo từng thư mục (`Root → DCIM → 100_FUJI / 101_FUJI`) hoặc tích chọn / bỏ chọn toàn bộ tệp trong một thư mục chỉ bằng 1 chạm.
   - Có nhãn phân biệt rõ: `Còn trong thẻ (FAT32 / exFAT / $MFT)` và trạng thái tệp đã xóa.

2. **📅 Lọc Nhanh Theo Ngày Chụp & Máy Chụp (`Date` / `Camera Filter`)**:
   - Thêm 2 bộ lọc **Ngày chụp** & **Máy chụp** ngay trên thanh lọc kết quả để tách riêng đúng ảnh cần khôi phục theo từng ngày sự kiện hoặc từng thân máy (Fujifilm, Sony, Canon, Nikon...).
   - Tự đọc sẵn ngày từ `FAT32`/`exFAT`/`$MFT` và tự trích xuất ngầm thông số **Máy chụp + Ngày chụp EXIF gốc** ngay cả khi dùng **Mở nhanh tệp (Show Files)**.

3. **📂 Chọn Thư Mục Lưu Linh Hoạt Sau Khi Bấm Khôi Phục**:
   - Khi bấm **"Khôi phục đã chọn"** hoặc **"Khôi phục riêng tệp này"**, app mở thẳng hộp thoại chọn thư mục lưu để bạn chọn nhanh ổ đĩa/thư mục đích theo từng lần xuất file (kèm cảnh báo chống ghi đè nếu chọn trùng ổ đang cứu).

---

### 📦 Tệp Cài Đặt Chính Thức v4.6.0:
- **Windows 10 / 11 Setup (64-bit)**: `DIPRecover-Setup-v4.6.0.exe` (Hỗ trợ tự cập nhật từ v4.5.x)
- **Windows Portable (Chạy từ USB)**: `DIPRecover-Portable-Win64.zip`
- **macOS Apple Silicon (M1–M4)**: `DIPRecover-macOS-arm64.dmg`
- **macOS Intel (x86_64)**: `DIPRecover-macOS-x86_64.dmg`
