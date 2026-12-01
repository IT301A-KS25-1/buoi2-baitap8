# PHÂN TÍCH LỖI – BÀI 8: PHÂN TRANG LỊCH SỬ ĐƠN HÀNG SHOPEE

## 1. Phân tích lỗi tính tổng số trang

Code cũ sử dụng phép chia nguyên:

`n_orders // size`

Với 7 đơn và 3 đơn mỗi trang:

`7 // 3 = 2`

Kết quả sai vì còn dư 1 đơn nhưng hệ thống không tính thêm trang cuối.

Công thức đúng để làm tròn lên, chỉ sử dụng phép tính số nguyên:

**total_pages = (n_orders + size - 1) // size**

Kiểm tra:

| Số đơn | Phép tính | Số trang đúng |
|---:|---|---:|
| 6 | (6 + 3 - 1) // 3 | 2 |
| 7 | (7 + 3 - 1) // 3 | 3 |
| 0 | (0 + 3 - 1) // 3 | 0 |

## 2. Phân tích lỗi vị trí bắt đầu trang

Code cũ sử dụng:

`start = page * size`

Với trang 1 và size = 3:

`start = 1 * 3 = 3`

Trong khi đó, danh sách `newest_first` có đơn mới nhất ở vị trí 0.

Vì vậy, trang 1 đã bỏ qua 3 đơn mới nhất.

Công thức đúng:

`start = (page - 1) * size`

Với trang 1:

`start = (1 - 1) * 3 = 0`

Như vậy, trang 1 bắt đầu từ đơn mới nhất.

## 3. Phân tích lỗi trang 0

Trang được đánh số bắt đầu từ 1 nhưng code cũ không kiểm tra số trang hợp lệ.

Khi page = 0:

`start = 0 * 3 = 0`

Do đó, chương trình lấy ngay 3 phần tử đầu tiên của `newest_first`, khiến trang 0 vẫn hiển thị đơn hàng.

Cần kiểm tra trước khi lấy dữ liệu:

- Nếu page < 1 thì trả về list rỗng.
- Nếu page > tổng số trang thì trả về list rỗng.

## 4. Phân tích bộ nhớ của orders[::-1]

Lệnh `orders[::-1]` tạo một danh sách mới chứa toàn bộ phần tử theo thứ tự đảo ngược.

Với 50.000 đơn hàng, lệnh này tạo thêm 50.000 phần tử tham chiếu trong danh sách mới.

Vì vậy, bộ nhớ phụ của `get_page` hiện tại là **O(n)**.

Đây là nguyên nhân khiến bộ nhớ tăng theo toàn bộ số đơn hàng của khách, dù ứng dụng chỉ cần hiển thị một trang.

## 5. Viết lại get_page không tạo bản sao toàn bộ danh sách

Đơn hàng mới nhất của trang page nằm ở vị trí:

`n_orders - 1 - (page - 1) * size`

Với mỗi đơn tiếp theo, chỉ số trong danh sách gốc giảm đi 1.

Ví dụ trang 2 với 7 đơn và size = 3:

- start = (2 - 1) * 3 = 3.
- Đơn đầu tiên: orders[7 - 1 - 3] = orders[3] = DH8004.
- Đơn thứ hai: orders[2] = DH8003.
- Đơn thứ ba: orders[1] = DH8002.

Kết quả trang 2:

`['DH8004', 'DH8003', 'DH8002']`

Cách làm mới chỉ duyệt các đơn cần lấy và thêm chúng vào một list kết quả, không tạo bản sao toàn bộ danh sách.

## 6. So sánh độ phức tạp trước và sau khi sửa

Gọi:
- n là tổng số đơn hàng.
- size là số đơn hàng mỗi trang.

| Tiêu chí | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Thời gian | O(n) | O(size) |
| Bộ nhớ phụ | O(n) | O(size) |

**Giải thích:**

- Trước khi sửa, `orders[::-1]` phải tạo danh sách mới gồm n phần tử, nên thời gian và bộ nhớ phụ đều là O(n).
- Sau khi sửa, chương trình chỉ duyệt tối đa size đơn hàng và tạo list kết quả chứa tối đa size phần tử, nên thời gian và bộ nhớ phụ đều là O(size).

## 7. Kết luận

Nguyên nhân gây lỗi là phép chia nguyên chưa làm tròn lên, công thức tính vị trí bắt đầu trang bị sai và không kiểm tra số trang hợp lệ.

Ngoài ra, việc đảo ngược toàn bộ danh sách bằng `orders[::-1]` gây tốn bộ nhớ không cần thiết.

Sau khi sửa, chương trình hiển thị đúng đơn mới nhất ở trang 1, không cho phép truy cập trang không hợp lệ và chỉ tạo danh sách kết quả của trang được yêu cầu.