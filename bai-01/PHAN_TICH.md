# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
biến i chạy những giá trị 0 1 2
đơn không bao giờ được xét: đơn cuối 
do len(orders)-1 nên vòng lặp không bao giờ xét đến

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú                                                                           |
|------|---|---------|--------------|-----------------------------------------------------------------------------------|
| 1    | 0 |     1   |   DH0901     | Không khớp DH0903, i tăng thành 1                                                 |
| 2    | 1 |     2   |   DH0902     | Trạng thái "Đã hủy" -> gặp continue, bỏ qua checked += 1 và i += 1, i giữ nguyên 1|
| 3    | 1 |     2   |   DH0902     |Vẫn xét DH0902 ("Đã hủy"), gặp continue, i vẫn là 1                                |
| 4    | 1 |     2   |   DH0902     |Lặp lại y hệt lượt 2 & 3; i không bao giờ đạt 2 nên lặp vô hạn                     |

Từ lượt lặp thứ 2 trở đi giá trị của i không còn thay đổi (luôn giữ nguyên là 1)

Vì sao vòng lặp không dừng: Khi i = 1, phần tử orders[1] có trạng thái "Đã hủy". Lệnh continue nhảy thẳng về đầu vòng lặp while mà bỏ qua câu lệnh i += 1 ở cuối thân vòng lặp. Do i mãi bằng 1 (luôn nhỏ hơn 2), điều kiện while i < len(orders) - 1 luôn đúng nên chương trình rơi vào vòng lặp vô hạn.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
dòng lệnh gây ra hiện tượng này là continue bên trong nhánh if orders[i]["status"] == "Đã hủy":
để ở mọi lượt lặp biến i đều tiến tới điều kiện dừng, ta tăng i ngay trước khi continue 
viết lại:
while i < len(orders):
    current_order = orders[i]
    i += 1
    checked += 1
    if current_order["status"] != "Đã hủy" and current_order["code"] == code:
        return i - 1, checked

## 4. Đơn đã hủy có được cộng vào checked không
Không (trong mã cũ) vì continue nằm trước checked += 1 cần đặt checked += 1 trước khi kiểm tra "Đã hủy" để tính đủ mỗi đơn được đọc.
## 5. Tra mã DH0902 phải trả về gì
Trả về (None, 3) (duyệt hết 3 đơn của week) không trả về 1 vì đơn "Đã hủy" coi như không tồn tại, trả về vị trí sẽ làm nhân viên nhầm là đơn hợp lệ
## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Tốt nhất: 1 đơn - đơn đầu tiên (index = 0) khớp mã và không bị hủy
Xấu nhất: n đơn - duyệt hết danh sách mà không tìm thấy mã hợp lệ không có mã, chỉ có ở đơn đã hủy, hoặc nằm ở đơn cuối cùng
## 7. Ba bộ dữ liệu thử

| Bộ             | Dữ liệu                                                                  | Kết quả mong đợi | Kết quả sau khi sửa |
|----------------|--------------------------------------------------------------------------|------------------|---------------------|
| Mã có          |[{"code":"A1","status":"Đã hủy"},{"code":"A2","status":"Đã giao"}], "A2"  |    (1, 2)        |       (1, 2)        |
| Mã không có    |[{"code":"A1","status":"Đang giao"},{"code":"A2","status":"Đã hủy"}], "A9"|    (None, 2)     |       (None, 2)     |
| Danh sách rỗng |       [], "A1"                                                           |    (None, 0)     |       (None, 0)     |
