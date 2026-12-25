# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch theo tiêu chí | Tiêu chí (`str`: `"1"`, `"2"` hoặc `"3"`, chấp nhận khoảng trắng hai đầu) | In danh sách suất dạng `<STT>. <mã> \| <giờ> \| P<phòng> \| <phim> \| <ghế> ghế` theo đúng tiêu chí; lịch gốc `shows` không đổi | Tiêu chí khác `"1"`, `"2"`, `"3"` (`"0"`, `"4"`, `"5"`, `""`, chữ): `Lỗi: Tiêu chí phải là 1, 2 hoặc 3` |
| 2. Đặt vé | Mã suất (`str`, không phân biệt hoa thường), Số vé (`str` số nguyên từ `1` đến số ghế trống) | `Đã đặt vé suất <MÃ>, còn <n> ghế` và cập nhật giảm ghế trống của suất | Mã không tồn tại: `Lỗi: Không có suất <MÃ>`; Suất còn 0 ghế: `Lỗi: Suất <MÃ> đã hết vé`; Số vé `<= 0`, `> ghế trống` hoặc không phải số nguyên (`0`, `43`, `-1`, `2.5`, `""`): `Lỗi: Số vé phải từ 1 đến <ghế trống>` |
| 3. Xem suất còn vé | Không cần nhập thêm | In các suất có `ghế trống > 0`, xếp theo tiêu chí 1 (giờ tăng, cùng giờ phòng tăng) | Suất đã về `0` ghế bị loại bỏ; nếu tất cả hết vé in `Không còn suất có ghế trống` |
| 4. Thoát / Menu chính | Lựa chọn menu chính (`str`: `"1"`..`"4"`) | Chọn `4`: in `Tạm biệt!` và kết thúc | Chọn khác `1..4`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo `shows = make_shows()`.
2. Lặp vô hạn cho đến khi chọn `4`:
   - Gọi `show_menu()` in menu chính (`1`–`4`).
   - Đọc `choice = input("Chọn chức năng (1-4): ").strip()`.
   - **Nếu `choice == "1"`**: in menu phụ 3 tiêu chí, đọc `criterion`, gọi `sort_shows(shows, criterion)` trong `try ... except ValueError` -> hợp lệ gọi `show_rows(rows)`, lỗi in `Lỗi: <thông báo>`.
   - **Nếu `choice == "2"`**: đọc mã suất và số vé, gọi `book(shows, code, seats_text)` trong `try ... except ValueError` -> hợp lệ in `Đã đặt vé suất <MÃ>, còn <n> ghế`, lỗi in `Lỗi: <thông báo>`.
   - **Nếu `choice == "3"`**: gọi `rows = still_open(shows)`, nếu rỗng in thông báo không còn suất, ngược lại gọi `show_rows(rows)`.
   - **Nếu `choice == "4"`**: in `Tạm biệt!` và `break`.
   - **Khác**: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

Mỗi suất là `[code, film, time, room, seats]` (chỉ số `0, 1, 2, 3, 4`).

### Khóa tuple cho 3 tiêu chí
- **Tiêu chí `"1"` (Theo giờ chiếu)**: `(show[2], show[3])` — giờ tăng dần (chuỗi `HH:MM`), cùng giờ thì số phòng tăng dần.
- **Tiêu chí `"2"` (Nhiều ghế trống nhất)**: `(-show[4], show[2], show[3])` — đổi dấu số ghế thành `-show[4]` để ghế trống giảm dần; cùng ghế thì giờ tăng dần; cùng giờ thì phòng tăng dần.
- **Tiêu chí `"3"` (Theo tên phim)**: `(show[1], show[2])` — tên phim tăng dần A–Z; cùng phim thì giờ chiếu tăng dần.

### Cách Python so sánh hai tuple
Python so sánh hai tuple theo **thứ tự từ điển (từng phần tử từ trái sang phải)**:
- So cặp phần tử đầu tiên (chỉ số `0`); nếu khác nhau thì kết luận ngay theo cặp này.
- Nếu bằng nhau, chuyển sang so tiếp cặp phần tử thứ hai (chỉ số `1`), rồi thứ ba (chỉ số `2`), v.v. cho đến khi gặp cặp đầu tiên khác nhau.

### Chạy tay tiêu chí 2 trên 6 suất mẫu
| Mã suất | Dữ liệu gốc `[phim, giờ, phòng, ghế]` | Khóa `(-ghế, giờ, phòng)` | Hạng sau khi xếp |
|---|---|---|---|
| `S01` | `["Lật Mặt 8", "19:30", 3, 42]` | `(-42, "19:30", 3)` | 5 |
| `S02` | `["Doraemon", "09:15", 1, 120]` | `(-120, "09:15", 1)` | 1 |
| `S03` | `["Lật Mặt 8", "09:15", 2, 42]` | `(-42, "09:15", 2)` | 3 |
| `S04` | `["Mai", "21:50", 1, 0]` | `(0, "21:50", 1)` | 6 |
| `S05` | `["Doraemon", "14:00", 2, 80]` | `(-80, "14:00", 2)` | 2 |
| `S06` | `["Mai", "19:30", 1, 42]` | `(-42, "19:30", 1)` | 4 |

Thứ tự khóa tăng dần:
`(-120, "09:15", 1) < (-80, "14:00", 2) < (-42, "09:15", 2) < (-42, "19:30", 1) < (-42, "19:30", 3) < (0, "21:50", 1)`.
-> Kết quả đúng: **`S02, S05, S03, S06, S01, S04`**.

## 4. Vì sao reverse=True sai

Khi dùng `sorted(shows, key=lambda s: (s[4], s[2], s[3]), reverse=True)`, tham số `reverse=True` **đảo ngược toàn bộ thứ tự của cả tuple**, nên không chỉ `ghế trống` giảm dần mà cả `giờ` và `phòng` cũng bị xếp **giảm dần** (giờ muộn đứng trước giờ sớm, phòng lớn đứng trước phòng nhỏ).

Cụ thể ở nhóm 3 suất cùng `42` ghế trống (`S03`, `S06`, `S01`):
- Khóa không đổi dấu: `S01 -> (42, "19:30", 3)`, `S06 -> (42, "19:30", 1)`, `S03 -> (42, "09:15", 2)`.
- Khi xếp giảm dần với `reverse=True`, thứ tự nhóm 42 ghế bị **sai thành**:
  **`S01 (19:30, P3)` -> `S06 (19:30, P1)` -> `S03 (09:15, P2)`**
  (toàn bộ kết quả sai là `S02, S05, S01, S06, S03, S04`), trái ngược hoàn toàn yêu cầu đúng là **`S03 (09:15, P2)` -> `S06 (19:30, P1)` -> `S01 (19:30, P3)`**.

## 5. Big-O, sorted và list.sort()

- **Độ phức tạp của `sort_shows`**: Python dùng thuật toán **Timsort** (kết hợp Merge sort và Insertion sort). Với `n` suất chiếu:
  - Thời gian: xấu nhất và trung bình **$O(n \log n)$** (tốt nhất $O(n)$ khi đã gần có thứ tự).
  - Bộ nhớ phụ: **$O(n)$** (lưu mảng khóa và mảng kết quả mới).
  - Với `20.000` suất, `sorted` chạy chỉ trong vài chục mili-giây (dễ dàng dưới giới hạn 2 giây).
- **Vì sao `sorted()` trả về list mới còn `list.sort()` trả về `None`?**
  - `sorted(iterable, key=...)` là hàm không làm thay đổi dữ liệu đầu vào (non-destructive): nó tạo và trả về một `list` mới đã sắp xếp, giúp giữ nguyên thứ tự lên lịch ban đầu của `shows`.
  - `list.sort()` là phương thức sắp xếp **tại chỗ (in-place)** làm thay đổi trực tiếp chính list gọi nó. Python cố ý cho `list.sort()` trả về `None` để nhắc lập trình viên rằng đối tượng gốc đã bị biến đổi và tránh nhầm lẫn rằng hàm trả về bản sao mới.
