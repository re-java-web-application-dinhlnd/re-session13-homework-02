# Báo Cáo Bài Tập 2: Ánh xạ thực thể Thuốc (Medicine Entity)

## Phần 1: Phân tích

**1. Tại sao Hibernate bắt buộc phải có `@Id`?**
- Hibernate cần `@Id` để xác định **khóa chính** của thực thể. Khóa chính giúp Hibernate có thể định danh duy nhất mỗi đối tượng, từ đó thực hiện chính xác các thao tác quản lý vòng đời thực thể và tương tác với cơ sở dữ liệu như tìm kiếm, cập nhật (Update) và xóa (Delete).

**2. Cách cấu hình để tên bảng trong DB khác với tên Class trong Java?**
- Mặc định Hibernate lấy tên Class làm tên bảng. Để cấu hình tên bảng khác đi, ta sử dụng Annotation `@Table(name = "tên_bảng_muốn_đặt")` ở mức class, đặt ngay dưới `@Entity`. Ở bài này, ta sử dụng `@Table(name = "medicines")`.
