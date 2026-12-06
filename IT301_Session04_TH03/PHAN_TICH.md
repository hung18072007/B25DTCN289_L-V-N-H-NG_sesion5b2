# Phân tích và thiết kế: mã vận đơn J&T

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả hợp lệ | Gặp bẫy |
|---|---|---|---|
| 1. Kiểm tra mã | Chọn 1 hoặc 2, nhập mã hoặc 9 chữ số | Báo mã hợp lệ hoặc in mã đầy đủ 10 số | Sai dạng, sai số kiểm tra hoặc khác 9 chữ số báo Lỗi, chọn sai báo Lựa chọn không hợp lệ |
| 2. Nhận đơn | Mã vận đơn, tên người nhận | Thêm vào cuối danh sách và báo tổng đơn | Sai dạng, sai Luhn, trùng mã hoặc thiếu tên báo Lỗi, danh sách giữ nguyên |
| 3. Kiểm tra lô mã | Chuỗi các mã cách nhau dấu phẩy | In số lượng hợp lệ và danh sách mã sai | Lô rỗng báo 0/0, không có mã sai thì không in dòng Mã sai |
| 4. Xem đơn đã nhận | Không nhập | In từng đơn theo số thứ tự | Danh sách rỗng báo Chưa có đơn nào |
| Menu | Chọn số từ 1 đến 5 | Chạy mục chọn, chọn 5 thì thoát | Nhập ngoài 1 đến 5 báo Lựa chọn không hợp lệ |

## 2. Luồng chương trình
1. Tạo danh sách đơn mẫu gồm 3 đơn.
2. Lặp lại việc in menu chính và nhận lựa chọn từ 1 đến 5.
3. Chọn 1: hỏi chọn 1 để làm sạch và kiểm tra Luhn một mã, hoặc chọn 2 để tính chữ số kiểm tra cho 9 số đầu.
4. Chọn 2: nhập mã và tên người nhận, kiểm tra hợp lệ và không trùng rồi thêm vào cuối danh sách.
5. Chọn 3: tách chuỗi theo dấu phẩy, lọc các mã sai bằng đệ quy rồi in số mã hợp lệ và danh sách mã sai nếu có.
6. Chọn 4: in toàn bộ đơn đã nhận.
7. Chọn 5: in lời tạm biệt và dừng chương trình, nhập sai thì báo lỗi và lặp lại.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| clean | Chuỗi rỗng trả về chuỗi rỗng | Bỏ ký tự đầu nếu là dấu cách hoặc gạch ngang, ngược lại đổi hoa rồi ghép với phần còn lại | Mỗi lần cắt text[1:] chuỗi ngắn đi 1 ký tự đến khi rỗng |
| luhn_sum | Chuỗi rỗng trả về 0 | Xử lý chữ số cuối (gấp đôi và trừ 9 nếu cần), cộng tổng phần đầu với trạng thái đảo ngược | Mỗi lần cắt digits[:-1] chuỗi ngắn đi 1 chữ số đến khi rỗng |
| invalid_codes | Danh sách rỗng trả về danh sách rỗng | Kiểm tra mã đầu tiên, nếu sai thì giữ lại rồi ghép với kết quả lọc phần còn lại | Mỗi lần bỏ 1 phần tử đầu nên danh sách ngắn dần về rỗng |

Chạy tay luhn_sum("8402193752", False):

| Tầng | Chữ số | Gấp đôi? | Giá trị cộng |
|---|---|---|---|
| 1 | 2 | Không | 2 |
| 2 | 5 | Có | 1 |
| 3 | 7 | Không | 7 |
| 4 | 3 | Có | 6 |
| 5 | 9 | Không | 9 |
| 6 | 1 | Có | 2 |
| 7 | 2 | Không | 2 |
| 8 | 0 | Có | 0 |
| 9 | 4 | Không | 4 |
| 10 | 8 | Có | 7 |

Tổng cộng từ tầng 10 lên tầng 1 bằng 40 (chia hết cho 10 nên mã hợp lệ).

## 4. Chi phí chép chuỗi khi cắt text[1:]
- Mỗi lần cắt tạo bản sao ngắn hơn 1 ký tự nên tổng số ký tự phải chép là (n - 1) + (n - 2) + ... + 1 = n(n - 1) / 2.
- Độ phức tạp thời gian theo độ dài chuỗi n là O(n^2).
