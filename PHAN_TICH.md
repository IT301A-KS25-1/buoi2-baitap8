# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 6 // 3 = 2 | 2 |
| 7 | 7 // 3 = 2 | 3 |
| 0 | 0 // 3 = 0 | 0 |

Công thức làm tròn lên:

`(n_orders + size - 1) // size`

Ví dụ với 7 đơn:

`(7 + 3 - 1) // 3 = 9 // 3 = 3`

## 2. start của trang 1 và công thức đúng

Mã hiện tại:

`start = page * size`

Với trang 1 và size = 3:

`start = 1 * 3 = 3`

Điều này sai vì trang 1 phải bắt đầu từ vị trí 0. Đơn mới nhất nằm ở vị trí 0 trong danh sách đảo ngược.

Công thức đúng:

`start = (page - 1) * size`

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

Trang 0 hiện đơn vì mã cũ không kiểm tra số trang hợp lệ trước khi lấy dữ liệu.

Với trang 0:

`start = 0 * 3 = 0`

Chương trình lấy 3 đơn đầu tiên trong danh sách đảo ngược.

Cần kiểm tra trước khi lấy đơn:

- `page < 1`: trả về list rỗng.
- `page > total_pages(len(orders), size)`: trả về list rỗng.
- `size <= 0`: trả về list rỗng.

## 4. Bộ nhớ phụ của orders[::-1]

`orders[::-1]` tạo một list mới chứa toàn bộ phần tử theo thứ tự đảo ngược.

Với khách có 50.000 đơn, lệnh này tạo thêm 50.000 phần tử tham chiếu.

Bộ nhớ phụ của `get_page` hiện tại là **O(n)**.

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

Đơn mới nhất của trang `page` nằm ở vị trí:

`index = n_orders - 1 - (page - 1) * size`

Với 7 đơn, trang 2, size = 3:

`index = 7 - 1 - (2 - 1) * 3 = 3`

Mỗi lượt tiếp theo giảm vị trí đi 1.

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

Kết quả trang 2:

`['DH8004', 'DH8003', 'DH8002']`

Dùng vòng lặp và `append()` để tạo list mới chỉ chứa các đơn của trang cần lấy, không sao chép toàn bộ danh sách và không sửa `orders`.

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n + size) = O(n) | O(n + size) = O(n) |
| Sau khi sửa | O(size) | O(size) |

Giải thích:

- Trước khi sửa: `orders[::-1]` phải duyệt và tạo bản sao toàn bộ n đơn, sau đó mới lấy các đơn của trang.
- Sau khi sửa: chỉ duyệt tối đa `size` phần tử và tạo list kết quả chứa tối đa `size` đơn.

Kết luận: Sau khi sửa, `get_page` giảm bộ nhớ phụ từ O(n) xuống O(size), đồng thời chỉ xử lý các đơn thuộc trang được yêu cầu.