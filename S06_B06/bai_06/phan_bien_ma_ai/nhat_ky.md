# Nhật ký giữ - sửa - loại bỏ: trang Chuyển Trọ Nhẹ

Họ tên: Bùi Nhật Minh
Lớp: CNTT04

## Nhật ký mã

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `font-family: 'Barlow', Arial, sans-serif` (`css/style.css`, dòng 4) | Giữ | Danh sách đúng bản thiết kế: Barlow, Arial, sans-serif | DevTools Computed ghi `Barlow, Arial, sans-serif`. Rendered Fonts của `h1`: Barlow / Barlow-Bold / Network resource (35 glyphs); nút chính: Barlow / Barlow-Bold / Network resource (15 glyphs). |
| `.hero-title` (`css/style.css`, dòng 36–40) | Sửa | Bỏ `!important`; giữ màu trắng theo thiết kế | Lần kiểm ban đầu script báo `!important` tại dòng 39; sau sửa script đạt 34/34. DevTools Computed: 30px, 700, line-height 37.5px, trắng. Rendered Fonts: Barlow-Bold, Network resource, 35 glyphs. |
| `.btn` (`css/style.css`, dòng 48–53) | Sửa | Bỏ `!important` khỏi `text-decoration`; để liên kết trong câu liên hệ có thể được gạch chân riêng | Lần kiểm ban đầu script báo `!important` tại dòng 52. Trong Styles của nút chính, `.btn` đặt `text-decoration: none`; gạch chân từ quy tắc liên kết mặc định bị gạch ngang. Sau sửa script đạt 34/34. |
| `.btn-primary` (`css/style.css`, dòng 55–59) | Sửa | Đổi chữ nút chính sang màu tối trong bản thiết kế để chữ trên nền cam đủ tương phản | DevTools Styles/Computed ghi chữ `#2b1a0b` (`rgb(43, 26, 11)`) trên nền `#f2a541` (`rgb(242, 165, 65)`). Tỷ lệ tính từ hai màu là 8.15:1; màu cũ trắng trên cam chỉ 2.05:1. |
| Liên kết câu liên hệ (`index.html`, dòng 49) và bộ chọn liên hệ (`css/style.css`, dòng 83–88) | Sửa | Dùng lớp `.contact-link` thay bộ chọn `#lien-he a`, để kiểu liên kết câu liên hệ không ghi đè màu nút trong cùng mục | Lần kiểm ban đầu script báo bộ chọn ID; sau sửa mục này đạt. Phân tích độ ưu tiên trong mã: bộ chọn ID cũ mạnh hơn `.btn-primary` và `.btn-secondary`. Styles hiện hiển thị quy tắc `.btn-primary` và `.btn` cho nút được chọn. |
| `.quote-card` và `.quote-author` (`css/style.css`, dòng 68–80) | Giữ | Nền, viền trái, khoảng đệm, cỡ chữ và màu chữ phụ đúng bảng thiết kế | CSS Validator: không lỗi. Tính từ mã màu: chữ trích dẫn trên `#e6f2ed` đạt 11.99:1; tên người nói trên nền trang đạt 5.99:1. |
| `nav a` (`css/style.css`, dòng 17–21) | Giữ | Trọng lượng 700, bỏ gạch chân và màu xanh rêu khớp thiết kế | Đối chiếu khai báo với `yeu_cau_gui_ai.md`; script đạt các mục cấu trúc, tên lớp và kiểu CSS. |
| `.contact-link` (`css/style.css`, dòng 84–88) | Sửa | Chỉ liên kết trong câu liên hệ có gạch chân; màu vẫn là xanh rêu | Bộ chọn lớp chỉ khớp liên kết trong câu liên hệ, không khớp các nút. Tỷ lệ chữ `#1f5f4a` trên nền `#f6faf8`, tính từ mã màu, là 7.14:1. |

## Công cụ nào thấy vấn đề nào

| Vấn đề | Script `kiem_tra.py` | Trình kiểm W3C | DevTools (Styles, Computed, tương phản, Rendered Fonts) | So với bản thiết kế |
|---|---|---|---|---|
| `!important` ở tiêu đề và nút | Lần đầu báo chưa đạt ở CSS dòng 39 và 52; sau sửa 34/34 | Không báo vì đây không phải lỗi cú pháp | Styles của `.hero-title` và `.btn` không còn `!important`; Computed của tiêu đề khớp 30px/700/37.5px | Responsive Preview 390 px: nội dung đọc được, nút nằm gọn trong khối tiêu đề, không thấy tràn ngang |
| Bộ chọn `#lien-he a` và màu nút ở mục Liên hệ | Lần đầu báo bộ chọn ID; sau sửa đạt | Không phát hiện độ ưu tiên làm ghi đè màu | Styles của nút chính cho thấy `.btn-primary` đặt màu chữ/nền, còn `.btn` đặt `text-decoration: none` | 390 px: các nút nằm trong khung nhìn; câu liên hệ giữ gạch chân |
| Tương phản chữ nút chính | Không kiểm tương phản | Không kiểm tương phản | Computed xác nhận `#2b1a0b` trên `#f2a541`; tỷ lệ tính từ hai màu là 8.15:1. Màu cũ trắng/cam là 2.05:1 | 390 px: chữ nút đọc được; màu theo bảng thiết kế |
| Cú pháp HTML | Các mục cấu trúc đạt | Nu HTML Checker 26.12.17 trả `messages: []` | Elements hiển thị đủ nội dung trang | 390 px: nội dung không mất câu |
| Cú pháp CSS | Các mục cú pháp đạt | W3C CSS Validator: “No Error Found” | Styles hiển thị quy tắc CSS đang áp dụng | 390 px: các khối nằm trong khung nhìn, trang cuộn dọc |
| Font thực tế | Kiểm tên Barlow khớp mã nhúng và có họ dự phòng | Không xác nhận font được vẽ | Computed ghi Barlow; Rendered Fonts ghi Barlow-Bold, nguồn Network resource (35 glyphs ở `h1`, 15 ở nút chính) | Barlow hiển thị trong Responsive Preview |
| Bố cục rộng | Không kiểm giao diện | Không kiểm giao diện | Responsive Preview đặt ở 1280 px | Toàn trang hiển thị trong khung responsive, không thấy tràn ngang |

## Việc dùng AI

- Tôi đã nhờ AI rà trang theo bản thiết kế, giải thích độ ưu tiên bộ chọn và kiểm tra tương phản.
- Tôi giữ đề xuất bỏ `!important`, thay bộ chọn ID bằng lớp riêng cho liên kết câu liên hệ và dùng `#2b1a0b` cho chữ nút chính. Tôi kiểm lại bằng script, W3C và DevTools.
- Tôi không thay bảng màu hoặc cỡ chữ ngoài các giá trị bị sai so với bản thiết kế.

## Ghi chú về phép đo tương phản

DevTools Computed xác nhận màu chữ và màu nền. Tỷ lệ trong nhật ký được tính từ các mã màu CSS bằng công thức tương phản WCAG; đây không phải số đọc trực tiếp từ pop-up color picker. Các cặp đã tính: chữ thân bài 13.07:1; liên kết xanh 7.14:1; tiêu đề trắng trên xanh 7.52:1; câu dẫn xanh nhạt trên xanh 6.21:1; nút chính 8.15:1; nút phụ 7.52:1; chữ trích dẫn 11.99:1; tên người nói/chân trang 5.99:1.