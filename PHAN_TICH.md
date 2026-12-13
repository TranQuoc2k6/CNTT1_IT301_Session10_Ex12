# Phân tích và thiết kế: sản phẩm đã xem gần đây

## 1. Input / Output

| Phương thức | Đầu vào | Trả về / tác dụng | Trong các bẫy |
|---|---|---|---|
| `RecentlyViewed(limit)` | `limit: int` (`>= 1`) | Khởi tạo `deque(maxlen=limit)` rỗng | `limit` là `0`, `-1`, `2.5`, `"3"`: báo `ValueError("Giới hạn phải là số nguyên dương")` |
| `view(product)` | `product: str` | Chuẩn hóa (`strip().upper()`), đưa lên đầu danh sách (không trả về gì) | - Xem lại mã đã có: đưa lên đầu, không trùng<br>- `"   "`, `""`: bỏ qua<br>- Giới hạn `1`: luôn chỉ còn sản phẩm vừa xem |
| `items()` | Không có | `list[str]`: mã sản phẩm mới nhất trước | Danh sách rỗng trả `[]` |
| `set_limit(limit)`, `clear()` | `limit: int` / không có | Đổi `maxlen` (giữ các mã mới nhất nếu giảm) / xóa sạch lịch sử | `set_limit` sai kiểu hoặc `< 1`: báo `ValueError`, giữ nguyên danh sách cũ |

## 2. Đầu nào là mới nhất; `maxlen` bỏ phía nào

- Chọn **đầu trái** của `deque` là **mới nhất** (chèn bằng `appendleft`), đầu phải là **cũ nhất**.
- Khi `deque` đã đủ `maxlen` phần tử, lệnh `appendleft` tự động đẩy bỏ phần tử ở **đầu phải** — chính là sản phẩm **cũ nhất** (nếu thêm nhầm bằng `append` vào đầu phải khi đầu trái là mới nhất thì `maxlen` sẽ đẩy mất sản phẩm mới nhất).

## 3. Các bước của `view`; chạy tay

- **Các bước của `view(product)`:**
  1. Chuẩn hóa `code = product.strip().upper()`; nếu rỗng thì dừng.
  2. Nếu `code in self._items`: gọi `self._items.remove(code)` để bỏ vị trí cũ.
  3. Gọi `self._items.appendleft(code)` để đưa lên đầu trái (nếu đầy, `deque` tự bỏ đầu phải).

| Lượt xem | Danh sách sau lượt (`items()`) |
|---|---|
| `SP01` | `['SP01']` |
| `sp02` | `['SP02', 'SP01']` |
| `' SP03 '` | `['SP03', 'SP02', 'SP01']` |
| `SP04` | `['SP04', 'SP03', 'SP02']` (`SP01` bị đẩy khỏi đầu phải) |
| `SP02` | `['SP02', 'SP04', 'SP03']` (`SP02` được xóa vị trí cũ rồi đưa lên đầu) |

- **Phép so sánh & so với `list.insert(0, ...)`:**
  - Kiểm tra và xóa `code` trên `deque` dài `N` tốn tối đa `N` phép so sánh (`O(N)`). Test dùng giới hạn `N = 20` cho `200.000` lượt xem vẫn chạy xong rất nhanh (`~0.08s`) vì `N = 20` là hằng số nhỏ.
  - So với `list.insert(0, ...)`: `insert(0, ...)` luôn phải dịch toàn bộ phần tử sang phải (`O(N)` mỗi lần chèn) và không có `maxlen` tự động bỏ phần tử cũ nhất ở cuối như `deque`.

## 4. `set_limit`

- Vì `deque.maxlen` không thể sửa trực tiếp sau khi khởi tạo, `set_limit(limit)` kiểm tra `limit` hợp lệ trước (sai thì báo `ValueError` và giữ nguyên danh sách), sau đó tạo `new_items = deque(maxlen=limit)` mới và duyệt lấy tối đa `limit` phần tử đầu tiên từ đầu trái (tức các sản phẩm mới nhất) sang `new_items`.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `limit=3`, xem `A, B, C, D` | `['D', 'C', 'B']` | `['D', 'C', 'B']` |
| `limit=3`, xem `A, B, C, A` | `['A', 'C', 'B']` | `['A', 'C', 'B']` |
| `limit=3`, xem `'sp01', ' SP01 ', '   ', ''` | `['SP01']` | `['SP01']` |
| `limit=1`, xem `A, B` | `['B']` | `['B']` |
| `limit=4` (`ABCD`) -> `set_limit(2)` -> `set_limit(3)` -> xem `E, F` | `['D', 'C']` rồi `['F', 'E', 'D']` | `['D', 'C']` rồi `['F', 'E', 'D']` |
| `RecentlyViewed(0)` / `set_limit(0)` / `200.000` lượt (`limit=20`) | Báo `ValueError` / `['SP49', 'SP48']` `< 2s` | Báo `ValueError` / `['SP49', 'SP48']` (`0.08s`) |

## 6. Độ phức tạp

- `view`: **`O(N)`** thời gian (do kiểm tra `in` và `remove` trên tối đa `N` phần tử; `appendleft` là `O(1)`), **`O(1)`** bộ nhớ phụ.
- `items`: **`O(N)`** thời gian và **`O(N)`** bộ nhớ phụ (chép sang `list`).
- `set_limit`: **`O(N)`** thời gian và **`O(N)`** bộ nhớ phụ (tạo `deque` mới tối đa `limit` phần tử).
- **Vì sao chấp nhận được khi `N` nhỏ:** Trên ứng dụng điện thoại, giới hạn sản phẩm xem gần đây rất nhỏ (mặc định `N = 20`), nên `O(N)` chỉ mất vài chục phép so sánh mỗi lượt xem, không gây chậm khi mở trang sản phẩm.
