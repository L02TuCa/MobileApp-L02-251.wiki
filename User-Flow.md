# 📂 **User flow**

## 📂 **User flow cho chức năng tìm kiếm tài liệu**
![Search Document](https://github.com/L02TuCa/MobileApp-L02-251/blob/main/user%20flow/Search_documents.jpg)

### 🚀 Bước 1: Open Document Library App

- Người dùng mở ứng dụng quản lý/thư viện tài liệu.

### 🖥️ Bước 2: View Library Dashboard

- Hệ thống hiển thị màn hình chính (dashboard) của thư viện.

### ❓ Bước 3: Decision: Create new document?

- Người dùng quyết định có muốn tạo tài liệu mới hay không.

- Nếu Yes → sang bước 4.

- Nếu No → sang bước 5 (duyệt tài liệu có sẵn).

### ✏️ Bước 4: Create document

- Hệ thống mở trình tạo và người dùng soạn tài liệu mới.

- Sau khi tạo xong, quay lại dashboard.

### 📑 Bước 5: Select document template

- Người dùng chọn một mẫu tài liệu (template) phù hợp.

### 📚 Bước 6: Browse existing documents

- Người dùng chọn duyệt tài liệu đã có sẵn trong thư viện.

### ❓ Bước 7: Decision: Search for document?

- Người dùng chọn cách tìm tài liệu: sắp xếp theo từ khóa?

- Nếu Yes → sang bước 8.

- Nếu No → sang bước 10.

### 🔍 Bước 8: Enter search keywords

- Người dùng nhập từ khóa tìm kiếm.

### 📄 Bước 9: View search results

- Hệ thống hiển thị danh sách tài liệu khớp với từ khóa.

### 🗂️ Bước 10: Select document category

- Người dùng chọn danh mục/môn học.

### 👁️ Bước 11: View documents in category

- Hệ thống hiển thị danh sách tài liệu trong danh mục đó.

### 🗂️ Bước 12: Select document

- Người dùng chọn một tài liệu cụ thể từ kết quả tìm kiếm hoặc danh mục.

### 👁️ Bước 13: View document

- Người dùng mở và đọc tài liệu.

- \[Optional\] Save to storage

- Người dùng có thể lưu tài liệu vào thư viện cá nhân (tùy chọn).

- Hành động này được biểu thị bằng đường nét đứt trong sơ đồ.

### 🔙 Bước 14: Return to library

- Người dùng quay lại dashboard để tiếp tục thao tác khác hoặc thoát app.

## 🧩 **User flow cho chức năng quản lý tài liệu người dùng (User storage)**

![User_storage](https://github.com/L02TuCa/MobileApp-L02-251/blob/main/user%20flow/User_storage.jpg)


### 🚀 Bước 1: Open App

- Người dùng mở ứng dụng.

### 🧭 Bước 2: Navigate to Student Documents

- Người dùng đi đến phần "Student Documents" trong ứng dụng.

### 📁 Bước 3: View Documents

- Hệ thống hiển thị danh sách tài liệu hiện có.

### ⚙️ Bước 4: Choose Action (Người dùng chọn hành động)

Người dùng có 3 lựa chọn chính:

- ➕ **Add (Thêm tài liệu)**

- ✏️ **Edit (Chỉnh sửa tài liệu)**

- 🗑️ **Delete (Xóa tài liệu)**

### ➕ Trường hợp 1: ➕ Add Document

### ➕ Bước 5a: Add Document

- Người dùng tải lên hoặc nhập nội dung của tài liệu mới.

### ✅ Bước 5b: Confirm Addition

- Người dùng xác nhận có muốn thêm tài liệu này hay không.

- Nếu Yes → sang bước 7a.

- Nếu No → quay lại 🔙 Return to Document List.

### 📄 Bước 5c: Document Added

- Tài liệu được thêm vào thư viện.

- Hệ thống quay về 🔙 Return to Document List.

### ✏️Trường hợp 2: ✏️ Edit Document

### ✏️ Bước 6a: Edit Document

- Người dùng chọn một tài liệu và chỉnh sửa nội dung.

### ✅ Bước 6b: Confirm Edit

- Người dùng xác nhận có muốn lưu thay đổi hay không.

- Nếu Yes → sang bước 7b.

- Nếu No → quay lại 🔙 Return to Document List.

### 📄 Bước 6c: Document Edited

- Thay đổi được lưu lại.

- Quay về 🔙 Return to Document List.

### 🗑️ Trường hợp 3: 🗑️ Delete Document

### 🗑️ Bước 7a: Delete Document

- Người dùng chọn một tài liệu để xóa.

### ⚠️ Bước 7b: Confirm Deletion

- Người dùng xác nhận có muốn xóa tài liệu hay không.

- Nếu Yes → sang bước 7c.

- Nếu No → quay lại 🔙 Return to Document List.

### ❌ Bước 7c: Document Deleted

- Tài liệu bị xóa khỏi hệ thống.

- Quay về 🔙 Return to Document List.

### 🔙 Bước 8: Return to Document List

- Sau khi hoàn thành hoặc hủy thao tác (thêm, sửa, xóa), người dùng quay
về danh sách tài liệu.

### 🚪 Bước 9: Close App

- Người dùng có thể thoát ứng dụng bất cứ lúc nào.

