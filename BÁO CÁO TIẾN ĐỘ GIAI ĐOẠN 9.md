BÁO CÁO TIẾN ĐỘ DỰ ÁN - GIAI ĐOẠN 9 (BUỔI 9)

1. Mục tiêu giai đoạn 9

Hoàn thiện phân hệ quản lý điểm chuyên sâu với các quy chế học vụ phức tạp (thi lại, học cải thiện, môn tiên quyết). Nâng cấp trải nghiệm người dùng (UX) cho giảng viên thông qua giao diện Thẻ (Card) động, tích hợp tính năng Nhập/Xuất bảng điểm Excel chuẩn form mẫu và tối ưu hóa hệ thống cơ sở dữ liệu bằng các cột tính toán tự động (Computed Columns).

2. Nội dung công việc đã hoàn thành

2.1. Xây dựng và tối ưu giao diện quản lý điểm

Đã triển khai thành công giao diện hiển thị cho tính năng quản lý điểm và chấm điểm, chú trọng vào trải nghiệm trực quan:

•	Giao diện Thẻ (Card) động cho Giảng viên: Lập trình tự động sinh các thẻ (GroupBox) hiển thị danh sách lớp học phần bao gồm tên môn, mã lớp, sĩ số, phòng học và nút thao tác "Nhập điểm" nổi bật.
•	Chuẩn hóa hiển thị lưới (DataGridView): Áp dụng chuẩn thiết kế chuyên nghiệp với Header xanh dương chữ trắng in đậm, dòng xen kẽ (zebra striping) màu xám nhạt, chiều cao dòng 40px và viền đơn mịn màng.
•	Phân quyền người dùng (RBAC): Lập trình tự động vô hiệu hóa các trường nhập điểm đối với tài khoản Sinh viên (RoleID = 1), đảm bảo chỉ Giảng viên và Admin mới có quyền thao tác thay đổi số liệu.

2.2. Triển khai quy chế học vụ và xử lý điểm

Dựa trên quy chế đào tạo, các chức năng xử lý điểm đã được số hóa hoàn toàn:

•	Quy chế môn tiên quyết: Tích hợp logic kiểm tra tự động khi thêm điểm thủ công hoặc nhập qua file Excel. Hệ thống sẽ cảnh báo, từ chối lưu hoặc bỏ qua dòng dữ liệu nếu sinh viên chưa có điểm tổng kết của môn tiên quyết tương ứng.
•	Quy chế thi lại/cải thiện: Xây dựng hàm TinhDiemTongKetCuoiCung() hỗ trợ tính điểm quá trình (40%) và cuối kỳ (60%). Đặc biệt xử lý logic thi lại (nếu rớt < 5.0, điểm tối đa chốt ở 6.0) và thi cải thiện (không giới hạn điểm), tự động lấy điểm lần thi mới nhất đè lên lần cũ.
•	Hiển thị quy đổi điểm: Xây dựng Model tự động chuyển đổi điểm hệ 10 sang điểm hệ 4 và điểm chữ (A, B, C, D, F) để hiển thị chi tiết cho sinh viên.

2.3. Quản lý luồng dữ liệu (Import/Export) và Tối ưu CSDL

•	Mô-đun Nhập/Xuất Excel:
o   Xuất file (Export): Tự động kết xuất bảng điểm .xlsx với định dạng chuyên nghiệp (Font bold, Background header), tự động đặt tên file theo cấu trúc Diem_[TênSV]_[HọcKỳ].xlsx.
o   Nhập file (Import): Thuật toán đọc file mẫu, kiểm tra môn tiên quyết, tự động cập nhật hoặc tạo mới kết quả học tập và thông báo chi tiết số lượng môn được cập nhật/bị bỏ qua.
•	Tối ưu Database (QLDSVDbContext): Bổ sung các cột lưu trữ DiemThiLan1 và DiemThiLan2. Đặc biệt, thiết lập DiemTongKet và DiemChu thành các Computed Column trong SQL Server để CSDL tự động tính toán (bằng Formula và lệnh IF-THEN-ELSE), giảm tải xử lý cho phía ứng dụng C#.

3. CHI TIẾT CÁC NÂNG CẤP CỦA GIAI ĐOẠN 9

3.1. Thuật toán Tính Điểm & Quy Chế Thi Lại

•	Công thức tính: Quá trình (40%) + Cuối kỳ (60%).
•	Lưu trữ rạch ròi điểm thi lần 1 (khi rớt) và điểm thi lần 2 (thi lại/cải thiện).
•	Xử lý giới hạn 6.0 điểm đối với trường hợp thi lại do điểm chính thức dưới 5.0.

3.2. Quản Lý Môn Tiên Quyết Toàn Diện

•	Truy vấn bảng DieuKienMonHoc trước mọi lệnh thêm/sửa điểm.
•	Chặn thao tác người dùng bằng MessageBox trên giao diện nhập liệu.
•	Bỏ qua tự động (Skip) các dòng không đủ điều kiện khi Import từ file Excel.

3.3. Giao Diện "Card" Lớp Học Phần Động (UC_GiangVien_ChamDiem)

•	Hàm TaoCardLopHocPhan() tự động "vẽ" các thẻ GroupBox kích thước 350×160px.
•	Khoảng cách giữa các thẻ được cố định ở mức 15px.
•	Nút "Nhập điểm" (Xanh lá) đính kèm thuộc tính Tag chứa Mã Lớp Học Phần để truyền dữ liệu và điều hướng sang màn hình chấm điểm chi tiết khi Click.

3.4. Hệ Thống Nhập/Xuất Bảng Điểm (UC_Diem)

•	Sử dụng thư viện ClosedXML để thao tác với file Excel.
•	File xuất ra được tô màu nền LightGray cho Header, in đậm chữ và tự động giãn độ rộng cột (AdjustToContents).
•	Thuật toán Import tự động dò tìm sinh viên, kiểm tra dữ liệu điểm hợp lệ (bằng decimal.TryParse) và thực thi Update/Add an toàn.

3.5. Computed Column trong Entity Framework

•	Cột DiemTongKet: Sử dụng Formula (DiemCC*0.1 + DiemGK*0.3 + DiemCK*0.6) ngay tại tầng Database.
•	Cột Điểm chữ: Tính bằng lệnh IF-THEN-ELSE nội tại SQL (A ≥ 8.5, B ≥ 7.0, C ≥ 5.5, D ≥ 4.0, F < 4.0).

4. Định hướng công việc tiếp theo

•	Tăng cường bảo mật cho quy trình lưu điểm của Giảng viên bằng hệ thống xác thực lại mật khẩu (Mã hóa BCrypt) khi thao tác lưu dữ liệu.
•	Triển khai tính năng Audit Trail (Nhật ký hoạt động hệ thống) để lưu vết lịch sử chi tiết mọi thay đổi dữ liệu nhạy cảm (Điểm số, Thông tin cá nhân).
•	Tiến hành rà soát lỗi tổng thể, kiểm thử hệ thống (Testing) và đóng gói phần mềm để chuẩn bị nghiệm thu.