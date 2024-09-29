# Tài liệu yêu cầu phần mềm (SRS) - Messenger-Clone

## Mục lục

- [1. Giới thiệu](#1-giới-thiệu)
  - [1.1. Mục đích](#11-mục-đích)
  - [1.2. Phạm vi](#12-phạm-vi)
  - [1.3. Định nghĩa và từ viết tắt](#13-định-nghĩa-và-từ-viết-tắt)
  - [1.4. Tổng quan tài liệu](#14-tổng-quan-tài-liệu)
- [2. Mô tả tổng quát](#2-mô-tả-tổng-quát)
  - [2.1. Môi trường hoạt động](#21-môi-trường-hoạt-động)
  - [2.2. Giả định và ràng buộc](#22-giả-định-và-ràng-buộc)
- [3. Yêu cầu chức năng](#3-yêu-cầu-chức-năng)
  - [3.1. Đăng ký/Đăng nhập](#31-đăng-kýđăng-nhập)
  - [3.2. Nhắn tin tức thì](#32-nhắn-tin-tức-thì)
  - [3.3. Quản lý nhóm chat](#33-quản-lý-nhóm-chat)
  - [3.4. Thông báo đẩy](#34-thông-báo-đẩy)
  - [3.5. Trạng thái người dùng](#35-trạng-thái-người-dùng)
- [4. Yêu cầu phi chức năng](#4-yêu-cầu-phi-chức-năng)
  - [4.1. Hiệu năng](#41-hiệu-năng)
  - [4.2. Bảo mật](#42-bảo-mật)
  - [4.3. Tính dễ sử dụng](#43-tính-dễ-sử-dụng)
- [5. Các yêu cầu khác](#5-các-yêu-cầu-khác)

---

## 1. Giới thiệu

### 1.1. Mục đích
Tài liệu này cung cấp các yêu cầu chi tiết cho dự án **Messenger-Clone**. Nó mô tả chức năng, các yêu cầu phi chức năng và các ràng buộc của hệ thống.

### 1.2. Phạm vi
Messenger-Clone là ứng dụng chat cho phép người dùng đăng ký tài khoản, gửi tin nhắn, chia sẻ hình ảnh và tạo các nhóm chat. Mục tiêu là cung cấp một nền tảng chat tức thì tương tự như Messenger.

### 1.3. Định nghĩa và từ viết tắt
- **UI**: User Interface (Giao diện người dùng).
- **API**: Application Programming Interface (Giao diện lập trình ứng dụng).
- **SRS**: Software Requirements Specification (Tài liệu yêu cầu phần mềm).

### 1.4. Tổng quan tài liệu
Tài liệu này gồm các yêu cầu chức năng, phi chức năng và các ràng buộc, cung cấp nền tảng cho việc thiết kế và phát triển dự án.

---

## 2. Mô tả tổng quát

### 2.1. Môi trường hoạt động
Messenger-Clone sẽ hoạt động trên các trình duyệt hiện đại và thiết bị di động có kết nối internet. Backend sẽ sử dụng Node.js và MongoDB để lưu trữ dữ liệu.

### 2.2. Giả định và ràng buộc
- Người dùng cần có kết nối internet để sử dụng dịch vụ.
- Ứng dụng cần hỗ trợ đa ngôn ngữ và có thể mở rộng trong tương lai.

---

## 3. Yêu cầu chức năng

### 3.1. Đăng ký/Đăng nhập
- Người dùng có thể đăng ký tài khoản bằng email.
- Người dùng có thể đăng nhập bằng email và mật khẩu đã đăng ký.

### 3.2. Nhắn tin tức thì
- Người dùng có thể gửi và nhận tin nhắn văn bản trong thời gian thực.
- Người dùng có thể gửi hình ảnh qua tin nhắn.

### 3.3. Quản lý nhóm chat
- Người dùng có thể tạo nhóm chat và mời bạn bè tham gia.
- Người dùng có thể đặt tên và chỉnh sửa thông tin nhóm.

### 3.4. Thông báo đẩy
- Người dùng sẽ nhận thông báo đẩy khi có tin nhắn mới hoặc thông báo hệ thống.

### 3.5. Trạng thái người dùng
- Người dùng có thể xem trạng thái trực tuyến của bạn bè.
- Hệ thống sẽ cập nhật trạng thái trực tuyến của người dùng theo thời gian thực.

---

## 4. Yêu cầu phi chức năng

### 4.1. Hiệu năng
- Hệ thống phải đảm bảo xử lý tối đa 1000 người dùng đồng thời mà không ảnh hưởng đến tốc độ xử lý.

### 4.2. Bảo mật
- Tất cả dữ liệu truyền tải giữa client và server phải được mã hóa.
- Người dùng phải thay đổi mật khẩu tối thiểu mỗi 6 tháng.

### 4.3
- Giao diện người dùng phải thân thiện, dễ hiểu và dễ sử dụng, với các hướng dẫn rõ ràng cho các chức năng chính.
- Ứng dụng phải hỗ trợ đa ngôn ngữ và có khả năng tương thích trên cả thiết bị di động và máy tính để bàn.

---

## 5. Các yêu cầu khác

### 5.1. Khả năng mở rộng
- Hệ thống phải được thiết kế để dễ dàng mở rộng để hỗ trợ thêm tính năng mới trong tương lai mà không ảnh hưởng đến hiệu suất tổng thể.

### 5.2. Khả năng bảo trì
- Mã nguồn của hệ thống phải được viết theo tiêu chuẩn và dễ dàng bảo trì.
- Hệ thống phải có khả năng giám sát và log các hoạt động chính để phục vụ cho việc bảo trì.

### 5.3. Khả năng tương thích
- Hệ thống phải hoạt động tốt trên tất cả các trình duyệt hiện đại (Chrome, Firefox, Safari).
- Ứng dụng di động phải tương thích với cả hệ điều hành iOS và Android.

---

## 6. Ràng buộc và giả định

### 6.1. Ràng buộc
- Hệ thống phải tuân thủ các tiêu chuẩn bảo mật dữ liệu và bảo vệ quyền riêng tư của người dùng theo các quy định hiện hành.
- Thời gian phát triển phần mềm là 6 tháng, với đội ngũ gồm 4 lập trình viên.

### 6.2. Giả định
- Người dùng có kiến thức cơ bản về việc sử dụng các ứng dụng chat.
- Dữ liệu lưu trữ và sao lưu sẽ được đảm bảo bởi một dịch vụ lưu trữ đám mây bên thứ ba.

---

## 7. Đánh giá và xác nhận

- Các yêu cầu chức năng và phi chức năng trong tài liệu này sẽ được xem xét lại và xác nhận bởi các bên liên quan trước khi bắt đầu quá trình phát triển.
- Yêu cầu có thể được điều chỉnh dựa trên phản hồi từ người dùng trong các giai đoạn phát triển tiếp theo.

---

## 8. Theo dõi và quản lý yêu cầu

- Mọi thay đổi yêu cầu sẽ được ghi lại và quản lý bằng hệ thống quản lý yêu cầu, có sự phê duyệt của quản lý dự án.
- Các yêu cầu mới sẽ được đánh giá về tác động đối với thời gian phát triển và chi phí dự án trước khi được thêm vào phạm vi dự án.

---

## 9. Tài liệu tham khảo

- [Node.js Documentation](https://nodejs.org)
- [MongoDB Documentation](https://www.mongodb.com)
- [React Documentation](https://reactjs.org)
