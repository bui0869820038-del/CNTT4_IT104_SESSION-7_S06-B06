# Yêu cầu bạn Phương đã gửi cho trợ lý AI

Phương chép nguyên văn yêu cầu dưới đây vào một trợ lý AI, nhận về hai tệp `index.html` và `css/style.css` nằm cạnh tệp này. Nhóm, trang và mọi tên trong bài là hư cấu.

> Viết giúp mình trang giới thiệu cho nhóm "Chuyển Trọ Nhẹ" (nhóm sinh viên năm cuối nhận chuyển phòng trọ). Chỉ dùng HTML và một tệp CSS ngoài `css/style.css`, không JavaScript, không thư viện ngoài, chỉ Google Fonts. Không dùng `margin`, `width`, `height`, `display`, Flexbox. Trang có: tên nhóm và thanh điều hướng (Bảng giá, Cảm nhận, Liên hệ); khối tiêu đề lớn có hai nút "Đặt lịch chuyển" (nút chính) và "Xem bảng giá" (nút phụ); mục Bảng giá (ba dòng giá); mục Cảm nhận (một câu trích và tên người nói); mục Liên hệ (một câu có liên kết tới trang nhắn tin của nhóm, rồi nút chính "Đặt lịch chuyển" và nút phụ "Câu hỏi thường gặp"); chân trang. Đặt tên lớp tiếng Anh theo vai trò: `hero`, `hero-title`, `hero-subtitle`, `btn`, `btn-primary`, `btn-secondary`, `quote-card`, `quote-author`, `site-name`. Làm đúng bản thiết kế sau:

## Bản thiết kế của trang

| Tên màu | Mã | Dùng cho |
|---|---|---|
| Nền trang | `#f6faf8` | nền cả trang |
| Chữ chính | `#22302b` | chữ thân bài |
| Xanh rêu (màu chính) | `#1f5f4a` | tên nhóm, liên kết điều hướng, tiêu đề mục, nền khối tiêu đề lớn, chữ và viền nút phụ, viền trái khối trích dẫn |
| Trắng | `#ffffff` | chữ tiêu đề lớn, nền nút phụ |
| Xanh nhạt | `#d6efe6` | câu dẫn trong khối tiêu đề lớn |
| Cam nhấn | `#f2a541` | nền và viền nút chính |
| Chữ trên nền cam | `#2b1a0b` | chữ nút chính |
| Nền trích dẫn | `#e6f2ed` | nền khối trích dẫn |
| Chữ phụ | `#55635d` | tên người nói, chân trang |

Phông: Barlow (Google Fonts) độ đậm 400 và 700, danh sách dự phòng `'Barlow', Arial, sans-serif`.

| Thành phần | Yêu cầu |
|---|---|
| Thân trang | 16px, dòng cao 1.6, chữ chính, nền trang |
| Tên nhóm | 22px, 700, xanh rêu |
| Liên kết điều hướng | 700, bỏ gạch chân, xanh rêu |
| Tiêu đề mục | 24px, xanh rêu |
| Khối tiêu đề lớn | nền xanh rêu, đệm 36px trên dưới và 20px trái phải, bo góc 12px, căn giữa |
| Tiêu đề lớn | 30px, dòng cao 1.25, trắng |
| Câu dẫn | 18px, xanh nhạt |
| Nút (phần chung) | đệm 10px trên dưới và 20px trái phải, bo góc 24px, 700, bỏ gạch chân |
| Nút chính | nền cam nhấn, viền 2px nét liền cam nhấn, chữ trên nền cam |
| Nút phụ | nền trắng, viền 2px nét liền xanh rêu, chữ xanh rêu |
| Khối trích dẫn | nền trích dẫn, viền trái 5px nét liền xanh rêu, đệm 14px trên dưới và 20px trái phải, bo góc 6px, 19px |
| Tên người nói | 15px, 700, chữ phụ, căn phải |
| Liên kết trong câu của mục Liên hệ | vẫn có gạch chân để người đọc nhận ra là liên kết |
| Chân trang | 14px, chữ phụ |

Nút nào cũng trông giống nhau ở mọi nơi trên trang. Chữ trên mọi nền đạt tương phản từ 4,5 : 1.
