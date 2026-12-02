
# Phân tích và thiết kế: check-in Vietjet

## 1. Input / Output

| Chức năng | Input | Output khi hợp lệ | Trường hợp lỗi |
|---|---|---|---|
| Xem toàn bộ | Lựa chọn 1 | In danh sách và tổng số hành khách | Menu phụ sai: Lựa chọn không hợp lệ. |
| Xem k người đầu | k là số nguyên dương | In k người đầu, nếu k lớn hơn số người thì in tất cả | Lỗi: Số hành khách phải là số nguyên dương |
| Xem k người cuối | k là số nguyên dương | In k người cuối, giữ thứ tự | Lỗi: Số hành khách phải là số nguyên dương |
| Check-in | Mã, họ tên, hành lý | Chèn đúng vị trí và in vị trí check-in | Mã sai định dạng, mã trùng, tên trống hoặc hành lý sai |
| Tìm tuần tự | Mã đặt chỗ | In hành khách hoặc không có mã, kèm số so sánh | Mã sai định dạng |
| Tìm có dừng sớm | Mã đặt chỗ | In kết quả, kèm số so sánh | Mã sai định dạng |
| Thống kê hành lý | Danh sách hành khách | In tổng kg và số người vượt 20 kg | Không có dữ liệu vẫn trả về 0 kg, 0 người |
| Menu chính | Số từ 1 đến 5 | Thực hiện chức năng tương ứng | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |
| Menu phụ | Lựa chọn tương ứng | Thực hiện chức năng | Lựa chọn không hợp lệ. |

Mã đặt chỗ hợp lệ gồm đúng 2 chữ cái và 3 chữ số.
Mã được chuyển thành chữ in hoa và bỏ khoảng trắng hai đầu.

Hành lý phải là số nguyên từ 0 đến 40 kg.
Nếu check-in sai dữ liệu, danh sách hành khách không thay đổi.

## 2. Luồng chương trình

1. Tạo danh sách hành khách bằng make_passengers().
2. Hiển thị menu chính.
3. Nhập lựa chọn:
   - 1: mở menu xem danh sách.
   - 2: nhập thông tin và check-in.
   - 3: mở menu tra cứu.
   - 4: thống kê hành lý.
   - 5: in lời chào và kết thúc chương trình.
4. Nếu nhập sai, in thông báo lỗi và tiếp tục vòng lặp.
5. Sau khi thực hiện chức năng, quay lại menu chính.

## 3. Số lần so sánh của hai cách tìm

Danh sách ban đầu tăng dần:
AB123, BK207, CK310, DN452, HV518, QT609.

| Mã | Tìm tuần tự | Tìm có dừng sớm |
|---|---:|---:|
| DN452 | 4 | 4 |
| CA000 | 6 | 3 |
| AA000 | 6 | 1 |
| ZZ999 | 6 | 6 |

Tìm tuần tự luôn đi từ đầu đến cuối nếu không tìm thấy mã.
Tìm có dừng sớm dừng khi gặp mã lớn hơn mã cần tìm.

Tìm có dừng sớm có lợi khi mã cần tìm nhỏ hơn một mã trong danh sách,
đặc biệt khi mã đó nằm gần đầu danh sách.

Nếu mã nằm cuối danh sách hoặc lớn hơn mọi mã, tìm có dừng sớm
không tiết kiệm số lần so sánh.

Big-O xấu nhất của cả hai cách tìm là O(n).

## 4. Chi phí check-in giữ thứ tự; bộ nhớ phụ của thống kê

Khi check-in, chương trình cần tìm vị trí chèn bằng cách duyệt danh sách.
Trong trường hợp xấu nhất phải duyệt n hành khách, nên tìm vị trí là O(n).

Sau khi tìm vị trí, list.insert() có thể phải dịch chuyển các phần tử
phía sau. Trường hợp xấu nhất cũng cần O(n) bước.

Vì vậy, tổng thời gian check-in là O(n).

Chức năng thống kê hành lý duyệt từng hành khách một lần.
Chương trình chỉ sử dụng hai biến: tổng kg và số người vượt giới hạn.
Không tạo danh sách phụ nên bộ nhớ phụ là O(1).
Thời gian thống kê là O(n).
