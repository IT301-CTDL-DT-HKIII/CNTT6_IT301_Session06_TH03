# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách đơn | Không cần nhập thêm | In từng dòng <i>. <mã> \| <trạng thái> \| <tiền>, cuối cùng in Tổng: <n> đơn | Bẫy 3 (danh sách rỗng): Chưa có đơn nào. |
| 2. Nhận đơn | Mã đơn dạng PC + 4 chữ số (chuỗi), Số tiền (chuỗi đổi sang int > 0) | Đã nhận <mã> <tiền>. | Bẫy 5 (mã sai): Lỗi: Mã đơn phải có dạng PC và 4 chữ số; (số tiền <= 0 hoặc không phải số): Lỗi: Số tiền phải là số nguyên dương |
| 3. Hủy đơn | Mã đơn (chuỗi, không phân biệt hoa thường) | Đã hủy <số lượng> đơn. (chuyển mọi đơn mã đó đang MOI sang HUY) | Bẫy 5 (không có mã hoặc đã hủy rồi): Lỗi: Không có đơn <MÃ> đang chờ |
| 4. Dọn danh sách | Chọn thao tác 1, 2 hoặc 3 (chuỗi) | 1: Đã bỏ <k> đơn hủy. Còn <n> đơn.; 2: Đã gộp <k> đơn trùng. Còn <n> đơn.; 3: Đã đảo thứ tự danh sách. | Bẫy 1 (giữ thứ tự đơn còn lại); Bẫy 2 (A, B, A không gộp); Bẫy 3 (rỗng, 1 đơn không lỗi); Bẫy 4 (200.000 đơn trong 2 giây); Bẫy 5 (menu phụ sai): Lựa chọn không hợp lệ. |
| 5. Thoát và Menu chính | Lựa chọn menu 1-5 (chuỗi) | Chuyển chức năng hoặc chọn 5 in Đã chốt danh sách đơn. Tạm biệt! rồi thoát | Bẫy 5 (nhập khác 1..5): Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo orders = make_orders() để lấy bản sao 9 đơn mẫu ban đầu.
2. Chạy vòng lặp while True:
   - Gọi show_menu() để in menu chính.
   - Đọc lựa chọn choice từ bàn phím:
     - Nếu chọn 1: gọi show_orders(orders) để in danh sách đơn hoặc thông báo Chưa có đơn nào.
     - Nếu chọn 2: đọc mã đơn và số tiền, gọi add_order(orders, code, amount_text); bắt ValueError để in Lỗi: <thông báo> mà không dừng chương trình.
     - Nếu chọn 3: đọc mã đơn, gọi cancel_order(orders, code); bắt ValueError để in Lỗi: <thông báo>.
     - Nếu chọn 4: gọi clean_menu(orders) để chọn 1 (bỏ đơn hủy), 2 (gộp đơn trùng liền nhau) hoặc 3 (đảo thứ tự tại chỗ).
     - Nếu chọn 5: in Đã chốt danh sách đơn. Tạm biệt! rồi break thoát vòng lặp.
     - Nếu nhập khác 1 đến 5: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.

## 3. Chạy tay compact

Danh sách 9 đơn mẫu ban đầu: PC1001(MOI), PC1002(HUY), PC1003(MOI), PC1003(MOI), PC1004(HUY), PC1005(MOI), PC1005(MOI), PC1005(MOI), PC1006(MOI).

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| 0 (PC1001, MOI) | 0 -> 1 | PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 0 |
| 1 (PC1002, HUY) | 1 | PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 0 |
| 2 (PC1003, MOI) | 1 -> 2 | PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 2 |
| 3 (PC1003, MOI) | 2 -> 3 | PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006 | 4 |
| 4 (PC1004, HUY) | 3 | PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006 | 4 |
| 5 (PC1005, MOI) | 3 -> 4 | PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006 | 6 |
| 6 (PC1005, MOI) | 4 -> 5 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006 | 8 |
| 7 (PC1005, MOI) | 5 -> 6 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006 | 10 |
| 8 (PC1006, MOI) | 6 -> 7 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004 | 12 |

Kết thúc compact trả về (7, 12): có 7 đơn MOI giữ đúng thứ tự ở đầu và tổng cộng 12 lần gán phần tử vào list.

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | Với n phần tử có k phần tử hủy, mỗi lần remove phải tìm và dịch các phần tử phía sau (với 200.000 đơn có 100.000 đơn hủy xen kẽ, số lượt dịch lên tới hàng tỷ lần) | O(n^2) |
| Dồn tại chỗ | Mỗi phần tử MOI chỉ đổi chỗ tối đa 1 lần trong 1 lượt duyệt (tối đa 2n phép gán, không dịch phần tử hàng loạt) | O(n) |

Vì sao del orders[k:] ở cuối chỉ chạy một lần là chấp nhận được: Khi gọi del orders[k:] ở cuối danh sách sau khi đã dồn xong, toàn bộ các phần tử cần giữ đều đã nằm gọn từ vị trí 0 đến k - 1 nên không có phần tử nào phía sau phải dịch chuyển. Python chỉ cắt bỏ phần đuôi thừa từ k đến hết trong một lần duy nhất (chi phí tỉ lệ với số phần tử bị cắt, tối đa O(n)), giữ tổng độ phức tạp của toàn hàm drop_cancelled vẫn là O(n).
