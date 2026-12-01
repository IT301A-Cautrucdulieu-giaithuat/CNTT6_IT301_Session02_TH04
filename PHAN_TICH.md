1. Phân tích Input, Output và luồng chương trình

Chức năng 1 (Xem bảng): đầu vào là danh sách nhân viên và lựa chọn kiểu xem (1 xem theo bảng gốc, 2 xem xếp hạng giảm dần). Đầu ra in từng dòng theo mẫu STT. Mã | Họ tên | Doanh số triệu. Nếu bảng rỗng thì in Chưa có nhân viên nào., chọn ngoài 1 và 2 thì in Lựa chọn không hợp lệ.. Khi xếp hạng nếu doanh số bằng nhau thì giữ người đứng trước trong bảng gốc.

Chức năng 2 (Cập nhật nhân viên): đầu vào là lựa chọn (1 cộng doanh số, 2 xóa nhân viên), mã nhân viên và doanh số cộng thêm (nếu chọn 1). Đầu ra cập nhật trực tiếp vào danh sách nhân viên. Nếu mã không tồn tại thì báo Không có nhân viên <MÃ>, nhập doanh số không phải số nguyên dương thì báo lỗi đúng theo quy định và giữ nguyên bảng, chọn menu phụ sai thì in Lựa chọn không hợp lệ..

Chức năng 3 (Cao nhất và thấp nhất): đầu vào là danh sách nhân viên. Đầu ra in 2 dòng Cao nhất: ... và Thấp nhất: .... Nếu bảng rỗng thì in Chưa có nhân viên nào., nếu nhiều người bằng điểm nhau thì lấy người đứng trước trong bảng.

Chức năng 4 (Thống kê): đầu vào là danh sách nhân viên, lựa chọn (1 đếm đạt KPI, 2 tính trung bình) và ngưỡng KPI (nếu chọn 1). Đầu ra in số người đạt KPI hoặc doanh số trung bình lấy 1 chữ số thập phân dùng dấu phẩy (ví dụ 104,0 triệu). Nếu bảng rỗng thì in Chưa có nhân viên nào. để tránh chia cho 0, nhập ngưỡng KPI không phải số nguyên dương thì báo lỗi, chọn menu phụ sai thì in Lựa chọn không hợp lệ..

Chức năng 5 (Thoát): đầu vào là lựa chọn 5, đầu ra in Đã chốt bảng doanh số. Tạm biệt! và dừng chương trình.

Luồng chương trình:
Bước 1: Tạo danh sách 5 nhân viên mẫu từ hàm make_staff().
Bước 2: Chạy vòng lặp hiển thị menu chính (1 đến 5) và đọc lựa chọn của người dùng.
Bước 3: Gọi chức năng tương ứng với lựa chọn (1 đến 4). Nếu người dùng nhập sai menu hoặc sai dữ liệu thì in thông báo lỗi rồi quay lại menu chính chứ không dừng chương trình. Nếu nhập ngoài 1 đến 5 thì in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5..
Bước 4: Khi người dùng chọn 5 thì in lời chào tạm biệt và thoát vòng lặp.

2. So sánh sort() và sorted() khi xếp hạng

Hàm sort() sắp xếp trực tiếp trên list hiện tại nên làm xáo trộn thứ tự bảng gốc, tốn O(1) bộ nhớ phụ.
Hàm sorted() tạo ra một list mới đã sắp xếp và giữ nguyên list gốc ban đầu, tốn O(n) bộ nhớ phụ.
Em chọn dùng sorted() vì bảng gốc dùng để chấm công nên không được phép làm đổi thứ tự sau khi xem xếp hạng. Ngoài ra thuật toán Timsort của sorted() có tính ổn định nên khi hai nhân viên bằng doanh số sẽ tự động giữ nguyên thứ tự đứng trước sau như trong bảng gốc.

3. Đánh giá độ phức tạp tìm cao nhất và thấp nhất trong một lượt duyệt

Cách duyệt một vòng lặp (hàm best_and_worst) có độ phức tạp thời gian là O(n) và bộ nhớ phụ là O(1) vì chỉ đi qua danh sách đúng một lần và dùng hai biến lưu người cao nhất, thấp nhất.
Nếu dùng cách sắp xếp rồi lấy phần tử đầu và cuối thì độ phức tạp thời gian lên tới O(n log n), đồng thời tốn O(n) bộ nhớ phụ (nếu dùng sorted) hoặc làm hỏng thứ tự bảng gốc (nếu dùng sort). Với chuỗi cửa hàng hàng trăm nghìn nhân viên, cách duyệt một lượt O(n) nhanh hơn và tiết kiệm bộ nhớ hơn nhiều.