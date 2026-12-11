# Robotics Mini — Tài Liệu Kiến Trúc & Prototype Sản Phẩm

Thư mục này chứa bộ tài liệu trình bày và bản mẫu tương tác mô hình sản phẩm Robot AI (ESP32-S3):

- `index.html`: Tài liệu kiến trúc tổng thể, 6 sơ đồ luồng chi tiết (OTA 6 số, Hội thoại & MCP, Web Flasher, Gói cước & Dự phòng, VietQR/PayOS, Quên mật khẩu SMTP), lộ trình build 5 giai đoạn và định hướng mở rộng.
- `so-do-khoi.html`: Sơ đồ khối phân tầng từ trên xuống dưới (Màu Xanh Lá: hệ thống mình xây dựng & quản lý · Màu Đỏ: dịch vụ tích hợp từ bên ngoài & phần Firmware tách riêng), kèm bộ lọc theo từng luồng.
- `prototype.html`: Giao diện Web Prototype tương tác đầy đủ chức năng của một User (Dashboard kích hoạt mã 6 số, Console hội thoại & MCP, MCP ngoài & API Key, Web Flasher & Serial/HWTEST, Gói VIP VietQR & Đăng nhập/Quên mật khẩu SMTP).

## Ghi chú: Firmware Xiaozhi vs Server & LLM

- **Xiaozhi** (`78/xiaozhi-esp32`) là **firmware (phần mềm chạy trên chip ESP32-S3)**, không phải "bộ não AI" và robot cũng **không gọi lên server của Xiaozhi**. Firmware này giúp mạch biết kết nối Wi-Fi, thu âm micro, phát loa, hiển thị màn hình và kết nối về **Server của mình**.
- **Tại sao tách Firmware sang repo riêng?**: Vì mã nguồn C++ / ESP-IDF của Xiaozhi rất nặng và gắn với phần cứng. Tách riêng để đội nhúng làm việc độc lập; khi build xong chỉ xuất ra file **`.bin`** đưa lên kho lưu trữ (**MinIO**) để nạp qua USB (Web Flasher) hoặc cập nhật OTA.
- **Bộ não AI (LLM Cloud)** nằm ở tầng gọi API từ **Server của mình** (Groq, Gemini, Claude, OpenRouter qua Base URL + API Key), tách biệt hoàn toàn với firmware trên chip.
