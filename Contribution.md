format this into markdown
👥 Contribution
Trang này ghi nhận mọi đóng góp cho dự án và hướng dẫn cách thức để các thành viên mới có thể tham gia phát triển.

🤝 Hướng Dẫn Đóng Góp
Chúng tôi hoan nghênh mọi đóng góp từ cộng đồng! Dưới đây là quy trình để bạn có thể đóng góp cho dự án.

📋 Quy Trình Đóng Góp
Fork Repository

Fork dự án về tài khoản GitHub của bạn.

Clone phiên bản đã fork về máy tính cá nhân.

bash
git clone https://github.com/<username-của-bạn>/<tên-repository>.git
Tạo Nhánh Tính Năng (Feature Branch)

Tạo một nhánh mới cho tính năng hoặc sửa lỗi mà bạn muốn đóng góp.

bash
git checkout -b feature/tên-tính-năng-mới
# hoặc
git checkout -b fix/sửa-lỗi-cụ-thể
Thực Hiện Thay Đổi

Phát triển tính năng hoặc sửa lỗi trên nhánh mới này.

Tuân thủ Quy tắc Code của dự án (nếu có).

Commit những thay đổi với message rõ ràng, dễ hiểu.

bash
git add .
git commit -m "feat: thêm tính năng tìm kiếm nâng cao"
# hoặc
git commit -m "fix: sửa lỗi crash khi tải ảnh"
Đồng Bộ Với Repository Gốc (Upstream)

Đảm bảo nhánh của bạn được cập nhật với nhánh chính từ repository gốc.

bash
git fetch upstream
git merge upstream/main
Push Lên Repository Của Bạn

Đẩy nhánh tính năng của bạn lên repository đã fork.

bash
git push origin feature/tên-tính-năng-mới
Tạo Pull Request (PR)

Truy cập repository gốc trên GitHub và tạo một Pull Request mới.

Trong PR, hãy mô tả chi tiết:

Tính năng/sửa lỗi bạn đã thực hiện.

Cách kiểm tra thay đổi.

Mọi thay đổi đáng chú ý khác.

⚠️ Quy Tắc Báo Cáo Lỗi (Bug Report)
Khi phát hiện lỗi, vui lòng tạo một Issue mới và cung cấp đầy đủ thông tin sau:

Tiêu đề: Mô tả ngắn gọn sự cố.

Môi trường: Hệ điều hành, phiên bản trình duyệt/thiết bị, v.v.

Bước tái hiện lỗi: Các bước cụ thể để tái hiện sự cố.

Hành vi mong đợi: Bạn mong đợi điều gì sẽ xảy ra.

Hành vi thực tế: Điều gì thực sự xảy ra.

Ảnh chụp màn hình/Ghi log (nếu có).

💡 Đề Xuất Tính Năng Mới
Chúng tôi luôn mong muốn lắng nghe ý tưởng từ cộng đồng! Để đề xuất tính năng mới:

Tạo một Issue mới.

Gắn nhãn enhancement hoặc feature-request.

Mô tả chi tiết tính năng, lý do tại sao nó hữu ích và cách triển khai mong muốn (nếu có).

🏆 Thành Viên Dự Án
Dự án được phát triển và duy trì bởi các thành viên sau:

👨‍💻 Nhóm Phát Triển Chính (L02 - 251)
STT	Họ và Tên	Vai Trò	Công Việc Chính
1	Nguyễn Văn A (Nhóm Trưởng)	Backend Developer	- Thiết kế kiến trúc hệ thống
- Phát triển API core
- Quản lý cơ sở dữ liệu
2	Trần Thị B	Frontend Developer	- Phát triển giao diện người dùng (React/Flutter)
- Tối ưu trải nghiệm người dùng (UX/UI)
3	Lê Văn C	Full-stack Developer	- Hỗ trợ cả Frontend và Backend
- Tích hợp hệ thống
- Kiểm thử (Testing)
4	Phạm Thị D	UI/UX Designer & BA	- Thiết kế giao diện và trải nghiệm người dùng
- Phân tích nghiệp vụ
- Viết tài liệu yêu cầu
🤝 Cộng Tác Viên (Contributors)
Chúng tôi trân trọng cảm ơn những đóng góp quý báu từ các cộng tác viên:

Tên Người Đóng Góp	Đóng Góp Chính	Link PR/Issue
Đỗ Văn E	Sửa lỗi hiển thị trên mobile	#25
Hoàng Thị F	Dịch tài liệu sang tiếng Anh	#42
Cộng Tác Viên Ẩn Danh	Đề xuất tính năng gợi ý tài liệu	#18
Danh sách này sẽ tiếp tục được cập nhật.

📜 Giấy Phép (License)
Dự án này được phân phối dưới giấy phép MIT License. Bạn có thể tự do sử dụng, sửa đổi và phân phối mã nguồn.

❓ Hỗ Trợ & Liên Hệ
Nếu bạn có bất kỳ câu hỏi nào, đừng ngần ngại:

Tạo một Issue trên repository.

Liên hệ trực tiếp với nhóm phát triển qua email: l02-tuca@example.com