# Windows on Pearl — Windows ARM64 Native Port

![Platform](https://img.shields.io/badge/Platform-ARM64-blue)
![Device](https://img.shields.io/badge/Device-Redmi%20Note%2012T%20Pro-orange)
![Firmware](https://img.shields.io/badge/Firmware-EDK2-purple)
![Milestone](https://img.shields.io/badge/Milestone-WoP--R304-blue)
![Status](https://img.shields.io/badge/Status-Experimental-yellow)

> **Cập nhật lần cuối:** 29/12/2026 (UTC+7)  
> **Mốc phát triển:** WoP-R304  
> **Maintainer:** [quangkyad](https://github.com/quangkyad)  
> **Trạng thái:** Nghiên cứu và phát triển trên phần cứng thật — chưa sẵn sàng sử dụng hằng ngày.

## 1. Giới thiệu

Windows on Pearl (WoP) là dự án nghiên cứu khả năng khởi động và vận hành Microsoft Windows ARM64 trực tiếp trên Xiaomi Redmi Note 12T Pro (codename **pearl**), sử dụng nền tảng MediaTek Dimensity 8200-Ultra.

Mục tiêu là xây dựng chuỗi khởi động UEFI, mô tả phần cứng ACPI và các driver ARM64 cần thiết để Windows có thể hoạt động trực tiếp trên SoC, không phụ thuộc vào Android, QEMU hay máy ảo. Dự án tận dụng kinh nghiệm từ quá trình chạy Ubuntu native trên pearl để nghiên cứu phần cứng, bộ nhớ, nguồn, ngắt và các bộ điều khiển ngoại vi.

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
| Hệ điều hành nghiên cứu | Windows ARM64, Windows PE ARM64 |
| Môi trường tham chiếu | Ubuntu 24.04 LTS native, Android/Termux |
| Mốc WinPE | Nhánh build 26100 |

## 3. Tiến độ tổng quan

Ký hiệu: ✅ Đã xác nhận hoạt động trong phạm vi thử nghiệm; 🟡 Đã phát triển hoặc hoạt động một phần; 🔴 Chưa hoạt động ổn định hoặc chưa xác nhận; ⚪ Kế hoạch.

| Hạng mục | Trạng thái | Ghi chú |
|---|---|---|
| EDK2 / UEFI | ✅ | Đã khởi động trên thiết bị thật |
| WinPE ARM64 | ✅ | Chạy được mã chẩn đoán trong môi trường Windows |
| Ứng dụng chẩn đoán ARM64 | ✅ | Thu thập thông tin hệ thống và lưu báo cáo |
| UFS trong WinPE | 🟡 | Đã xác nhận đường dẫn lưu/đọc lại báo cáo; chưa chứng minh toàn bộ chức năng lưu trữ |
| PearlUFS | 🟡 | Driver boot-start đã được tích hợp và truy vấn dịch vụ |
| Logical drives / volume | 🟡 | WinPE nhận các ổ logic; cần xác minh ánh xạ và mount ổ đích |
| ACPI | 🟡 | Đọc được FACP, APIC, DSDT, SSDT; chưa hoàn thiện mô tả thiết bị |
| CPU / SMP | 🟡 | Probe hiện báo 1 CPU / 1 group; chưa xác nhận đầy đủ đa nhân |
| USB xHCI | 🟡 | Có kết quả phục hồi controller ở giai đoạn UEFI; chưa xác nhận USB hoạt động trong Windows |
| DISM | 🟡 | Đã nghiên cứu bộ thành phần; lần thử R304 chưa thực thi thành công |
| Windows Desktop native | 🔴 | Chưa khởi động ổn định; từng gặp INACCESSIBLE_BOOT_DEVICE (0x7B) |
| Màn hình / GOP / WDDM | 🟡 | Đã thử nghiệm nhiều phương án; chưa xác nhận desktop hiển thị |
| USB OTG / bàn phím / chuột | 🔴 | Chưa xác nhận hoạt động trong Windows |
| Wi-Fi | 🟡 | Đang nghiên cứu từ nguồn và firmware Ubuntu; chưa hoạt động trong Windows |
| SSH / điều khiển từ xa | ⚪ | Mục tiêu kết nối mạng tối thiểu để chẩn đoán |
| Touchscreen | ⚪ | Chưa xác nhận |
| GPU acceleration | ⚪ | Chưa có driver WDDM hoạt động được xác nhận |
| Audio / Bluetooth / modem | ⚪ | Chưa xác nhận |
| Pin, sạc, quản lý nguồn | ⚪ | Cần phát triển và kiểm thử |

## 4. Kiến trúc dự án

```mermaid
flowchart TD
    A[MediaTek ARM64 hardware] --> B[Boot chain]
    B --> C[EDK2 UEFI]
    C --> D[ACPI and UEFI protocols]
    D --> E[Windows Boot Manager]
    E --> F[Windows ARM64 kernel / WinPE]
    F --> G[PearlUFS and storage stack]
    F --> H[Diagnostic applications]
    G --> I[Target Windows volume]
    H --> J[Persistent diagnostic reports]
    I -. Future milestone .-> K[Windows Desktop]
```

Sơ đồ mô tả kiến trúc mục tiêu và đường dẫn chẩn đoán đang nghiên cứu, không khẳng định tất cả thành phần đã hoàn thiện.

## 5. Những kết quả đã đạt được

### 5.1. UEFI và môi trường khởi động

- Khởi động EDK2 trên phần cứng pearl.
- Phát triển các bản firmware và ứng dụng EFI phục vụ kiểm tra từng giai đoạn.
- Nghiên cứu ánh xạ MMIO, DMA, bộ nhớ và giao tiếp UFS trong UEFI.
- Xây dựng quy trình kiểm tra firmware volume, module PE/COFF và tính toàn vẹn của bản build.
- Sử dụng log chẩn đoán để phân biệt lỗi firmware với lỗi Windows kernel và driver.

### 5.2. Windows PE ARM64

WinPE đã vượt qua giai đoạn chỉ quan sát màn hình khởi động: chương trình chẩn đoán ARM64 có thể thực thi và tạo báo cáo hệ thống.

Môi trường đang nghiên cứu thuộc nhánh Windows build 26100. Các bản WIM tham chiếu có revision khác nhau; cần kiểm tra tương thích trước khi tích hợp thành phần hệ thống.

### 5.3. UFS và lưu trữ native

PearlUFS là hướng phát triển driver lưu trữ dành riêng cho nền tảng pearl.

Các kết quả R304:

- Dịch vụ PearlUFS được cấu hình boot-start (Start=0), nhóm SCSI Miniport.
- Có đường dẫn driver pearlufs.sys trong DriverStore.
- Truy vấn dịch vụ không trả lỗi (SERVICE_QUERY_ERROR=0).
- Các thành phần storufs, disk, partmgr, volmgr, mountmgr và Ntfs có thể được truy vấn.
- WinPE ghi nhận logical drives và volume đích ở trạng thái online.
- Báo cáo chẩn đoán 8.503 byte được lưu và đọc lại thành công trên UFS; CRC32: B035D4F8.

Các kết quả này xác nhận khả năng thực thi chẩn đoán và lưu báo cáo qua đường dẫn lưu trữ đã thử nghiệm. Chúng không tự chứng minh PearlUFS đã xử lý mọi yêu cầu I/O, hỗ trợ đầy đủ DMA, ghi sector thô hoặc có thể dùng làm boot disk Windows Desktop ổn định.

### 5.4. ACPI và CPU

Đã đọc được các bảng ACPI FACP, APIC, DSDT và SSDT từ môi trường Windows. Việc này cung cấp nền tảng để nghiên cứu nhận diện thiết bị, tài nguyên MMIO, interrupt và quản lý nguồn.

Probe R304 hiện báo 1 CPU / 1 group. Việc đưa toàn bộ nhân CPU vào hoạt động và kiểm tra ổn định SMP vẫn là mục tiêu tiếp theo.

### 5.5. USB

Các thử nghiệm firmware thuộc nhánh R240–R244 ghi nhận trạng thái R244_XHCI_RECOVERED và kết quả cài đặt giao diện firmware thành công. Đây là tiến bộ ở tầng controller/firmware, chưa phải bằng chứng USB HID, OTG hoặc thiết bị lưu trữ USB đã sử dụng được trong Windows.

### 5.6. Hiển thị

Các nhánh R161–R164 đã phát triển và thử nghiệm ứng dụng GDI, display, resolution và VGA probe. Các lần thử có ghi nhận hành vi tắt nguồn, nhưng màn hình vẫn có vấn đề hiển thị. Chưa xác nhận Windows Desktop, framebuffer ổn định hoặc tăng tốc đồ họa.

### 5.7. Wi-Fi và SSH

Đang nghiên cứu firmware, driver và mã nguồn Wi-Fi từ bản Ubuntu native đã hoạt động trên pearl. Mục tiêu trước mắt không phải hoàn thiện toàn bộ tính năng Wi-Fi, mà là có kết nối mạng tối thiểu và kênh SSH phục vụ chẩn đoán Windows.

Driver Linux không thể sử dụng trực tiếp như driver Windows; cần lớp driver tương thích với mô hình Windows và kiểm thử giao tiếp phần cứng.

## 6. Nhật ký phát triển

| Mốc | Nội dung |
|---|---|
| R10Dxx | Nghiên cứu EDK2, UFS, DMA và tính ổn định firmware |
| R161–R164 | Thử nghiệm GDI, display, resolution và VGA probe |
| R206 | Checkpoint phát triển và kiểm tra tiếp nối |
| R220 | Phát triển, đóng gói và kiểm tra hướng native UFS ARM64 |
| R240–R244 | Chẩn đoán USB xHCI và phục hồi controller ở firmware |
| R241-D51–D53 | Thu thập firmware, nguồn Wi-Fi và kernel tham chiếu Ubuntu |
| R292 | Checkpoint Windows native; lỗi boot disk 0x7B vẫn là vấn đề |
| R301–R303 | Chuẩn bị WinPE ARM64 và nghiên cứu tích hợp DISM |
| R304 | WinPE thực thi probe, nhận volume, lưu và đọc lại báo cáo UFS; DISM còn bị chặn ở bước tìm ký tự ổ đĩa |

Các mốc trên là nhật ký nghiên cứu chọn lọc, không phải danh sách bản phát hành công khai.

## 7. Vấn đề đang xử lý

### Ưu tiên P0 — DISM và ổ đích

R304 chưa chạy được DISM do dừng ở bước tìm ký tự ổ đĩa trống. Cần sửa logic nhận diện/gán drive letter, xác minh volume đích, sau đó thử inventory DISM trước khi thực hiện thao tác thay đổi image.

### Ưu tiên P0 — Windows native boot

Lỗi INACCESSIBLE_BOOT_DEVICE (0x7B) từng xuất hiện trong các lần boot Windows đầy đủ. Cần xác minh đường dẫn boot storage, cấu hình boot-critical driver, khả năng nhận diện phân vùng và hoạt động của storage stack trong giai đoạn kernel khởi động.

### Ưu tiên P1 — Độ ổn định UFS

Kiểm thử đọc lặp lại, checksum, timeout, reset controller, DMA và khả năng nhận diện phân vùng. Chỉ mở rộng sang kiểm thử ghi có kiểm soát sau khi xác minh an toàn dữ liệu.

### Ưu tiên P1 — USB, mạng và hiển thị

Hoàn thiện kênh nhập liệu và chẩn đoán từ xa để giảm phụ thuộc vào màn hình. Tiếp tục xác minh framebuffer, ACPI và driver đồ họa.

## 8. Roadmap

### Giai đoạn A — Hoàn thiện nền tảng WinPE
- [x] Khởi động EDK2 trên thiết bị thật.
- [x] Thực thi chương trình chẩn đoán Windows ARM64.
- [x] Lưu và đọc lại báo cáo chẩn đoán trên UFS.
- [ ] Hoàn thiện nhận diện và mount volume đích.
- [ ] Chạy DISM inventory thành công.
- [ ] Xác minh độ ổn định của storage stack.

### Giai đoạn B — Windows ARM64 native
- [ ] Khắc phục lỗi boot disk 0x7B.
- [ ] Khởi động Windows đầy đủ từ UFS.
- [ ] Xác nhận desktop và giao diện đăng nhập.
- [ ] Hoàn thiện ACPI và hỗ trợ đa nhân.
- [ ] Kiểm thử reboot, shutdown và khởi động lặp lại.

### Giai đoạn C — Driver và ngoại vi
- [ ] USB xHCI, OTG, bàn phím và chuột.
- [ ] Wi-Fi tối thiểu và SSH.
- [ ] Màn hình, cảm ứng và GPU.
- [ ] Âm thanh, Bluetooth và các cảm biến.
- [ ] Pin, sạc, nhiệt độ và quản lý nguồn.
- [ ] Đánh giá khả năng hỗ trợ modem, camera và APU/NPU.

### Giai đoạn D — Bản phát hành ổn định
- [ ] Quy trình build có thể tái lập.
- [ ] Kiểm tra checksum và tương thích trước khi cài đặt.
- [ ] Tài liệu sao lưu, phục hồi và xử lý lỗi.
- [ ] Bộ kiểm thử độ ổn định dài hạn.
- [ ] Phát hành bản thử nghiệm công khai khi đủ điều kiện an toàn.

Roadmap là mục tiêu nghiên cứu, không phải cam kết thời hạn hoặc bảo đảm mọi phần cứng sẽ được hỗ trợ.

## 9. Phương pháp phát triển và kiểm thử

Dự án ưu tiên thử nghiệm từng lớp: firmware → ACPI → WinPE → storage → Windows đầy đủ → ngoại vi. Mỗi bản build cần có định danh phiên bản, log, checksum và kết quả kiểm thử trên thiết bị thật.

Ưu tiên thao tác chỉ đọc trong giai đoạn chẩn đoán, tránh thay đổi GPT hoặc phân vùng không liên quan. Kết quả build thành công không đồng nghĩa driver hoạt động trên phần cứng. Kết quả trên Ubuntu cũng không đồng nghĩa Windows đã hỗ trợ thiết bị tương ứng.

## 10. Cài đặt và phát hành

Hiện chưa có hướng dẫn cài đặt Windows hoàn chỉnh được xác nhận an toàn cho người dùng phổ thông. Repository này trước mắt đóng vai trò công bố tiến độ và tài liệu nghiên cứu; không nên coi README là bằng chứng toàn bộ mã nguồn, firmware hoặc driver đã được phát hành.

**Cảnh báo:** Thử nghiệm firmware, bootloader và phân vùng có thể gây mất dữ liệu, mất khả năng khởi động hoặc hỏng thiết bị. Không flash bản build không rõ nguồn gốc hoặc không đúng codename.

## 11. Đóng góp

Các đóng góp hữu ích gồm nghiên cứu EDK2/ACPI trên MediaTek, driver lưu trữ Windows ARM64, USB xHCI, đồ họa, mạng và phân tích log. Khi báo lỗi, vui lòng cung cấp phiên bản WoP, thiết bị, giai đoạn boot, kết quả mong đợi, kết quả thực tế và log đã loại bỏ thông tin cá nhân.

- [Issues](https://github.com/quangkyad/Windows-port-Pearl/issues)
- [Pull requests](https://github.com/quangkyad/Windows-port-Pearl/pulls)
- [Releases](https://github.com/quangkyad/Windows-port-Pearl/releases)

## 12. Tài liệu tham khảo và bản quyền

- [TianoCore EDK II](https://github.com/tianocore/edk2)
- [EDK2 Xiaomi MediaTek MT6895 — CrackerCat](https://github.com/CrackerCat/EDK2-Xiaomi-MediaTek-MT6895)
- [Microsoft Windows Driver documentation](https://learn.microsoft.com/en-us/windows-hardware/drivers/)
- [Windows PE documentation](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/winpe-intro)

Windows và các thành phần Microsoft thuộc quyền sở hữu của các bên tương ứng. Mã nguồn, firmware và driver bên thứ ba tuân theo giấy phép riêng. Giấy phép của mã nguồn do dự án phát triển sẽ được công bố khi có quyết định chính thức; không mặc định toàn bộ repository được cấp phép MIT hay GPL.

---

## Current status — English summary

Windows on Pearl is an experimental native Windows ARM64 port for the Xiaomi Redmi Note 12T Pro (pearl). EDK2 boots on real hardware, and Windows PE ARM64 can execute diagnostic applications. At milestone R304, an 8,503-byte diagnostic report was successfully persisted and read back from UFS. Storage integration, drive-letter assignment, DISM execution, full Windows boot, display, USB and networking remain under development. A fully functional Windows desktop is not yet confirmed.

**Last updated: 2026-12-29 · WoP-R304**
