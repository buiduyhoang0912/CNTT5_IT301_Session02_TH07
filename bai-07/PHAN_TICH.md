# Phân tích và thiết kế: đối soát VNPAY

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Menu chính | choice (str: 1 đến 5) | Chạy chức năng 1-4 hoặc thoát | Bẫy 5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |
| 1. Xem tóm tắt hai sổ | Không có | Hệ thống: <n> giao dịch, tổng <tiền> và Ngân hàng: <n> giao dịch, tổng <tiền> | Bẫy 2 (sổ rỗng): in 0 giao dịch, tổng 0đ |
| 2. Thêm giao dịch | Chọn sổ (1 hoặc 2), mã (str), số tiền (str) | Đã thêm <MÃ> <tiền>. Sổ có <n> giao dịch. | Bẫy 5 (chọn sổ sai): Lựa chọn không hợp lệ.<br>Bẫy 3: Lỗi: Mã giao dịch phải gồm VP và 4 chữ số trở lên / Lỗi: Mã <MÃ> đã có trong sổ / Lỗi: Số tiền phải là số nguyên dương |
| 3. Đối soát | Chọn giải pháp (1 hoặc 2) | In 3 dòng tăng dần theo mã: Chỉ có ở hệ thống, Chỉ có ở ngân hàng, Lệch số tiền | Bẫy 1, 4: khớp đúng, giữ nguyên hai sổ.<br>Bẫy 2: nhóm rỗng in (không có).<br>Bẫy 5: Lựa chọn không hợp lệ. |
| 4. Đo so sánh hai giải pháp | Không có | Bảng n \| giải pháp 1 (ms) \| giải pháp 2 (ms) với n = 1000, 2000, 4000 | Không có |
| 5. Thoát | Chọn 5 | Đã lưu biên bản đối soát. Tạm biệt! | Không có |

## 2. Luồng chương trình

1. Khởi tạo system, bank = make_books().
2. Lặp vô hạn: gọi show_menu(), đọc lựa chọn 1-5.
3. Rẽ nhánh vào chức năng tương ứng; bắt ValueError ở chức năng 2 để báo lỗi mà không dừng chương trình; nhập sai menu thì báo lỗi và hỏi lại; chọn 5 thì thoát vòng lặp.

## 3. Hai giải pháp đối soát

Ràng buộc: không dùng dict, set, collections và không làm đổi thứ tự hai sổ gốc.

### Giải pháp 1

Ý tưởng: Duyệt lồng nhau (tìm kiếm tuyến tính). Lấy từng giao dịch trong system quét tìm trong bank để phân loại trùng (so tiền) hoặc chỉ có ở hệ thống; sau đó lấy từng giao dịch trong bank quét tìm trong system để lấy các giao dịch chỉ có ở ngân hàng; cuối cùng sắp xếp 3 danh sách kết quả tăng dần theo mã.

Minh họa trên dữ liệu mẫu: VP1001, VP1002, VP1006 khớp cả mã và tiền; VP1003 khớp mã nhưng lệch tiền (89.000đ và 98.000đ); VP1005 chỉ có ở hệ thống; VP1004 chỉ có ở ngân hàng.

Các bước / mã giả:
- Với mỗi (mã_s, tiền_s) trong system: tìm mã_s trong bank. Nếu thấy và tiền_s != tiền_b thì thêm (mã_s, tiền_s, tiền_b) vào diff_amount; nếu không thấy thì thêm mã_s vào only_system.
- Với mỗi (mã_b, _) trong bank: nếu mã_b không có trong system thì thêm mã_b vào only_bank.
- Sắp xếp tăng dần only_system, only_bank, diff_amount rồi trả về.

### Giải pháp 2

Ý tưởng: Sắp xếp bản sao + hai con trỏ. Dùng sorted() tạo hai bản sao xếp tăng dần theo mã là sys_sorted và bank_sorted (giữ nguyên sổ gốc). Dùng hai con trỏ i, j đi từ đầu đến cuối hai bản sao:
- Nếu mã[i] == mã[j]: so sánh tiền (khác thì ghi vào diff_amount), tăng cả i và j.
- Nếu mã[i] < mã[j]: mã[i] không có bên ngân hàng, ghi vào only_system và tăng i.
- Ngược lại: mã[j] không có bên hệ thống, ghi vào only_bank và tăng j.
- Khi một sổ hết thì đưa phần còn lại của sổ kia vào nhóm tương ứng. Kết quả tự động xếp tăng dần.

Minh họa trên dữ liệu mẫu (sau khi xếp bản sao):
- i=0, j=0: VP1001 == VP1001 (khớp) -> i=1, j=1
- i=1, j=1: VP1002 == VP1002 (khớp) -> i=2, j=2
- i=2, j=2: VP1003 == VP1003 (lệch 89.000đ và 98.000đ) -> i=3, j=3
- i=3, j=3: VP1005 > VP1004 -> ghi VP1004 vào only_bank, j=4
- i=3, j=4: VP1005 < VP1006 -> ghi VP1005 vào only_system, i=4
- i=4, j=4: VP1006 == VP1006 (khớp) -> xong.

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (Big-O, số đo) | O(N * M), n = 4.000 mất 214.2 ms | O(N log N + M log M), n = 4.000 mất 1.3 ms, n = 100.000 mất 92.2 ms |
| Bộ nhớ phụ | O(K) cho kết quả | O(N + M) cho 2 bản sao đã sắp xếp |
| Độ dễ đọc | Dễ hiểu | Trung bình |
| Dễ bảo trì | Dễ | Dễ |
| Phù hợp ngày sale | Không phù hợp (100.000 giao dịch rất chậm) | Phù hợp (100.000 giao dịch chạy dưới 0.1 giây, đạt mức dưới 2 giây) |

Phiên bản Python, máy đo: Python 3.15.2, Windows (Intel64).

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 1.000 | 15.2 | 0.3 |
| 2.000 | 55.5 (x3.7) | 0.7 (x1.9) |
| 4.000 | 214.2 (x3.9) | 1.3 (x2.0) |

Lựa chọn và lý do: Chọn Giải pháp 2 cho ngày sale vì độ phức tạp O(N log N) xử lý 100.000 giao dịch chỉ mất khoảng 92.2 ms (nhanh hơn rất nhiều so với giới hạn 2 giây), đồng thời giữ nguyên thứ tự hai sổ kiểm toán và không dùng dict/set.
