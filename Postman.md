# Bước 1: Cài đặt Postman
* Truy cập vào trang web chính thức của Postman để tải ứng dụng: https://www.postman.com/downloads/
* Chọn phiên bản phù hợp với hệ điều hành của bạn (Windows, MacOS, Linux).
* Sau khi tải xuống, tiến hành cài đặt bằng cách chạy file cài đặt đã tải về.
# Bước 2: Khởi động và Đăng nhập vào Postman
* Nếu đã có tài khoản Postman, nhập địa chỉ email và mật khẩu để đăng nhập.
* Nếu chưa có tài khoản, bạn có thể chọn "Sign Up" để đăng ký một tài khoản miễn phí.
# Bước 3: Tạo một Collection mới
* Trên giao diện chính của Postman, bạn sẽ thấy phía bên trái có mục "Collections".
* Nhấn vào "New Collection" để tạo một bộ sưu tập mới.
* Đặt tên cho bộ sưu tập (ví dụ: "API Testing").

![image](https://github.com/anhhducnguyen/travelEasyy/assets/124127169/f0de3e54-460a-4c38-9f81-c478a3ddf149)
# Bước 4: Tạo một Request (Yêu cầu API)
* Trên thanh bên trái của Postman, chọn bộ sưu tập mà bạn vừa tạo.
* Nhấn vào nút "New" để tạo một yêu cầu mới (request).
* Đặt tên cho yêu cầu (ví dụ: "Get Tour").

![image](https://github.com/anhhducnguyen/travelEasyy/assets/124127169/71214813-c542-4661-a2e8-29a5d6717be2)
# Bước 5: Cấu hình yêu cầu API
* Trong cửa sổ yêu cầu mới, chọn phương thức HTTP phù hợp (GET, POST, PUT, DELETE,...) từ thanh bên trái.
* Nhập URL của API vào ô địa chỉ URL (Request URL).
* Thêm Headers (tiêu đề yêu cầu) và Params (tham số yêu cầu):
  * Để thêm Headers: Nhấn vào tab "Headers", sau đó nhập tên và giá trị cho mỗi header.
  * Để thêm Params: Nhấn vào tab "Params", sau đó nhập tên và giá trị cho mỗi tham số.
* Thêm Body (nếu cần):
  * Nếu yêu cầu API của bạn yêu cầu dữ liệu gửi đi (ví dụ như khi sử dụng phương thức POST), bạn cần thêm dữ liệu vào tab "Body".
  * Chọn loại dữ liệu (raw, form, json,...) và nhập dữ liệu tương ứng.

![image](https://github.com/anhhducnguyen/travelEasyy/assets/124127169/ff1a506d-57c3-48c8-888e-358488eaadc5)
# Bước 6: Gửi yêu cầu và xem kết quả
* Sau khi cấu hình yêu cầu, nhấn vào nút "Send" (Gửi) để gửi yêu cầu API đến máy chủ. Postman sẽ thực hiện yêu cầu và hiển thị kết quả phản hồi từ máy chủ trong cửa sổ dưới cùng.
* Kiểm tra kết quả phản hồi từ máy chủ được hiển thị trong cửa sổ Response của Postman.
* Nếu cần, có thể sử dụng các tính năng của Postman để debug và xem chi tiết hơn về các thông tin phản hồi như Headers, Status Code, Body,...

![image](https://github.com/anhhducnguyen/travelEasyy/assets/124127169/90fbbd68-248b-43d9-9bcc-2124ae1c512d)
