## 🛡️ Bản Nâng Cấp DIPRecover Pro v4.6.1 — Kiểm Tra Thẻ Thông Minh (Smart Card Check)

Phiên bản **v4.6.1** bổ sung công cụ **Kiểm tra thẻ thông minh (Smart Card Check)** chẩn đoán thẻ nhớ SD/CF/USB trong 2–5 giây trước khi cứu dữ liệu (100% Read-Only):

### 🌟 Tính Năng Mới Nổi Bật trong v4.6.1:
1. **🛡️ Chẩn Đoán Thẻ Nhớ 100% Read-Only Trong 2–5 Giây**:
   - **Kiểm tra Phần cứng & I/O**: Phát hiện khóa chống ghi `Write-Protected / LOCK` (`IOCTL_DISK_IS_WRITABLE`), đo tốc độ đọc mẫu, độ trễ (latency ms) và đếm lỗi đọc/bad sector tại ~24 điểm đầu–giữa–cuối thẻ.
   - **Chẩn đoán Hệ thống tệp & Rút nóng**: Kiểm tra cờ `Dirty Bit` trên `exFAT` (`VolumeFlags`) và `FAT32`, đối chiếu `Main Boot Sector` vs `Backup Boot Sector` (sector 12 exFAT / sector 6 FAT32) để xác định khả năng phục hồi cây thư mục gốc.
   - **Phát hiện Ẩn File & Dấu Vết Điện Thoại**: Tìm nhanh dấu vết cắm iPhone/Android/macOS (`Android`, `LOST.DIR`, `.Spotlight-V100`, `.Trashes`, `FOUND.000`) và bất thường ẩn thư mục `DCIM`.
   - **Nhận diện nhanh Máy Ảnh (Camera Profile)**: Gợi ý hãng máy ảnh (`Canon`, `Sony`, `Fujifilm`, `Nikon`, `DJI`, `GoPro`, `Panasonic`, `Olympus`) từ thư mục `DCIM` / header mẫu.

2. **🎯 Chấm Điểm 0–100 & Nút Hành Động 1-Click Tối Ưu**:
   - Phân loại trạng thái rõ ràng (`HEALTHY`, `HOT_UNPLUG_OR_HIDDEN`, `FS_CORRUPTED_RAW`, `READ_ONLY_LOCKED`, `HARDWARE_WARNING`).
   - Tự đề xuất và nối thẳng 1 chạm sang **Mở nhanh Show Files**, **Quét ảnh/video máy ảnh**, hoặc **Sao lưu ảnh đĩa Byte-to-byte (.raw)** khi phát hiện lỗi phần cứng/bad sector.

---

### 📦 Tệp Cài Đặt Chính Thức v4.6.1:
- **Windows 10 / 11 Setup (64-bit)**: `DIPRecover-Setup-v4.6.1.exe`
- **Windows Portable (Chạy từ USB)**: `DIPRecover-Portable-Win64.zip`
- **macOS Apple Silicon (M1–M4)**: `DIPRecover-macOS-arm64.dmg`
- **macOS Intel (x86_64)**: `DIPRecover-macOS-x86_64.dmg`
