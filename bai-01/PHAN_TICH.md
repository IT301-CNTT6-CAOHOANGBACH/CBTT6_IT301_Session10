# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)

Đỉnh list trong mã cũ được đọc ở chỉ số `0`. Bảng dưới đây theo đúng thứ tự các thao tác của kịch bản:

| Thao tác | `_items` sau thao tác | Giá trị trả về / kết quả |
|---|---|---|
| Bắt đầu | `[]` | — |
| `push("TH01")` | `["TH01"]` | `None` |
| `push("TH02")` | `["TH01", "TH02"]` | `None` |
| `push("TH03")` | `["TH01", "TH02", "TH03"]` | `None` |
| `peek()` | `["TH01", "TH02", "TH03"]` | `"TH01"` |
| `pop()` | `["TH02", "TH03"]` | `"TH01"` |
| `size()` | `["TH02", "TH03"]` | `2` |
| `peek()` | `["TH02", "TH03"]` | `"TH02"` |
| `pop()` | `["TH03"]` | `"TH02"` |
| `pop()` | `[]` | `"TH03"` |
| `is_empty()` | `[]` | `True` |
| `peek()` | `[]` | Ném `IndexError("list index out of range")` |

Mã cũ coi thùng đầu tiên được thêm, `TH01`, là thùng trên cùng, nên lấy sai thứ tự LIFO.

## 2. Vị trí đỉnh và hai đầu list

- Mã cũ dùng `append()` để thêm ở **cuối** list, nhưng `pop(0)` để lấy ở **đầu** list; hai thao tác không cùng một đầu.
- Sửa lại đặt đỉnh ở **cuối**: `push()` dùng `append()` và `pop()` dùng `pop()` không đối số. `peek()` đọc `_items[-1]`.
- LIFO yêu cầu lấy đúng phần tử vừa được thêm gần nhất. Thêm và lấy ở cùng đầu bảo đảm phần tử cuối cùng được thêm là phần tử đầu tiên được lấy. Với mã cũ, lấy ở đầu làm thùng vào trước bị lấy trước.

## 3. Hiệu năng và độ phức tạp

Với chồng đang có `n` thùng, `pop(0)` phải dịch `n - 1` tham chiếu còn lại về trước. Lấy hết chồng cũ phải dịch tổng cộng `(n - 1) + (n - 2) + ... + 1 = n(n - 1) / 2` tham chiếu.

| Thao tác | Mã cũ (đỉnh/ lấy ở đầu) | Sau khi sửa (đỉnh ở cuối) |
|---|---:|---:|
| `push()` | O(1) amortized | O(1) amortized |
| `pop()` | O(n) | O(1) |
| Lấy hết n thùng | O(n²) | O(n) |

Ở cuối list, `append()` và `pop()` đều O(1) amortized, nên lấy hết 100.000 thùng chỉ cần O(n) thao tác tổng cộng.

## 4. Sửa lỗi `peek()`

`peek()` cũ truy cập `_items[0]` ngay cả khi list rỗng. Python phát sinh lỗi chỉ số mặc định `IndexError("list index out of range")`, không phải thông báo theo đặc tả. Bản sửa kiểm tra `is_empty()` trước khi truy cập và ném chính xác `IndexError("ngăn xếp rỗng")`; `pop()` cũng giữ cùng thông báo này.

## 5. Các thứ tự lấy ra có thể với ba thùng

Giả sử các lần xếp theo thứ tự `TH01`, `TH02`, `TH03`, nhưng nhân viên được xen kẽ thao tác xếp và lấy. Có năm thứ tự lấy hết hợp lệ:

1. `TH01, TH02, TH03` — xếp/lấy từng thùng xen kẽ.
2. `TH01, TH03, TH02`
3. `TH02, TH01, TH03`
4. `TH02, TH03, TH01`
5. `TH03, TH02, TH01` — xếp cả ba rồi lấy hết.

Thứ tự `TH01, TH02, TH03` **có thể xảy ra**, vì có thể xếp `TH01` rồi lấy ngay trước khi xếp `TH02`, sau đó làm tương tự với `TH02` và `TH03`. Nếu xếp cả ba thùng trước rồi mới lấy thì thứ tự bắt buộc là `TH03, TH02, TH01`. Thứ tự duy nhất không thể tạo ra khi đầu vào cố định là `TH03, TH01, TH02`.

## 6. Bốn bộ dữ liệu kiểm thử

| Trường hợp | Thao tác | Kết quả mong đợi |
|---|---|---|
| Chồng rỗng | Gọi `pop()` và `peek()` | Mỗi thao tác ném `IndexError("ngăn xếp rỗng")`; chồng vẫn rỗng. |
| Chồng 1 thùng | `push("TH01")`, `peek()`, `pop()` | `peek()` trả `"TH01"` mà không xóa; `pop()` trả `"TH01"`; chồng rỗng, `size()` là `0`. |
| Push sau khi đã pop | `push("TH01")`, `pop()`, `push("TH02")`, `peek()`, `pop()` | Hai lần `pop()` lần lượt trả `"TH01"` và `"TH02"`; sau lần thêm lại, đỉnh là `"TH02"`. |
| Peek liên tiếp 2 lần | `push("TH01")`, `push("TH02")`, gọi `peek()` hai lần | Cả hai lần đều trả `"TH02"`; `size()` vẫn là `2` và lần `pop()` kế tiếp trả `"TH02"`. |

## 7. Nếu cài bằng chuỗi nút (Linked List)

Nên đặt đỉnh ở `head`. Thêm nút mới làm `head` và xóa nút `head` đều O(1). Với danh sách liên kết đơn, lấy nút cuối ở `tail` thường phải duyệt tìm nút đứng trước nên tốn O(n). Máy quét không cần sửa nếu lớp vẫn giữ nguyên giao diện `push`, `pop`, `peek`, `is_empty`, `size` và hành vi của chúng; chỉ phần cài đặt bên trong thay đổi.
