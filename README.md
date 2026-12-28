# Windows on Pearl — Windows ARM64 Native Port

![Platform](https://img.shields.io/badge/Platform-ARM64-blue)
![Device](https://img.shields.io/badge/Device-Redmi%20Note%2012T%20Pro-orange)
![Firmware](https://img.shields.io/badge/Firmware-EDK2-purple)
![Milestone](https://img.shields.io/badge/Milestone-WoP--R304-blue)
![Status](https://img.shields.io/badge/Status-Experimental-yellow)

> **Cập nhật lần cuối:** 29/12/2026 (UTC+7)    
> **Maintainer:** [quangkyad](https://github.com/quangkyad)  
> **Trạng thái:** Nghiên cứu và phát triển

## 1. Giới thiệu

Windows on Pearl (WoP) là dự án nghiên cứu khả năng khởi động Windows ARM64 trực tiếp trên Xiaomi Redmi Note 12T Pro (codename **pearl**), sử dụng nền tảng MediaTek Dimensity 8200-Ultra.

Mục tiêu là xây dựng chuỗi khởi động UEFI, mô tả phần cứng ACPI và các driver ARM64 cần thiết để Windows có thể hoạt động trực tiếp trên SoC.

Đây là dự án cộng đồng độc lập, không phải bản Windows được Xiaomi, MediaTek hoặc Microsoft hỗ trợ chính thức.

## 2. Thiết bị mục tiêu

| Thành phần | Thông tin |
|---|---|
| Thiết bị | Xiaomi Redmi Note 12T Pro |
| Codename | pearl |
| SoC | MediaTek Dimensity 8200-Ultra (MT6896) |
| Kiến trúc | AArch64 / ARM64 |
| GPU | Arm Mali-G610 MC6 |
| Bộ nhớ lưu trữ | UFS |
| Firmware thử nghiệm | EDK2 / UEFI |
| Hệ điều hành nghiên cứu | Windows ARM64 |
| Mốc WinPE | Nhánh build 26100 |

## 3. Tiến độ tổng quan

Ký hiệu: ✅ Đã xác nhận hoạt động trong phạm vi thử nghiệm; 🟡 Đã phát triển hoặc hoạt động một phần; 🔴 Chưa hoạt động ổn định hoặc chưa xác nhận; ⚪ Kế hoạch.

| Hạng mục | Trạng thái | Ghi chú |
|---|---|---|
| EDK2 / UEFI | ✅ | Đã khởi động trên thiết bị thật |
| WinPE ARM64 | ✅ | Chạy được mã chẩn đoán trong môi trường Windows |
| Khởi động Windows cơ bản | ✅ | Vào giao diện CMD |
| UFS trong WinPE | 🟡 | Đã xác nhận đường dẫn lưu/đọc lại báo cáo; chưa chứng minh toàn bộ chức năng lưu trữ |
| Logical drives / volume | 🟡 | WinPE nhận các ổ logic; cần xác minh ánh xạ và mount ổ đích |
| ACPI | 🟡 | Đọc được FACP, APIC, DSDT, SSDT; chưa hoàn thiện mô tả thiết bị |
| CPU / SMP | 🟡 | Hiện tại chỉ nhận 1 CPU chưa rõ lý do |
| USB xHCI | 🟡 | Có kết quả phục hồi controller ở giai đoạn UEFI; chưa xác nhận USB hoạt động trong Windows |
| Windows Desktop native | 🔴 | Chưa khởi động ổn định |
| Màn hình / GOP / WDDM | 🟡 | Chưa ổn định thiếu driver cảm ứng |
| USB OTG / bàn phím / chuột | 🔴 | Chưa xác nhận hoạt động trong Windows |
| Wi-Fi | 🟡 | Chưa hoạt động |
| GPU acceleration | ⚪ | Chưa có driver WDDM hoạt động được xác nhận |
| Audio / Bluetooth / modem | ⚪ | Chưa xác nhận |
| Pin, sạc, quản lý nguồn | ⚪ | Cần phát triển và kiểm thử |


## 4. Những kết quả đã đạt được

### 4.1. UEFI và môi trường khởi động

- Khởi động EDK2 trên phần cứng pearl.
- Phát triển các bản firmware và ứng dụng EFI phục vụ kiểm tra từng giai đoạn.
- Nghiên cứu ánh xạ MMIO, DMA, bộ nhớ và giao tiếp UFS trong UEFI.
- Xây dựng quy trình kiểm tra firmware volume, module PE/COFF và tính toàn vẹn của bản build.
- Sử dụng log chẩn đoán để phân biệt lỗi firmware với lỗi Windows kernel và driver.

### 4.2. Windows PE ARM64

WinPE đã vượt qua giai đoạn chỉ quan sát màn hình khởi động: chương trình chẩn đoán ARM64 có thể thực thi và tạo báo cáo hệ thống.

Môi trường đang nghiên cứu thuộc nhánh Windows build 26100. Các bản WIM tham chiếu có revision khác nhau; cần kiểm tra tương thích trước khi tích hợp thành phần hệ thống.

### 4.3. UFS và lưu trữ native

- Các thành phần storufs, disk, partmgr, volmgr, mountmgr và Ntfs có thể được truy vấn.
- WinPE ghi nhận logical drives và volume đích ở trạng thái online.

### 4. ACPI và CPU

Đã đọc được các bảng ACPI FACP, APIC, DSDT và SSDT từ môi trường Windows. Việc này cung cấp nền tảng để nghiên cứu nhận diện thiết bị, tài nguyên MMIO, interrupt và quản lý nguồn.

WinPE hiện báo 1 CPU / 1 group. Việc đưa toàn bộ nhân CPU vào hoạt động và kiểm tra ổn định SMP vẫn theo.


## 5

### Giai đoạn A — Hoàn thiện nền tảng ✅

- [x] Khởi động EDK2 trên thiết bị thật.
- [x] Thực thi chương trình chẩn đoán Windows ARM64.

### Giai đoạn B — Windows ARM64 native 🔵

- [ ] Khởi động Windows đầy đủ từ UFS.
- [ ] Xác nhận desktop và giao diện đăng nhập.
- [ ] Hoàn thiện ACPI và hỗ trợ đa nhân.
- [ ] Kiểm thử reboot, shutdown và khởi động lặp lại.

### Giai đoạn C — Driver và ngoại vi 🔴
- [ ] USB xHCI, OTG, bàn phím và chuột.
- [ ] Wi-Fi tối thiểu và SSH.
- [ ] Màn hình, cảm ứng và GPU.
- [ ] Âm thanh, Bluetooth và các cảm biến.
- [ ] Pin, sạc, nhiệt độ và quản lý nguồn.
- [ ] Đánh giá khả năng hỗ trợ modem, camera và APU/NPU.

### Giai đoạn D — Bản phát hành ổn định 🔴

- [ ] Phát hành bản thử nghiệm công khai khi đủ điều kiện an toàn.


## 10. Cài đặt và phát hành

Hiện chưa có hướng dẫn cài đặt Windows hoàn chỉnh được xác nhận an toàn cho người dùng phổ thông. Repository này trước mắt đóng vai trò công bố tiến độ và tài liệu nghiên cứu; không nên coi README là bằng chứng toàn bộ mã nguồn, firmware hoặc driver đã được phát hành.

**Cảnh báo:** Thử nghiệm firmware, bootloader và phân vùng có thể gây mất dữ liệu, mất khả năng khởi động hoặc hỏng thiết bị. Không flash bản build không rõ nguồn gốc hoặc không đúng codename.

## 11. Đóng góp

Các đóng góp hữu ích gồm nghiên cứu EDK2/ACPI trên MediaTek, driver lưu trữ Windows ARM64, USB xHCI, đồ họa, mạng và phân tích log. Khi báo lỗi, vui lòng cung cấp phiên bản WoP, thiết bị, giai đoạn boot, kết quả mong đợi, kết quả thực tế và log đã loại bỏ thông tin cá nhân.

- [Issues](https://github.com/quangkyad/Windows-port-Pearl/issues)
- [Pull requests](https://github.com/quangkyad/Windows-port-Pearl/pulls)
- [Releases](https://github.com/quangkyad/Windows-port-Pearl/releases)

## 12. Tài liệu tham khảo và bản quyền
- [Microsoft Windows Driver documentation](https://learn.microsoft.com/en-us/windows-hardware/drivers/)
- [Windows PE documentation](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/winpe-intro)

Windows và các thành phần Microsoft thuộc quyền sở hữu của các bên tương ứng. Mã nguồn, firmware và driver bên thứ ba tuân theo giấy phép riêng. Giấy phép của mã nguồn do dự án phát triển sẽ được công bố khi có quyết định chính thức; không mặc định toàn bộ repository được cấp phép MIT hay GPL.


**Last updated: 2026-12-29 ·**
