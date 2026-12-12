# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Trước khi chèn: `_size` = 3, `_capacity` = 4, `_data` = ["Đón khách", "Bến Thành", "Sân bay", None]

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| 1 | _data[2] = _data[1] | ["Đón khách", "Bến Thành", "Bến Thành", None] |
| 2 | _data[3] = _data[2] | ["Đón khách", "Bến Thành", "Bến Thành", "Bến Thành"] |
| Gán giá trị | _data[1] = "Chợ Lớn" | ["Đón khách", "Chợ Lớn", "Bến Thành", "Bến Thành"] |

Vòng làm mất "Sân bay": vòng j = 1, vì ghi `_data[2] = _data[1]` đè lên "Sân bay" khi chưa kịp dịch nó sang ô 3

## 2. Vòng dịch đúng chiều; chạy tay lại

```python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

Chạy tay (size = 3, index = 1):

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| 1 | _data[3] = _data[2] | ["Đón khách", "Bến Thành", "Sân bay", "Sân bay"] |
| 2 | _data[2] = _data[1] | ["Đón khách", "Bến Thành", "Bến Thành", "Sân bay"] |
| Gán giá trị | _data[1] = "Chợ Lớn" | ["Đón khách", "Chợ Lớn", "Bến Thành", "Sân bay"] |

Số lần dịch: 2 (= size − index), khớp `dịch: 2` trong kết quả đúng

## 3. Vì sao lần chèn thứ hai báo IndexError

Sau lần chèn đầu `_size` = 4 và `_capacity` = 4 nên vùng lưu trữ đã đầy, nhưng `insert` không gọi `_resize`

Vòng dịch ghi `_data[j + 1]` với j = 3 tức `_data[4]`, ngoài vùng lưu trữ nên báo `IndexError`, cách sửa là mở rộng gấp đôi trước khi dịch khi `_size == _capacity`

## 4. Chỉ số âm

Mã hiện tại chỉ chặn `index > _size`, không xử lý chỉ số âm nên `-1` được dùng thẳng làm chỉ số vòng lặp và ghi sai ô

Theo đặc tả, `index = -1` phải thành `_size - 1` (với 4 điểm là chỉ số 3, chèn trước điểm cuối), còn `index = -99` nhỏ hơn `-len` nên thành 0 (chèn đầu)

Cách sửa: nếu `index < 0` thì cộng `_size`, nếu vẫn âm thì đặt 0

## 5. Số tham chiếu phải dịch; Big-O

Lộ trình 6 điểm, số tham chiếu dịch = size − index:

| Chèn vào | Số tham chiếu dịch |
|---|---|
| 0 | 6 |
| 2 | 4 |
| len (6) | 0 |

Trường hợp xấu nhất (chèn đầu): O(n)

Trường hợp tốt nhất (chèn cuối, không dịch): O(1), khi phải mở rộng thì chép n tham chiếu nhưng khấu hao vẫn O(1)

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng, insert(0, "A") | ["A"], dịch 0 | ["A"], dịch 0 |
| ["A", "B"] (đầy), insert(0, "X") | ["X", "A", "B"], capacity 4, dịch 2 | ["X", "A", "B"], capacity 4, dịch 2 |
| ["A", "B", "C"], insert(-1, "X") rồi insert(-99, "Y") | ["A", "B", "X", "C"] rồi ["Y", "A", "B", "X", "C"] | đúng |
| ["A", "B", "C"], insert(99, "Z") | ["A", "B", "C", "Z"], dịch 0 | ["A", "B", "C", "Z"], dịch 0 |
