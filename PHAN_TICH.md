# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ

## 1. brute với bộ 2

Dữ liệu:

```python
prices = [480]
budget = 960
```

Code hiện tại:

```python
for i in range(len(prices)):
    for j in range(i, len(prices)):
        if prices[i] + prices[j] == budget:
            return i, j
```

Chạy tay:

| Vòng | i | j | prices[i] | prices[j] | Tổng | Kết quả |
|---|---:|---:|---:|---:|---:|---|
| 1 | 0 | 0 | 480 | 480 | 960 | Trả về `(0, 0)` |

`brute()` trả về `(0, 0)` là sai vì chỉ có một dịch vụ nhưng chương trình lại sử dụng dịch vụ đó hai lần.

Dòng sai:

```python
for j in range(i, len(prices)):
```

Sửa thành:

```python
for j in range(i + 1, len(prices)):
```

Sau khi sửa, `brute([480], 960)` trả về `None`.

Bản đối chiếu sai nguy hiểm hơn hàm cần kiểm tra sai vì nó là tiêu chuẩn để đánh giá các hàm khác. Nếu bản đối chiếu sai, hàm đúng có thể bị kết luận sai và hàm sai có thể được chấp nhận.

## 2. Bộ 5: hai cặp đúng

Dữ liệu:

```python
prices = [400, 100, 500, 200]
budget = 600
```

`brute()` trả về:

```python
(0, 3)
```

Vì `400 + 200 = 600`.

`find_hash()` trả về:

```python
(1, 2)
```

Vì `100 + 500 = 600`.

Cả hai đều đúng vì hai cặp đều có tổng bằng 600 và sử dụng hai vị trí khác nhau.

Dòng sai trong `is_valid()`:

```python
return result == brute(prices, budget)
```

Dòng này yêu cầu kết quả phải giống hệt bản vét cạn, trong khi bài toán có thể có nhiều đáp án đúng.

Cần kiểm tra tính hợp lệ của kết quả thay vì so sánh hai kết quả bằng nhau.

## 3. Ba điều kiện của một cặp hợp lệ

| Điều kiện | Kết quả sai bị loại (ví dụ) |
|---|---|
| Kết quả phải có đủ hai vị trí `(i, j)` | `(0,)` không đủ hai vị trí |
| Phải thỏa mãn `0 <= i < j < len(prices)` | `(1, 0)` bị đảo vị trí; `(0, 0)` dùng cùng một dịch vụ |
| Tổng hai giá phải bằng budget | `[100, 200]`, budget `500`, kết quả `(0, 1)` có tổng sai |

## 4. Trường hợp không có cặp

Vẫn phải gọi `brute()` để xác định danh sách có tồn tại cặp đáp án hợp lệ hay không.

Quy tắc:
- Nếu `brute()` trả về `None`, kết quả hợp lệ duy nhất là `None`.
- Nếu `brute()` tìm thấy cặp, kết quả phải là một cặp hợp lệ bất kỳ.

Ví dụ:

```python
prices = []
budget = 500
```

Nếu hàm cần kiểm tra trả về `(0, 1)` thì bị đánh giá sai tại nhánh:

```python
if expected is None:
    return result is None
```

## 5. adjacent_only sau khi sửa

**Bộ 4:**

```python
prices = [150, 320, 480, 250, 600, 410]
budget = 730
```

`adjacent_only()` tìm được `(2, 3)` vì `480 + 250 = 730`.

**Bộ 5:**

```python
prices = [400, 100, 500, 200]
budget = 600
```

`adjacent_only()` tìm được `(1, 2)` vì `100 + 500 = 600`.

Cả hai đều hợp lệ nên không bị đánh giá sai.

**Bộ 6:**

```python
prices = [100, 500, 300, 400]
budget = 500
```

Không có hai giá đứng kề nhau nào có tổng bằng 500. Tuy nhiên, vị trí 0 và 3 có tổng bằng 500.

`adjacent_only()` trả về `None` nên bị đánh giá sai ở bộ 6.

Nếu bỏ bộ 6, `adjacent_only()` sẽ vượt qua tất cả các bộ còn lại dù thuật toán vẫn sai.

## 6. Hai bộ dữ liệu bổ sung

**Bộ 1: Bắt lỗi đảo vị trí `(j, i)`**

```python
prices = [200, 400]
budget = 600
```

Kết quả đúng: `(0, 1)`.

Kết quả sai cần phát hiện: `(1, 0)`.

**Bộ 2: Bắt lỗi ghép một giá với chính nó**

```python
prices = [480]
budget = 960
```

Kết quả đúng: `None`.

Kết quả sai cần phát hiện: `(0, 0)`.

## 7. Chi phí của bộ đối chiếu

Gọi:
- `m` là số bộ dữ liệu.
- `n` là số giá tối đa trong mỗi bộ.

`brute()` sử dụng hai vòng lặp nên có độ phức tạp O(n²).

Do `cross_check()` gọi `brute()` cho từng bộ:

- Thời gian: O(m × n²).
- Bộ nhớ phụ của `brute()`: O(1).
- Bộ nhớ lưu danh sách kết quả sai: O(m).

Bộ đối chiếu chỉ nên dùng dữ liệu nhỏ vì thuật toán vét cạn có độ phức tạp O(n²). Khi số lượng giá tăng, thời gian kiểm tra cũng tăng nhanh.

## 8. Kết quả cross_check sau khi sửa

| Hàm | Các bộ sai |
|---|---|
| `find_hash` | `[]` |
| `adjacent_only` | `[6]` |
| Hàm luôn trả về `None` | `[3, 4, 5, 6]` |

Giải thích:

- `find_hash` đạt tất cả sáu bộ vì luôn tìm được đáp án hợp lệ hoặc trả `None` khi không có đáp án.
- `adjacent_only` chỉ sai ở bộ 6 vì không tìm được cặp nằm cách xa nhau.
- Hàm luôn trả `None` sai ở bộ 3, 4, 5, 6 vì những bộ này đều có ít nhất một cặp hợp lệ.

## Kết luận

Bộ đối chiếu ban đầu có hai lỗi chính:

1. `brute()` cho phép `i == j`, dẫn đến việc ghép một dịch vụ với chính nó.
2. `is_valid()` so sánh hai kết quả bằng `==`, không chấp nhận trường hợp có nhiều đáp án đúng.

Sau khi sửa, bộ đối chiếu kiểm tra đúng điều kiện của bài toán, giúp phân biệt hàm đúng và hàm sai.