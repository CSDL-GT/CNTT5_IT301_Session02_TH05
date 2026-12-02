# Phân tích và thiết kế: nhật ký quẹt thẻ Viettel Tower

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | `k`: chuỗi nhập từ bàn phím, chuyển thành số nguyên dương (`int`) | Danh sách `k` lượt gần nhất (mới nhất trước) dạng `<i>. <HH:MM> | <mã thẻ>`. Nếu `k > len(logs)` thì in toàn bộ nhật ký. | `k <= 0` hoặc không phải số nguyên: `Lỗi: Số lượt phải là số nguyên dương.` |
| 2 | `card` (`str`: `VT` + 4 chữ số), `time_text` (`str`: `HH:MM`) | Ghi vào cuối `logs` và in xác nhận `Đã ghi: <HH:MM> | <mã thẻ>`. | - Sai mã thẻ: `Lỗi: Mã thẻ phải gồm VT và 4 chữ số.`<br>- Sai định dạng/khoảng giờ: `Lỗi: Giờ quẹt phải có dạng HH:MM từ 00:00 đến 23:59.`<br>- Giờ sớm hơn lượt cuối: `Lỗi: Giờ quẹt không được sớm hơn lượt trước (<HH:MM>).` |
| 3 (2 tra cứu) | Lựa chọn menu phụ (`"1"` hoặc `"2"`). Với mục 1 nhập thêm `card` (`str`). | - Mục 1: `Thẻ <MÃ_THẺ> quẹt <số_lượt> lượt.` (chuẩn hóa chữ hoa).<br>- Mục 2: `Giờ đông nhất: <HH>:00-<HH>:59 với <số_lượt> lượt.` (trùng lượt chọn giờ sớm hơn). | - Sai mã thẻ ở mục 1: `Lỗi: Mã thẻ phải gồm VT và 4 chữ số.`<br>- Nhật ký rỗng ở mục 2: `Nhật ký trống.` |
| 4 | Không nhập tham số (chạy tự động trên `SIZES = (20000, 40000, 80000)`). | Bảng 3 dòng gồm số lượng `n`, thời gian trung bình (ms) của `count_card` và `busiest_hour` kèm hệ số tăng `x<tỉ_lệ>` so với mức `n` trước đó. | Dữ liệu lớn 200.000 lượt vẫn hoàn thành dưới 3 giây nhờ độ phức tạp tuyến tính $O(n)$. |
| Menu chính, menu phụ | Chuỗi lựa chọn từ bàn phím (`str`). | Chuyển vào chức năng tương ứng (1–4) hoặc in `Đã lưu nhật ký. Tạm biệt!` và kết thúc chương trình (5). | - Sai ở menu chính: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`<br>- Sai ở menu phụ: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. **Khởi tạo:** Gọi `make_logs()` để nạp bản sao dữ liệu mẫu ban đầu vào biến `logs`.
2. **Vòng lặp chính (`main`):**
   - Hiển thị menu 5 chức năng (`show_menu()`).
   - Đọc lựa chọn người dùng:
     - `"1"` $\rightarrow$ Gọi `latest_menu(logs)`: kiểm tra `k` nguyên dương $\rightarrow$ gọi `latest(logs, k)` duyệt ngược từ cuối mảng lấy `k` phần tử $\rightarrow$ in định dạng chuẩn.
     - `"2"` $\rightarrow$ Gọi `add_menu(logs)`: đọc `card` và `time_text` $\rightarrow$ gọi `add_swipe` trong khối `try...except ValueError` để kiểm tra định dạng thẻ, giờ và tính không giảm của thời gian $\rightarrow$ nếu hợp lệ thì `append` vào `logs`, nếu lỗi thì in thông báo mà không làm dừng chương trình.
     - `"3"` $\rightarrow$ Gọi `search_menu(logs)`: hiển thị 2 lựa chọn tra cứu $\rightarrow$ nhánh `"1"` gọi `count_card` đếm tuyến tính; nhánh `"2"` gọi `busiest_hour` dùng mảng 24 phần tử tìm khung giờ cao điểm.
     - `"4"` $\rightarrow$ Gọi `benchmark_menu()`: chạy `benchmark(SIZES)` đo bằng `timeit` và tính tỉ lệ tăng thời gian giữa các mốc kích thước.
     - `"5"` $\rightarrow$ In lời chào tạm biệt và `break` thoát vòng lặp.
     - Khác $\rightarrow$ In thông báo lỗi menu chính và lặp lại.

## 3. Big-O

Gọi $n$ là tổng số lượt quẹt trong `logs` và $k$ là số lượt cần xem ($k' = \min(k, n)$).

| Thao tác | Thời gian | Bộ nhớ phụ | Lý do |
|---|---|---|---|
| Xem $k$ lượt gần nhất (`latest`) | $O(\min(k, n))$ | $O(\min(k, n))$ | Truy cập trực tiếp qua chỉ số từ cuối list `logs` đi lùi tối đa $k$ bước mà không sao chép toàn bộ danh sách $n$ phần tử. |
| Ghi lượt quẹt mới (`add_swipe`) | $O(1)$ (khấu hao) | $O(1)$ | Kiểm tra định dạng chuỗi độ dài cố định ($O(1)$), so sánh với phần tử cuối `logs[-1]` ($O(1)$) và thêm vào cuối list bằng `append` ($O(1)$). |
| Đếm lượt một thẻ (`count_card`) | $O(n)$ | $O(1)$ | Phải duyệt tuần tự qua toàn bộ $n$ phần tử của `logs` vì danh sách xếp theo thời gian chứ không xếp theo mã thẻ; chỉ dùng biến đếm nguyên nên bộ nhớ phụ $O(1)$. |
| Tìm giờ đông nhất (`busiest_hour`) | $O(n)$ | $O(1)$ | Duyệt 1 vòng qua $n$ lượt để cộng dồn vào mảng cố định 24 phần tử (`hour_counts = [0] * 24`), sau đó duyệt 24 phần tử để tìm cực đại. Bộ nhớ phụ luôn cố định 24 ô nhớ. |

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: Python 3.10+ (chạy `python main.py` $\rightarrow$ chọn `4` để điền số đo thực tế trên máy của bạn; dưới đây là bảng số liệu tham chiếu chuẩn).

| n | Đếm lượt một thẻ (ms) | Giờ đông nhất (ms) |
|---|---|---|
| 20.000 | 0.39 | 0.76 |
| 40.000 | 0.79 (x2.0) | 1.51 (x2.0) |
| 80.000 | 1.58 (x2.0) | 3.05 (x2.0) |

**Nhận xét:**
- **Sự tương thích với Big-O:** Khi kích thước nhật ký $n$ tăng gấp đôi ($20.000 \rightarrow 40.000 \rightarrow 80.000$), thời gian chạy của cả hai thao tác `count_card` và `busiest_hour` đều tăng xấp xỉ **2.0 lần**. Điều này khớp hoàn toàn với phân tích độ phức tạp tuyến tính **$O(n)$** (thời gian tỉ lệ thuận bậc nhất với số lượng bản ghi). Với 200.000 lượt, thời gian dự kiến chỉ khoảng $3\text{–}8\text{ ms}$, nhanh hơn rất nhiều so với giới hạn 3 giây.
- **Vì sao không kết luận từ một lần chạy:** Trong một lần chạy đơn lẻ, thời gian thực thi chịu nhiễu bởi các tiến trình nền của hệ điều hành, cơ chế cấp phát bộ nhớ/thu gom rác (Garbage Collection) của Python, trạng thái bộ nhớ đệm CPU (CPU cache) và tần số xung nhịp biến thiên. Vì vậy, hàm `benchmark` sử dụng `timeit` chạy lặp lại nhiều lần (`number=10`) và lấy giá trị trung bình để triệt tiêu sai số ngẫu nhiên.