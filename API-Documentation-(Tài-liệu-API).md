## Mục lục

- [1. Giới thiệu](#1-giới-thiệu)
- [2. Xác thực (Authentication)](#2-xác-thực-authentication)
  - [2.1. Đăng ký (Sign Up)](#21-đăng-ký-sign-up)
  - [2.2. Đăng nhập (Login)](#22-đăng-nhập-login)
  - [2.3. Đăng xuất (Logout)](#23-đăng-xuất-logout)
- [3. Người dùng (Users)](#3-người-dùng-users)
  - [3.1. Lấy thông tin người dùng](#31-lấy-thông-tin-người-dùng)
  - [3.2. Cập nhật hồ sơ người dùng](#32-cập-nhật-hồ-sơ-người-dùng)
- [4. Tin nhắn (Messages)](#4-tin-nhắn-messages)
  - [4.1. Gửi tin nhắn](#41-gửi-tin-nhắn)
  - [4.2. Lấy danh sách tin nhắn](#42-lấy-danh-sách-tin-nhắn)
- [5. Nhóm chat (Group Chats)](#5-nhóm-chat-group-chats)
  - [5.1. Tạo nhóm chat](#51-tạo-nhóm-chat)
  - [5.2. Thêm thành viên vào nhóm](#52-thêm-thành-viên-vào-nhóm)
  - [5.3. Lấy thông tin nhóm](#53-lấy-thông-tin-nhóm)
- [6. WebSocket API](#6-websocket-api)
  - [6.1. Nhận tin nhắn mới](#61-nhận-tin-nhắn-mới)

---

## 1. Giới thiệu

**Messenger-Clone API** cung cấp các điểm cuối (API endpoints) để xây dựng các tính năng chính của ứng dụng nhắn tin bao gồm đăng ký, đăng nhập, gửi tin nhắn, tạo nhóm chat, và quản lý hồ sơ người dùng. API sử dụng giao thức **RESTful** với các yêu cầu HTTP và phản hồi dưới định dạng **JSON**.

---

## 2. Xác thực (Authentication)

### 2.1. Đăng ký (Sign Up)

- **Endpoint**: `/api/auth/signup`
- **Method**: `POST`
- **Mô tả**: Tạo tài khoản mới cho người dùng.
- **Body**:
  ```json
  {
    "name": "John Doe",
    "email": "johndoe@example.com",
    "password": "password123"
  }
