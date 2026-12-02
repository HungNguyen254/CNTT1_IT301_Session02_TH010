# Phân tích và thiết kế: bảng xếp hạng Liên Quân

## 1. Input / Output

### Bảng Input / Output theo từng chức năng

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Menu chính | Lựa chọn `choice` (`str`, kỳ vọng `"1"`–`"5"`) | Hiển thị menu 5 lựa chọn và thực hiện chức năng tương ứng | Nhập ngoài `1`–`5` hoặc không phải số: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` (hỏi lại, không thoát) |
| 1. Xem top k | `k` (`str`, chuyển sang số nguyên dương `int > 0`) | In từng dòng `<hạng>. <tên> - <điểm> điểm`; bằng điểm giữ nguyên thứ tự đăng ký; `k > n` in cả `n` người; danh sách rỗng không in người nào | `k <= 0`, số thực, chữ hoặc rỗng: `Lỗi: Số người phải là số nguyên dương` |
| 2. Cập nhật điểm sau trận | `name` (`str`, không phân biệt hoa thường, bỏ khoảng trắng hai đầu); `delta_text` (`str`, số nguyên từ `-100` đến `100`, cho phép dấu `+`/`-`) | Cộng/trừ điểm (thấp nhất là `0`) và in `<Tên chuẩn> có <điểm mới> điểm, hạng <hạng mới>/<n>.` | Tên không tồn tại: `Lỗi: Không có người chơi <tên>` (bảng giữ nguyên). Điểm không phải số nguyên hoặc ngoài `[-100, 100]`: `Lỗi: Điểm trận phải là số nguyên từ -100 đến 100` (bảng giữ nguyên). Trừ quá điểm hiện tại: điểm về `0`. |
| 3. Tra cứu hạng | `name` (`str`, không phân biệt hoa thường, bỏ khoảng trắng hai đầu) | In `Hạng của <Tên chuẩn>: <h>/<n> (<điểm> điểm).` | Tên không tồn tại: `Không có người chơi <tên>` |
| 4. Đo so sánh bản cũ và bản mới | Không nhập thêm (dùng `SIZES = (500, 1000, 2000)`) | In bảng `n \| bản cũ (ms) \| bản mới (ms)` kèm hệ số tăng `(x...)` từ dòng thứ 2 | Không có bẫy nhập liệu |
| 5. Thoát | Chọn `"5"` ở menu | In `Đã khóa bảng xếp hạng. GG!` và kết thúc chương trình | Không có |

### Luồng chương trình (mã giả)

```text
Khởi tạo players = make_players()
Lặp vô hạn:
    Gọi show_menu()
    Đọc choice = input("Chọn chức năng (1-5): ").strip()
    Nếu choice == "1":
        Gọi top_menu(players)
    Ngược lại nếu choice == "2":
        Gọi match_menu(players)
    Ngược lại nếu choice == "3":
        Đọc name = input("Tên người chơi: ").strip()
        Tìm player = find_player(players, name) và rank = rank_fast(players, name)
        Nếu player là None: in "Không có người chơi {name}"
        Ngược lại: in "Hạng của {player[0]}: {rank}/{len(players)} ({player[1]} điểm)."
    Ngược lại nếu choice == "4":
        Gọi benchmark_menu()
    Ngược lại nếu choice == "5":
        In "Đã khóa bảng xếp hạng. GG!"
        Thoát vòng lặp
    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 2. Phân tích bản cũ

| Hàm | Việc làm | Số bước theo n | Big-O |
|---|---|---|---|
| `top_slow(players, k)` | Sao chép `players` sang `pool` ($n$ bước). Lặp tối đa $m = \min(k, n)$ lần; mỗi lần duyệt toàn bộ `pool` còn lại để tìm chỉ số `best` có điểm cao nhất rồi `pop(best)` (dịch chuyển các phần tử phía sau). | $n + \sum_{j=0}^{m-1} 2(n - j) \approx 2mn - m^2 + n$. Khi $k \ge n$: $\approx n^2 + 2n$ bước. | $O(n \cdot \min(k, n))$; trường hợp tổng quát ($k = n$) là $O(n^2)$ |
| `rank_slow(players, name)` | Gọi `top_slow(players, len(players))` để dựng lại toàn bộ bảng xếp hạng từ đầu đến cuối, sau đó duyệt tuyến tính bảng `ranked` để tìm vị trí đầu tiên khớp `name`. | $\approx n^2 + 3n$ bước (từ `top_slow` với $k = n$ cộng thêm tối đa $n$ phép so sánh tên). | $O(n^2)$ |

**Vì sao tra hạng một người lại tốn như dựng cả bảng:** `rank_slow` gọi `top_slow(players, len(players))` để sắp xếp lại toàn bộ $n$ người chơi theo thứ tự giảm dần điểm (tốn $O(n^2)$ bước) chỉ để lấy chỉ số của 1 người chơi duy nhất. Việc tra hạng thực chất không cần biết thứ tự tương đối giữa những người khác nhau — ta chỉ cần biết điểm và vị trí đăng ký của người cần tìm, rồi đếm xem có bao nhiêu người xếp trước họ.

## 3. Thiết kế bản mới; bằng điểm

- **`find_player(players, name)`**: Chuẩn hóa `target = name.strip().lower()`, duyệt tuần tự `players`, trả về phần tử `[tên, điểm]` đầu tiên có `player[0].lower() == target`, hoặc `None` nếu không thấy. Độ phức tạp $O(n)$.
- **`top_fast(players, k)`**:
  - Nếu `k <= 0`: trả về `[]` (khớp `top_slow` khi `k <= 0`).
  - Dùng `sorted(players, key=lambda p: p[1], reverse=True)[:k]`.
  - **Vì sao bằng điểm vẫn đúng thứ tự:** Hàm `sorted()` của Python đảm bảo **tính ổn định (stable)** ngay cả khi truyền `reverse=True`: các phần tử có cùng giá trị khóa `p[1]` luôn giữ nguyên thứ tự xuất hiện ban đầu trong `players` (ai đăng ký trước đứng trước). Đồng thời `sorted()` tạo danh sách mới nên không làm biến đổi `players`.
- **`rank_fast(players, name)`**:
  - Bước 1: Dùng `find_player(players, name)` để tìm người chơi `target` và lấy điểm `target_score = target[1]`. Nếu `target is None`, trả về `None`.
  - Bước 2: Duyệt **một lượt** qua `players` (không sắp xếp, không gọi bản cũ), khởi tạo `rank = 1` và cờ `seen_target = False`:
    - Nếu `player is target`: gán `seen_target = True` và bỏ qua.
    - Ngược lại: nếu `player[1] > target_score` (điểm cao hơn) **hoặc** (`player[1] == target_score` và `not seen_target`, tức bằng điểm nhưng đăng ký trước `target`), tăng `rank += 1`.
  - Trả về `rank`.
  - **Vì sao bằng điểm vẫn đúng thứ tự:** Những người có điểm bằng `target_score` nhưng nằm trước `target` trong danh sách đăng ký có `seen_target == False` nên được cộng vào `rank` (xếp trên `target`), còn những người cùng điểm nằm sau `target` có `seen_target == True` nên không được cộng. Kết quả khớp hoàn toàn `rank_slow`.
- **`apply_match(players, name, delta_text)`**:
  - Tìm `player = find_player(players, name)`; nếu không thấy, ném `ValueError(f"Không có người chơi {name.strip()}")`.
  - Kiểm tra `delta_text` phải khớp chuỗi số nguyên `[+-]?\d+` và nằm trong `[-100, 100]`; nếu sai, ném `ValueError("Điểm trận phải là số nguyên từ -100 đến 100")` (không sửa `players`).
  - Cập nhật `player[1] = max(0, player[1] + delta)` để đảm bảo điểm không âm, rồi trả về `player`.
- **`benchmark(sizes, number=1)`**:
  - Với mỗi `n` trong `sizes`, tạo `players = make_big_players(n)`, lấy tên người cuối `players[-1][0]`, dùng `timeit.timeit` đo thời gian trung bình (ms) của `rank_slow` và `rank_fast`, trả về danh sách bộ `(n, slow_ms, fast_ms)`.

## 4. Big-O và số đo

So sánh độ phức tạp giữa hai phiên bản:

- `top_slow`: $O(n \cdot \min(k, n))$ ($O(n^2)$ khi $k = n$) $\longrightarrow$ `top_fast`: $O(n \log n)$ (Timsort) + $O(k)$ cắt lát.
- `rank_slow`: $O(n^2)$ $\longrightarrow$ `rank_fast`: $O(n)$ (chỉ dùng bộ nhớ phụ $O(1)$).

Phiên bản Python, máy đo: `Python 3.14.5 (64-bit)`, Windows 11 (`Intel64 Family 6 Model 165 Stepping 3`)

| n | Bản cũ (ms) | Bản mới (ms) |
|---|---|---|
| 500 | 9.2 | 0.06 |
| 1.000 | 36.3 (x4.0) | 0.17 (x2.9) |
| 2.000 | 156.1 (x4.3) | 0.22 (x1.3) |

## Nghiên cứu mở rộng

Đo bằng `nghien_cuu.py` (`timeit`, trung bình 3 lần chạy):

| Dữ liệu 200.000 số | Thời gian sorted (ms) |
|---|---|
| Ngẫu nhiên | 62.72 |
| Đã xếp | 4.30 |
| Xếp ngược | 4.50 |
| Đã xếp, đảo 1% | 8.80 |

Tính ổn định và Timsort:

- **Tính ổn định (Stability):** Một thuật toán sắp xếp được gọi là ổn định nếu khi hai phần tử có khóa so sánh bằng nhau, thứ tự tương đối ban đầu của chúng được giữ nguyên sau khi sắp xếp. Trong `top_fast`, khóa sắp xếp chỉ là điểm `p[1]`; nhờ tính ổn định của `sorted()` (kể cả với `reverse=True`), hai người chơi bằng điểm như `ShadowFox` (đăng ký trước) và `KiraVN` (đăng ký sau) luôn giữ đúng thứ tự `ShadowFox` trước `KiraVN` mà không cần thêm tiêu chí phụ.
- **Vì sao Timsort chạy rất nhanh trên dữ liệu gần như đã xếp:** Timsort là thuật toán lai giữa Merge Sort và Binary Insertion Sort. Thay vì chia mù quáng như Mergesort truyền thống, Timsort quét mảng đầu vào để phát hiện các đoạn đã có thứ tự tự nhiên (*natural runs* — tăng dần hoặc giảm dần chặt; đoạn giảm dần được đảo ngược lại thành tăng dần).
  - Nếu dữ liệu **đã xếp** hoặc **xếp ngược**, toàn bộ mảng chỉ tạo thành **1 run duy nhất** nên không cần thao tác trộn (merge) nào $\rightarrow$ chi phí xấp xỉ $O(n)$.
  - Nếu dữ liệu **gần như đã xếp** (chỉ đảo 1% vị trí), số lượng *natural runs* rất ít và độ dài trung bình lớn; các đoạn ngắn được mở rộng lên kích thước tối thiểu `minrun` bằng Binary Insertion Sort, rồi trộn các run với chiến lược stack/Powersort (CPython từ 3.11+ thay chính sách trộn của Timsort bằng Powersort) cùng cơ chế *galloping* (nhảy cóc khi trộn các dải ít chồng lấn). Nhờ vậy số phép so sánh và ghi nhớ giảm mạnh so với dữ liệu ngẫu nhiên hoàn toàn ($O(n \log n)$).

Nguồn đã đọc:

1. Python Software Foundation — *Sorting HOWTO*: https://docs.python.org/3/howto/sorting.html
2. CPython Source (`Objects/listsort.txt`, Tim Peters & Powersort): https://github.com/python/cpython/blob/main/Objects/listsort.txt
