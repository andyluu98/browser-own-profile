# 02. Chrome profile riêng: mỗi thương hiệu, mỗi kênh một profile

Profile là "một người dùng" trong Chrome: chứa cookie, phiên đăng nhập, lịch sử. Bộ công cụ **chỉ điều khiển Chrome profile riêng**, không bao giờ nối vào Chrome chính anh/chị dùng hằng ngày.

| | Chrome profile riêng |
|---|---|
| Thư mục | `%LOCALAPPDATA%\browser-own-profile\<tên profile>` (mặc định `chrome`) |
| Đăng nhập | Một lần bằng lệnh `login --site <trang>`, sau đó dùng lâu dài |
| Hỏi "Allow remote debugging?" | Không |
| Cần bật `chrome://inspect/#remote-debugging` | Không |
| Tài khoản cá nhân (Gmail, ngân hàng trên Chrome chính) | Không nằm trong profile này, công cụ không chạm tới |

Từ Chrome 136, Chrome khóa việc điều khiển thư mục dữ liệu mặc định để chống đánh cắp cookie; muốn điều khiển Chrome chính phải bật remote debugging và bấm Allow mỗi lần chạy. Bộ công cụ đã bỏ hẳn cách đó (cờ `--main` cũ) từ 28/11/2026.

## Chọn profile bằng biến `BOK_PROFILE`

Biến `BOK_PROFILE` trỏ tới thư mục profile. Không đặt biến thì dùng profile mặc định `%LOCALAPPDATA%\browser-own-profile\chrome`.

Cách gọn nhất: mỗi thương hiệu hoặc kênh một **lệnh tắt toàn cục**, đặt trong `%USERPROFILE%\.local\bin` (thư mục này phải nằm trong User `PATH`). Ví dụ `browser-work.cmd` (tạo thêm `browser-work.bat` cùng nội dung):

```bat
@echo off
setlocal
set "BOK_PROFILE=%LOCALAPPDATA%\browser-own-profile\chrome-work"
"<đường dẫn repo>\run.bat" %*
```

Sau đó gọi từ bất kỳ đâu:

```bat
browser-work doctor
browser-work login --site google
browser-work check --site google
```

`doctor` phải in đúng dòng `Chrome riêng: ...\browser-own-profile\chrome-work` và kết thúc bằng `SẴN SÀNG`. Các profile tách biệt nhau, không lẫn phiên đăng nhập.

Hướng dẫn đầy đủ từng bước, có sẵn prompt giao cho AI tự cài: [06_huong-dan-cai-dat-profile-rieng-antigravity.html](06_huong-dan-cai-dat-profile-rieng-antigravity.html).

## Đăng nhập lần đầu

1. Chạy `<lệnh tắt> login --site google` trực tiếp trên máy (Win + R hoặc PowerShell). Không chạy từ khung lệnh tự động của AI: cửa sổ Chrome con có thể bị đóng khi lệnh kết thúc.
2. Đăng nhập tài khoản cần dùng, mở thêm tab để đăng nhập các trang khác (Facebook, TikTok Studio, Instagram, Shopee).
3. **Đóng hẳn** cửa sổ Chrome đó (kể cả biểu tượng Chrome ở khay hệ thống, chọn Exit).
4. Chạy `<lệnh tắt> check --site google`: Chrome riêng tự mở, in tiêu đề trang và các nút nhìn thấy rồi tự đóng, không hỏi Allow.

## Kết quả thử thật

| Việc | Chrome profile riêng |
|---|---|
| Shopee tìm sản phẩm | Chạy được sau khi `login --site shopee` (12/10/2026) |
| TikTok Studio đi tới nút Post | Chạy được, không captcha (12/10/2026) |
| Facebook đăng bài kèm ảnh | **Đã đăng thật** (12/10/2026) |
| TikTok đọc bình luận một video | Profile mới bị captcha kéo thanh trượt, lần sau khung bình luận trống (12/10/2026). Profile đã đăng nhập TikTok và dùng một thời gian thì khả năng đọc được cao hơn; chưa thử lại |

Cửa sổ Chrome dùng profile nào thì phải **đóng hẳn** trước khi chạy lệnh trên profile đó.
