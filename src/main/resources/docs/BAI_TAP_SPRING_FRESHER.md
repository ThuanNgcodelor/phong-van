# BÀI TẬP ĐÁNH GIÁ SPRING BOOT - FRESHER

## Hướng dẫn chung
- Thời gian làm bài: 3-4 giờ
- Sử dụng Spring Boot 2.7+ hoặc 3.x
- Có thể sử dụng H2 Database hoặc MySQL
- Code phải chạy được và có thể test bằng Postman/cURL
- Mỗi bài có thang điểm riêng, tổng 100 điểm

---

## BÀI 1: QUẢN LÝ SINH VIÊN (20 điểm)

### Yêu cầu
Xây dựng REST API quản lý sinh viên với các chức năng:

1. **Entity Student** gồm các thuộc tính:
   - id (Long, auto increment)
   - fullName (String, required)
   - email (String, required, unique, format email hợp lệ)
   - phoneNumber (String, optional)
   - dateOfBirth (LocalDate, required, phải từ 18-30 tuổi)
   - gpa (Double, required, từ 0.0-4.0)

2. **Các API cần implement:**
   - `POST /api/students` - Tạo sinh viên mới
   - `GET /api/students` - Lấy danh sách tất cả sinh viên
   - `GET /api/students/{id}` - Lấy thông tin 1 sinh viên
   - `PUT /api/students/{id}` - Cập nhật thông tin sinh viên
   - `DELETE /api/students/{id}` - Xóa sinh viên

### Tiêu chí chấm điểm

| Tiêu chí | Điểm |
|----------|------|
| Entity được định nghĩa đúng với annotations (@Entity, @Id, etc.) | 3 |
| Repository kế thừa JpaRepository | 2 |
| Service layer có logic xử lý | 3 |
| Controller có đầy đủ 5 endpoints với annotations đúng | 5 |
| Validation đầu vào (email format, tuổi, GPA range) | 4 |
| Exception handling (ví dụ: student not found) | 3 |

---

## BÀI 2: XÁC THỰC VÀ PHÂN QUYỀN CƠ BẢN (25 điểm)

### Yêu cầu
Mở rộng bài 1 với chức năng đăng ký, đăng nhập và phân quyền:

1. **Entity User** gồm:
   - id (Long, auto increment)
   - username (String, required, unique)
   - password (String, required, mã hóa bằng BCrypt)
   - role (Enum: ADMIN, USER)

2. **Các API cần implement:**
   - `POST /api/auth/register` - Đăng ký tài khoản (mặc định role USER)
   - `POST /api/auth/login` - Đăng nhập (trả về JWT token hoặc session)
   - Bảo vệ API sinh viên:
     - USER: chỉ được xem (GET)
     - ADMIN: được full quyền (CRUD)

3. **Yêu cầu kỹ thuật:**
   - Sử dụng Spring Security
   - Mã hóa password
   - Có thể dùng JWT hoặc Session-based authentication

### Tiêu chí chấm điểm

| Tiêu chí | Điểm |
|----------|------|
| Entity User với password được mã hóa BCrypt | 4 |
| API register và login hoạt động đúng | 5 |
| Cấu hình Spring Security cơ bản | 5 |
| Phân quyền ADMIN/USER cho các endpoint | 6 |
| Xử lý lỗi (wrong credentials, duplicate username) | 3 |
| JWT implementation (nếu có) | 2 (bonus) |

---

## BÀI 3: QUAN HỆ VÀ PAGINATION (20 điểm)

### Yêu cầu
Mở rộng hệ thống với quan hệ giữa Student và Course:

1. **Entity Course:**
   - id (Long, auto increment)
   - courseName (String, required)
   - credits (Integer, required, từ 1-5)
   - instructor (String, required)

2. **Quan hệ:**
   - Một sinh viên có thể đăng ký nhiều khóa học (Many-to-Many)
   - Một khóa học có thể có nhiều sinh viên

3. **Các API cần implement:**
   - `POST /api/courses` - Tạo khóa học mới
   - `GET /api/courses` - Lấy danh sách khóa học (có pagination)
   - `POST /api/students/{studentId}/enroll/{courseId}` - Đăng ký khóa học
   - `GET /api/students/{studentId}/courses` - Xem khóa học của sinh viên
   - `GET /api/courses/{courseId}/students` - Xem sinh viên trong khóa học

4. **Pagination:**
   - API lấy danh sách sinh viên và khóa học phải hỗ trợ pagination
   - Parameters: `page`, `size`, `sortBy`

### Tiêu chí chấm điểm

| Tiêu chí | Điểm |
|----------|------|
| Entity Course được định nghĩa đúng | 3 |
| Quan hệ Many-to-Many được thiết lập đúng (@ManyToMany) | 5 |
| API đăng ký và xem khóa học hoạt động | 5 |
| Pagination được implement với Pageable | 5 |
| Xử lý trường hợp đăng ký trùng, course/student không tồn tại | 2 |

---

## BÀI 4: XÂY DỰNG TRANG LOGIN/REGISTER VỚI HTML + REST API (25 điểm)

### Yêu cầu
Xây dựng hệ thống đăng ký/đăng nhập hoàn chỉnh với giao diện HTML:

1. **Backend REST API:**
   - `POST /api/auth/register` - Đăng ký tài khoản
     - Input: username, password, email, fullName
     - Validation: email hợp lệ, password ít nhất 6 ký tự
     - Trả về: success message hoặc error
   
   - `POST /api/auth/login` - Đăng nhập
     - Input: username, password
     - Validation: kiểm tra username/password
     - Trả về: user info + token/session
   
   - `GET /api/auth/profile` - Lấy thông tin user đã login
     - Yêu cầu: phải đăng nhập mới truy cập được
     - Trả về: thông tin user hiện tại

2. **Frontend HTML/CSS/JavaScript:**
   - Tạo file `login.html` với form đăng nhập
   - Tạo file `register.html` với form đăng ký
   - Tạo file `profile.html` hiển thị thông tin sau khi đăng nhập
   - Sử dụng `fetch()` hoặc `XMLHttpRequest` để call API
   - Hiển thị thông báo lỗi/thành công (có thể dùng alert hoặc div)
   - CSS tự do, khuyến khích đẹp và responsive

3. **Yêu cầu kỹ thuật:**
   - Spring Security cấu hình CORS cho phép frontend gọi API
   - Session hoặc JWT để quản lý đăng nhập
   - Password được mã hóa BCrypt
   - Redirect tự động sau khi login thành công

### Tiêu chí chấm điểm

| Tiêu chí | Điểm |
|----------|------|
| Backend API register/login hoạt động đúng | 6 |
| Session/JWT authentication được implement | 4 |
| HTML form đăng ký/đăng nhập rõ ràng | 4 |
| JavaScript call API và xử lý response đúng | 5 |
| Hiển thị error/success message cho user | 3 |
| CSS trang trí đẹp, giao diện responsive | 2 |
| CORS được cấu hình đúng | 1 |

---

## BÀI 5: QUẢN LÝ SẢN PHẨM VỚI GIAO DIỆN HTML (20 điểm)

### Yêu cầu
Xây dựng trang quản lý sản phẩm đơn giản với frontend và backend:

1. **Entity Product:**
   - id (Long, auto increment)
   - productName (String, required)
   - price (Double, required, > 0)
   - quantity (Integer, required, >= 0)
   - category (String, required)
   - description (String, optional)

2. **Backend REST API:**
   - `GET /api/products` - Lấy danh sách sản phẩm (có thể search theo tên)
   - `GET /api/products/{id}` - Lấy chi tiết 1 sản phẩm
   - `POST /api/products` - Thêm sản phẩm mới (chỉ ADMIN)
   - `PUT /api/products/{id}` - Cập nhật sản phẩm (chỉ ADMIN)
   - `DELETE /api/products/{id}` - Xóa sản phẩm (chỉ ADMIN)

3. **Frontend HTML/CSS/JavaScript:**
   - Tạo file `products.html` hiển thị danh sách sản phẩm dạng bảng (table)
   - Có nút "Add Product" mở form thêm sản phẩm (có thể modal hoặc trang mới)
   - Mỗi sản phẩm có nút "Edit" và "Delete"
   - Search box để tìm kiếm sản phẩm theo tên
   - Call API bằng JavaScript fetch()
   - Cập nhật danh sách real-time sau khi thêm/sửa/xóa

4. **Yêu cầu bảo mật:**
   - Chỉ user đã login mới xem được danh sách
   - Chỉ ADMIN mới được thêm/sửa/xóa
   - USER thường chỉ được xem

### Tiêu chí chấm điểm

| Tiêu chí | Điểm |
|----------|------|
| Entity Product và Repository đúng | 3 |
| Backend API CRUD hoàn chỉnh | 5 |
| HTML hiển thị danh sách sản phẩm dạng table | 3 |
| Form thêm/sửa sản phẩm hoạt động | 4 |
| JavaScript call API và render data động | 3 |
| Phân quyền ADMIN/USER cho các thao tác | 2 |

---

## BONUS (Cộng thêm điểm nếu làm)

| Tính năng | Điểm cộng |
|-----------|-----------|
| Docker Compose để chạy ứng dụng | +5 |
| Logging với SLF4J/Logback có ý nghĩa | +3 |
| Caching với Spring Cache (@Cacheable) | +5 |
| Custom exception classes cho từng loại lỗi | +2 |
| README.md chi tiết hướng dẫn chạy project | +2 |
| Git commits có message rõ ràng | +3 |

---

## TỔNG KẾT ĐÁNH GIÁ

### Thang điểm tổng quát

- **90-100 điểm:** Xuất sắc - Hiểu rất tốt Spring Boot, code chất lượng cao
- **75-89 điểm:** Khá - Nắm vững kiến thức cơ bản, thiếu một số phần nâng cao
- **60-74 điểm:** Trung bình - Làm được các chức năng cơ bản, còn nhiều thiếu sót
- **< 60 điểm:** Yếu - Chưa đáp ứng yêu cầu fresher

### Các tiêu chí đánh giá bổ sung

- **Code structure:** Code có tổ chức tốt theo package (controller, service, repository, dto, entity)
- **Naming convention:** Tên biến, class, method có ý nghĩa và theo chuẩn Java
- **Exception handling:** Xử lý lỗi đầy đủ, message rõ ràng
- **Code reusability:** Tránh duplicate code, có base classes/utilities khi cần
- **Best practices:** Tuân thủ SOLID principles (ở mức cơ bản)

---

## GỢI Ý THỜI GIAN PHÂN BỔ

- Bài 1: 45 phút
- Bài 2: 60 phút
- Bài 3: 45 phút
- Bài 4: 45 phút
- Bài 5: 45 phút
- **Tổng:** 3.5 giờ (còn 30 phút để review và fix bugs)

---

## CÂU HỎI VẤN ĐÁP (Có thể hỏi thêm)

1. **Spring Boot khác gì Spring Framework?**
2. **Giải thích vòng đời của một Bean?**
3. **@Component, @Service, @Repository khác nhau thế nào?**
4. **Dependency Injection là gì? Constructor injection vs Field injection?**
5. **Transactional annotation hoạt động như thế nào?**
6. **N+1 query problem là gì? Cách giải quyết?**
7. **Sự khác biệt giữa PUT và PATCH?**
8. **HTTP status codes thông dụng (200, 201, 400, 401, 403, 404, 500)?**
