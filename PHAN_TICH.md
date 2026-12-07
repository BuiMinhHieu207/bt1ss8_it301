# Phân tích lỗi: đếm và tìm bài hát trong danh sách phát

## 1. Chạy tay `count()` trên danh sách bốn bài

Với danh sách `ZM001 -> ZM002 -> ZM003 -> ZM004 -> None`, hàm cũ bắt đầu bằng `current = head` và `total = 0`. Điều kiện cũ là `current.next is not None`, nên chỉ chạy khi node hiện tại chưa phải node cuối.

| Vòng lặp | `current` trước vòng | `total` sau khi tăng | `current` sau khi chuyển |
|---|---|---:|---|
| 1 | ZM001 | 1 | ZM002 |
| 2 | ZM002 | 2 | ZM003 |
| 3 | ZM003 | 3 | ZM004 |

Vòng lặp dừng khi `current` đang ở node `ZM004`, vì `ZM004.next` là `None`. Node `ZM004` chưa được đếm, nên kết quả chỉ là 3 thay vì 4.

## 2. Điều kiện đúng của vòng `while` trong `count`

Đổi điều kiện thành:

```python
while current is not None:
```

Như vậy, vòng lặp xử lý cả node cuối cùng. Mỗi lần lặp tăng `total` một đơn vị rồi chuyển `current` sang node kế tiếp. Khi `current` trở thành `None`, toàn bộ node đã được đếm.

## 3. Vì sao `empty.count()` báo `AttributeError`? Sau khi sửa còn lỗi không?

Danh sách mới tạo có `head = None`, vì vậy `current = self.head` cũng bằng `None`. Ở hàm cũ, điều kiện `current.next is not None` cố truy cập thuộc tính `next` của `None`, gây lỗi `AttributeError: 'NoneType' object has no attribute 'next'`.

Sau khi đổi điều kiện thành `current is not None`, Python kiểm tra `current` trước và nhận giá trị `False`, nên không truy cập `.next`. Vòng lặp được bỏ qua và hàm trả về `total = 0`; không còn lỗi.

## 4. Trong `find`, biến nào bị dời đi? Sau `find("ZM003")`, `head` trỏ tới node nào?

Hàm cũ dời trực tiếp `self.head` bằng lệnh `self.head = self.head.next`. Khi gọi `find("ZM003")`, hàm lần lượt bỏ qua `ZM001` và `ZM002`, sau đó tìm thấy `ZM003` ở vị trí 2. Vì vậy, sau lời gọi này, `head` đã trỏ tới node `ZM003`, không còn trỏ tới node đầu `ZM001`.

## 5. Các node `ZM001`, `ZM002` còn trong bộ nhớ không? Còn đi tới được không?

Việc dời `head` không tự nối lại hay xóa các node đó. Tuy nhiên, danh sách không còn con trỏ từ `head` để đi tới `ZM001` và `ZM002`; danh sách liên kết đơn chỉ có liên kết `next` theo chiều tiến, không có liên kết ngược. Các node bị mất đường tham chiếu từ danh sách và có thể được bộ quản lý bộ nhớ thu hồi khi không còn tham chiếu nào khác. Vì thế, ta không thể đi tới chúng thông qua `Playlist` sau khi `head` bị dời.

## 6. Vì sao `find("ZM999")` trả về 2? Khi không tìm thấy phải trả về gì?

Sau lần tìm `ZM003`, `head` đã ở `ZM003`. Lần tìm `ZM999` tiếp tục duyệt từ `ZM003`: bỏ qua `ZM003` (vị trí 0), bỏ qua `ZM004` (vị trí 1), rồi kết thúc khi `head` thành `None`. Biến `position` lúc đó bằng 2 nên hàm cũ trả về 2.

Khi không tìm thấy mã bài, hàm phải trả về `None` để biểu thị không có kết quả, không trả về vị trí đếm được.

## 7. Vòng lặp của `find` viết lại với biến `current`

```python
position = 0
current = self.head
while current is not None:
    if current.value == code:
        return position
    current = current.next
    position += 1
return None
```

`current` là biến duyệt riêng; `self.head` được giữ nguyên. Vì vậy, thao tác tìm kiếm chỉ đọc và không làm mất các node khỏi danh sách.

## 8. Big-O thời gian của `count` và `find`, kèm lý do

- `count`: **O(n)**. Hàm phải đi qua từng node đúng một lần để đếm đủ `n` bài.
- `find`: **O(n)** trong trường hợp xấu nhất. Hàm có thể phải kiểm tra cả `n` node nếu mã bài nằm ở cuối danh sách hoặc không tồn tại. Trường hợp tốt nhất là **O(1)** nếu bài cần tìm nằm ngay tại `head`.

Cả hai hàm chỉ dùng một số biến phụ (`current`, `total` hoặc `position`), không tạo danh sách mới, nên độ phức tạp bộ nhớ phụ trợ là **O(1)**.
