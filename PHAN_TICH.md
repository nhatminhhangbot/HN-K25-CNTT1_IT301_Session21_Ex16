# Phân tích và thiết kế: đối soát hóa đơn gộp với hai sổ

## 1. Input / Output

| Hàm                  | Đầu vào                                                                                | Trả về khi hợp lệ                                                                           | Trả về trong các bẫy                                                                                                                                                                               |
| -------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `match_brute`        | `rooms` (list int), `extras` (list int), `invoice` (int)                               | Tuple `(i, j)` đầu tiên thỏa `rooms[i] + extras[j] == invoice`                              | Sổ rỗng: `None`. Cùng giá trị ở hai sổ: `(0, 0)` cho `[400], [400], 800`. Không khớp: `None`. Nhiều cặp đúng: cặp đầu tiên theo thứ tự `(i, j)`.                                                   |
| `match_two_pointers` | `rooms` (list int đã xếp tăng), `extras` (list int đã xếp tăng), `invoice` (int)       | Tuple `((i, j), steps)` với `steps` là số lần tính tổng                                     | Sổ rỗng: `(None, 0)`. Cùng giá trị ở hai sổ: `((0, 0), 1)` cho `[400], [400], 800`; `(None, 2)` cho `[400, 400], [100], 800`. Không khớp: `(None, steps)` với `steps <= len(rooms) + len(extras)`. |
| `match_hash`         | `rooms` (list int, không cần xếp), `extras` (list int, không cần xếp), `invoice` (int) | Tuple `(i, j)` với `j` là vị trí xuất hiện đầu tiên của `invoice - rooms[i]` trong `extras` | Sổ rỗng: `None`. Cùng giá trị ở hai sổ: `(0, 0)` cho `[400], [400], 800`. Không khớp: `None`.                                                                                                      |
| `match_line`         | `rooms`, `extras`, `invoice` (dựa trên kết quả `match_two_pointers`)                   | Chuỗi `"Hóa đơn <invoice>: tiền phòng <rooms[i]> + phụ thu <extras[j]>, <steps> bước"`      | Sổ rỗng: `"Hóa đơn <invoice>: không khớp, 0 bước"`. Không khớp: `"Hóa đơn <invoice>: không khớp, <steps> bước"`.                                                                                   |

## 2. Ba giải pháp (ý tưởng, các bước)

### 2.1. Vét cạn (`match_brute`)

- **Ý tưởng:** Thử mọi cặp chỉ số `(i, j)` với `i` duyệt `rooms` và `j` duyệt `extras`, dừng ngay khi gặp cặp đầu tiên có tổng bằng `invoice`.
- **Các bước:**
  - B1: Duyệt `i` từ `0` đến `len(rooms) - 1`.
  - B2: Với mỗi `i`, duyệt `j` từ `0` đến `len(extras) - 1`.
  - B3: Nếu `rooms[i] + extras[j] == invoice`, trả về `(i, j)`.
  - B4: Hết hai vòng lặp mà không khớp thì trả về `None`.

### 2.2. Hai con trỏ trên hai list (`match_two_pointers`)

- **Ý tưởng:** Tận dụng tính đơn điệu của hai sổ đã xếp tăng dần: đặt `i` ở đầu `rooms` (nhỏ nhất) và `j` ở cuối `extras` (lớn nhất), thu hẹp dần vùng tìm kiếm sau mỗi lần so sánh tổng với `invoice`.
- **Các bước:**
  - B1: Nếu `rooms` rỗng hoặc `extras` rỗng, trả về `(None, 0)`.
  - B2: Khởi tạo `i = 0`, `j = len(extras) - 1`, `steps = 0`.
  - B3: Khi `i < len(rooms)` và `j >= 0`, tăng `steps` thêm 1 và tính `total = rooms[i] + extras[j]`.
  - B4: Nếu `total == invoice`, trả về `((i, j), steps)`. Nếu `total < invoice`, tăng `i` thêm 1; ngược lại giảm `j` thêm 1.
  - B5: Thoát vòng lặp tức là không khớp, trả về `(None, steps)`.

### 2.3. Bảng băm (`match_hash`)

- **Ý tưởng:** Đưa bài toán tìm cặp `(i, j)` về bài toán tra cứu phần bù `need = invoice - rooms[i]` trong `extras` theo thời gian O(1) trung bình, không phụ thuộc thứ tự sắp xếp.
- **Các bước:**
  - B1: Nếu `rooms` rỗng hoặc `extras` rỗng, trả về `None`.
  - B2: Duyệt `extras` một lượt để tạo `first_index[val] = j`, chỉ gán nếu `val` chưa có (giữ vị trí đầu tiên).
  - B3: Duyệt `rooms` một lượt; với mỗi `rooms[i]`, tính `need = invoice - rooms[i]`. Nếu `need in first_index`, trả về `(i, first_index[need])`.
  - B4: Không tìm thấy thì trả về `None`.

## 3. Lưu đồ và chạy tay hai con trỏ (hóa đơn 1080, 900)

### Lưu đồ

```text
[Bắt đầu]
   |
   v
rooms rỗng hoặc extras rỗng? --(Có)--> Trả (None, 0)
   | (Không)
   v
i = 0, j = len(extras) - 1, steps = 0
   |
   v
[i < len(rooms) và j >= 0]? --(Sai)--> Trả (None, steps)
   | (Đúng)
   v
steps += 1; total = rooms[i] + extras[j]
   |
   +-- total == invoice --> Trả ((i, j), steps)
   +-- total < invoice  --> i += 1 --> quay lại kiểm tra vòng lặp
   +-- total > invoice  --> j -= 1 --> quay lại kiểm tra vòng lặp
```

### Chạy tay hóa đơn 1080

| Bước | i   | j   | rooms[i] + extras[j] | So với hóa đơn | Dịch                  |
| ---- | --- | --- | -------------------- | -------------- | --------------------- |
| 1    | 0   | 4   | 300 + 500 = 800      | 800 < 1080     | i -> 1                |
| 2    | 1   | 4   | 450 + 500 = 950      | 950 < 1080     | i -> 2                |
| 3    | 2   | 4   | 450 + 500 = 950      | 950 < 1080     | i -> 3                |
| 4    | 3   | 4   | 700 + 500 = 1200     | 1200 > 1080    | j -> 3                |
| 5    | 3   | 3   | 700 + 380 = 1080     | 1080 == 1080   | Dừng, trả ((3, 3), 5) |

### Chạy tay hóa đơn 900

| Bước | i   | j   | rooms[i] + extras[j] | So với hóa đơn | Dịch                  |
| ---- | --- | --- | -------------------- | -------------- | --------------------- |
| 1    | 0   | 4   | 300 + 500 = 800      | 800 < 900      | i -> 1                |
| 2    | 1   | 4   | 450 + 500 = 950      | 950 > 900      | j -> 3                |
| 3    | 1   | 3   | 450 + 380 = 830      | 830 < 900      | i -> 2                |
| 4    | 2   | 3   | 450 + 380 = 830      | 830 < 900      | i -> 3                |
| 5    | 3   | 3   | 700 + 380 = 1080     | 1080 > 900     | j -> 2                |
| 6    | 3   | 2   | 700 + 200 = 900      | 900 == 900     | Dừng, trả ((3, 2), 6) |

## 4. Vì sao bỏ được một khoản; vì sao j đi từ cuối

- Khi rooms[i] + extras[j] < invoice: vì extras đã xếp tăng dần nên mọi extras[k] với k <= j đều nhỏ hơn hoặc bằng extras[j], suy ra rooms[i] + extras[k] <= rooms[i] + extras[j] < invoice. Không có khoản nào ở extras[0..j] ghép được với rooms[i], nên bỏ được rooms[i] bằng cách tăng i.
- Khi rooms[i] + extras[j] > invoice: vì rooms đã xếp tăng dần nên mọi rooms[k] với k >= i đều lớn hơn hoặc bằng rooms[i], suy ra rooms[k] + extras[j] >= rooms[i] + extras[j] > invoice. Không có khoản nào ở rooms[i..n-1] ghép được với extras[j], nên bỏ được extras[j] bằng cách giảm j.
- Vì sao j phải bắt đầu từ cuối extras: nếu thử cho cả hai con trỏ cùng đi từ đầu với hóa đơn 1080, ở (i=0, j=0) ta có 300 + 50 = 350 < 1080. Lúc này cả hai chiều tăng i lẫn tăng j đều làm tổng tăng nên không có cơ sở loại trừ an toàn: nếu tăng i lên 1 (450) thì bỏ lỡ các cặp (0, j) lớn hơn, còn nếu chỉ tăng một phía cố định thì dễ vượt qua cặp đúng. Đặt i ở đầu (nhỏ nhất) và j ở cuối (lớn nhất) tạo ra hai đầu biên đối nghịch để tăng hoặc giảm tổng có kiểm soát.

## 5. Bảng so sánh

| Tiêu chí              | Vét cạn                     | Hai con trỏ                 | Bảng băm                            |
| --------------------- | --------------------------- | --------------------------- | ----------------------------------- |
| Thời gian             | O(n \* m)                   | O(n + m)                    | O(n + m) trung bình                 |
| Bộ nhớ phụ            | O(1)                        | O(1)                        | O(m)                                |
| Điều kiện dữ liệu     | Không cần xếp               | Cả hai sổ phải xếp tăng dần | Không cần xếp                       |
| Số bước trên kịch bản | Tối đa n \* m (tới 30 bước) | 5, 3, 6, 6, 5 bước          | 1 lượt extras + tối đa 1 lượt rooms |
| Phù hợp 200.000 khoản | Không phù hợp               | Rất phù hợp (< 2 giây)      | Rất phù hợp (< 2 giây)              |

Lựa chọn và lý do:

- Khi hai sổ đã xếp sẵn: chọn hai con trỏ vì đạt O(n + m) thời gian, O(1) bộ nhớ phụ và đếm được số bước phục vụ đối soát.
- Khi sổ chưa xếp: chọn bảng băm vì đạt O(n + m) trung bình mà không cần sắp xếp lại.
- Vẫn giữ vét cạn: làm bản đối chiếu tham chiếu để kiểm thử chéo tính đúng đắn trên các bộ dữ liệu biên và ngẫu nhiên.

## 6. Bộ dữ liệu thử

| Đầu vào                                                                     | Mong đợi           | Vét cạn | Hai con trỏ   | Bảng băm |
| --------------------------------------------------------------------------- | ------------------ | ------- | ------------- | -------- |
| rooms=[300,450,450,700,900,1200], extras=[50,120,200,380,500], invoice=1080 | Khớp tổng 1080     | (3, 3)  | ((3, 3), 5)   | (3, 3)   |
| rooms=[], extras=[50,120,200,380,500], invoice=500                          | Không khớp, 0 bước | None    | (None, 0)     | None     |
| rooms=[400], extras=[400], invoice=800                                      | Khớp (0, 0)        | (0, 0)  | ((0, 0), 1)   | (0, 0)   |
| rooms=[400,400], extras=[100], invoice=800                                  | Không khớp         | None    | (None, 2)     | None     |
| rooms=[300,450,450,700,900,1200], extras=[50,120,200,380,500], invoice=2000 | Không khớp, 6 bước | None    | (None, 6)     | None     |
| rooms=[900,300,700], extras=[500,50,380], invoice=1080                      | Khớp (chưa xếp)    | (2, 2)  | Không áp dụng | (2, 2)   |
