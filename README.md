# Phần mềm Quản lý Kho Điện Máy (KHODIENMAY)

Đây là một ứng dụng Desktop được phát triển bằng **C# Windows Forms** (.NET Framework 4.7.2) giúp số hóa và tối ưu hóa quy trình quản lý kho hàng hóa, vật tư cho các cửa hàng, doanh nghiệp điện máy.

## 🚀 Các tính năng chính

- **Quản lý danh mục mặt hàng:** 
  - Thêm, sửa, xóa, và tra cứu thông tin chi tiết các mặt hàng nhanh chóng.
- **Quản lý nhập kho:** 
  - Lập phiếu nhập kho từ nhà cung cấp.
  - Theo dõi lịch sử và chi tiết các lần nhập hàng.
- **Quản lý xuất kho:** 
  - Lập phiếu xuất kho cho khách hàng.
  - Quản lý số lượng hàng hóa xuất ra theo từng đợt.
- **Kiểm kê hàng hóa:** 
  - Lập phiếu kiểm kê định kỳ để đối chiếu số lượng thực tế với hệ thống.
- **Tra cứu và Tìm kiếm:** 
  - Công cụ tìm kiếm linh hoạt theo mã, tên hàng hóa hoặc mã chứng từ.
- **Báo cáo & Thống kê:** 
  - Xem và in các báo cáo xuất-nhập-tồn trực quan.

## 🛠 Công nghệ sử dụng

- **Ngôn ngữ lập trình:** C#
- **Nền tảng:** .NET Framework 4.7.2
- **Giao diện:** Windows Forms (WinForms)
- **Cơ sở dữ liệu:** SQL Server (sử dụng ADO.NET)

## ⚙️ Hướng dẫn cài đặt và sử dụng

1. **Clone repository về máy:**
2. **Thiết lập Cơ sở dữ liệu:**
- Mở SQL Server Management Studio (SSMS).
- Chạy script SQL trong file `Database.sql` (nằm trong thư mục `quản lý kho`) để tạo cơ sở dữ liệu `QuanLyKho` và các bảng dữ liệu mẫu.
3. **Cấu hình chuỗi kết nối (Connection String):**
- Mở project bằng Visual Studio.
   - Kiểm tra file `App.config` và đảm bảo chuỗi kết nối `DefaultConnection` trỏ đúng vào server SQL của bạn.
4. **Build và Chạy ứng dụng:**
- Nhấn `F5` hoặc nút `Start` trong Visual Studio để biên dịch và chạy phần mềm.

## 📸 Hình ảnh demo
<img width="941" height="673" alt="image" src="https://github.com/user-attachments/assets/e64f6c5d-c22a-4af5-826e-8ab8f5c9969d" />
<img width="939" height="674" alt="image" src="https://github.com/user-attachments/assets/fe8dfeb4-d018-41a2-9ae1-9a9e15036453" />
<img width="936" height="682" alt="image" src="https://github.com/user-attachments/assets/c7410f04-f8a6-485c-9832-fbcaeede4cff" />
<img width="939" height="677" alt="image" src="https://github.com/user-attachments/assets/7e4837c0-5866-43a1-8a8b-896d3eafe398" />
<img width="934" height="678" alt="image" src="https://github.com/user-attachments/assets/2e9edf1e-1798-48bd-b71e-430d7dd8c5c8" />
<img width="940" height="676" alt="image" src="https://github.com/user-attachments/assets/5a9dc930-b2c9-4df2-8a2b-3df4b218c1a3" />
<img width="1234" height="920" alt="image" src="https://github.com/user-attachments/assets/e151b892-cd5b-4e9e-a966-1ea8e9dabd7e" />


---
**Tác giả:** [mai93379-beep](https://github.com/mai93379-beep)
