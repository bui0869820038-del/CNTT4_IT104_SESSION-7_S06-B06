# S06-B06 [Giỏi] Phản biện trang do AI sinh cho nhóm Chuyển Trọ Nhẹ

- Mức độ: Giỏi (GOOD) · Thời gian dự kiến: 25 phút · Mức AI: AI-2 (được nhờ AI giải thích thông báo của công cụ và đề xuất cách sửa; mọi đề xuất phải tự kiểm chứng và ghi vào nhật ký)
- Kiến thức: Session 02, 04, 06 (khung trang, màu, chữ, bộ chọn, độ ưu tiên, Google Fonts) và `padding`, `border`, `border-left`, `border-radius` dạng đơn giản

Tệp phát: `S06_B06.zip`, giải nén rồi mở thư mục `S06_B06/bai_06` (link tải gắn trên LMS)

## 1. Bối cảnh

Bạn Phương cùng lớp làm trang cho nhóm "Chuyển Trọ Nhẹ" của mấy anh chị năm cuối. Phương gửi cho một trợ lý AI yêu cầu kèm bản thiết kế và nhận về `index.html`, `css/style.css`. Mở trên máy thấy đẹp, Phương định gửi đường dẫn cho nhóm tối nay, nhưng nhờ bạn soát trước theo đúng bản thiết kế. Nhóm, trang và mọi tên trong bài là hư cấu.

## 2. Bạn nhận được

Thư mục `phan_bien_ma_ai/`:

- `yeu_cau_gui_ai.md`: yêu cầu Phương đã gửi AI, kèm bảng màu, phông và bảng thành phần (đây là bản thiết kế để đối chiếu).
- `index.html`, `css/style.css`: trang do AI sinh. Trang có một số vấn đề thuộc phạm vi Session 02 đến 06; đề không nói bao nhiêu và ở đâu. Phần lớn trang là đúng.
- `nhat_ky.md`: mẫu nhật ký giữ - sửa - loại bỏ, có sẵn một dòng ví dụ.
- `kiem_tra.py`: script kiểm các quy tắc chung của môn.

## 3. Việc cần làm

1. Dùng đủ bốn nguồn bằng chứng: script (`python kiem_tra.py` trong thư mục `phan_bien_ma_ai`), trình kiểm W3C cho HTML và CSS, DevTools (ngăn Styles, Computed, ô màu để đo tương phản, Rendered Fonts), và so trang với bảng của `yeu_cau_gui_ai.md` ở chế độ thiết bị 390 px. Có vấn đề chỉ một công cụ thấy.
2. Với mỗi vấn đề: chỉ ra dòng trong tệp, nêu hậu quả với người xem trang.
3. Sửa ngay trong `index.html`, `css/style.css`, sao cho khớp bản thiết kế (không đổi màu, cỡ theo ý mình).
4. Ghi `nhat_ky.md`: ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ" cho đoạn bạn đã soát và thấy đúng. Cột bằng chứng ghi điều công cụ báo hoặc điều bạn đo được, không ghi "em thấy". Điền bảng "Công cụ nào thấy vấn đề nào".
5. Nếu có nhờ AI: ghi ở cuối nhật ký bạn đã hỏi gì, đề xuất nào giữ, đề xuất nào loại và vì sao.

## 4. Kết quả mong đợi

Trang trông đúng bảng của `yeu_cau_gui_ai.md` ở 390 px và 1280 px; trình kiểm W3C: 0 lỗi, 0 cảnh báo cho HTML, 0 lỗi cho CSS; mọi dòng chữ trên mọi nút đạt từ 4,5 : 1 khi đo bằng DevTools; hai nút cùng biến thể trông giống hệt nhau ở mọi nơi; nội dung của trang không mất câu nào. Script báo mọi mục đạt. Script đạt hết chưa có nghĩa là trang đã ổn: nó không biết bản thiết kế, không đo tương phản thật.

## 5. Tự kiểm trước khi nộp

Cách chạy script: (1) VS Code, File > Open Folder, chọn thư mục `bai_06`; (2) Terminal > New Terminal; (3) gõ hai lệnh dưới, mỗi lệnh một lần Enter. Windows báo không có `python` thì thử `py`, macOS thử `python3`.

```text
cd phan_bien_ma_ai
python kiem_tra.py
```

- Script báo mọi mục đạt; trình kiểm W3C như mục 4; chế độ thiết bị 390 px.

Lỗi thường gặp:

- Chỉ sửa điều script báo rồi dừng.
- Đổi một bộ chọn theo `id` thành bộ chọn theo vùng có lớp: hết dòng báo của script nhưng quy tắc mới vẫn có thể thắng lớp của thành phần. Kiểm lại trong ngăn Styles.
- Xóa `!important` mà không kiểm lại; nhờ AI viết lại cả tệp rồi nộp (mỗi thay đổi phải có một dòng nhật ký).

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S06_B06` (ví dụ `CNTT1_IT104_S06_B06`). Gốc kho là các tệp trong `phan_bien_ma_ai`: `index.html`, `css/style.css` đã sửa, `nhat_ky.md` đã điền. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
