## Mục lục

- [1. Giới thiệu](#1-giới-thiệu)
  - [1.1. Mục đích](#11-mục-đích)
  - [1.2. Phạm vi](#12-phạm-vi)
  - [1.3. Mục tiêu kiểm thử](#13-mục-tiêu-kiểm-thử)
  - [1.4. Các thành phần sẽ kiểm thử](#14-các-thành-phần-sẽ-kiểm-thử)
- [2. Chiến lược kiểm thử](#2-chiến-lược-kiểm-thử)
  - [2.1. Kiểm thử chức năng](#21-kiểm-thử-chức-năng)
  - [2.2. Kiểm thử phi chức năng](#22-kiểm-thử-phi-chức-năng)
- [3. Công cụ kiểm thử](#3-công-cụ-kiểm-thử)
- [4. Lịch trình kiểm thử](#4-lịch-trình-kiểm-thử)
- [5. Vai trò và trách nhiệm](#5-vai-trò-và-trách-nhiệm)
- [6. Tiêu chí chấp nhận](#6-tiêu-chí-chấp-nhận)
- [7. Rủi ro và phương án giải quyết](#7-rủi-ro-và-phương-án-giải-quyết)
- [8. Tài liệu tham khảo](#8-tài-liệu-tham-khảo)

---

## 1. Giới thiệu

### 1.1. Mục đích
Tài liệu này cung cấp kế hoạch kiểm thử chi tiết cho dự án **Messenger-Clone**. Nó nhằm đảm bảo rằng tất cả các chức năng của hệ thống hoạt động đúng như mong đợi, đồng thời đáp ứng các yêu cầu về hiệu suất và bảo mật.

### 1.2. Phạm vi
Phạm vi kiểm thử bao gồm cả kiểm thử chức năng và kiểm thử phi chức năng của ứng dụng Messenger-Clone trên cả môi trường web và di động.

### 1.3. Mục tiêu kiểm thử
- Xác minh rằng tất cả các chức năng chính (đăng nhập, nhắn tin, quản lý nhóm) hoạt động chính xác.
- Đảm bảo rằng ứng dụng đáp ứng yêu cầu về hiệu suất, bảo mật và tính ổn định.
- Phát hiện và khắc phục lỗi trước khi phát hành sản phẩm.

### 1.4. Các thành phần sẽ kiểm thử
- **Đăng ký/Đăng nhập**: Kiểm thử luồng đăng ký và đăng nhập của người dùng.
- **Nhắn tin tức thì**: Kiểm thử chức năng gửi và nhận tin nhắn giữa người dùng.
- **Quản lý nhóm chat**: Kiểm thử việc tạo nhóm, mời thành viên và nhắn tin trong nhóm.
- **Thông báo đẩy**: Kiểm thử tính năng thông báo đẩy khi có tin nhắn mới.
- **Trạng thái người dùng**: Kiểm thử việc hiển thị trạng thái trực tuyến/ngoại tuyến của người dùng.

---

## 2. Chiến lược kiểm thử

### 2.1. Kiểm thử chức năng
Các trường hợp kiểm thử chức năng sẽ tập trung vào các chức năng cốt lõi của ứng dụng:
- **Đăng ký/Đăng nhập**:
  - Đăng ký tài khoản với thông tin hợp lệ và không hợp lệ.
  - Đăng nhập với thông tin chính xác và sai mật khẩu.
- **Nhắn tin**:
  - Gửi tin nhắn văn bản và hình ảnh.
  - Xác minh rằng tin nhắn được gửi và nhận đúng cách.
- **Nhóm chat**:
  - Tạo nhóm, mời thành viên và gửi tin nhắn trong nhóm.
  - Xóa thành viên và xóa nhóm.

### 2.2. Kiểm thử phi chức năng
- **Hiệu năng**: Kiểm tra hiệu suất khi có 1000 người dùng đồng thời.
- **Bảo mật**: Đảm bảo tất cả thông tin người dùng và tin nhắn được mã hóa.
- **Khả năng mở rộng**: Đánh giá khả năng ứng dụng xử lý được khối lượng dữ liệu tăng cao.

---

## 3. Công cụ kiểm thử

- **Cypress**: Kiểm thử giao diện người dùng.
- **Postman**: Kiểm thử API và chức năng backend.
- **JMeter**: Kiểm thử hiệu năng và tải.
- **Jira**: Quản lý các trường hợp kiểm thử và theo dõi lỗi.

---

## 4. Lịch trình kiểm thử

| Giai đoạn                 | Thời gian dự kiến     | Hoạt động                                                   |
|---------------------------|-----------------------|--------------------------------------------------------------|
| Thiết lập môi trường kiểm thử  | Tuần 1                | Cài đặt và thiết lập môi trường kiểm thử.                     |
| Kiểm thử chức năng         | Tuần 2 - Tuần 3       | Thực hiện các trường hợp kiểm thử chức năng chính.            |
| Kiểm thử phi chức năng     | Tuần 4                | Thực hiện kiểm thử hiệu năng và bảo mật.                      |
| Kiểm thử tích hợp          | Tuần 5                | Kiểm thử tích hợp các thành phần backend và frontend.         |
| Kiểm thử hệ thống          | Tuần 6                | Kiểm thử toàn bộ hệ thống và hoàn thành báo cáo kiểm thử.     |

---

## 5. Vai trò và trách nhiệm

| Thành viên                  | Vai trò                | Trách nhiệm                                                   |
|-----------------------------|------------------------|---------------------------------------------------------------|
| Nguyễn Văn A                 | Quản lý kiểm thử       | Quản lý quá trình kiểm thử và xác nhận kết quả kiểm thử.       |
| Trần Thị B                   | Kỹ sư kiểm thử phần mềm | Thực hiện kiểm thử chức năng và phi chức năng.                 |
| Lê Văn C                     | Kỹ sư kiểm thử hiệu năng| Thực hiện kiểm thử hiệu năng, tải và bảo mật.                  |

---

## 6. Tiêu chí chấp nhận

- Tất cả các trường hợp kiểm thử chức năng phải thành công 100%.
- Ứng dụng phải đáp ứng các yêu cầu về hiệu suất, bảo mật và khả năng mở rộng.
- Không được có lỗi nghiêm trọng hoặc lỗi bảo mật trong hệ thống trước khi phát hành.

---

## 7. Rủi ro và phương án giải quyết

| Rủi ro                                           | Phương án giải quyết                                         |
|--------------------------------------------------|-------------------------------------------------------------|
| Không đủ thời gian để thực hiện kiểm thử toàn diện| Ưu tiên kiểm thử các chức năng cốt lõi, phân bổ lại tài nguyên.|
| Hệ thống không đáp ứng yêu cầu hiệu năng         | Tối ưu hóa code backend và cơ sở dữ liệu.                    |
| Lỗi bảo mật phát hiện quá muộn                   | Triển khai kiểm thử bảo mật sớm trong quá trình phát triển.  |

---

## 8. Tài liệu tham khảo

- [Cypress Documentation](https://www.cypress.io)
- [Postman Documentation](https://www.postman.com)
- [JMeter Documentation](https://jmeter.apache.org)
- [Jira Documentation](https://www.atlassian.com/software/jira)
