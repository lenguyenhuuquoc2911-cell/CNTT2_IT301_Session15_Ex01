# Phân tích lỗi: danh bạ tài xế

## 1. Chạy tay kịch bản (mã hiện tại)

Mã hiện tại tính `h = h + ord(ch)` rồi trả về `h % 8`. Mã ASCII của các ký tự xuất hiện trong hai mã: `'T' = 84`, `'X' = 88`, `'0' = 48`, `'1' = 49`.

| Ký tự | h của TX1001 | h của TX1010 |
|---|---|---|
| (khởi tạo) | 0 | 0 |
| `T` (84) | 0 + 84 = 84 | 0 + 84 = 84 |
| `X` (88) | 84 + 88 = 172 | 84 + 88 = 172 |
| `1` (49) | 172 + 49 = 221 | 172 + 49 = 221 |
| `0` (48) | 221 + 48 = 269 | 221 + 48 = 269 |
| `0` (48) / `1` (49) | 269 + 48 = 317 | 269 + 49 = 318 |
| `1` (49) / `0` (48) | 317 + 49 = 366 | 318 + 48 = 366 |
| **Chỉ số (`h % 8`)** | **6** | **6** |

**Vì sao hai mã cho cùng `h`?**
Phép cộng có tính giao hoán (`a + b = b + a`). Vì mã hiện tại chỉ cộng dồn mã ASCII mà không nhân `h` với `31` trước khi cộng ký tự tiếp theo, thứ tự các ký tự không làm thay đổi kết quả. Hai mã `"TX1001"` và `"TX1010"` gồm cùng một tập ký tự (`T, X, 1, 1, 0, 0`) nên luôn cho cùng `h = 366` và cùng rơi vào ô `6`.

## 2. Khoảng giá trị của h và số ô tối đa được dùng

Với mã gồm `TX` và 5 chữ số (`TX00000` đến `TX99999`), mã chữ số nằm từ `'0' = 48` đến `'9' = 57`:

- Giá trị nhỏ nhất (`TX00000`): `84 + 88 + 5 × 48 = 172 + 240 = 412`.
- Giá trị lớn nhất (`TX99999`): `84 + 88 + 5 × 57 = 172 + 285 = 457`.

Vậy giá trị `h` của mã hiện tại chỉ nằm trong đoạn **`[412, 457]`** (tổng cộng **46 giá trị** nguyên phân biệt).

- Khi vẫn còn dòng `return h % 8`, dù bảng có `32.768` ô thì tối đa chỉ dùng được **8 ô** (từ chỉ số `0` đến `7`).
- Kể cả nếu đã đổi `% 8` thành `% self._capacity` nhưng vẫn giữ công thức cộng đơn thuần `h = h + ord(ch)`, tối đa cũng chỉ dùng được **46 ô** (từ chỉ số `412` đến `457`) trên `32.768` ô.

## 3. Dòng làm các ô từ 8 trở đi luôn rỗng

Trong `danh_ba_tai_xe.py`, dòng gây lỗi là:

```python
return h % 8