# Phân tích và thiết kế: tra cứu kho trang sức PNJ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem kho** | Chọn `"1"` (`str`) | In từng dòng `<vị trí>. <mã> \| <tên>`, chỉ số từ `0` | Kho rỗng: không in dòng sản phẩm nào, không báo lỗi |
| **2. Tra mã sản phẩm** | `Mã sản phẩm` (`str`, dạng `PNJ` + 4 chữ số, không phân biệt hoa thường, bỏ khoảng trắng hai đầu) | - Có trong kho: `Tìm thấy <MÃ> \| <Tên> ở vị trí <i> (<k> lần xét)`.<br>- Không có: `Không có <MÃ> (<k> lần xét)`. | - **Bẫy 1 (đầu/cuối):** `PNJ1003` -> vị trí `0` (`3` lần xét); `PNJ1030` -> vị trí `6` (`3` lần xét).<br>- **Bẫy 2 (không có):** `PNJ1020` -> `Không có PNJ1020 (3 lần xét)`.<br>- **Bẫy 3 (kho rỗng):** `Không có <MÃ> (0 lần xét)`.<br>- Sai định dạng mã (`PNJ10`): `Lỗi: Mã sản phẩm phải có dạng PNJ và 4 chữ số`. |
| **3. Thêm sản phẩm** | `Mã sản phẩm` (`str`), `Tên sản phẩm` (`str`, `1..30` ký tự sau `.strip()`) | Chèn vào đúng vị trí giữ thứ tự tăng dần theo mã, in `Đã thêm <MÃ> ở vị trí <i>` | - **Bẫy 3 & 4:** Kho rỗng thêm ở `0`; mã nhỏ nhất vào `0`, lớn nhất vào cuối.<br>- Mã sai dạng: `Lỗi: Mã sản phẩm phải có dạng PNJ và 4 chữ số`.<br>- Mã trùng (`pnj1008`): `Lỗi: Mã sản phẩm đã có: PNJ1008`.<br>- Tên rỗng hoặc `> 30` ký tự: `Lỗi: Tên sản phẩm phải có từ 1 đến 30 ký tự`. |
| **4. Thoát** | Chọn `"4"` (`str`) | In `Kho có <n> sản phẩm. Tạm biệt!` và thoát | Chọn menu ngoài `1..4`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. **Khởi tạo:** Gọi `items = make_stock()` (7 sản phẩm mẫu đã xếp tăng dần theo mã).
2. **Vòng lặp menu (`while True`):**
   - In menu chính qua `show_menu()`, đọc lựa chọn `choice`.
   - **Chọn `"1"`:** Duyệt `enumerate(items)` in chỉ số, mã và tên.
   - **Chọn `"2"`:** Nhập mã → chuẩn hóa bằng `check_code` → gọi `find_item(items, clean_code)` tìm kiếm nhị phân trên đoạn đóng `[0, len(items) - 1]` → in kết quả kèm số lần xét (hoặc bắt `ValueError` in `Lỗi: ...`).
   - **Chọn `"3"`:** Nhập mã và tên → gọi `add_item(items, code_text, name_text)`: kiểm tra mã bằng `check_code`, tìm vị trí chèn bằng `insert_position` (tìm kiếm nhị phân), kiểm tra trùng tại vị trí `pos`, kiểm tra độ dài tên `[1, 30]`, chèn `items.insert(pos, ...)` → in thông báo (hoặc `Lỗi: ...`).
   - **Chọn `"4"`:** In tổng số sản phẩm và thoát.

## 3. Tìm kiếm nhị phân: giải thuật, lưu đồ, chạy tay

**Các bước giải thuật `find_item(items, code)`:**
- **B1:** Khởi tạo `lo = 0`, `hi = len(items) - 1`, `steps = 0`.
- **B2:** Nếu `lo > hi`, trả về `(None, steps)`.
- **B3:** Tính `mid = (lo + hi) // 2`, tăng `steps += 1`.
- **B4:** Nếu `items[mid][0] == target`, trả về `(mid, steps)`.
- **B5:** Nếu `items[mid][0] < target`, gán `lo = mid + 1`; ngược lại gán `hi = mid - 1`. Quay lại **B2**.

```mermaid
flowchart TD
    S["B1: lo = 0, hi = len(items) - 1, steps = 0"] --> C{"B2: lo <= hi?"}
    C -- "Không" --> R1["Trả (None, steps)"]
    C -- "Có" --> M["B3: mid = (lo + hi) // 2; steps += 1"]
    M --> E{"B4: items[mid][0] == target?"}
    E -- "Có" --> R2["Trả (mid, steps)"]
    E -- "Không" --> L{"B5: items[mid][0] < target?"}
    L -- "Có" --> U1["lo = mid + 1"] --> C
    L -- "Không" --> U2["hi = mid - 1"] --> C
```

**Chạy tay trên 7 mã mẫu** `["PNJ1003"(0), "PNJ1008"(1), "PNJ1012"(2), "PNJ1017"(3), "PNJ1021"(4), "PNJ1026"(5), "PNJ1030"(6)]`:

| Truy vấn | Lần xét | `lo` | `hi` | `mid` | `items[mid][0]` | Hành động tiếp theo | Kết quả |
|---|---|---|---|---|---|---|---|
| **`PNJ1003`** | 1 | `0` | `6` | `3` | `PNJ1017` | `PNJ1017 > PNJ1003` → `hi = 2` | — |
| | 2 | `0` | `2` | `1` | `PNJ1008` | `PNJ1008 > PNJ1003` → `hi = 0` | — |
| | 3 | `0` | `0` | `0` | `PNJ1003` | Khớp! | **`(0, 3)`** |
| **`PNJ1030`** | 1 | `0` | `6` | `3` | `PNJ1017` | `PNJ1017 < PNJ1030` → `lo = 4` | — |
| | 2 | `4` | `6` | `5` | `PNJ1026` | `PNJ1026 < PNJ1030` → `lo = 6` | — |
| | 3 | `6` | `6` | `6` | `PNJ1030` | Khớp! | **`(6, 3)`** |
| **`PNJ1020`** | 1 | `0` | `6` | `3` | `PNJ1017` | `PNJ1017 < PNJ1020` → `lo = 4` | — |
| | 2 | `4` | `6` | `5` | `PNJ1026` | `PNJ1026 > PNJ1020` → `hi = 4` | — |
| | 3 | `4` | `4` | `4` | `PNJ1021` | `PNJ1021 > PNJ1020` → `hi = 3` (`lo > hi`) | **`(None, 3)`** |

## 4. Vì sao `lo <= hi`; vì sao vòng lặp dừng

- **Vì sao điều kiện bắt buộc phải là `lo <= hi`:** Khi đoạn tìm kiếm thu hẹp còn **đúng 1 phần tử** thì `lo == hi`. Nếu dùng `while lo < hi:`, vòng lặp thoát ngay mà **không kiểm tra phần tử cuối cùng đó**:
  - *Thử `lo < hi` khi tra mã đầu `PNJ1003`:* Lần 1 `hi = 2`, lần 2 `hi = 0`. Lúc này `lo = 0, hi = 0`, điều kiện `0 < 0` là `False` nên thoát và trả sai `(None, 2)` dù `PNJ1003` đang nằm ngay tại chỉ số `0`! Tương tự với mã cuối `PNJ1030` tại `lo = 6, hi = 6`.
- **Vì sao vòng lặp luôn dừng:** Ở mỗi vòng chưa tìm thấy, đoạn đóng `[lo, hi]` có độ dài $L = hi - lo + 1 \ge 1$. Vì `lo <= mid <= hi`, khi gán `lo = mid + 1` hoặc `hi = mid - 1`, phần tử `mid` bị loại bỏ khỏi đoạn nên độ dài đoạn mới giảm ít nhất `1` (thực tế giảm tối thiểu một nửa). Do đó `hi - lo + 1` giảm ngặt về `0` (`lo > hi`) sau hữu hạn bước → vòng lặp luôn dừng.

## 5. Số lần xét nhiều nhất và Big-O

- **Số lần xét nhiều nhất với `n` mã:** $\lfloor \log_2 n \rfloor + 1$ lần (với `n = 9.000` mã, $\lfloor \log_2(9000) \rfloor + 1 = 13 + 1 = \mathbf{14}$ lần xét; với `n = 7` là `3` lần xét).
- **Big-O của tra cứu (`find_item`):**
  - Thời gian: **`O(log n)`** (xấu nhất/trung bình), `O(1)` tốt nhất.
  - Bộ nhớ phụ: **`O(1)`**.
- **Big-O của thêm sản phẩm (`add_item`):**
  - Tìm vị trí chèn (`insert_position`): **`O(log n)`** (tìm kiếm nhị phân).
  - Chèn vào `list` Python (`items.insert(pos, ...)`): **`O(n)`** trong trường hợp xấu nhất (khi chèn vào vị trí `0`, phải dịch phải toàn bộ `n` phần tử).
  - Tổng thời gian của `add_item`: `O(log n) + O(n) =` **`O(n)`**.
