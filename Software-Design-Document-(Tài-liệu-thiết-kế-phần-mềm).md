# Tài liệu thiết kế phần mềm (SDD) - Messenger-Clone

## Mục lục

- [1. Giới thiệu](#1-giới-thiệu)
  - [1.1. Mục đích](#11-mục-đích)
  - [1.2. Phạm vi](#12-phạm-vi)
  - [1.3. Định nghĩa và từ viết tắt](#13-định-nghĩa-và-từ-viết-tắt)
  - [1.4.
- [2. Kiến trúc tổng thể](#2-kiến-trúc-tổng-thể)
  - [2.1. Tổng quan kiến trúc](#21-tổng-quan-kiến-trúc)
  - [2.2. Các thành phần chính](#22-các-thành-phần-chính)
- [3. Thiết kế hệ thống](#3-thiết-kế-hệ-thống)
  - [3.1. Thiết kế Backend](#31-thiết-kế-backend)
    - [3.1.1. API Gateway](#311-api-gateway)
    - [3.1.2. Xử lý yêu cầu người dùng](#312-xử-lý-yêu-cầu-người-dùng)
    - [3.1.3. Cơ sở dữ liệu](#313-cơ-sở-dữ-liệu)
  - [3.2. Thiết kế Frontend](#32-thiết-kế-frontend)
    - [3.2.1. Giao diện người dùng (UI)](#321-giao-diện-người-dùng-ui)
    - [3.2.2. Quản lý trạng thái](#322-quản-lý-trạng-thái)
- [4. Thiết kế chi tiết](#4-thiết-kế-chi-tiết)
  - [4.1. Đăng ký/Đăng nhập](#41-đăng-kýđăng-nhập)
  - [4.2. Nhắn tin tức thì](#42-nhắn-tin-tức-thì)
  - [4.3. Quản lý nhóm chat](#43-quản-lý-nhóm-chat)
- [5. Ràng buộc và giả định](#5-ràng-buộc-và-giả-định)
- [6. Tài liệu tham khảo](#6-tài-liệu-tham-khảo)

---

## 1. Giới thiệu

### 1.1. Mục đích
Tài liệu này cung cấp mô tả chi tiết về kiến trúc và thiết kế của dự án **Messenger-Clone**. Mục tiêu là đảm bảo rằng phần mềm có kiến trúc rõ ràng, dễ bảo trì và dễ mở rộng.

### 1.2. Phạm vi
Tài liệu này bao gồm thiết kế của cả phần **backend** (xử lý dữ liệu và logic nghiệp vụ) và **frontend** (giao diện người dùng). Nó cũng bao gồm các mô tả về kiến trúc tổng thể, thành phần, và các yêu cầu kỹ thuật cụ thể.

### 1.3. Định nghĩa và từ viết tắt
- **API**: Application Programming Interface (Giao diện lập trình ứng dụng).
- **UI**: User Interface (Giao diện người dùng).
- **DB**: Database (Cơ sở dữ liệu).

### 1.4. Tổng quan
Ứng dụng Messenger-Clone bao gồm phần frontend được phát triển bằng React.js và phần backend sử dụng Node.js và MongoDB. Dữ liệu sẽ được trao đổi thông qua API dựa trên kiến trúc RESTful.

---

## 2. Kiến trúc tổng thể

### 2.1. Tổng quan kiến trúc
Messenger-Clone sử dụng kiến trúc **Client-Server**, trong đó phía **client** (frontend) gửi các yêu cầu đến **server** (backend) để xử lý và lưu trữ dữ liệu. Giao diện người dùng trên trình duyệt hoặc di động giao tiếp với backend qua các **API**.

### 2.2. Các thành phần chính

- **Frontend**: Giao diện người dùng (UI) được xây dựng bằng React.js. Giao tiếp với backend qua các API HTTP.
- **Backend**: Xử lý logic nghiệp vụ và tương tác với cơ sở dữ liệu. Được xây dựng bằng Node.js và Express.js.
- **Cơ sở dữ liệu**: Sử dụng MongoDB để lưu trữ thông tin người dùng, tin nhắn và dữ liệu nhóm chat.

---

## 3. Thiết kế hệ thống

### 3.1. Thiết kế Backend

#### 3.1.1. API Gateway
API Gateway sẽ đóng vai trò là điểm giao tiếp duy nhất giữa frontend và backend. Nó sẽ xử lý tất cả các yêu cầu đến từ client và chuyển chúng tới các dịch vụ backend tương ứng.

#### 3.1.2. Xử lý yêu cầu người dùng
- **Xác thực**: Mọi yêu cầu đến từ người dùng phải được xác thực bằng **JWT (JSON Web Token)**.
- **Xử lý logic**: Backend sẽ nhận yêu cầu từ API Gateway và xử lý dựa trên logic nghiệp vụ (ví dụ: gửi tin nhắn, tạo nhóm chat, v.v.).

#### 3.1.3. Cơ sở dữ liệu
Sử dụng MongoDB để lưu trữ:
- **Người dùng**: Thông tin đăng ký, hồ sơ cá nhân, trạng thái trực tuyến.
- **Tin nhắn**: Nội dung tin nhắn, thời gian gửi, thông tin người gửi và người nhận.
- **Nhóm chat**: Tên nhóm, thành viên nhóm, tin nhắn trong nhóm.

### 3.2. Thiết kế Frontend

#### 3.2.1. Giao diện người dùng (UI)
- **Trang đăng nhập/đăng ký**: Cho phép người dùng tạo tài khoản mới hoặc đăng nhập vào tài khoản hiện có.
- **Trang chính**: Hiển thị danh sách bạn bè và nhóm chat. Người dùng có thể chọn để bắt đầu cuộc trò chuyện.
- **Trang nhắn tin**: Hiển thị cuộc trò chuyện giữa người dùng và bạn bè hoặc nhóm chat.

#### 3.2.2. Quản lý trạng thái
Sử dụng **Redux** để quản lý trạng thái toàn cục của ứng dụng, bao gồm:
- Thông tin người dùng.
- Danh sách bạn bè.
- Các cuộc hội thoại hiện tại.

---

## 4. Thiết kế chi tiết

### 4.1. Đăng ký/Đăng nhập
- **Flow**:
  1. Người dùng nhập email và mật khẩu.
  2. Frontend gửi yêu cầu đăng nhập đến API.
  3. Backend kiểm tra thông tin và trả về token xác thực nếu thông tin chính xác.

### 4.2. Nhắn tin tức thì
- **Flow**:
  1. Người dùng chọn một người bạn hoặc nhóm để nhắn tin.
  2. Frontend gửi tin nhắn qua API.
  3. Backend lưu trữ tin nhắn vào MongoDB và đẩy thông báo thời gian thực đến người nhận.

### 4.3. Quản lý nhóm chat
- **Flow**:
  1. Người dùng tạo nhóm chat mới và mời bạn bè.
  2. Backend tạo bản ghi mới trong MongoDB và thông báo cho các thành viên nhóm.

---

## 5. Ràng buộc và giả định
- Ứng dụng phải hoạt động tốt trên các thiết bị di động và máy tính bàn.
- Ứng dụng phải hỗ trợ tối thiểu 1000 người dùng đồng thời.
- Người dùng phải có kết nối internet để sử dụng các chức năng của ứng dụng.

---

## 6. Tài liệu tham khảo
- [Node.js Documentation](https://nodejs.org)
- [MongoDB Documentation](https://www.mongodb.com)
- [React.js Documentation](https://reactjs.org)
- [Redux Documentation](https://redux.js.org)
