
# Hướng dẫn cài đặt - Messenger-Clone

## Mục lục

- [1. Yêu cầu hệ thống](#1-yêu-cầu-hệ-thống)
- [2. Cài đặt Backend](#2-cài-đặt-backend)
  - [2.1. Cài đặt Node.js và NPM](#21-cài-đặt-nodejs-và-npm)
  - [2.2. Cài đặt MongoDB](#22-cài-đặt-mongodb)
  - [2.3. Cấu hình tệp môi trường](#23-cấu-hình-tệp-môi-trường)
  - [2.4. Chạy ứng dụng Backend](#24-chạy-ứng-dụng-backend)
- [3. Cài đặt Frontend](#3-cài-đặt-frontend)
  - [3.1. Cài đặt Node.js và NPM](#31-cài-đặt-nodejs-và-npm)
  - [3.2. Cài đặt React.js](#32-cài-đặt-reactjs)
  - [3.3. Chạy ứng dụng Frontend](#33-chạy-ứng-dụng-frontend)
- [4. Chạy ứng dụng đầy đủ](#4-chạy-ứng-dụng-đầy-đủ)

---

## 1. Yêu cầu hệ thống

Trước khi cài đặt **Messenger-Clone**, bạn cần đảm bảo rằng hệ thống của mình đáp ứng các yêu cầu sau:

- **Node.js** phiên bản 14.x trở lên
- **NPM** phiên bản 6.x trở lên
- **MongoDB** phiên bản 4.x hoặc mới hơn
- **Git** để quản lý mã nguồn
- Trình duyệt web hiện đại như Google Chrome hoặc Firefox

---

## 2. Cài đặt Backend

### 2.1. Cài đặt Node.js và NPM

Để bắt đầu, bạn cần cài đặt **Node.js** và **NPM**:

- Truy cập trang web [Node.js](https://nodejs.org/) và tải xuống phiên bản Node.js phù hợp với hệ điều hành của bạn.
- Làm theo hướng dẫn để cài đặt Node.js và NPM.

Kiểm tra cài đặt bằng cách chạy các lệnh sau trong terminal/cmd:

```bash
node -v
npm -v
```

### 2.2. Cài đặt MongoDB

1. Truy cập trang [MongoDB](https://www.mongodb.com/try/download/community) và tải xuống phiên bản MongoDB cho hệ điều hành của bạn.
2. Cài đặt MongoDB theo hướng dẫn từ trang chủ.
3. Sau khi cài đặt xong, chạy MongoDB bằng lệnh sau:

```bash
mongod
```

### 2.3. Cấu hình tệp môi trường

Tạo một tệp `.env` trong thư mục gốc của dự án backend với nội dung như sau:

```bash
PORT=5000
MONGO_URI=mongodb://localhost:27017/messenger-clone
JWT_SECRET=your_jwt_secret
```

### 2.4. Chạy ứng dụng Backend

1. Tải về mã nguồn của **Messenger-Clone**:

```bash
git clone https://github.com/your-repository/messenger-clone.git
```

2. Cài đặt các package cần thiết:

```bash
cd messenger-clone/backend
npm install
```

3. Chạy ứng dụng backend:

```bash
npm start
```

Nếu mọi thứ đúng, bạn sẽ thấy thông báo **Server is running on port 5000**.

---

## 3. Cài đặt Frontend

### 3.1. Cài đặt Node.js và NPM

Nếu bạn đã cài đặt Node.js và NPM trong phần cài đặt backend, hãy bỏ qua bước này.

### 3.2. Cài đặt React.js

Ứng dụng frontend của **Messenger-Clone** được xây dựng bằng **React.js**.

1. Trong thư mục `messenger-clone/frontend`, cài đặt các package cần thiết:

```bash
cd ../frontend
npm install
```

### 3.3. Chạy ứng dụng Frontend

Sau khi cài đặt thành công các package, bạn có thể chạy ứng dụng frontend bằng lệnh:

```bash
npm start
```

Ứng dụng sẽ tự động mở trên trình duyệt ở địa chỉ `http://localhost:3000`.

---

## 4. Chạy ứng dụng đầy đủ

Để chạy cả **backend** và **frontend** cùng lúc:

1. Mở một terminal/cmd để chạy **backend**:

```bash
cd messenger-clone/backend
npm start
```

2. Mở một terminal/cmd khác để chạy **frontend**:

```bash
cd messenger-clone/frontend
npm start
```

Bây giờ bạn có thể truy cập vào ứng dụng **Messenger-Clone** qua trình duyệt tại địa chỉ `http://localhost:3000` và bắt đầu sử dụng.

---

Chúc bạn cài đặt thành công!
