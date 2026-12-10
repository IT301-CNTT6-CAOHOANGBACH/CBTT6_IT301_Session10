# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần `enqueue` của mã cũ

Mã cũ chỉ nối nút mới vào `tail.next` mà không cập nhật `tail`:

1. Thêm TK101: `head` và `tail` cùng trỏ tới TK101.
2. Thêm TK102: TK101.next trỏ tới TK102, nhưng `tail` vẫn trỏ TK101.
3. Thêm TK103: do `tail` vẫn là TK101, lệnh nối ghi TK101.next thành TK103.

Trạng thái cuối:

```text
head, tail
    |
    v
[TK101] -> [TK103] -> None

[TK102] -> None
```

TK102 bị mất khỏi chuỗi bắt đầu từ `head` vì liên kết duy nhất từ TK101 đã bị ghi đè bởi TK103. `tail` cũng vẫn trỏ sai vào TK101.

## 2. Sửa `enqueue`; vì sao `peek` lộ lỗi; sửa `peek`

Sau khi nối nút mới bằng `self.tail.next = node`, phải cập nhật `self.tail = node`. Ba lần thêm khi đó tạo chuỗi:

```text
head                         tail
 |                             |
 v                             v
[TK101] -> [TK102] -> [TK103] -> None
```

`peek()` vẫn trả sai đơn nếu trả về `self.tail.value`: `tail` là đơn cuối cùng (TK103), không phải đơn đầu tiên cần đóng gói. `peek()` phải trả về `self.head.value`, không thay đổi chuỗi hay kích thước.

## 3. Hàng rỗng rồi thêm 2 đơn

Sau khi `enqueue` và `peek` đã được sửa, nhưng trước khi sửa lỗi `dequeue`, thao tác lấy lần lượt TK101, TK102 rồi TK103 có trạng thái:

| Thời điểm | `head` | `tail` | Chuỗi có thể đi tới từ `head` |
|---|---|---|---|
| Trước khi lấy TK103 | TK103 | TK103 | TK103 |
| Sau khi lấy TK103 (mã cũ) | `None` | TK103 (con trỏ cũ) | Rỗng |

Lần `enqueue("TK104")` tiếp theo thấy `tail` vẫn khác `None`, nên gắn TK104 vào `TK103.next`. Tuy nhiên `head` vẫn là `None`, vì vậy TK104 không thể được lấy từ đầu hàng. Nếu tiếp tục thêm TK105 khi `tail` chưa được cập nhật, liên kết `TK103.next` còn bị ghi đè.

Khi `dequeue` được sửa đúng, sau khi lấy đơn cuối cùng cả `head` lẫn `tail` đều là `None`. Khi đó `enqueue("TK104")` nhận ra hàng rỗng và đặt nút TK104 làm cả `head` lẫn `tail`; TK105 được nối vào sau TK104.

## 4. Sửa `dequeue`; vì sao `tail` phải là `None`

Sau khi chuyển `head` sang `head.next`, nếu `head is None` nghĩa là nút cuối cùng vừa được lấy. Phải đặt `tail = None` để hai con trỏ cùng biểu diễn hàng rỗng. Nếu không, `tail` là con trỏ lỗi thời, khiến lần thêm sau nối vào chuỗi không còn truy cập được từ `head`.

`enqueue` dựa vào `tail is None` để nhận biết hàng rỗng và khởi tạo đồng thời `head` và `tail` cho nút mới. Vì thế trạng thái rỗng cần được giữ nhất quán: `head is None` khi và chỉ khi `tail is None`.

## 5. Độ phức tạp Big-O

| Phương thức | Độ phức tạp | Lý do |
|---|---|---|
| `enqueue(order)` | O(1) | Nối tại `tail` rồi cập nhật `tail`. |
| `dequeue()` | O(1) | Lấy nút `head` rồi dịch `head`. |
| `peek()` | O(1) | Đọc giá trị tại `head`. |
| `size()` | O(1) | Đọc biến đếm `_size`. |

Nếu không có `tail`, phải duyệt từ `head` đến nút cuối mỗi lần thêm, nên `enqueue()` tốn O(n), với n là số đơn trong hàng.

## 6. Bốn bộ dữ liệu thử và kết quả mong đợi

| Trường hợp | Thao tác | Kết quả mong đợi |
|---|---|---|
| Hàng có 1 đơn | Thêm A; `peek()`; `dequeue()` | `peek()` trả A, `size()` là 1; `dequeue()` trả A; sau đó `head` và `tail` đều là `None`, `size()` là 0. |
| Lấy hết rồi thêm lại | Thêm A; lấy A; thêm X, Y; lấy hai đơn | Lấy A; sau đó lần lượt lấy X, Y; hàng rỗng và `size()` là 0. |
| `peek()` khi hàng rỗng | Tạo hàng mới; gọi `peek()` | Phát sinh `IndexError` với thông báo `hàng đợi rỗng`. |
| Thêm xen kẽ lấy đơn | Thêm A, B; lấy một đơn; thêm C; lấy hai đơn | Lần lượt lấy A, B, C theo FIFO; cuối cùng `size()` là 0. |

## 7. Vì sao kiểm tra `q.tail is None` sau khi lấy hết

Kết quả trả về của `dequeue()` vẫn có thể đúng khi lấy nút cuối cùng, dù `tail` chưa được đặt về `None`. Nhưng con trỏ `tail` cũ làm trạng thái nội bộ sai và khiến thao tác thêm tiếp theo gắn nút vào chuỗi không còn bắt đầu từ `head`. Kiểm tra `q.tail is None` xác nhận bất biến của hàng rỗng được duy trì, nhờ đó bắt được lỗi trước khi nó gây lỗi dây chuyền.
