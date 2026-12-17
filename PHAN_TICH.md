# Phân tích lỗi: băng chuyền đóng gói cài bằng list đổi đầu cuối

## 1. _items sau bốn lần enqueue; peek đọc chỗ nào
Sau khi enqueue TK201, TK202, TK203, TK204 bằng insert(0): _items = ["TK204", "TK203", "TK202", "TK201"]
peek đọc _items[0] nên trả "TK204" (đơn mới nhất, sai; đơn tiếp theo phải là "TK201" ở cuối list)

## 2. take_batch khi còn ít đơn
Mã cũ gọi pop() đủ k lần nên khi còn ít hơn k đơn sẽ lỗi IndexError: pop from empty list; sửa bằng cách dừng khi hết đơn

## 3. Chi phí enqueue; số đo
enqueue dùng insert(0) phải dịch toàn bộ list nên O(n) mỗi lần, n đơn là O(n²)

| Số đơn | Thời gian thêm (giây) |
|---|---|
| 20.000 | 0,22 |
| 40.000 | 0,85 |
| 80.000 | 3,4 |

Phiên bản Python và máy đo: Python 3.14.4 64-bit, Windows, CPU Intel64 Family 6 Model 186

## 4. Cách lưu mới; phương thức phải viết lại
Dùng collections.deque; viết lại enqueue (append), dequeue (popleft), peek (_items[0]), take_batch (popleft tối đa k đơn); size giữ nguyên len

## 5. Big-O của take_batch
O(k), chính xác là O(min(k, n))

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Rỗng | peek None, dequeue None, take_batch(2) trả [] | Đạt |
| Enqueue A, B, C | peek A; dequeue A; peek B | Đạt |
| Enqueue A, B; take_batch(3) | Trả ["A", "B"], lần sau trả [] | Đạt |
| 200.000 đơn | peek 0, take_batch(2) trả [0, 1], size 199998, dưới 1 giây | Đạt |
