# Phân tích lỗi: kiểm tra dấu ngoặc trong mẫu tin nhắn

## 1. matches của mã hiện tại; viết lại

- **Kết quả của `matches("{", "]")` ở mã hiện tại:** Trả về `True`. Nguyên nhân là hàm cũ chỉ kiểm tra `open_ch` có nằm trong tập dấu mở `"([{"` và `close_ch` có nằm trong tập dấu đóng `")]}"` hay không, chứ không đối chiếu xem hai ký tự có thuộc cùng một loại ngoặc tương ứng hay không.
- **Viết lại hàm `matches(open_ch, close_ch)`:**

```python
def matches(open_ch, close_ch):
    # True nếu dấu mở open_ch và dấu đóng close_ch là một cặp: (), [] hoặc {}.
    return (
        (open_ch == "(" and close_ch == ")")
        or (open_ch == "[" and close_ch == "]")
        or (open_ch == "{" and close_ch == "}")
    )
```

## 2. Chạy tay mẫu thiếu dấu đóng

Xét chuỗi `"Đơn (dự kiến {ngay}"` qua từng ký tự:

| *Ký tự* | *Ngăn xếp sau ký tự* |
| ----- | ----- |
| `Đ`, `ơ`, `n`, `' '` | `[]` |
| `(` | `['(']` |
| `d`, `ự`, `' '`, `k`, `i`, `ế`, `n`, `' '` | `['(']` |
| `{` | `['(', '{']` |
| `n`, `g`, `a`, `y` | `['(', '{']` |
| `}` | `['(']` (pop `'{'`, khớp `'}'`) |

- **Khi hết chuỗi:** Ngăn xếp vẫn còn `['(']` (dấu mở `'('` chưa có dấu đóng tương ứng).
- **Hàm hiện tại trả gì:** Trả về `True` (sai), vì kết thúc vòng lặp hàm cũ `return True` luôn mà không kiểm tra ngăn xếp có rỗng hay không.

## 3. Chạy tay mẫu đóng thừa; cách sửa

- **Chạy tay `"Hoàn tiền) cho đơn {ma_don}"` trên mã hiện tại:**
  - Duyệt từ `'H'` đến `'n'`, không có dấu ngoặc nào nên ngăn xếp vẫn rỗng (`stack == []`).
  - Khi gặp ký tự `')'` (thuộc `")]}"`), chương trình chạy vào nhánh `elif ch in ")]}":` và gọi `top = stack.pop()` trong lúc `stack` đang rỗng.
  - Dòng `top = stack.pop()` ném ra lỗi **`IndexError: pop from empty list`**, làm công cụ kiểm tra dừng đột ngột và bỏ qua tất cả các mẫu tin nhắn phía sau.
- **Cách sửa:** Kiểm tra ngăn xếp có rỗng trước khi gọi `pop()`; nếu rỗng thì trả về `False` ngay:

```python
if not stack:
    return False
top = stack.pop()
```

## 4. Ba kiểu sai và ba dòng xử lý

| *Kiểu sai* | *Dòng xử lý* |
| ----- | ----- |
| Lệch cặp | `if not matches(top, ch): return False` |
| Đóng thừa | `if not stack: return False` |
| Mở thừa | `return len(stack) == 0` |

## 5. Số lần push, pop; Big-O

Giả sử mẫu tin nhắn có độ dài $n$ ký tự:

- **Số lần `push` tối đa:** $n$ lần (khi toàn bộ $n$ ký tự của chuỗi đều là dấu mở).
- **Số lần `pop` tối đa:** $n$ lần (mỗi dấu mở được đẩy vào ngăn xếp chỉ có thể được lấy ra tối đa 1 lần).
- **Độ phức tạp thời gian (Big-O):** $O(n)$ — duyệt qua từng ký tự của chuỗi đúng một lần; mỗi thao tác `append`, `pop` và kiểm tra điều kiện đều tốn $O(1)$.
- **Độ phức tạp bộ nhớ phụ (Big-O):** $O(n)$ — trong trường hợp xấu nhất (chuỗi gồm toàn dấu mở), ngăn xếp lưu tối đa $n$ phần tử.

## 6. Bộ dữ liệu thử

| *Dữ liệu* | *Kết quả mong đợi* | *Sau khi sửa* |
| ----- | ----- | ----- |
| `""` | `True` (Hợp lệ) | `True` (Hợp lệ) |
| `"([)]"` | `False` (Sai ngoặc) | `False` (Sai ngoặc) |
| `")("` | `False` (Sai ngoặc) | `False` (Sai ngoặc) |
| `"({[a]})"` | `True` (Hợp lệ) | `True` (Hợp lệ) |
| `"((("` | `False` (Sai ngoặc) | `False` (Sai ngoặc) |

- **Phản biện đề xuất chỉ đếm số dấu mở và số dấu đóng:** Cách đếm tổng số lượng sẽ cho kết quả sai với các chuỗi như `"{[}]"` hoặc `"([)]"`. Cụ thể, `"{[}]"` có 2 dấu mở (`{`, `[`) và 2 dấu đóng (`}`, `]`) — tổng số dấu mở bằng tổng số dấu đóng — nhưng thứ tự đóng mở bị lệch cặp/chéo nhau nên thực tế là **Sai ngoặc** (`False`). Việc chỉ đếm số lượng bỏ qua loại ngoặc và nguyên tắc LIFO (mở sau phải đóng trước).
