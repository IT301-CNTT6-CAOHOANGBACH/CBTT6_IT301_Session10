# Phân tích và thiết kế: kiểm tra thẻ định dạng

## 1. Phân tích Input/Output

| Hàm | Input | Output khi hợp lệ | Output khi không hợp lệ |
|---|---|---|---|
| `find_tags(text)` (có sẵn) | `text`: chuỗi mô tả (`str`) | Danh sách `(vị_trí, thẻ)` theo thứ tự xuất hiện; vị trí là chỉ số của `<`. Trả `[]` nếu không có thẻ. | Bỏ qua dấu `<` không tạo thành thẻ dạng `<ten>`, `</ten>` hoặc `<ten/>`. |
| `check_tags(text)` | `text`: chuỗi mô tả (`str`) | `None` nếu các thẻ mở/đóng đúng thứ tự; thẻ tự đóng không cần ghép cặp. | Trả về chuỗi lỗi đầu tiên: thẻ đóng không có thẻ mở; không khớp với thẻ mở gần nhất; hoặc thẻ mở sau cùng chưa đóng. |
| `review_message(text)` | `text`: chuỗi mô tả (`str`) | Chuỗi `Hợp lệ (N thẻ).`, với `N` gồm cả thẻ tự đóng. | Chuỗi `Từ chối: ` nối với thông báo lỗi của `check_tags`. |

Ví dụ lỗi:

- `"<b>Giảm <i>50%</b></i>"` trả `Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8`.
- `"Giá < 100k, </u>bảo hành"` trả `Thẻ </u> ở vị trí 12 không có thẻ mở`; dấu `<` trong phép so sánh không phải thẻ.
- `"<b>Hàng <i>mới"` trả `Thẻ <i> ở vị trí 8 chưa đóng`.
- `"<b>A</b><br/>"` được `review_message` báo `Hợp lệ (3 thẻ).`.

## 2. Thiết kế Stack

Stack chứa các thẻ mở chưa được đóng. Mỗi phần tử là cặp `(tên_thẻ_chữ_thường, vị_trí_mở)`. Tên được chuyển về chữ thường để so khớp không phân biệt hoa thường; vị trí giúp báo chính xác vị trí của thẻ mở trong lỗi. Khi gặp thẻ mở, đẩy cặp vào stack. Thẻ tự đóng được bỏ qua. Khi gặp thẻ đóng, so tên với phần tử trên cùng: nếu stack rỗng thì không có thẻ mở; nếu tên khác thì báo không khớp; nếu trùng thì lấy phần tử trên cùng ra.

## 3. Chạy tay

Với mô tả `<b>Giảm <i>50%</b></i>`:

| Thẻ gặp (vị trí) | Xử lý | Stack sau thẻ (đáy → đỉnh) |
|---|---|---|
| `<b>` (0) | Đẩy `("b", 0)` | `[("<b>", 0)]` |
| `<i>` (8) | Đẩy `("i", 8)` | `[("<b>", 0), ("<i>", 8)]` |
| `</b>` (14) | So với đỉnh là `i`; khác `b`, nên trả lỗi ngay | `[("<b>", 0), ("<i>", 8)]` |

Không tiếp tục tới `</i>` vì lỗi đầu tiên đã được xác định tại `</b>`.

## 4. So sánh với Lesson 02

Ba tình huống sai dấu ngoặc có cách xử lý tương ứng:

1. Gặp dấu đóng khi stack rỗng (ngoặc đóng thừa) → thẻ đóng **không có thẻ mở**.
2. Dấu đóng không khớp với dấu mở trên đỉnh stack → thẻ đóng **không khớp** với thẻ mở gần nhất.
3. Hết chuỗi mà stack còn phần tử → thẻ mở **chưa đóng**; báo phần tử trên cùng.

## 5. Vì sao báo thẻ mở sau cùng?

Thẻ mở sau cùng là phần tử trên đỉnh stack. Với quy tắc lồng thẻ, nó phải được đóng trước các thẻ bên ngoài. Nếu đến hết mô tả mà nó vẫn còn trên stack, đây là thẻ gần điểm lỗi nhất và là thẻ đang chặn việc đóng đúng thứ tự của các thẻ ngoài. Vì vậy thông báo lỗi chỉ rõ thẻ mở trên cùng.

## 6. Phản biện và mở rộng

### Đếm số lượng theo tên là chưa đủ

`"<b><i></b></i>"` có một thẻ mở và một thẻ đóng cho cả `b` lẫn `i`, nên cách đếm riêng từng tên sẽ cho rằng cân bằng. Tuy nhiên, `</b>` xuất hiện khi `<i>` còn nằm trên đỉnh stack, nên thứ tự lồng sai và mô tả không hợp lệ.

### Hỗ trợ thuộc tính

Nếu cần nhận dạng `<a href=...>`, phần nhận dạng và phân tích cú pháp trong `find_tags` phải thay đổi để đọc tên thẻ trước thuộc tính, xử lý dấu ngoặc kép/giá trị thuộc tính và vẫn phân biệt thẻ đóng, thẻ tự đóng. Stack vẫn giữ tên thẻ đã chuẩn hóa cùng vị trí mở; cách đẩy thẻ mở, so sánh với đỉnh khi đóng, và phát hiện ba loại lỗi không đổi.

## 7. Bộ test và độ phức tạp

Các kết quả chạy thật dưới đây lấy từ `review_message` hoặc `check_tags` tương ứng; bảng bao phủ các bẫy trong đề và có nhiều hơn sáu đầu vào.

| Đầu vào | Kết quả dự kiến (tính tay) | Kết quả chạy thật |
|---|---|---|
| `<b>Tai nghe</b> <i>chống ồn</i><br/>Pin <b>30 giờ</b>` | `Hợp lệ (7 thẻ).` | `Hợp lệ (7 thẻ).` |
| `<b>Giảm <i>50%</b></i>` | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` |
| `Giá < 100k, </u>bảo hành 12 tháng` | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` |
| `<B>Hàng chính hãng</b>` | `Hợp lệ (2 thẻ).` | `Hợp lệ (2 thẻ).` |
| `<ul><li>Màu đen<li>Màu trắng</ul>` | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` |
| `Không có thẻ nào` | `Hợp lệ (0 thẻ).` | `Hợp lệ (0 thẻ).` |
| `<b>Hàng <i>mới` | `Từ chối: Thẻ <i> ở vị trí 8 chưa đóng` | `Từ chối: Thẻ <i> ở vị trí 8 chưa đóng` |
| `"<b>" * 20000 + "x" + "</b>" * 20000` (được tạo trong test) | `check_tags` trả `None` | `check_tags` trả `None` |

Gọi `n` là độ dài mô tả và `t` là số thẻ được nhận dạng. Phần duyệt danh sách thẻ và thao tác stack tốn `O(t)` thời gian, stack dùng `O(t)` bộ nhớ phụ trong trường hợp lồng sâu nhất. Với bộ nhận dạng quét tuyến tính, tổng thời gian là `O(n + t)` (tương đương `O(n)`). Hàm `find_tags` có sẵn giữ nguyên; do dùng `str.find(">")` mỗi khi gặp `<`, trường hợp đầu vào có rất nhiều dấu `<` không có `>` có thể khiến bước nhận dạng tốn `O(n^2)`. Danh sách kết quả của `find_tags` cũng chiếm `O(t)` bộ nhớ; `check_tags` không dùng đệ quy.
