# Nhật ký giữ - sửa - loại bỏ: trang Trạm sạc để bàn Tổ Ong H6

Họ tên: ...
Lớp: ...

Mỗi dòng là một đoạn mã bạn đã soát. Ít nhất 5 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc số đo bạn đọc được: tên mục của script, thông báo của trình kiểm, bề rộng ở chế độ thiết bị, điều thấy ở thẻ Elements.

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<html lang="vi">` (dòng 2) | Giữ | Nội dung tiếng Việt, khai báo đúng ngôn ngữ | Script: mục "Phần tử gốc html có lang=\"vi\"" đạt |
| `<meta charset="UTF-8">` và `<meta name="viewport" content="width=device-width, initial-scale=1.0">` (dòng 4-5) | Giữ | Khai báo bảng mã UTF-8 đứng đầu `head`; có thẻ `viewport` chuẩn để trang hiển thị đúng kích thước trên điện thoại | Script: mục "Khai báo bảng mã UTF-8 đứng đầu head" và "Thẻ viewport trong head" đạt |
| `<img src="images/tram-sac.png" ... width="560" height="420">` (dòng 10) | Sửa | Ảnh rộng 560 px vượt quá bề ngang phần thân trang trên màn hình 390 px (374 px), làm trang tràn ngang và bị thu nhỏ nội dung trên điện thoại. Sửa thành `width="360" height="270"` (giữ nguyên tỷ lệ gốc 4:3) | Chrome 157 ở 390 px trước sửa: `docScrollWidth` = 568 px > `docClientWidth` = 390 px, `innerWidth` = 568 px, `horizontalScroll` = `true`; sau sửa: ảnh hiện 360 x 270 px, `docScrollWidth` = 390 px, `horizontalScroll` = `false` |
| `<p>Mở hộp, bạn sẽ thấy: <ul>...</ul></p>` (dòng 19-25) | Sửa | Đặt khối `<ul>` bên trong `<p>` là sai quan hệ cha con; trình duyệt tự đóng `<p>` trước `<ul>` và biến thẻ `</p>` dư thành một `<p>` rỗng gây khoảng trống thừa. Sửa bằng cách đóng `</p>` ngay ở dòng 19 và bỏ `</p>` dư ở dòng 25 | Script: "Chưa đạt Thẻ lồng nhau đúng quan hệ cha con - `<ul>` ở dòng 20 nằm trong `<p>` ở dòng 19"; DOM/Elements trong Chrome 157 trước sửa: `<ul>` có `parentTag` là `BODY` và phát sinh `emptyPs` = 1; sau sửa `emptyPs` = 0 và script đạt mục này |
| `<h4>Cổng sạc</h4>` (dòng 27) | Sửa | Đứng ngay sau `<h2>Thông số kỹ thuật</h2>` (dòng 26) nhưng dùng `<h4>`, nhảy cóc qua cấp `<h3>`, làm sai cấu trúc dàn ý trang. Sửa thành `<h3>Cổng sạc</h3>` | Script: "Chưa đạt Đúng một h1, cấp tiêu đề không nhảy bậc - Tiêu đề \"Cổng sạc\" (h4, dòng 27) đứng sau một tiêu đề h2: nhảy cấp, cần h3"; sau sửa script đạt 17/17 |
| `<h4>Kích thước và khối lượng</h4>` (dòng 58 gốc, dòng 57 sau khi bỏ `</p>` dư) | Sửa | Là mục con đồng cấp với "Cổng sạc" dưới `<h2>Thông số kỹ thuật</h2>`, nhưng dùng `<h4>` khiến nó bị hiểu nhầm là mục con của "Cổng sạc". Sau khi sửa dòng 27 thành `<h3>`, script không báo dòng này nên phải tự soát và sửa thành `<h3>Kích thước và khối lượng</h3>` | Soát cây phần tử trong DOM/Elements: dưới `<h2>Thông số kỹ thuật</h2>` có hai mục ngang hàng là "Cổng sạc" và "Kích thước và khối lượng", cả hai phải là `<h3>` |
| `<table>...</table>` gồm `thead`, `tbody`, `tfoot` và `colspan` (dòng 28-57) | Giữ | Bảng dùng đúng cho dữ liệu thông số, chia đủ 3 phần, mọi hàng đều chiếm đúng 3 cột và không tràn bề ngang điện thoại | Script: mục "Bảng chỉ dùng cho dữ liệu, có ô tiêu đề" và "Bảng nào cũng có số cột nhất quán, ô trong đầu bảng là th" đạt; Chrome 390 px: bảng rộng 296,17 px (< 374 px) |
| `<b>H6-01</b>` (dòng 67) và `<ol>...</ol>` (dòng 61-65) | Giữ | Quy trình dùng lần đầu có thứ tự bước nên dùng `<ol>` hợp lý; `<b>` dùng cho mã sản phẩm không mang nghĩa cảnh báo khẩn cấp và không phải thẻ lỗi thời | Script: mục "Không có thẻ, thuộc tính trình bày lỗi thời" đạt |
| `<a href="https://example.com/to-ong-h6/dat-mua" target="_blank" rel="noopener">Mở trang đặt mua</a>` (dòng 68) | Giữ | Có `href` hợp lệ, chữ bấm rõ nghĩa, mở tab mới kèm `rel="noopener"` | Script: mục "Liên kết nào cũng có href, chữ bấm; mở tab mới thì kèm rel=\"noopener\"" đạt |

## Công cụ nào thấy vấn đề nào

| Vấn đề | Script | Trình kiểm W3C | Chế độ thiết bị 390 px | Thẻ Elements |
|---|---|---|---|---|
| Ảnh `width="560"` tràn ngang màn hình 390 px (dòng 10) | Không | Chưa kiểm trực tiếp (bị chặn xác thực Cloudflare khi gửi tự động; cần tự upload kiểm tra trên trình duyệt) | Có (`docScrollWidth` = 568 px, `horizontalScroll` = `true`) | Có (ảnh rộng 560 px > `bodyClientWidth` 374 px) |
| `<ul>` lồng trong `<p>` và `</p>` dư (dòng 19-25) | Có (báo dòng 19-20) | Chưa kiểm trực tiếp (bị chặn Cloudflare; cần tự upload trên trình duyệt để kiểm chứng) | Có (gián tiếp qua khoảng trống thừa của `<p>` rỗng) | Có (`<ul>` nằm trực tiếp dưới `BODY` và có 1 `<p>` rỗng) |
| Nhảy cấp `h2` -> `h4` ở "Cổng sạc" (dòng 27) | Có (báo dòng 27) | Chưa kiểm trực tiếp (bị chặn Cloudflare) | Không | Có (`<h4>` đứng sau `<h2>`) |
| Sai cấp `<h4>` ở "Kích thước và khối lượng" (dòng 58 gốc) | Không (sau khi sửa dòng 27 thành `h3`, script không bắt `h3` -> `h4`) | Chưa kiểm trực tiếp (bị chặn Cloudflare) | Không | Có (cùng cấp với `<h3>Cổng sạc</h3>` dưới `<h2>`) |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: Rà soát các lỗi cấu trúc, hiển thị trên màn hình 390 px và đề xuất chỉnh sửa cho `phan_bien_ma_ai/trang-ai.html`.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Giữ các chỉnh sửa ở dòng 10 (đổi thành `width="360" height="270"` giữ tỷ lệ 4:3), dòng 19-25 (đóng `</p>` trước `<ul>` và xóa `</p>` thừa), dòng 27 và dòng 58 gốc (đổi cả hai `<h4>` thành `<h3>`); kiểm chứng lại bằng `python phan_bien_ma_ai/kiem_tra.py` (17/17 mục đạt) và Chrome 157 ở 390 px (`horizontalScroll` = `false`, `emptyPs` = 0).
- Đề xuất tôi loại, và vì sao: Không sửa các phần vốn đúng như bảng thông số kỹ thuật (dòng 28-57), `<b>H6-01</b>` (dòng 67) và liên kết mở tab mới (dòng 68); không tự ghi kết quả W3C khi chưa upload được qua xác thực Cloudflare trên trình duyệt.
