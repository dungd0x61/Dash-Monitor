<div align="center">

**🇻🇳 Tiếng Việt** · [🇬🇧 English](README.en.md)

<img src="docs/logo.png" width="112" alt="DashMonitor">

# DashMonitor

### ⚡ Gọn nhẹ · Một màn hình · Đủ thông tin

**Theo dõi nhiệt độ, tải, quạt và ổ đĩa trên Windows**

[![Phiên bản](https://img.shields.io/github/v/release/dunghkjhhlkk1/Dash-Monitor?label=phi%C3%AAn%20b%E1%BA%A3n&color=0d9488)](https://github.com/dunghkjhhlkk1/Dash-Monitor/releases/latest)
[![Lượt tải](https://img.shields.io/github/downloads/dunghkjhhlkk1/Dash-Monitor/total?label=l%C6%B0%E1%BB%A3t%20t%E1%BA%A3i&color=2dd4bf)](https://github.com/dunghkjhhlkk1/Dash-Monitor/releases)
![Windows](https://img.shields.io/badge/Windows-64--bit-1d4ed8)

<img src="docs/pulse.svg" width="880" alt="">

## [⬇️ Tải bản mới nhất](https://github.com/dunghkjhhlkk1/Dash-Monitor/releases/latest)

Giải nén rồi chạy `DashMonitor.exe`, không cần bộ cài.

<img src="docs/demo.gif" width="880" alt="DashMonitor">

<sub>Ảnh chụp bản 1.3.0 (sắp phát hành) với dữ liệu mẫu. Bản tải hiện tại là 1.1.1, giao diện có khác.</sub>

</div>

## ⚡ Vì sao chọn DashMonitor?

- 🪶 **Gọn nhẹ:** viết bằng Rust, file tải vài MB
- 👀 **Nhìn một lần là đủ:** các thông số chính nằm trên một màn hình
- 🔔 **Báo sớm:** cảnh báo khi máy quá nóng, RAM hoặc ổ đĩa sắp đầy

## ✨ Chức năng

| | |
|---|---|
| 🌡️ **Nhiệt độ** | CPU, GPU, bo mạch chủ, ổ cứng (tùy phần cứng hỗ trợ) |
| 📈 **Biểu đồ** | Diễn biến trực tiếp của CPU, RAM, GPU |
| 💾 **Ổ đĩa** | Dung lượng, tốc độ đọc/ghi, sức khỏe SSD |
| 🌀 **Quạt** | Chỉnh tốc độ nếu bo mạch hỗ trợ |
| 📌 **Khay hệ thống** | Rê chuột vào biểu tượng để xem nhanh |
| 🪟 **Windows** | Khởi động cùng máy, toàn màn hình (F11) |
| 🌗 **Nền sáng / tối** | Từ bản 1.3.0 |
| 🧰 **Tự cài thành phần thiếu** | Từ bản 1.3.0 |

## 🌗 Nền tối và nền sáng

Có từ bản 1.3.0 (sắp phát hành).

| Tối | Sáng |
|:---:|:---:|
| <img src="docs/toi.png" width="430" alt="Tối"> | <img src="docs/sang.png" width="430" alt="Sáng"> |

## 🚀 Cài đặt

1. Thoát bản cũ, giải nén file zip vào thư mục mới.
2. Chạy `DashMonitor.exe` và chấp nhận yêu cầu quyền quản trị.
3. Nếu máy chưa có .NET 8 Runtime: bản 1.1.1 sẽ hỏi trước khi tải từ Microsoft. Từ bản 1.3.0, app tự cài ngầm .NET 8 và driver [PawnIO](https://github.com/namazso/PawnIO.Setup) (đọc nhiệt độ CPU, quạt). Cần có mạng.

## ⚠️ Lưu ý

- Nếu Windows hiện **"Windows protected your PC"**: bấm **More info** → **Run anyway** (app chưa được ký số).
- Chỉnh quạt quá thấp có thể làm máy nóng, hãy theo dõi nhiệt độ khi chỉnh.

## 📦 Thành phần bên thứ ba

- [LibreHardwareMonitorLib](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) (MPL-2.0)
- Be Vietnam Pro (SIL OFL 1.1)
- [Lucide](https://lucide.dev) (ISC)
