## 🚀 Bản Nâng Cấp DIPRecover Pro v4.5.0 — Chẩn Đoán S.M.A.R.T. Thật, Kiểm Tra MBR/GPT, Soi Sector Hex & Bản Portable Chạy Từ USB

Phiên bản **v4.5.0** bổ sung hàng loạt công cụ chẩn đoán phần cứng chuyên sâu cho kỹ thuật viên cứu dữ liệu và nâng cấp tính an toàn khi cứu ổ hệ thống:

### 🌟 Tính Năng Mới Nổi Bật trong v4.5.0:
1. **📦 Bản Windows Portable Chạy Ngay Từ USB (`DIPRecover-Portable-Win64.zip`)**:
   - Giải nén và chạy trực tiếp từ USB hoặc ổ đĩa ngoài **không cần cài đặt** — tránh tuyệt đối việc ghi đè dữ liệu mới lên ổ `C:` khi bạn cần cứu tệp vừa lỡ tay xóa trên ổ hệ thống.

2. **🩺 Đọc Thông Số S.M.A.R.T. Phần Cứng Thật (Nhiệt Độ, Giờ Chạy, Hao Mòn SSD)**:
   - Hỗ trợ đọc trực tiếp từ Storage Reliability Counter / ATA S.M.A.R.T. (Windows) và Apple NVMe `IOKit` (macOS):
     - 🌡️ **Nhiệt độ thực tế & Ngưỡng nhiệt tối đa (°C)**
     - ⏱️ **Số giờ đã hoạt động (Power-On Hours)**
     - 🔋 **% Độ bền / Hao mòn còn lại của SSD NVMe/SATA** (hoặc RPM với HDD)
     - 🛡️ **Số lỗi đọc / Reallocated Sectors cảnh báo sớm nguy cơ chết ổ**

3. **🛡️ Kiểm Tra Nhanh Sức Khỏe Bảng Phân Vùng (MBR / GPT Health Check)**:
   - Kiểm tra 100% Read-Only chữ ký `0x55AA`, bảng phân vùng MBR, kiểm định **Primary & Backup GPT Header CRC32**, **Partition Array CRC32**, phát hiện phân vùng chồng chéo, phân vùng vượt dung lượng đĩa hoặc phân vùng bị mã hóa **BitLocker (`-FVE-FS-`)**.

4. **🔬 Trình Soi Sector Hex Trực Tiếp (`Sector Viewer` theo `LBA` / Offset)**:
   - Nhập trực tiếp `LBA` (`LBA 0`, `LBA 2048`...), địa chỉ `0xHex` hoặc byte offset thập phân để soi từng khối `512 B` / `4096 B`.
   - Tự động phân tích nhận diện dấu hiệu **thẻ nhớ lỗi NAND (`FF FF`), vùng trống đã TRIM (`00 00`), GPT Header, NTFS/exFAT/FAT32 Boot, BitLocker, hoặc header Ảnh RAW / Video**.

---

### 📦 Tệp Cài Đặt Chính Thức v4.5.0:
- **Windows 10 / 11 Setup (64-bit)**: `DIPRecover-Setup-v4.5.0.exe` (Bộ cài Inno Setup 6, hỗ trợ tự nâng cấp 1 chạm)
- **Windows Portable (Chạy từ USB)**: `DIPRecover-Portable-Win64.zip` (Không cần cài đặt)
- **macOS Apple Silicon (M1–M4)**: `DIPRecover-macOS-arm64.dmg`
- **macOS Intel (x86_64)**: `DIPRecover-macOS-x86_64.dmg`
