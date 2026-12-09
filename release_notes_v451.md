## 🛠️ Bản Vá Quan Trọng DIPRecover Pro v4.5.1 — Nối Mảnh Ảnh Toàn Diện (Khắc Phục Lỗi Ảnh Bị Xám 1/5 Đuôi)

Phiên bản **v4.5.1** tập trung sửa triệt để lỗi khiến ảnh JPEG/RAW phục hồi chỉ hiển thị được phần trên (~4/5 ảnh) và bị xám phần dưới khi tệp bị phân mảnh hoặc nằm xen kẽ với tệp đang sống trên ổ đĩa:

### ✅ Các Sửa Lỗi & Nâng Cấp Chính trong v4.5.1:
1. **Giải mã đầy đủ bản ghi mở rộng NTFS `$ATTRIBUTE_LIST (0x20)`**:
   - Tự động truy vết các Extension MFT Record (kể cả khi `$ATTRIBUTE_LIST` ở dạng non-resident) và sắp xếp lại các đoạn `Data Runs` theo đúng thứ tự `LowestVCN`, tránh mất phần đuôi 1/5 ảnh trên ổ NTFS bị phân mảnh cao.
   - Xử lý chính xác NTFS sparse run (điền `0x00` thay vì bỏ qua gây lệch byte) và kiểm tra nguy cơ ghi đè `$Bitmap` ở cả đầu, giữa và cuối từng mảnh.

2. **Nối mảnh thông minh qua `AllocationMap` khi Quét Sâu JPEG (`carver.py`)**:
   - Khi ảnh đã xóa nằm trên vùng trống nhưng gặp phải các cluster đang chứa tệp sống ở giữa, bộ quét `_parse_jpeg_fast` tự động nhảy qua vùng cluster đang cấp phát và kiểm tra luồng entropy tiếp theo để nối nốt phần đuôi tới `0xFF 0xD9`.
   - Sửa lỗi trùng lặp `seen_offsets` khiến Deep Scan trước đây quét đè một bản liên tục bị hỏng lên kết quả ghép mảnh chuẩn của Hệ thống tệp (`$MFT` / `exFAT` / `FAT32`).
   - Hỗ trợ đầy đủ hơn các biến thể JPEG Progressive (`SOF2`) và sửa lỗi biên đệm `0xFF` padding.

3. **Nâng cấp bộ đọc phân vùng `exFAT` & `FAT32` (Thẻ nhớ máy ảnh)**:
   - **exFAT**: Đọc cờ `NoFatChain` (`GeneralSecondaryFlags & 0x02`), dò chuỗi FAT exFAT khi còn nguyên và tự động kích hoạt nối mảnh Bitmap cho tệp ảnh phân mảnh bị Windows xóa chuỗi FAT.
   - **FAT32**: Tạo `AllocationMap` từ FAT1, duyệt đệ quy thư mục con (`DCIM/100...`), giải mã tên dài LFN (`0x0F`) và ghép chuỗi cluster đa mảnh.

---

### 📦 Tệp Cài Đặt Chính Thức v4.5.1:
- **Windows 10 / 11 Setup (64-bit)**: `DIPRecover-Setup-v4.5.1.exe` (Hỗ trợ tự cập nhật trực tiếp từ v4.4.0 / v4.5.0)
- **Windows Portable (Chạy từ USB)**: `DIPRecover-Portable-Win64.zip`
- **macOS Apple Silicon (M1–M4)**: `DIPRecover-macOS-arm64.dmg`
- **macOS Intel (x86_64)**: `DIPRecover-macOS-x86_64.dmg`
