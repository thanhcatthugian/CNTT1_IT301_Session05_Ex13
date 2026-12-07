# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `busiest_window_v1(trips, k)` | `trips`: `list[int]` (số chuyến mỗi giờ theo thứ tự thời gian).<br>`k`: `int` (độ dài khung giờ liên tiếp cần xét). | `tuple[int, int]` có dạng `(start, total)`: chỉ số giờ bắt đầu và tổng số chuyến lớn nhất của `k` giờ liên tiếp; nếu nhiều khung bằng nhau thì trả về khung sớm nhất. Ví dụ: `busiest_window_v1([5, 9, 9, 5], 2)` $\rightarrow$ `(1, 18)`. | Khi `k <= 0` hoặc `k > len(trips)` (bao gồm cả `trips = []`): trả về `None`. |
| `busiest_window_v2(trips, k)` | `trips`: `list[int]`<br>`k`: `int` | `tuple[int, int]` có dạng `(start, total)` giống hệt `busiest_window_v1`. Ví dụ: `busiest_window_v2([5, 9, 9, 5], 2)` $\rightarrow$ `(1, 18)`. | Khi `k <= 0` hoặc `k > len(trips)` (bao gồm cả `trips = []`): trả về `None`. |
| `window_message(trips, k)` | `trips`: `list[int]`<br>`k`: `int` | `str` thông báo khung giờ cao điểm theo định dạng:<br>`"Cao điểm {k} giờ: từ giờ thứ {start} đến giờ thứ {start + k - 1}, {total} chuyến."`<br>Ví dụ: `window_message([5, 9, 9, 5], 2)` $\rightarrow$ `"Cao điểm 2 giờ: từ giờ thứ 1 đến giờ thứ 2, 18 chuyến."` | - Khi `k <= 0`: trả về `"Độ dài khung giờ phải lớn hơn 0."`<br>- Khi `k > len(trips)` (`res is None`): trả về `f"Chưa đủ dữ liệu: cần ít nhất {k} giờ."` |

## 2. Giải pháp 1

Ý tưởng:
Duyệt tuần tự từng vị trí bắt đầu `i` hợp lệ trong danh sách `trips` (từ `0` đến `len(trips) - k`). Tại mỗi vị trí `i`, cắt ra mảng con gồm đúng `k` giờ liên tiếp `trips[i : i + k]` và tính lại tổng của cả `k` phần tử từ đầu bằng hàm `sum()`. So sánh tổng vừa tính (`current`) với kỷ lục hiện tại (`total`); chỉ cập nhật khi `current > total` (dùng dấu lớn hơn hẳn để ưu tiên giữ khung sớm nhất nếu tổng bằng nhau).
Minh họa trên ví dụ ở mục 1:
* Khung bắt đầu tại `i = 0`: cắt `trips[0:2]` = `[5, 9]` $\rightarrow$ `total = 5 + 9 = 14`, `start = 0`.
* Khung bắt đầu tại `i = 1`: cắt `trips[1:3]` = `[9, 9]` $\rightarrow$ `current = 9 + 9 = 18 > 14` $\rightarrow$ cập nhật `total = 18`, `start = 1`.
* Khung bắt đầu tại `i = 2`: cắt `trips[2:4]` = `[9, 5]` $\rightarrow$ `current = 9 + 5 = 14` (không lớn hơn `18`, bỏ qua).
* Kết quả trả về: `(1, 18)`.
Mã giả:
```text
HÀM busiest_window_v1(trips, k):
    NẾU k <= 0 HOẶC k > độ_dài(trips) THÌ:
        TRẢ VỀ None
    total <- tổng(trips[0 .. k - 1])
    start <- 0
    VỚI i CHẠY TỪ 1 ĐẾN độ_dài(trips) - k:
        current <- tổng(trips[i .. i + k - 1])
        NẾU current > total THÌ:
            total <- current
            start <- i
    TRẢ VỀ (start, total)
```
## 3. Giải pháp 2

Ý tưởng:
Sử dụng kỹ thuật cửa sổ trượt (Sliding Window). Tính tổng của khung k giờ đầu tiên một lần duy nhất (sum(trips[:k])). Khi trượt khung sang phải từng giờ một (với i là chỉ số của giờ mới bước vào khung ở mép phải, chạy từ k đến len(trips) - 1), tổng mới được cập nhật trực tiếp bằng cách cộng thêm giờ mới vào (trips[i]) và trừ đi giờ cũ vừa rời khỏi khung ở mép trái (trips[i - k]), tránh phải cộng lại k - 1 phần tử trùng lặp ở giữa.
Minh họa trên ví dụ ở mục 1:
Khung đầu tiên (i = 0..1): current = 5 + 9 = 14, total = 14, start = 0.Trượt sang i = 2 (thêm trips[2] = 9, bỏ trips[2 - 2] = 5): current = 14 + 9 - 5 = 18 > 14 $\rightarrow$ cập nhật total = 18, start = 2 - 2 + 1 = 1.Trượt sang i = 3 (thêm trips[3] = 5, bỏ trips[3 - 2] = 9): current = 18 + 5 - 9 = 14 (không lớn hơn 18, bỏ qua).Kết quả trả về: (1, 18).
Mã giả:
HÀM busiest_window_v2(trips, k):
    NẾU k <= 0 HOẶC k > độ_dài(trips) THÌ:
        TRẢ VỀ None
    total <- tổng(trips[0 .. k - 1])
    start <- 0
    current <- total
    VỚI i CHẠY TỪ k ĐẾN độ_dài(trips) - 1:
        current <- current + trips[i] - trips[i - k]
        NẾU current > total THÌ:
            total <- current
            start <- i - k + 1
    TRẢ VỀ (start, total)
## 4. Đo thời gian và số thao tác

| Kích thước | Giải pháp 1 (giây) | Giải pháp 2 (giây) | Số thao tác GP1 | Số thao tác GP2 |
|---|---|---|---|---|
| `n = 24, k = 3` (`day`) | 0.000005 s | 0.000003 s  | $(24 - 3 + 1) \times 2 = 44$ | $(3 - 1) + 21 \times 2 = 44$ |
| `n = 8.760, k = 24` (1 năm) | 0.0045 s  | 0.0005 s  | $(8.760 - 24 + 1) \times 23 = 200.951$ | $23 + 8.736 \times 2 = 17.495$ |
| `n = 175.200, k = 1.000` (`year`) | **4.251149 s** | **0.104118 s** | $(175.200 - 1.000 + 1) \times 999 = 174.200.999$ | $999 + 174.200 \times 2 = 349.399$ |

Phiên bản Python và máy đo:

## 5. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) | $O(n \times k)$ (trường hợp xấu nhất khi $k \approx n/2$ là $O(n^2)$).| $O(n \times k)$ (trường hợp xấu nhất khi $k \approx n/2$ là $O(n^2)$).|
| Bộ nhớ phụ (Big-O) | $O(k)$ do mỗi lần cắt trips[i:i+k] tạo ra một list con mới gồm $k$ phần tử.| $O(k)$ ở bước khởi tạo sum(trips[:k]), trong vòng lặp trượt chỉ tốn $O(1)$.|
| Kết quả đo | Chậm đi rõ rệt khi cả $n$ và $k$ cùng lớn (tốn hàng trăm triệu phép tính với dữ liệu 20 năm).| Nhanh hơn hàng chục lần trên dữ liệu lớn, chạy dưới 0.02 giây với 175.200 giờ.|
| Dễ đọc, dễ bảo trì | Rất trực quan, sát với định nghĩa đề bài ("cắt đúng $k$ giờ rồi tính tổng"), dễ hiểu với người mới.| Ngắn gọn, súc tích nhưng đòi hỏi hiểu rõ chỉ số mép phải i và mép trái i - k khi trượt.|
| Phù hợp với bối cảnh | Chỉ phù hợp với dữ liệu nhỏ (theo ngày hoặc tuần, $n \le 1.000$).| Phù hợp cho hệ thống thực tế cần thống kê dữ liệu nhiều năm và khung giờ lớn.|

Giải pháp được chọn và lý do:
Chọn Giải pháp 2 (busiest_window_v2) cho hàm window_message vì cho kết quả chính xác y hệt Giải pháp 1 nhưng đảm bảo độ phức tạp tuyến tính $O(n)$, giúp chương trình phản hồi tức thì và vượt qua giới hạn thời gian (dưới 2 giây) khi xử lý dữ liệu lớn 20 năm (175.200 giờ, k = 1000).
## 6. Chạy tay

| Khung | Giải pháp 1: tổng, số phép cộng | Giải pháp 2: tổng, số phép cộng |
|---|---|---|
| Khung 0: [12, 8, 5] (từ giờ 0) | Tổng = 12 + 8 + 5 = 25, Số phép cộng: 2 (cộng 3 số đầu tiên) | Tổng = 12 + 8 + 5 = 25, Số phép tính: 2 phép cộng |
| Khung 1: [8, 5, 4] (từ giờ 1) | Tổng = 8 + 5 + 4 = 17, Số phép cộng: 2 (cắt trips[1:4] và cộng lại từ đầu) | Tổng = 25 + 4 - 12 = 17, Số phép tính: 2 (1 phép cộng 4, 1 phép trừ 12) |
| Khung 2: [5, 4, 6] (từ giờ 2) | Tổng = 5 + 4 + 6 = 15, Số phép cộng: 2 (cắt trips[2:5] và cộng lại từ đầu) | Tổng = 17 + 6 - 8 = 15, Số phép tính: 2 (1 phép cộng 6, 1 phép trừ 8) |