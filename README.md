# Gear Tray

App nhỏ ở khay Windows: báo pin chuột, bàn phím, tai nghe không dây; chỉnh DPI, đèn, EQ; xem nhiệt độ và tình trạng máy. Miễn phí, tiếng Việt.

### [⬇ Tải Gear Tray cho Windows](https://github.com/DuckAnh2511/gear-tray-app/releases/latest/download/GearTray.zip)

Windows 10/11 64-bit, khoảng 10 MB.

![Theme Bàn máy](anh/ban-may.png)

![Theme Thẻ tối](anh/the-toi.png)

Ảnh chụp với dữ liệu mẫu.

## Cài

1. Tải `GearTray.zip` ở trên, bấm chuột phải → **Extract All** để giải nén.
2. Mở thư mục vừa giải nén, chạy **Install.cmd**, bấm **Yes** khi Windows hỏi quyền admin.
3. Trình cài hỏi có cài thêm driver PawnIO không. Driver này để đọc nhiệt độ CPU và tốc độ quạt, bỏ qua vẫn dùng được phần còn lại.

App tự kiểm tra và cài bản mới. Tắt được ở **Cài đặt → Chung**.

**Windows cảnh báo khi mở?** App chưa có chữ ký số nên SmartScreen sẽ hỏi lại: bấm **More info → Run anyway** nếu bạn tải từ đúng trang này. Mã SHA-256 của từng bản nằm ở trang [Releases](https://github.com/DuckAnh2511/gear-tray-app/releases). Máy đang bật **Smart App Control** sẽ chặn hẳn app và không có nút bỏ qua. Đừng tắt lớp bảo vệ đó chỉ để chạy app này.

## Làm được gì

- **Pin:** hiện phần trăm ngay trên icon khay, lịch sử 7 ngày, ước tính còn bao nhiêu giờ, báo khi yếu.
- **Chuột Logitech và Razer:** DPI, tần số quét, đèn, tự đổi theo từng game.
- **Tai nghe:** pin từng tai của AirPods, chống ồn và EQ của Sony WH-1000XM5. EQ cho mọi loa và tai nghe cần cài thêm Equalizer APO.
- **Máy tính:** nhiệt độ, sức khoẻ ổ cứng, FPS khi chơi game (không chèn gì vào game), nhật ký rớt mạng, khám máy.
- **Đèn:** đồng bộ Skydimo, chuột Logitech và bàn phím Aula F75.
- **Khác:** macro, màn phụ, xem từ điện thoại trong cùng Wi-Fi, hai theme giao diện.

## Thiết bị hỗ trợ

| Đã thử trên máy thật | Làm theo tài liệu công khai, chưa thử hết |
|---|---|
| Logitech G Pro Wireless, Aula F75, Sony WH-1000XM5, AirPods | Chuột Razer và Logitech khác, ATK, VXE, VGN, MCHOSE, Ajazz, Akko, Zowie, SteelSeries, HyperX, Corsair, tay cầm Xbox / PS4 / PS5, Galaxy Buds, Skydimo, sạc CUKTECH 10 Ultra |

Thiết bị của bạn không hiện hoặc hiện sai? Vào **Cài đặt → Góp ý** trong app và ghi rõ tên, hãng.

## Quyền riêng tư

- Không cần tài khoản, không quảng cáo, không gửi thống kê sử dụng.
- App kết nối Internet để: kiểm tra bản mới trên GitHub, tải ảnh thiết bị từ trang của hãng, đo mạng. Tính năng nào cần thêm (Loa Google, EQ theo mẫu tai nghe, ghép sạc CUKTECH) thì chỉ kết nối khi bạn dùng tới.
- Góp ý chỉ gửi khi bạn bấm nút, và trang đó hiện đủ những gì sẽ gửi kèm.
- Cài đặt và lịch sử nằm trên máy bạn, trong thư mục `data` cạnh app.

## Gỡ

Trong app: **Cài đặt → Tắt hẳn Gear Tray**. Sau đó xoá tác vụ `GearTray` trong Task Scheduler, thư mục `%LOCALAPPDATA%\GearTray` và lối tắt trong Start Menu.

Hướng dẫn đầy đủ nằm trong `HUONG-DAN.txt`, phần mềm nguồn mở đã dùng nằm trong `THIRD-PARTY.txt`, đều có trong gói tải.

Gear Tray là app cá nhân, không liên quan tới Logitech, Razer, Sony, Apple hay các hãng được nhắc tên.
