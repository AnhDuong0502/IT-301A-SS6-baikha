# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity` (`int`, sức chứa tối đa của hàng chờ, `>= 1`) | Đối tượng `KitchenQueue` rỗng với mảng cố định `_data` gồm `capacity` ô `None`, `_size = 0`, `_front = 0`, `_rear = 0` | `capacity` không phải kiểu `int` (`2.5`, `"3"`) hoặc `capacity < 1` (`0`, `-3`) $\rightarrow$ ném `ValueError("Sức chứa phải là số nguyên dương")` |
| `enqueue(code)` | `code` (mã đơn, ví dụ `str` `"GF1"`) | Ghi mã đơn vào cuối hàng tại `_data[_rear]`, tăng `_size`, dịch `_rear` xoay vòng và trả về `True` | **Bẫy 1 (hàng đầy `_size == _capacity`):** trả về `False`, vùng lưu trữ và thứ tự đơn giữ nguyên. **Bẫy 2 & 3:** tự động ghi vòng về các ô trống đầu mảng |
| `dequeue()` | Không có tham số | Trả về mã đơn đứng đầu tại `_data[_front]`, gán lại ô vừa lấy bằng `None`, dịch `_front` xoay vòng và giảm `_size` | **Bẫy 1 (hàng rỗng `_size == 0`):** trả về `None`. **Bẫy 4:** gán `_data[_front] = None` ngay khi lấy để giải phóng tham chiếu thừa |
| `peek()`, `size()`, `is_full()`, `to_list()` | Không có tham số | `peek()`: mã đơn đầu hàng (không xóa); `size()`: số đơn đang chờ (`int`); `is_full()`: `True`/`False`; `to_list()`: `list` các đơn theo thứ tự từ đầu tới cuối hàng | Khi hàng rỗng: `peek()` trả `None`, `size()` trả `0`, `is_full()` trả `False`, `to_list()` trả `[]`. Khi xoay vòng (**Bẫy 2**): `to_list()` vẫn trả đúng thứ tự đơn cũ trước, đơn mới sau |

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

Để quản lý hàng chờ vòng trên mảng cố định `_data = [None] * capacity` mà không bao giờ phải dồn phần tử, lớp `KitchenQueue` lưu thêm 4 thuộc tính kiểu số nguyên (`O(1)` bộ nhớ):
- `_capacity`: sức chứa tối đa của mảng `_data`.
- `_front` (khởi tạo `0`): chỉ số của ô đang giữ **đơn đứng đầu hàng** (đơn vào sớm nhất hiện còn trong hàng).
- `_rear` (khởi tạo `0`): chỉ số của **ô trống kế tiếp** sẽ dùng để ghi đơn mới vào cuối hàng.
- `_size` (khởi tạo `0`): số lượng đơn hiện có trong hàng. Nhờ có `_size`, ta phân biệt tức thì trạng thái **hàng rỗng** (`_size == 0`) và **hàng đầy** (`_size == _capacity`) dù ở cả hai trạng thái này `_front` và `_rear` đều bằng nhau.

Mô phỏng vùng lưu trữ 3 ô (`KitchenQueue(3)`) qua từng bước của **Bẫy 2** (hàng 3 chỗ đã đầy, lấy 2 đơn, thêm 2 đơn mới):

| Bước | `_data` | Đầu hàng (`_front`) & Ô ghi tiếp (`_rear`) | Số đơn (`_size`) |
|---|---|---|---|
| Khởi tạo `KitchenQueue(3)` | `[None, None, None]` | `_front = 0` (rỗng), `_rear = 0` | `0` |
| `enqueue("A")` | `['A', None, None]` | `_front = 0` (`'A'`), `_rear = 1` | `1` |
| `enqueue("B")` | `['A', 'B', None]` | `_front = 0` (`'A'`), `_rear = 2` | `2` |
| `enqueue("C")` (đầy) | `['A', 'B', 'C']` | `_front = 0` (`'A'`), `_rear = 0` | `3` |
| `dequeue()` $\rightarrow$ `'A'` | `[None, 'B', 'C']` | `_front = 1` (`'B'`), `_rear = 0` | `2` |
| `dequeue()` $\rightarrow$ `'B'` | `[None, None, 'C']` | `_front = 2` (`'C'`), `_rear = 0` | `1` |
| `enqueue("D")` (vòng về ô 0) | `['D', None, 'C']` | `_front = 2` (`'C'`), `_rear = 1` | `2` |
| `enqueue("E")` (ghi ô 1, đầy) | `['D', 'E', 'C']` | `_front = 2` (`'C'`), `_rear = 2` | `3` |

Ở bước cuối, dù trong mảng vật lý `'D'` và `'E'` nằm ở ô `0, 1` còn `'C'` nằm ở ô `2`, đầu hàng vẫn là `_front = 2` (`'C'`) nên `to_list()` và các lệnh `dequeue()` tiếp theo trả ra đúng thứ tự `['C', 'D', 'E']`.

## 3. Công thức ô ghi và ô đầu hàng

- **Khi thêm đơn mới (`enqueue`):**
  - Ô ghi hiện tại là `_rear` (luôn thỏa mãn `_rear == (_front + _size) % _capacity`).
  - Sau khi gán `_data[_rear] = code`, chỉ số ô ghi kế tiếp được cập nhật bằng:
    `_rear = (_rear + 1) % _capacity`
- **Khi lấy đơn đầu hàng (`dequeue`):**
  - Đọc mã đơn tại `_data[_front]`, xóa tham chiếu bằng `_data[_front] = None`.
  - Chỉ số đơn đầu hàng mới được cập nhật bằng:
    `_front = (_front + 1) % _capacity`
- **Khi xuất danh sách từ đầu đến cuối (`to_list`):**
  - Đơn đứng thứ `i` tính từ đầu hàng (`0 <= i < _size`) nằm tại ô:
    `index = (_front + i) % _capacity`
- **Cơ chế "quay về đầu vùng" khi chạm ô cuối:**
  - Chỉ số hợp lệ của mảng gồm `capacity` ô chạy từ `0` đến `capacity - 1`. Khi con trỏ `_front` hoặc `_rear` đang ở ô cuối cùng `capacity - 1`, việc cộng thêm `1` đưa giá trị lên `capacity`. Phép chia lấy dư `capacity % capacity` cho kết quả bằng `0`, tự động đưa con trỏ nhảy vòng về ô đầu tiên của mảng trong thời gian `O(1)` mà không bao giờ tràn chỉ số (`IndexError`).

## 4. So với list và pop(0)

- **Số tham chiếu phải dịch với 200.000 đơn trên hàng 50 chỗ:**
  - **Bản cũ dùng `list` và `pop(0)`:** Trong Python, `list` là mảng động liên tiếp nên mỗi lần gọi `pop(0)` để lấy phần tử ở chỉ số `0`, toàn bộ `k - 1` tham chiếu phía sau phải dịch sang trái 1 ô (`O(k)`):
    - Nếu hàng đang đầy `50` chỗ rồi thực hiện `200.000` lượt lấy (xen kẽ thêm mới): mỗi lần `pop(0)` phải dịch `49` tham chiếu $\rightarrow$ tổng cộng **`49 × 200.000 = 9.800.000` lượt dịch tham chiếu**.
    - Trong kịch bản chạy thử của đề (duy trì 40 đơn chờ, `199.960` lần lấy khi hàng vừa tăng lên 41 đơn): mỗi lần `pop(0)` phải dịch `40` tham chiếu $\rightarrow$ tổng cộng **`40 × 199.960 = 7.998.400` lượt dịch tham chiếu**.
  - **Bản mới dùng mảng vòng (`KitchenQueue`):** Mỗi lượt `enqueue` và `dequeue` chỉ truy cập trực tiếp 1 ô theo chỉ số và cập nhật số nguyên bằng phép `%`, **số tham chiếu phải dịch là `0`** trên cả `200.000` đơn.

- **Cách mở rộng vùng lưu trữ (như mảng động) nếu sau này cho phép tăng gấp đôi sức chứa khi `_front != 0`:**
  - Khi hàng đầy (`_size == old_cap`) và muốn mở rộng lên `new_cap = 2 * old_cap`, **không được chép nguyên xi theo chỉ số vật lý `0 .. old_cap - 1`** (vì như ở cuối Bẫy 2 mảng đang là `['D', 'E', 'C']` với `_front = 2`, nếu chép thẳng thành `['D', 'E', 'C', None, None, None]` thì các ô trống mới lại chèn vào giữa `'C'` và `'D'`, làm hỏng thứ tự vòng).
  - **Quy trình chép đúng thứ tự:**
    1. Tạo mảng mới `new_data = [None] * new_cap`.
    2. Duyệt `i` từ `0` đến `_size - 1`, chép lần lượt từng đơn theo thứ tự logic từ đầu hàng về đầu mảng mới ("duỗi thẳng" vòng tròn):
       `new_data[i] = self._data[(self._front + i) % old_cap]`
    3. Cập nhật `self._data = new_data`, `self._capacity = new_cap`, đặt lại `self._front = 0` và `self._rear = self._size`. Khi đó thứ tự FIFO được bảo toàn nguyên vẹn (`['C', 'D', 'E', None, None, None]`).

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Khởi tạo sai sức chứa: `KitchenQueue(0)`, `KitchenQueue(-3)`, `KitchenQueue(2.5)`, `KitchenQueue("3")` | Ném `ValueError("Sức chứa phải là số nguyên dương")` ở cả 4 trường hợp | Ném `ValueError("Sức chứa phải là số nguyên dương")` (Đạt) |
| **Bẫy 1 (Đầy & rỗng):** `q = KitchenQueue(2)`; thêm `"A", "B", "C"`; sau đó `dequeue()` 3 lần và `peek()` | Thêm trả `[True, True, False]`, `is_full() == True`; 3 lần lấy trả `"A"`, `"B"`, `None`; `peek()` trả `None` | Trả đúng `[True, True, False]`, `True`, `"A"`, `"B"`, `None`, `None` (Đạt) |
| **Bẫy 2 (Xoay vòng 3 chỗ):** `q = KitchenQueue(3)`; thêm `"A", "B", "C"`; lấy 2 lần; thêm `"D", "E"`; gọi `to_list()` | `to_list()` trả `['C', 'D', 'E']`, `is_full() == True`, lấy hết 3 lần ra `['C', 'D', 'E']` | `to_list()` ra `['C', 'D', 'E']`, `is_full() == True`, lấy ra `['C', 'D', 'E']` (Đạt) |
| **Bẫy 3 (Hàng 1 chỗ):** `q = KitchenQueue(1)`; lặp 5 lần: `enqueue(k)`, `enqueue(99)`, `dequeue()` | Mỗi vòng: lần thêm đầu `True`, thêm `99` trả `False`, `dequeue()` trả đúng `k` | Cả 5 vòng đều trả `True`, `False`, `k` (Đạt) |
| **Bẫy 4 (Không giữ tham chiếu thừa):** `q = KitchenQueue(3)`; `enqueue("A")`; `dequeue()`; kiểm tra `q._data` | `q._data == [None, None, None]` (mọi ô đều là `None`) | `q._data == [None, None, None]` (Đạt) |
| **Bẫy 5 (Hiệu năng 200.000 đơn, không dồn):** `KitchenQueue(50)`, thêm `200.000` đơn `GF0..GF199999`, hễ `size() > 40` thì `dequeue()` | Hoàn thành dưới 1 giây; đã nấu `199960`, đang chờ `40`, `peek()` là `"GF199960"` | Chạy xong ~0.06 giây; đã nấu `199960`, đang chờ `40`, đầu hàng `"GF199960"` (Đạt) |
| **Kịch bản mẫu `main`:** `KitchenQueue(3)`, thêm `GF1..GF4`, nấu 1, thêm `GF5`, nấu 4 lần | In khớp từng dòng mẫu trong `README.md` | Khớp 100% kịch bản mẫu (Đạt) |

## 6. Độ phức tạp

*(Với `c = capacity` là sức chứa cố định của hàng chờ và `k = _size <= c` là số đơn hiện đang chờ):*

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `KitchenQueue(capacity)` (`__init__`) | `O(c)` | `O(c)` (cấp phát mảng cố định `_data` một lần duy nhất) |
| `enqueue(code)` | `O(1)` | `O(1)` |
| `dequeue()` | `O(1)` | `O(1)` |
| `peek()` | `O(1)` | `O(1)` |
| `size()` | `O(1)` | `O(1)` |
| `is_full()` | `O(1)` | `O(1)` |
| `to_list()` | `O(k)` (tối đa `O(c)`) | `O(k)` (tối đa `O(c)`, tạo list kết quả mới, không thêm ô vào `_data`) |
