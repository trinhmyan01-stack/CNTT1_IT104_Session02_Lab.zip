# Phiếu ghi kết quả kiểm - chặng 6

Họ tên: ...
Lớp: ...
Ngày kiểm: 14/12/2026
Trình duyệt và phiên bản: Google Chrome 157.0.8103.81 (chạy qua DevTools Protocol)

Ghi số liệu bạn đọc được trên máy của mình, không chép từ tài liệu hướng dẫn.

| Việc kiểm | Kết quả của tôi |
|---|---|
| `python kiem_tra.py`: số mục đạt trên tổng số mục | 43/43 mục đạt ở chặng 5 (`python kiem_tra.py 5`); 48/48 mục đạt ở bản mở rộng chặng 8 (`python kiem_tra.py nang-cao`) |
| Trình kiểm W3C: số lỗi, số cảnh báo | Chưa kiểm được trực tiếp (`https://validator.w3.org/nu/` trả về trang xác thực Cloudflare chống bot khi gọi tự động; cần tự upload `starter/index.html` trên trình duyệt) |
| Trình kiểm W3C sau khi xóa tạm thuộc tính gộp cột: báo là lỗi hay cảnh báo | Chưa kiểm được trực tiếp trên `validator.w3.org/nu/` do trang chặn xác thực Cloudflare (cần tự kiểm thử trực tiếp trên trình duyệt) |
| Chế độ thiết bị 390 px: có phải cuộn ngang không | Không (`docScrollWidth` = 390 px, `docClientWidth` = 390 px) |
| Thẻ Elements: kích thước hiển thị của ảnh chân dung | 200 x 200 px (ảnh gốc `naturalWidth` 400 x `naturalHeight` 400 px) |
| Thẻ Elements: bề rộng của bảng ở 390 px | 374 px |
| Bề rộng 1280 px: có phải cuộn ngang không | Không (`docScrollWidth` = 1265 px, `docClientWidth` = 1265 px; bảng rộng 553,34 px) |

Một điều tôi phải sửa sau khi kiểm (nếu có): Không phát hiện lỗi hiển thị hay cuộn ngang ở 390 px và 1280 px; cần tự upload `starter/index.html` lên `https://validator.w3.org/nu/` trên trình duyệt để hoàn tất lớp kiểm W3C.
