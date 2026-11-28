# 05. Xử lý lỗi (các lỗi đã gặp thật)

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| "Chrome hồ sơ tự động đã mở sẵn hoặc không chạy được" | Cửa sổ Chrome lúc chạy `login` chưa đóng hẳn | Đóng mọi cửa sổ của Chrome đó; nếu Chrome chạy nền, bấm biểu tượng Chrome ở khay hệ thống rồi chọn Exit |
| "Trang yêu cầu đăng nhập" | Profile chưa đăng nhập trang đó | Chạy `login --site <trang>` |
| "DỪNG: Trang đang hỏi xác minh" | Trang nghi là máy | Xem [docs/03](03_vi-sao-bi-chan.md); không chạy lặp lại |
| "Access is denied" ở `%LOCALAPPDATA%\browser-own-profile` | Lệnh chạy trong sandbox của AI, không được ghi ra ngoài thư mục làm việc | Chạy lệnh trên PowerShell/CMD của máy, hoặc cho phép AI chạy lệnh đó ngoài sandbox |
| Gõ lệnh tắt (ví dụ `browser-work`) báo không nhận diện | `%USERPROFILE%\.local\bin` chưa nằm trong User `PATH` | Thêm vào `PATH` (xem [docs/02](02_chon-profile.md)), mở lại terminal |
| `doctor` in sai thư mục `Chrome riêng:` | Lệnh tắt đặt sai `BOK_PROFILE` | Sửa dòng `set "BOK_PROFILE=..."` trong file `.cmd` và `.bat` của lệnh tắt |
| "Không tách được dòng nào", có file `-raw.txt` | Trang đổi bố cục | Đọc file raw, sửa mốc trong `browser_kit/parse.py`, thêm mẫu vào test |
| "phần tử đang bị thứ khác che" ở nút Post của Facebook | Chú thích nổi (tooltip) do con trỏ ảo đang nằm trên một biểu tượng | Đã xử lý: công cụ dời con trỏ ra góc rồi kiểm tra lại. Bài không bị đăng khi gặp lỗi này |
| Bấm không ăn, báo hết thời gian chờ | Tab nằm nền không vẽ lại | Đã xử lý trong `worker.py` (giả lập tab đang được chọn); nếu vẫn gặp, báo lại kèm trang |

## Những recipe chưa chạy thật

`tiktok-post` đã chạy thật tới nút Post ngày 12/10/2026 (ô mô tả của TikTok Studio là `combobox`, được điền sẵn tên file). `facebook-post` đã **đăng thật** một bài kèm ảnh (Chrome riêng, đã đăng nhập). `tiktok-post` chưa bấm đăng thật lần nào. Lần đầu dùng:

1. Chạy, đến bước hỏi "Bấm nút 'Post'?" thì gõ **không** để xem các bước trước có đúng không.
2. Đúng hết thì chạy lại và gõ **có**.
3. Báo lại chỗ sai (tên nút khác, không thấy ô mô tả...) để sửa recipe.
