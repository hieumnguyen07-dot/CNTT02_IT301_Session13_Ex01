# Phân tích lỗi: danh bạ tài xế

## 1. Chạy tay kịch bản (mã hiện tại)

Công thức hiện tại: h = h + ord(ch) (bỏ qua h \* 31), với ord('T') = 84, ord('X') = 88, ord('0') = 48, ord('1') = 49.

| Ký tự | h của TX1001 | h của TX1010 |
| --- | --- | --- |
| T | 84 | 84 |
| X | 172 | 172 |
| 1 | 221 | 221 |
| 0 | 269 | 269 |
| 0 | 317 | 318 (ký tự '1') |
| 1 | 366 | 366 (ký tự '0') |

Vì sao hai mã cho cùng h? Phép cộng có tính giao hoán (a + b = b + a), nên mọi hoán vị của cùng một tập ký tự đều cho cùng tổng mã ASCII (366). Thứ tự chữ số không ảnh hưởng tới h.

## 2. Khoảng giá trị của h và số ô tối đa được dùng

Với mã gồm TX (84 + 88 = 172) và 5 chữ số (ord('0') = 48 đến ord('9') = 57):

* Giá trị nhỏ nhất (TX00000): 172 + 5 \* 48 = 412.
* Giá trị lớn nhất (TX99999): 172 + 5 \* 57 = 457.
* Khoảng giá trị của h: \[412, 457\] (chỉ có tối đa 457 - 412 + 1 = 46 giá trị khác nhau).
* Dù bảng có 32.768 ô, h % 32768 chỉ có thể rơi vào tối đa 46 ô (và với return h % 8 ở mã hiện tại thì chỉ tối đa 8 ô).

## 3. Dòng làm các ô từ 8 trở đi luôn rỗng

Dòng return h % 8 trong \_index cứng hóa kích thước modulo thành 8, bỏ qua self.\_capacity.

Cách sửa: Đổi thành return h % self.\_capacity (kết hợp cập nhật h = h \* 31 + ord(ch) theo đúng đặc tả).

## 4. Chạy tay hàm băm đúng (h % 16)

Áp dụng h = (h \* 31 + ord(ch)) % 16 (với 84 % 16 = 4, 88 % 16 = 8, 48 % 16 = 0, 49 % 16 = 1):

| Ký tự | h % 16 của TX1001 | h % 16 của TX1010 |
| --- | --- | --- |
| T | 4 | 4 |
| X | 4 | 4 |
| 1 | 13 | 13 |
| 0 | 3 | 3 |
| 0 | 13 | 14 (ký tự '1') |
| 1 | 4 | 2 (ký tự '0') |

Hai mã còn chung ô không? Không. TX1001 vào ô 4, còn TX1010 vào ô 2.

## 5. Ô dài nhất với 20.000 tài xế, trước và sau khi sửa

* Trước khi sửa (trên bảng 32.768 ô, nhưng return h % 8): Tất cả 20.000 mã chỉ dồn vào 8 ô (0..7), ô dài nhất vào khoảng vài nghìn cặp (xấp xỉ 20.000 / 8 = 2.500 cặp, lệch theo phân phối h % 8). Số lần so sánh trung bình khi get rất lớn (hàng trăm đến hơn nghìn cặp).
* Sau khi sửa (h = h \* 31 + ord(ch), return h % self.\_capacity): Các mã phân bố đều trên 32.768 ô (hệ số tải 20.000 / 32.768 ≈ 0,61), ô dài nhất thường <= 10 cặp (thực tế khoảng 4–7 cặp), số lần so sánh trung bình khi get chỉ khoảng < 1–2 cặp (khớp test_20000_tai_xe_rai_deu).

## 6. Tính đúng hay tốc độ

put và get vẫn trả đúng tên vì cơ chế chaining kiểm tra trực tiếp pair\[0\] == code bên trong bucket được chọn; mọi khóa trùng nhau vẫn đi cùng một bucket nên không mất dữ liệu. Do đó, lỗi hàm băm kém ảnh hưởng chủ yếu tới tốc độ (độ phức tạp tra cứu suy biến từ O(1) trung bình sang gần O(n) khi dồn bucket), không làm sai kết quả chức năng cơ bản.

## 7. Tăng số ô mà quên sửa dòng return

Nếu khởi tạo DriverTable(32) nhưng giữ return h % 8, 16 ô mới (chỉ số 16 đến 31) sẽ không bao giờ được sử dụng (luôn rỗng). Toàn bộ dữ liệu vẫn chỉ dồn vào 8 ô đầu (0..7), gây lãng phí bộ nhớ và không cải thiện được độ dài bucket.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| --- | --- | --- |
| Hai mã hoán vị chữ số (TX1001, TX1010 trên bảng 16 ô) | \_index("TX1001") != \_index("TX1010") (cụ thể 4 và 2) | Khác ô (4 và 2) |
| Mã có chỉ số > 8 trên bảng 16 ô (TX1009) | \_index("TX1009") == 12 | 12 |
| Mã không có trong bảng (get("TX9999", "không có")) | "không có" | "không có" |
| Cập nhật tên mã đã có (put("TX1001", "An"), rồi put("TX1001", "An (ca tối)")) | get("TX1001") == "An (ca tối)", \_size không tăng thêm | "An (ca tối)", \_size giữ nguyên |
