## User Story 10: Authentication

Mô tả:
Authentication (Xác thực) trong Laravel là quá trình xác minh danh tính của người dùng, thường thông qua việc kiểm tra tên người dùng/email và mật khẩu.

Laravel cung cấp nhiều công cụ mạnh mẽ và dễ sử dụng để xây dựng hệ thống xác thực, bao gồm:

Các gói xác thực tự động như Laravel Breeze, Jetstream, Fortify hoặc Sanctum.

Các lớp bảo mật tùy chỉnh giúp lập trình viên linh hoạt trong việc kiểm soát quá trình đăng nhập, đăng xuất và phân quyền người dùng.

Lợi ích:

Đảm bảo an toàn cho hệ thống và người dùng.

Giảm thiểu rủi ro truy cập trái phép.

Dễ dàng mở rộng tích hợp với API hoặc OAuth (Google, Facebook, GitHub, ...).


## User Story 11: CRUD Operations

Mô tả:
CRUD là viết tắt của Create, Read, Update, Delete — bốn chức năng cơ bản và thiết yếu trong mọi ứng dụng có tương tác với cơ sở dữ liệu.

Trong Laravel, các thao tác CRUD được thực hiện nhanh chóng và hiệu quả thông qua Eloquent ORM (Object-Relational Mapping), cho phép:

Create: Thêm dữ liệu mới vào bảng.

Read: Truy vấn và hiển thị dữ liệu.

Update: Cập nhật thông tin hiện có.

Delete: Xóa bản ghi không còn cần thiết.

Ưu điểm:

Cú pháp ngắn gọn, thân thiện với lập trình viên.

Dễ dàng bảo trì và mở rộng.

Tích hợp chặt chẽ với các lớp Controller và Model trong kiến trúc MVC của Laravel.