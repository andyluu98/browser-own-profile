---
name: browser-own-profile
description: Điều khiển Chrome profile riêng (đã đăng nhập sẵn, tách biệt Chrome chính, mỗi thương hiệu một profile) của người dùng qua browser-harness để đăng video lên TikTok Studio, đăng bài Facebook (chữ, kèm một ảnh), đọc sản phẩm bán chạy trên Shopee, đọc bình luận một video TikTok. Dùng khi người dùng gọi "browser-own-profile" hoặc muốn tự động đăng video vừa làm lên TikTok/Facebook của họ, hay lấy dữ liệu Shopee/TikTok bằng tài khoản của chính họ. Không lách captcha, không like/comment hàng loạt.
---

# browser-own-profile

## Chạy lệnh

Mọi lệnh chạy trên **Chrome profile riêng**, không bao giờ nối vào Chrome chính của người dùng (không remote debugging, không bảng Allow). Profile chọn bằng biến `BOK_PROFILE`; không đặt thì dùng `%LOCALAPPDATA%\browser-own-profile\chrome`.

Gọi lệnh theo thứ tự ưu tiên:

1. **Lệnh tắt của từng thương hiệu** trong `%USERPROFILE%\.local\bin` (ví dụ `browser-work`, `browser-ces`): mỗi lệnh đã đặt sẵn `BOK_PROFILE` của nó. Liệt kê thư mục đó để biết máy có những lệnh nào; người dùng nói rõ thương hiệu hoặc kênh thì gọi đúng lệnh đó, không rõ thì hỏi.
2. Lệnh chung `browser-own-profile <lệnh>` (profile mặc định) nếu có.
3. Không có lệnh tắt: `"<gốc plugin>\run.bat" <lệnh>` (macOS `run.sh`); gốc plugin là hai cấp trên thư mục skill này. Cần profile riêng thì đặt `BOK_PROFILE` trước khi gọi.

Chưa có profile cho thương hiệu người dùng cần: tạo lệnh tắt theo `docs/02_chon-profile.md` của plugin (hai file `.cmd` và `.bat`, đặt `BOK_PROFILE=%LOCALAPPDATA%\browser-own-profile\<tên thư mục>`), hỏi tên lệnh và tên thư mục trước khi tạo.

Môi trường Python, kết quả (`output\`) và nhật ký (`logs\`) nằm cố định ở `%LOCALAPPDATA%\browser-own-profile\`.

Lệnh `<lệnh tắt> doctor` phải in "SẴN SÀNG" và dòng `Chrome riêng:` đúng thư mục profile. Báo "CHƯA CÓ PYTHON" thì hướng dẫn người dùng cài Python 3.11+ (tick "Add python.exe to PATH"), rồi chạy lại.

## Bảng lệnh

| Người dùng muốn | Lệnh |
|---|---|
| Đăng video vừa làm lên TikTok | `<lệnh tắt> tiktok-post --video "<đường dẫn tuyệt đối .mp4>" --caption "..."` |
| Đăng bài Facebook (có thể kèm ảnh) | `<lệnh tắt> facebook-post --text "..." [--image "<đường dẫn ảnh>"]` |
| Đăng ảnh/video lên Instagram | `<lệnh tắt> instagram-post --media "<đường dẫn file>" --caption "..."` |
| Sản phẩm bán chạy Shopee | `<lệnh tắt> shopee --keyword "..." [--min 800000 --max 1200000] --limit 10` |
| Bình luận một video TikTok | `<lệnh tắt> tiktok-comments --url "<link>" --limit 30 [--an-ten]` |
| Thử mở một trang | `<lệnh tắt> check --site <tiktok, tiktok-studio, facebook, instagram, threads, shopee, google>` |
| Đăng nhập một trang | `<lệnh tắt> login --site <trang> --no-wait` |

Đường dẫn file luôn là đường dẫn tuyệt đối. Khoảng giá mơ hồ ("tầm 1 triệu"): tự chọn khoảng hợp lý và nói rõ.

## Quy trình

1. **Đăng nhập khi cần.** Lệnh báo "Trang yêu cầu đăng nhập" (hoặc không thấy ô chọn video, ô soạn bài vì chưa đăng nhập): chạy `<lệnh tắt> login --site <trang> --no-wait`, nhờ người dùng đăng nhập trong cửa sổ Chrome vừa mở rồi **đóng hẳn cửa sổ đó**, chờ họ báo xong, chạy lại việc lúc nãy. Cửa sổ mở từ khung lệnh của AI có thể tự đóng khi lệnh kết thúc; khi đó đưa người dùng đúng câu lệnh để tự chạy bằng Win + R hoặc PowerShell. Báo "Chrome hồ sơ tự động đã mở sẵn" nghĩa là cửa sổ chưa đóng hẳn (kể cả biểu tượng Chrome ở khay hệ thống, chọn Exit).
2. **Đăng bài luôn hỏi người dùng.** Lần chạy đầu không có `--yes`: lệnh đi tới nút Đăng rồi in "CẦN XÁC NHẬN" và không bấm. Hỏi người dùng trong chat, nêu rõ trang, nội dung hoặc caption, file. Họ đồng ý rõ ràng thì chạy lại **đúng lệnh đó** thêm `--yes`. Câu trả lời khác (im lặng, "chắc vậy", "để xem") là không. Không tự thêm `--yes`, không dùng một lần đồng ý cho bài khác.
3. **Báo kết quả** kèm đường dẫn file CSV hoặc file nhật ký mới nhất (dòng "Nhật ký: ..." cuối lệnh). Có lỗi thì đọc nhật ký trước khi đoán.

## Chrome profile riêng

- Chỉ dùng Chrome profile riêng; không đề nghị bật `chrome://inspect/#remote-debugging`, không nối vào Chrome chính (cách `--main` cũ đã bỏ ngày 28/11/2026).
- Đọc bình luận TikTok có thể bị trả khung trống với profile mới: báo người dùng, gợi ý đăng nhập TikTok trong profile đó và dùng một thời gian rồi thử lại.

## Ranh giới bắt buộc

- Lệnh báo **"DỪNG: Trang đang hỏi xác minh"**: dừng và báo người dùng. Không giải captcha, không chạy lại liên tục, không viết thêm code để né (giả chuột, giả dấu vân tay, đổi tài khoản).
- Không like hay comment hàng loạt, mỗi lần chạy một bài. Không tăng `LIMITS` trong `browser_kit/guard.py` khi chưa giải thích rủi ro.
- Không đọc, không gửi đi thư mục profile Chrome (chứa phiên đăng nhập).
- Không cài Playwright, Puppeteer hay thư viện điều khiển trình duyệt khác khi chưa hỏi.
- Skill `post-to-facebook` (Kimi WebBridge) là công cụ khác; chỉ dùng skill này khi người dùng gọi browser-own-profile hoặc cần các lệnh ở bảng trên.
