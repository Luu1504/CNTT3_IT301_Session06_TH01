# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output


| Chức năng                  | Dữ liệu nhập (kiểu)           | Kết quả in ra khi hợp lệ                                                                                                                                                     | Thông báo trong các bẫy                                                                                                                       |
| ---------------------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Chức năng 1 (Xem quầy)    | Không nhập                      | In danh sách từng thuốc kèm số thứ tự và dòng thống kê số ô đang lưu, số lần đã chép                                                                         | Vẫn in dòng thống kê với số phần tử bằng 0                                                                                               |
| Chức năng 2 (Nhập thuốc) | Mã thuốc, tên thuốc, số hộp | Mã đã có thì cộng dồn số hộp và báo cộng thêm; mã mới thì thêm vào cuối và báo thêm mới                                                                   | Báo lỗi định dạng mã phải là LC và 3 chữ số , lỗi số hộp không nguyên dương hoặc lỗi tên thuốc trống; giữ nguyên quầy. |
| Chức năng 3 (Tra cứu)     | Mã thuốc                        | Đặt lại biến đếm so sánh về 0; nếu thấy thì báo vị trí đếm từ 1, tên, số hộp và số lần so sánh; không thấy thì báo không có kèm số lần so sánh | Chuẩn hóa khoảng trắng và chữ hoa thường trước khi tìm                                                                                 |
| Chức năng 4 (Bán thuốc)  | Mã thuốc, số hộp              | Trừ số hộp và thông báo số lượng còn lại                                                                                                                              | Báo lỗi không có thuốc, lỗi số hộp không nguyên dương hoặc lỗi không đủ hàng; giữ nguyên quầy                                |
| hức năng 5 (Thoát)        | Không nhập                      | In lời chào đóng quầy và dừng chương trình.                                                                                                                            | Báo lựa chọn không hợp lệ và yêu cầu nhập lại                                                                                          |

## 2. Luồng chương trình

* Khởi tạo quầy mẫu từ make\_shelf().
* Lặp vô hạn: in menu -> đọc lựa chọn -> rẽ nhánh xử lý (bắt lỗi ValueError ở chức năng 2 và 4 để thông báo mà không dừng chương trình) -> lặp lại cho đến khi chọn 5 thì thoát.

## 3. Mảng động khi thêm 1 đến 9 thuốc


| Lần thêm | size   | capacity | copies |
| ---------- | ------ | -------- | ------ |
| 1          | 1      | 1        | 0      |
| 2          | 2      | 2        | 1      |
| 3          | 3      | 4        | 3      |
| 4          | 4      | 4        | 3      |
| 5          | 5      | 8        | 7      |
| 6 -> 8     | 6 -> 8 | 8        | 7      |
| 9 -> 8     | 9      | 16       | 15     |

Tổng số lần chép khi thêm n thuốc:

## 4. Tìm theo mã và Big-O


| Thao tác | Big-O | Lý do                                                                                       |
| --------- | ----- | -------------------------------------------------------------------------------------------- |
| append    | O(1)  | gán trực tiếp vào vị trí cuối hiện tại của\_data                                   |
| append    | O(n)  | tạo mảng mới gấp đôi sức chứa và chép n phần tử sang; tính trung bình là O(1) |
| find      | O(n)  | duyệt tuần tự qua tối đa size phần tử                                                 |
| items     | O(n)  | duyệt qua đúng size phần tử đầu tiên, bỏ qua các ô trống                         |
