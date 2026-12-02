# Phân tích bài 4 - Bảng doanh số TGDĐ

## 1. Dữ liệu và cách tổ chức

Mỗi nhân viên được lưu dưới dạng `[mã, họ tên, doanh số]`. Toàn bộ nhân viên được đặt trong một danh sách. Dữ liệu mẫu có 5 người, được tạo bằng `make_staff()` để khi chạy lại chương trình thì có bảng ban đầu.

Các hàm trong `doanh_so.py` chỉ xử lý dữ liệu, không nhập hay in ra màn hình. File `main.py` chịu trách nhiệm nhập lựa chọn và hiện thông báo.

## 2. Input, output và trường hợp lỗi

| Chức năng | Dữ liệu vào | Kết quả bình thường | Trường hợp cần xử lý |
| --- | --- | --- | --- |
| Xem bảng (1) | Lựa chọn 1 hoặc 2 | In bảng theo thứ tự gốc hoặc doanh số giảm dần | Chọn sai: `Lựa chọn không hợp lệ.`; bảng rỗng: `Chưa có nhân viên nào.` |
| Cộng doanh số (2 -> 1) | Mã nhân viên, số tiền đơn mới | Tăng doanh số và in nhân viên mới cập nhật | Mã không tồn tại: `Lỗi: Không có nhân viên <MÃ>`; số sai: `Lỗi: Doanh số phải là số nguyên dương` |
| Xóa nhân viên (2 -> 2) | Mã nhân viên | Xóa và báo số nhân viên còn lại | Mã không tồn tại: `Lỗi: Không có nhân viên <MÃ>` |
| Cao nhất, thấp nhất (3) | Danh sách nhân viên | In người có doanh số lớn nhất và nhỏ nhất | Bảng rỗng: `Chưa có nhân viên nào.`; bằng nhau chọn người đứng trước |
| Đếm KPI (4 -> 1) | Ngưỡng KPI nguyên dương | In số người có doanh số từ ngưỡng trở lên | Số sai: `Lỗi: Ngưỡng KPI phải là số nguyên dương`; bảng rỗng: `Chưa có nhân viên nào.` |
| Trung bình (4 -> 2) | Danh sách nhân viên | In trung bình 1 chữ số thập phân, dùng dấu phẩy | Bảng rỗng: `Chưa có nhân viên nào.` |
| Thoát (5) | Chọn 5 | In `Đã chốt bảng doanh số. Tạm biệt!` | Lựa chọn menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

Mã nhân viên khi tìm không phân biệt chữ hoa, chữ thường và bỏ khoảng trắng đầu cuối. Dữ liệu sai không được làm thay đổi bảng.

## 3. Các bước chương trình

1. Tạo bảng nhân viên mẫu.
2. Hiện menu chính và đọc lựa chọn.
3. Nếu chọn xem bảng thì đọc menu phụ, in bảng gốc hoặc bản xếp hạng.
4. Nếu chọn cập nhật thì đọc menu phụ. Với thao tác cộng doanh số, kiểm tra mã và số tiền hợp lệ trước khi cộng. Với thao tác xóa, tìm đúng mã rồi xóa.
5. Nếu chọn cao nhất, thấp nhất thì duyệt danh sách một lần để tìm cả hai người.
6. Nếu chọn thống kê thì đếm số người đạt KPI hoặc tính tổng rồi chia cho số nhân viên.
7. Nếu chọn 5 thì in lời tạm biệt và kết thúc. Các lựa chọn sai được báo lỗi, sau đó hiện menu tiếp.

## 4. Vì sao chọn sorted() thay vì sort()?

- `sort()` sắp xếp ngay trên danh sách đang có, vì vậy dễ làm mất thứ tự gốc dùng để chấm công. Nó sắp xếp tại chỗ, thường dùng ít bộ nhớ phụ hơn so với việc tạo một danh sách kết quả mới.
- `sorted()` tạo ra danh sách mới, không đảo thứ tự của danh sách ban đầu. Cách này cần thêm O(n) bộ nhớ để chứa các phần tử tham chiếu của danh sách kết quả.
- Bài này dùng `sorted(staff, key=..., reverse=True)` vì yêu cầu giữ thứ tự bảng gốc. Python sắp xếp ổn định nên các nhân viên có doanh số bằng nhau vẫn giữ thứ tự ban đầu.
- Thời gian sắp xếp thông thường là O(n log n) cho cả hai cách. Việc sắp xếp bên trong có thể cần bộ nhớ làm việc bổ sung.

## 5. Tìm cao nhất và thấp nhất trong một lượt

- Nếu không có nhân viên, trả về `(None, None)`.
- Ban đầu đặt cả `best` và `worst` bằng nhân viên đầu tiên.
- Duyệt các nhân viên còn lại: nếu doanh số lớn hơn `best` thì cập nhật `best`, nếu nhỏ hơn `worst` thì cập nhật `worst`.
- Chỉ so sánh `>` và `<`, không cập nhật khi bằng nhau nên người đứng trước được giữ lại.

Cách làm này có thời gian **O(n)**, bộ nhớ phụ **O(1)**. Nếu sắp xếp rồi lấy hai đầu thì mất **O(n log n)** thời gian và phải tạo danh sách mới nếu không được làm đổi bảng gốc, nên không phù hợp bằng.

## 6. Kiểm tra

Chạy lệnh `python3 kiem_tra.py` trong cùng thư mục. File kiểm tra của đề có 7 mục: tìm/cộng, xóa, xếp hạng, tìm hai cực trị, kiểm tra 200.000 nhân viên, thống kê và kiểm tra menu CLI. Không sửa file kiểm tra được cung cấp.
