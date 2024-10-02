## Giới thiệu

Đây là tài liệu API cho ứng dụng Messenger Clone, cung cấp các endpoint để giao tiếp với server của ứng dụng. Tất cả các yêu cầu phải được thực hiện qua giao thức HTTPS và yêu cầu có token xác thực trong phần header.

## Authentication

### Đăng nhập

- **Endpoint:** `/api/auth/login`
- **Phương thức:** POST
- **Mô tả:** Đăng nhập và nhận token xác thực.
- **Tham số yêu cầu:**
  - `email`: (string) Địa chỉ email của người dùng.
  - `password`: (string) Mật khẩu của người dùng.

- **Phản hồi:**
  ```json
  {
    "token": "jwt_token",
    "user": {
      "id": 1,
      "name": "Nguyen Van A",
      "email": "user@example.com"
    }
  }
  ```

### Đăng ký

- **Endpoint:** `/api/auth/register`
- **Phương thức:** POST
- **Mô tả:** Tạo tài khoản mới.
- **Tham số yêu cầu:**
  - `name`: (string) Tên người dùng.
  - `email`: (string) Địa chỉ email.
  - `password`: (string) Mật khẩu.

- **Phản hồi:**
  ```json
  {
    "message": "Đăng ký thành công, vui lòng xác minh email."
  }
  ```

## User

### Thông tin người dùng

- **Endpoint:** `/api/user/profile`
- **Phương thức:** GET
- **Mô tả:** Lấy thông tin cá nhân của người dùng đã đăng nhập.
- **Tham số yêu cầu:** Không có (yêu cầu xác thực).

- **Phản hồi:**
  ```json
  {
    "id": 1,
    "name": "Nguyen Van A",
    "email": "user@example.com",
    "created_at": "2023-10-01T12:34:56Z"
  }
  ```

## Chat

### Gửi tin nhắn

- **Endpoint:** `/api/chat/send`
- **Phương thức:** POST
- **Mô tả:** Gửi tin nhắn mới trong một cuộc trò chuyện.
- **Tham số yêu cầu:**
  - `chat_id`: (int) ID của cuộc trò chuyện.
  - `message`: (string) Nội dung tin nhắn.

- **Phản hồi:**
  ```json
  {
    "message_id": 123,
    "chat_id": 1,
    "sender_id": 1,
    "message": "Xin chào!",
    "timestamp": "2023-10-02T10:00:00Z"
  }
  ```

### Nhận tin nhắn

- **Endpoint:** `/api/chat/messages/{chat_id}`
- **Phương thức:** GET
- **Mô tả:** Lấy danh sách tin nhắn trong một cuộc trò chuyện.
- **Tham số yêu cầu:**
  - `chat_id`: (int) ID của cuộc trò chuyện.

- **Phản hồi:**
  ```json
  [
    {
      "message_id": 123,
      "chat_id": 1,
      "sender_id": 1,
      "message": "Xin chào!",
      "timestamp": "2023-10-02T10:00:00Z"
    },
    {
      "message_id": 124,
      "chat_id": 1,
      "sender_id": 2,
      "message": "Chào bạn!",
      "timestamp": "2023-10-02T10:01:00Z"
    }
  ]
  ```

## Conversations

### Tạo cuộc trò chuyện mới

- **Endpoint:** `/api/conversations/create`
- **Phương thức:** POST
- **Mô tả:** Tạo cuộc trò chuyện mới.
- **Tham số yêu cầu:**
  - `participants`: (array) Danh sách ID người tham gia.

- **Phản hồi:**
  ```json
  {
    "chat_id": 1,
    "participants": [1, 2],
    "created_at": "2023-10-02T09:00:00Z"
  }
  ```

### Lấy danh sách cuộc trò chuyện

- **Endpoint:** `/api/conversations`
- **Phương thức:** GET
- **Mô tả:** Lấy danh sách các cuộc trò chuyện của người dùng.
- **Tham số yêu cầu:** Không có (yêu cầu xác thực).

- **Phản hồi:**
  ```json
  [
    {
      "chat_id": 1,
      "last_message": "Xin chào!",
      "participants": [1, 2],
      "updated_at": "2023-10-02T10:00:00Z"
    },
    {
      "chat_id": 2,
      "last_message": "Chào bạn!",
      "participants": [1, 3],
      "updated_at": "2023-10-02T09:30:00Z"
    }
  ]
  ```

## Kết luận

Đây là các API cơ bản của Messenger Clone để hỗ trợ người dùng thực hiện các thao tác như đăng ký, đăng nhập, gửi và nhận tin nhắn, cũng như quản lý cuộc trò chuyện.
