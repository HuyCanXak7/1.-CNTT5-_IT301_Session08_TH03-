
# PHÂN TÍCH VÀ THIẾT KẾ: CELLPHONES PRE-ORDER CLI

## 1. Input / Output

| Chức năng | Input | Output khi thành công | Trường hợp lỗi |
|---|---|---|---|
| Xem toàn bộ | Chọn 1 | Danh sách và Tổng: n khách | Menu phụ sai: Lựa chọn không hợp lệ. |
| Xem một trang | Chọn 2, vị trí bắt đầu | Tối đa 3 khách, kèm vị trí | Vị trí không phải số nguyên hoặc ngoài phạm vi |
| Khách đặt cọc | Mã khách | Mã khách và vị trí cuối | Mã sai định dạng hoặc đã tồn tại |
| Chèn khách ưu tiên | Mã khách, vị trí | Mã khách và vị trí được chèn | Mã sai, mã trùng hoặc vị trí sai |
| Hủy suất | Vị trí | Mã khách và vị trí bị hủy | Danh sách rỗng hoặc vị trí sai |
| Thoát | Chọn 5 | Thông báo kết thúc | Không có |
| Menu chính | Lựa chọn | Thực hiện chức năng tương ứng | Lựa chọn sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

Mã khách hợp lệ có dạng KH và 3 chữ số. Mã được chuyển thành chữ hoa và loại bỏ khoảng trắng ở hai đầu.

Vị trí người dùng nhập bắt đầu từ 1. Chỉ số trong danh sách liên kết bắt đầu từ 0.

## 2. Luồng chương trình

1. Khởi tạo danh sách bằng make_list(), gồm KH101 đến KH105.
2. Hiển thị menu chính.
3. Nhận lựa chọn của người dùng.
4. Nếu chọn xem danh sách:
   - Chọn 1 để in toàn bộ danh sách và tổng số khách.
   - Chọn 2 để nhập vị trí bắt đầu và hiển thị tối đa 3 khách.
5. Nếu chọn khách đặt cọc:
   - Kiểm tra mã khách.
   - Nếu hợp lệ, thêm node vào cuối.
6. Nếu chọn chèn khách ưu tiên:
   - Kiểm tra mã khách trước.
   - Kiểm tra vị trí từ 1 đến n + 1.
   - Chèn node vào vị trí tương ứng.
7. Nếu chọn hủy suất:
   - Kiểm tra danh sách không rỗng.
   - Kiểm tra vị trí từ 1 đến n.
   - Xóa node tại vị trí đó.
8. Nếu chọn 5, kết thúc chương trình.
9. Nếu nhập sai, in thông báo lỗi và quay lại menu.

## 3. Sơ đồ con trỏ

### 3.1. Chèn vào đầu

Trước:

head
 |
 v
[A] -> [B] -> [C] -> None
                 ^
                tail

Sau khi chèn X:

head
 |
 v
[X] -> [A] -> [B] -> [C] -> None
                        ^
                       tail

Thay đổi:
- X.next trỏ đến head cũ.
- head trỏ đến X.
- Nếu danh sách rỗng, tail cũng trỏ đến X.

### 3.2. Chèn vào giữa

Trước:

[A] -> [B] -> [C] -> None

Sau khi chèn X giữa B và C:

[A] -> [B] -> [X] -> [C] -> None

Thay đổi:
- X.next trỏ đến C.
- B.next trỏ đến X.
- head và tail không thay đổi.

### 3.3. Chèn vào vị trí n + 1

Trước:

[A] -> [B] -> [C] -> None
                 ^
                tail

Sau:

[A] -> [B] -> [C] -> [X] -> None
                        ^
                       tail

Thay đổi:
- X.next = None.
- C.next trỏ đến X.
- tail trỏ đến X.

### 3.4. Hủy vị trí n

Trước:

[A] -> [B] -> [C] -> [D] -> None
                        ^
                       tail

Sau:

[A] -> [B] -> [C] -> None
                 ^
                tail

Thay đổi:
- Tìm node đứng trước node cuối.
- Đặt C.next = None.
- tail trỏ đến C.

Nếu hủy node duy nhất, head và tail đều được đặt thành None.

## 4. Số node đi qua và Big-O

Gọi k là vị trí tính từ 1.

| Phương thức | Số node cần đi qua | Big-O |
|---|---|---|
| get(index) | index + 1 node trong trường hợp hợp lệ | O(n) |
| insert_at(index) | Tối đa index node để đến node đứng trước vị trí chèn | O(n) |
| remove_at(index) | Tối đa index node để đến node đứng trước vị trí xóa | O(n) |
| page(start) | start - 1 node để đến vị trí đầu trang, sau đó tối đa 3 node | O(n) |
| count() | n node | O(n) |
| add_last() | Không cần duyệt node vì có tail | O(1) |

Với vị trí k tính từ 1:
- Chèn đầu: không cần duyệt node.
- Chèn giữa hoặc cuối: cần đi qua tối đa k - 1 node để tìm node đứng trước.
- Hủy đầu: không cần duyệt node.
- Hủy giữa hoặc cuối: cần đi qua tối đa k - 1 node để tìm node đứng trước.

## 5. So với list Python

Danh sách liên kết đơn:
- Chèn đầu chỉ đổi con trỏ head, độ phức tạp O(1).
- Không cần dịch chuyển các node khác.
- Muốn tìm vị trí bất kỳ phải duyệt từ head.

List Python:
- Chèn đầu bằng insert(0, x) phải dịch chuyển các phần tử hiện có sang phải.
- Độ phức tạp O(n).
- Truy cập theo chỉ số nhanh hơn, thường là O(1).

Kết luận: Danh sách liên kết đơn phù hợp với thao tác chèn và xóa khi đã tìm được vị trí. List Python phù hợp khi cần truy cập phần tử thường xuyên bằng chỉ số.
