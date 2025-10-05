TÀI LIỆU ĐẶC TẢ CHỨC NĂNG (FSD)
HỆ THỐNG QUẢN LÝ THI CÔNG HỆ THỐNG ĐIỆN NHẸ (ELV Construction Management System)
1. Thông tin Chung
Mục	Chi tiết
Tên Dự án	Hệ thống Quản lý Thi công ELV (ELV CMS)
Mục tiêu	Tập trung hóa việc quản lý dự án, công việc, thiết bị (BOQ), mua hàng, và tự động hóa quy trình cho đội giám sát thi công hệ thống điện nhẹ siêu thị.
Phiên bản	2.0 (Bản cập nhật)
Ngày tạo	04/10/2025
Người tạo	Coding Partner
Công nghệ đề xuất	Backend: Strapi (Node.js/PostgreSQL) - Frontend: React.js (SPA)


2. Định nghĩa Người dùng và Phân quyền
Vai trò (Role)	Mô tả	Quyền hạn Chính (CRUD: Create, Read, Update, Delete)
Quản trị viên (Admin)	Quản lý hệ thống, cấu hình.	Toàn quyền (Full CRUD), Quản lý User/Role, Cấu hình Trạng thái Động (F-A1).
Giám sát (Supervisor)	Quản lý dự án tổng thể và giám sát đội thi công.	CRUD Dự án, Công việc, Vendor, Mua hàng. Xem Audit Log.
Kỹ sư (Engineer)	Trực tiếp thực hiện, cập nhật công việc/checklist tại công trường.	R/U (Read/Update) Công việc được giao, Cập nhật checklist, Cập nhật thông tin dẫn đến Gửi Email Tự động (F-P4).
Mua hàng (Purchaser)	Quản lý đơn mua hàng, vendor, và giấy tờ.	CRUD Vendor, Mua hàng, Giấy tờ. Nhận Email Thông báo (F-P4).


3. Đặc tả Chức năng theo Module
3.1. Module: Cấu hình Hệ thống & Audit Log (Admin & Configuration)
Đây là module Admin để cấu hình động quy trình nghiệp vụ và theo dõi lịch sử hệ thống.

ID	Tên chức năng	Mô tả chi tiết	Quyền truy cập
F-A1	Quản lý Cấu hình Trạng thái Dự án (Động)	Admin có thể Thêm, Sửa, Xóa các trạng thái cho Dự án (ví dụ: Design Review, Procurement, Site Mobilization).	Admin
F-A2	Thiết lập Checklist Tự động	Trong mỗi trạng thái (F-A1), Admin có thể cấu hình một Checklist các công việc cần hoàn thành. Khi dự án chuyển sang trạng thái này, các công việc này sẽ được tạo tự động và gán cho Engineer.	Admin
F-A3	Cấu hình Email Template & Người nhận	Admin có thể định nghĩa các Email Template (ví dụ: HTML/Markdown) và cấu hình địa chỉ người nhận (theo Vai trò: Supervisor, Purchaser, v.v.) khi: a) Trạng thái dự án thay đổi. b) Các trường quan trọng (Model, Số lượng, ETA) thay đổi.	Admin
F-A4	Audit Log (Nhật ký Kiểm tra)	Hệ thống ghi lại lịch sử thao tác của người dùng: Ai đã thực hiện hành động gì (CREATE/UPDATE/DELETE), trên mô hình nào, khi nào, và chi tiết thay đổi (trường dữ liệu cũ/mới).	Admin, Supervisor
F-A5	Tìm kiếm & Lọc Log	Cho phép tìm kiếm và lọc Audit Log theo User, Hành động, Mô hình, và Khoảng thời gian.	Admin, Supervisor


3.2. Module: Dashboard & Theo dõi Công việc
ID	Tên chức năng	Mô tả chi tiết	Quyền truy cập
F-D1	Dashboard Tổng quan	Hiển thị các chỉ số quan trọng (KPIs): Số lượng Dự án đang chạy, Tỷ lệ hoàn thành công việc theo tuần, Số công việc quá hạn.	Supervisor, Admin
F-D2	Theo dõi theo Giai đoạn/Trạng thái	Hiển thị danh sách/biểu đồ các Công việc được nhóm theo Trạng thái Dự án (F-A1) hiện tại.	Supervisor, Admin
F-D3	Hoàn thành Checklist Tự động	Engineer có thể check hoàn thành các mục trong Checklist được tạo tự động khi dự án chuyển trạng thái.	Engineer
F-D4	Hệ thống Nhắc việc	Gửi thông báo tự động (email hoặc trong ứng dụng) cho Engineer về các công việc/checklist: - Sắp đến hạn (ví dụ: trong 24 giờ tới). - Đã quá hạn.	Hệ thống


3.3. Module: Quản lý Thiết bị & BOQ
ID	Tên chức năng	Mô tả chi tiết	Quyền truy cập
F-B1	Quản lý Danh mục Thiết bị	Thêm, Sửa, Xóa các mục thiết bị cơ bản (Mã vật tư, Tên, Đơn vị tính, Đơn giá mặc định).	Supervisor, Admin
F-B2	Tạo BOQ theo Dự án	Tạo danh sách BOQ, bao gồm: Mã vật tư, Tên, Đơn vị tính, Số lượng cần, Đơn giá.	Supervisor, Admin
F-B3	Export Excel/CSV	Xuất BOQ của một Dự án ra tệp .xlsx hoặc .csv.	Supervisor, Admin, Purchaser
F-B4	Theo dõi Thay đổi Thiết bị (Triggers)	Khi Engineer hoặc Supervisor cập nhật các trường quan trọng của thiết bị trong BOQ (ví dụ: Model hoặc Số lượng), hệ thống sẽ kích hoạt Email Thông báo (F-P4).	Supervisor, Engineer, Admin


3.4. Module: Quản lý Vendor & Mua hàng
ID	Tên chức năng	Mô tả chi tiết	Quyền truy cập
F-P1	Quản lý Vendor	Thêm, Sửa, Xóa thông tin nhà cung cấp (Tên, Địa chỉ, Liên hệ, Mã số thuế).	Purchaser, Supervisor, Admin
F-P2	Quản lý Đơn mua hàng (PO)	Tạo đơn PO mới, liên kết các mục BOQ đã tạo vào PO, chỉ định Vendor.	Purchaser, Supervisor, Admin
F-P3	Cập nhật Thời gian Giao hàng (Triggers)	Cập nhật Thời gian Giao hàng Dự kiến (ETA) hoặc Thời gian Giao hàng Thực tế. Hành động này sẽ kích hoạt Email Thông báo (F-P4).	Purchaser, Supervisor
F-P4	Gửi Email Thông báo Thay đổi (Tự động)	Khi các thông tin quan trọng (ví dụ: Model, Số lượng, ETA) thay đổi, hệ thống sẽ tự động gửi email (theo cấu hình F-A3) đến các bên liên quan. Yêu cầu: Người dùng phải nhập Diễn giải/Ghi chú Thay đổi trước khi lưu để làm rõ nội dung email.	Hệ thống


4. Yêu cầu Phi chức năng
Mục	Chi tiết
Khả năng mở rộng	Hệ thống phải có khả năng xử lý ít nhất 50 người dùng đồng thời và 100+ dự án đang hoạt động.
Bảo mật	Áp dụng mã hóa mật khẩu, kiểm soát truy cập dựa trên vai trò (RBAC) nghiêm ngặt. Audit Log (F-A4) là bắt buộc.
Hiệu suất	Thời gian tải trang dưới 3 giây. Thời gian phản hồi API dưới 500ms.
Triển khai	Triển khai tách biệt Frontend (Static Hosting) và Backend (Cloud Server).


