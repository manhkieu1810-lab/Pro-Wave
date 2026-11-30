# Pro Wave: phần mới thêm

## Zoom
| Thao tác | Tác dụng |
|---|---|
| Ctrl + lăn chuột | Zoom ngang tại vị trí con trỏ (vùng Tracks và Piano Roll) |
| Alt + lăn chuột | Zoom dọc: chiều cao track / phím piano |
| Shift + lăn chuột | Cuộn ngang |
| + / - | Zoom vùng Tracks |
| Z | Zoom vừa cả bài |

## Phím tắt
Các phím sửa region không hoạt động khi chuột đang ở trong Piano Roll.

| Phím | Tác dụng |
|---|---|
| Space | Phát / dừng (có sẵn) |
| Home / End | Về đầu / cuối bài |
| Ctrl+C / X / V | Chép / cắt / dán region (dán tại đầu phát) |
| Ctrl+D | Nhân đôi region (giống Ctrl+R) |
| Ctrl+E | Cắt region tại đầu phát |
| Ctrl+J | Nối region |
| Ctrl+A | Chọn tất cả region |
| Delete | Xóa (có sẵn) |
| Ctrl+Z / Ctrl+Y | Hoàn tác / làm lại (có sẵn) |
| L | Bật/tắt lặp (cycle) |
| R | Bật/tắt ghi âm |
| M / S | Mute / Solo track đang chọn |
| Alt + mũi tên lên / xuống | Nâng / hạ tone region audio đang chọn, mỗi lần 1 nửa cung |

Khi Musical Typing đang mở (Ctrl+K), các phím chữ dùng để chơi nốt.

## Chỉnh tone audio
Chọn region audio, mở Inspector (phím I), kéo ô **Transpose** (-24 đến +24 nửa cung).
Độ dài giữ nguyên, file gốc không bị sửa. Tone được xử lý nền nên cần chờ một chút.
Region đã đổi tone vẫn cắt và nối được.
Các chỉnh audio có sẵn ở cùng chỗ: Gain, Fade In/Out, Curve, Reverse, X-Fade.

## Build trên Windows
1. Cài Rust từ https://rustup.rs (chấp nhận cài Visual Studio C++ Build Tools).
2. Giải nén mã nguồn, mở terminal trong thư mục đó.
3. Chạy: `cargo build --release -p prowave-app`
4. Chương trình nằm ở `target\release\prowave.exe`.

Hoặc dùng GitHub: tạo fork, đẩy mã đã sửa lên, vào tab Actions, chọn "Release builds", bấm "Run workflow"
rồi tải file Windows ở phần Artifacts.

Dự án dùng giấy phép GPL-3.0-or-later: nếu chia sẻ bản đã sửa, phải kèm mã nguồn theo cùng giấy phép.
