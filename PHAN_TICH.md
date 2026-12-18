# Phân tích và thiết kế: Quay lại, Tiến tới VnExpress

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập | `Đang đọc: <MÃ>` | Mới mở ứng dụng đang ở trang chủ `A100` |
| 2 | Mã bài (str, dạng `A` + 3 chữ số, không phân biệt hoa thường) | `Đang đọc: <MÃ>` (đẩy bài cũ vào `back`, xóa sạch `forward`) | `Lỗi: Mã bài phải có dạng A và 3 chữ số` hoặc `Lỗi: Bạn đang đọc bài <MÃ>` (trạng thái giữ nguyên) |
| 3 | Không cần nhập | `Đang đọc: <MÃ>` (đẩy bài hiện tại vào `forward`, lấy bài gần nhất ở `back`) | `back` rỗng in: `Lỗi: Không có bài để quay lại` |
| 4 | Không cần nhập | `Đang đọc: <MÃ>` (đẩy bài hiện tại vào `back`, lấy bài trên đỉnh `forward`) | `forward` rỗng in: `Lỗi: Không có bài để tiến tới` |
| 5 (2 loại lịch sử) | Loại lịch sử 1 hoặc 2 (str) | Danh sách mã ngăn cách bằng `, ` (bài sẽ tới trước đứng trước), không làm đổi `back`/`forward` | Lịch sử rỗng in `(trống)`; chọn loại sai in: `Lựa chọn không hợp lệ.` |
| Menu chính | Lựa chọn 1-6 (str) | Chạy đúng chức năng; chọn 6 in `Cảm ơn bạn đã đọc VnExpress!` rồi dừng | Nhập sai (chữ, số ngoài 1-6, Enter trống) in: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` rồi hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo `reader = Reader()` (`current = "A100"`, `back = deque(maxlen=5)`, `forward = []`).
2. Chạy vòng lặp `while True`:
   - In menu chính 1-6 và đọc lựa chọn của người dùng.
   - Chọn 1: in `Đang đọc: <reader.current>`.
   - Chọn 2: nhập mã bài, gọi `visit(reader, text)` để kiểm tra định dạng, kiểm tra khác bài đang đọc, đưa bài hiện tại vào `back`, cập nhật `current`, xóa sạch `forward`. Có `ValueError` thì in `Lỗi: <thông báo>`.
   - Chọn 3: gọi `go_back(reader)`; nếu `back` rỗng thì bắt lỗi và in `Lỗi: Không có bài để quay lại`.
   - Chọn 4: gọi `go_forward(reader)`; nếu `forward` rỗng thì bắt lỗi và in `Lỗi: Không có bài để tiến tới`.
   - Chọn 5: hiện menu phụ (1 quay lại, 2 tiến tới), gọi `history(reader, "back" / "forward")` in danh sách hoặc `(trống)`.
   - Chọn 6: in lời cảm ơn rồi `break` thoát chương trình.
   - Nhập khác 1-6: báo lựa chọn không hợp lệ và quay lại menu.

## 3. Trạng thái sau từng thao tác

| Thao tác | current | back (cũ -> mới) | forward (đáy -> đỉnh) |
|---|---|---|---|
| Khởi tạo `Reader()` | A100 | `[]` | `[]` |
| Quay lại (lỗi rỗng) | A100 | `[]` | `[]` |
| Mở `a201` (`A201`) | A201 | `[A100]` | `[]` |
| Mở `A202` | A202 | `[A100, A201]` | `[]` |
| Mở `A202` (lỗi đang đọc) | A202 | `[A100, A201]` | `[]` |
| Quay lại | A201 | `[A100]` | `[A202]` |
| Quay lại | A100 | `[]` | `[A202, A201]` |
| Tiến tới | A201 | `[A100]` | `[A202]` |
| Mở `A305` (xóa `forward`) | A305 | `[A100, A201]` | `[]` |
| Mở tiếp `A306..A309` (quá 5 bài) | A309 | `[A201, A305, A306, A307, A308]` | `[]` |

## 4. deque(maxlen) và Big-O

Vì sao xóa phần tử đầu list mỗi lần đầy là chậm và dễ sai:
- Nếu dùng `list` và gọi `pop(0)` khi đầy, mỗi lần xóa ở đầu list phải dịch toàn bộ các phần tử phía sau sang trái, tốn O(k) (nếu giới hạn lớn sẽ rất chậm).
- Ngoài ra việc tự kiểm tra đầy rồi tự xóa thủ công dễ nhầm đầu (ví dụ xóa cuối bằng `pop()` thay vì xóa đầu), dẫn đến mất nhầm bài vừa đọc thay vì bài cũ nhất.

`deque(maxlen=5)` làm gì khi `append` lúc đã đủ 5 phần tử:
- Khi gọi `back.append(item)` lúc `back` đã có đủ 5 phần tử, `deque` tự động bỏ phần tử cũ nhất ở đầu trái rồi thêm phần tử mới vào đầu phải trong đúng O(1). Nhờ vậy kích thước không bao giờ vượt 5 và bài vừa đọc luôn được giữ ở cuối.

Big-O thời gian các thao tác:
- `visit`: O(1) cho việc kiểm tra và `back.append(...)`; xóa `forward.clear()` tốn O(m) với m là số bài đang nằm trong `forward` (tính khấu hao qua cả quá trình duyệt là O(1) vì mỗi bài chỉ vào `forward` tối đa một lần trước khi bị xóa).
- `go_back`: O(1) (`forward.append` và `back.pop()` đều ở cuối).
- `go_forward`: O(1) (`back.append` và `forward.pop()` đều ở cuối).
- `history`: O(k) với k là số bài trong danh sách cần xem (với `back` tối đa 5 bài nên là O(1)).
