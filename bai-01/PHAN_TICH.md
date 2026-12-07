# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng| Dữ liệu nhập (kiểu)| Kết quả in ra khi hợp lệ                      | Thông báo trong các bẫy |
| 1        |không nhập gì       |hiện danh sách đơn và tổng tiền thu hộ|không có|
| 2        |string              |Đã thêm đơn <mã>. Hiện có <n> đơn.             |<mã> này đã có trong danh sách |
| 3        |string              |Tìm thấy:mã đơn, người nhận, quận, tiền thu hộ |Không tìm thấy mã này trong danh sách<mã>  |
| 4        |string              |Quận <tên> có <k> đơn |Không tìm thấy quận này |
| Menu     |int                 |Hiển thị chức năng                             |Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình
- vào vòng lặp hiện menu
- chọn chức năng mong muốn
    + 1: chạy show_orders
    + 2: chạy add_menu
    + 3: chạy find_menu
    + 4: chạy district_menu
    + 5: thoát khỏi vòng lặp
    + trường hợp khác: in lỗi, hiện lựa chọn nhập lại
## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---         |---        |---|
| Mã ở đầu   |GH1001     |1 đơn |
| Mã ở cuối  |GH1005     |5 đơn |
| Mã không có|GH1006     |5 đơn |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
|1 |O(n) |Duyệt qua hết mảng để in từng dòng và tiền thu hộ |
|2 |O(n) |Kiểm tra hết mảng xem có trùng không,  |
|3 |O(n) |Tìm kiếm trong mảng.Tốt nhất là O(1), xấu nhất là O(n) |
|4 |O(n) |Kiểm tra quận tất cả đơn đếm đủ số đơn |
