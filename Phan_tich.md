## 1. Input và Output

| Chức năng | Input | Output |
|---|---|---|
| 1. Xem kho | Không có | Danh sách sách và tổng giá trị kho |
| 2. Nhập sách | Mã, tên, giá, số lượng | Thêm sách hoặc cộng số lượng tồn |
| 3. Bán sách | Mã sách, số lượng bán | Thông báo bán thành công hoặc lỗi |
| 4. Top 3 | Không có | 3 sách có số lượng tồn nhiều nhất |
| 5. Thoát | Không có | Thông báo kết thúc chương trình |

## 2. Xử lý dữ liệu sai

- Số lượng và giá bán phải là số nguyên dương.
- Mã sách không được để trống hoặc trùng.
- Tên sách không được để trống.
- Nếu mã sách không có trong kho thì không thể bán.
- Nếu số lượng bán lớn hơn số lượng tồn thì báo lỗi và giữ nguyên kho.
- Nếu bán đúng số lượng tồn thì số lượng còn lại bằng 0.
- Nếu nhập sai lựa chọn menu thì thông báo và yêu cầu nhập lại.
- Khi dữ liệu sai, chương trình không được dừng.

## 3. Luồng chương trình

1. Tạo danh sách sách mẫu.
2. Hiển thị menu chức năng.
3. Người dùng nhập lựa chọn.
4. Kiểm tra lựa chọn có hợp lệ không.
5. Thực hiện chức năng tương ứng:
   - Xem kho và tính tổng giá trị.
   - Nhập sách mới hoặc cộng thêm sách cũ.
   - Kiểm tra số lượng rồi bán sách.
   - Tìm và hiển thị Top 3 sách tồn nhiều nhất.
6. Nếu có lỗi thì in thông báo và quay lại menu.
7. Nếu chọn 5 thì kết thúc chương trình.

## 4. Cách tìm Top 3

Em sử dụng hàm `sorted()` để sắp xếp sách theo số lượng tồn giảm dần.

Không sắp xếp trực tiếp danh sách kho vì sẽ làm thay đổi thứ tự ban đầu của sách. Điều này có thể ảnh hưởng đến dữ liệu đang được quản lý.

Hàm `sorted()` tạo ra một danh sách mới nên danh sách kho ban đầu không bị thay đổi. Khi số lượng tồn bằng nhau, sách vẫn giữ thứ tự xuất hiện ban đầu.

Cách này cần thêm O(n) bộ nhớ phụ để lưu danh sách đã sắp xếp.

## 5. Độ phức tạp Big-O

Gọi n là số đầu sách trong kho.

| Chức năng | Big-O | Giải thích |
|---|---|---|
| Xem kho | O(n) | Duyệt qua từng đầu sách để tính tổng |
| Nhập sách | O(n) | Tìm mã sách trong danh sách |
| Bán sách | O(n) | Tìm sách trước khi bán |
| Top 3 | O(n log n) | Sắp xếp danh sách sách theo số lượng tồn |