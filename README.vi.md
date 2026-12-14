# Mạch điều tốc quạt và phun sương siêu âm theo nhiệt độ

[English](README.md) · [Xem video hoạt động](https://www.youtube.com/watch?v=nQPNTrD4Em0) · [Ảnh chế tạo và lắp ráp](docs/prototype.md)

Hệ thống gồm ba bo mạch tương tự dùng chung nguồn 12 V DC. Nhánh quạt thay đổi độ rộng xung PWM theo nhiệt độ. Nhánh phun sương dùng mạch so sánh và rơ-le để bật đầu phun áp điện khi nhiệt độ đạt khoảng 51 °C.

| [▶ Xem video trên YouTube](https://www.youtube.com/watch?v=nQPNTrD4Em0) | [Các bo mạch sau khi hàn](docs/prototype.md) |
|:---:|:---:|
| [![Mặt trước sản phẩm](images/prototype.png)](https://www.youtube.com/watch?v=nQPNTrD4Em0) | ![Ba bo mạch và biến áp](images/boards.png) |

## Kết quả thực nghiệm của nhóm

Số liệu lấy từ mục 3.1, trang in 39 của báo cáo. Chưa có dữ liệu đo gốc để kiểm chứng độc lập.

| Đại lượng | Kết quả ghi nhận |
|---|---|
| Dải nhiệt độ điều tốc quạt | 25–45 °C |
| Công suất quạt tối đa | Khoảng 12 W |
| Ngưỡng bật phun sương | Khoảng 51 °C, mục tiêu 50 °C |
| Nguồn chung | 12 V DC, khoảng 1,4 A khi cả hai tải hoạt động tối đa |

Luồng gió làm sương phân tán nhanh và khó quan sát. Hai nhánh tải có độ sụt áp khác nhau nên việc chỉnh nguồn chung gặp khó khăn. [Kế hoạch đo bổ sung](docs/prototype.md) đề xuất cách đánh giá hai vấn đề này.

## Kiến trúc phần cứng

| Bo mạch | Đường tín hiệu | Dự án Proteus |
|---|---|---|
| [Điều tốc quạt](hardware/fan/README.md) | NTC → NE5534 → NE555 PWM → BD139 → quạt | [machquat_final](hardware/fan/machquat_final.pdsprj) |
| [Phun sương](hardware/mist/README.md) | NTC → LM358 → rơ-le → NE555 → IRFZ44N → đầu phun | [phunsuong_final](hardware/mist/phunsuong_final.pdsprj) |
| [Nguồn xung](hardware/supply/README.md) | AC hạ áp cách ly → cầu chỉnh lưu → lọc → LM2596 → 12 V DC | [machnguonxung_final](hardware/supply/machnguonxung_final.pdsprj) |

Tần số thiết kế của mạch kích đầu phun là **113 kHz**. Bo nguồn và bo phun sương mỗi bo dùng một cuộn cảm **L1 = 220 µH**. Cuộn cảm trên bo nguồn tích trữ năng lượng cho mạch hạ áp. Cuộn cảm trên bo phun sương thuộc tầng kích đầu phun áp điện.

## Xem thiết kế

Giải nén và mở từng tệp bằng Proteus Design Suite có hỗ trợ sơ đồ nguyên lý và PCB. Hệ thống không cần firmware. Bản sao đã đồng bộ giá trị L1, sửa nhãn J1 theo sơ đồ khối và loại mã khách hàng trong metadata. Xem [chi tiết bản phát hành](docs/prototype.md#design-files).

> **Đầu vào nguồn** — J1 trên bo nguồn nhận điện áp thứ cấp của biến áp cách ly. Báo cáo ghi 12 VAC. Tuyệt đối không đấu trực tiếp điện lưới vào J1. Kiểm tra lại biến áp và định mức linh kiện trước khi thử.

Đây là dự án nhóm. Đã kiểm tra cấu trúc tệp và nội dung nhãn. Chưa mở lại các bản sao trong Proteus, chạy DRC hoặc đo lại trên phần cứng.
