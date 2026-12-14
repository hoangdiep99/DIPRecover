## 🚀 Bản Nâng Cấp Lớn DIPRecover Pro v5.0.0 — Toàn Diện Chặng 1, Chặng 2 & Hỗ Trợ APFS / HFS+ / ext4

Phiên bản **v5.0.0** mang đến bước nhảy vọt về khả năng cứu dữ liệu đa nền tảng, kiểm định ảnh thực tế và công cụ bàn giao chuyên nghiệp cho nhiếp ảnh gia, tiệm cho thuê máy ảnh & kỹ thuật viên:

### 🌟 Các Nâng Cấp Trọng Tâm Trong v5.0.0:

1. **🍏🐧 Mở Rộng Đọc Bảng Hệ Thống Tệp `APFS` / `HFS+` (macOS) & `ext4` (Linux/NAS)**:
   - Hỗ trợ **Show Files (Mở nhanh tệp)**, dựng cây thư mục gốc, lấy tên file gốc và đọc bản đồ vùng cấp phát trên ổ SSD/thẻ định dạng **HFS+**, **APFS (không mã hóa)** và **ext4/ext3/ext2** (bao gồm quét Inode/slack đã xóa trên ext4).
   - Tự động nhận diện phân vùng APFS/HFS+/ext4 cả trên bảng GPT & MBR.

2. **🎬 Nâng Cấp Sửa Lỗi Video Streaming 4K/8K & Phục Hồi Âm Thanh (`soun`)**:
   - Đọc luồng `mdat` theo từng khối 16 MB (**không tốn RAM**, xử lý mượt video dung lượng lớn >10 GB).
   - Tự động dò và tái tạo track **Âm thanh (`soun`)** cho chuẩn PCM (`sowt`/`twos`/`lpcm`) và AAC ADTS song song với luồng hình ảnh (`vide`).

3. **🔍 Kiểm Định Chất Lượng Ảnh Thật (Soi Ảnh Xám / Cụt) & Nối Mảnh RAW/Video**:
   - Nút **Soi ảnh xám/lỗi** giải mã pixel thực tế để phân loại chính xác *Ảnh sạch 100%*, *Bị xám/cụt phần dưới* hoặc *Hỏng dữ liệu*, kèm bộ lọc chất lượng trực tiếp.
   - Mở rộng nối mảnh theo `AllocationMap` cho cả tệp **RAW (`.NEF`, `.CR3`, `.ARW`, `.DNG`...)** và **Video (`.MP4`, `.MOV`)** khi có file sống nằm xen giữa.

4. **🛡️ Smart Card Check & Vá Boot Sector Bản Sao (`.img`) + Xuất Biên Bản PDF/HTML**:
   - Thêm nút **Tạo ảnh vá Boot (.img)** khi phát hiện Main Boot hỏng nhưng Backup Boot (Sector 12 / 6) còn nguyên — nhân bản **100% Read-Only trên thẻ gốc**, vá Boot trên bản sao `.img` để mở ngay Show Files.
   - Nút **Xuất Biên bản** tạo phiếu chẩn đoán & bàn giao thẻ nhớ dạng **PDF A4** hoặc **HTML** chuẩn in.

5. **💾 Sao Lưu Byte-to-Byte Hoàn Chỉnh (`.map.json`) & Báo Cáo Khôi Phục + SHA-256**:
   - Bổ sung nút **Dừng sao lưu**, kiểm tra dung lượng trống ổ đích, tốc độ + ETA đếm ngược, xuất bản đồ bad sector `.map.json` và cho phép **Thử đọc lại riêng các vùng lỗi**.
   - Ghi log lỗi chi tiết tại `AppData/DIPRecover/logs/`, hiện **Báo cáo Kết quả Khôi phục** kèm xuất **CSV / TXT**.
   - Tự động xác thực **SHA-256** bản cài trước khi tự cập nhật trong `updater.py`.

---

### 📦 Tệp Cài Đặt Chính Thức v5.0.0:
- **Windows 10 / 11 Setup (64-bit)**: `DIPRecover-Setup-v5.0.0.exe`
- **Windows Portable (Chạy từ USB)**: `DIPRecover-Portable-Win64.zip`
- **macOS Apple Silicon (M1–M4)**: `DIPRecover-macOS-arm64.dmg`
- **macOS Intel (x86_64)**: `DIPRecover-macOS-x86_64.dmg`
