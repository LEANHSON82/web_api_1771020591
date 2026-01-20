# BÀI KIỂM TRA HỌC PHẦN: LẬP TRÌNH MOBILE
## ĐỀ SỐ: 05 - XÂY DỰNG WEB API

**Mã sinh viên:** 1771020591
**Dự án:** Ứng dụng xem thực đơn và đặt món nhà hàng

---

## 📋 Tổng quan
Dự án bao gồm 2 thành phần chính:
1.  **Backend (Node.js/Express):** Cung cấp RESTful API, kết nối cơ sở dữ liệu MySQL.
2.  **Mobile App (Flutter):** Giao diện người dùng cho phép xem thực đơn, chi tiết món ăn.

## 🛠 Yêu cầu hệ thống
-   **Node.js**: v14 trở lên
-   **MySQL**: Đang chạy ở cổng 3306
-   **Flutter SDK**: Phiên bản mới nhất (Stable channel)
-   **Git**

---

## 🚀 Hướng dẫn Cài đặt & Chạy dự án

### Phần 1: Backend (Server)

1.  **Truy cập thư mục backend:**
    ```bash
    cd backend
    ```

2.  **Cài đặt các thư viện:**
    ```bash
    npm install
    ```

3.  **Cấu hình Database:**
    *   File cấu hình: `backend/.env`
    *   Thông tin mặc định:
        *   User: `root`
        *   Password: `leanhson123`
        *   Database Name: `db_exam_1771020591`
    *   *Lưu ý: Bạn có thể chỉnh sửa file `.env` để khớp với mật khẩu MySQL trên máy của bạn.*

4.  **Khởi tạo Database & Dữ liệu mẫu (Bắt buộc):**
    Chạy lần lượt các lệnh sau để tạo bảng và nạp dữ liệu món ăn, bàn ăn...
    ```bash
    npx sequelize-cli db:create
    npx sequelize-cli db:migrate
    npx sequelize-cli db:seed:all
    ```

5.  **Chạy Server:**
    ```bash
    npm run dev
    ```
    ✅ Server sẽ khởi chạy tại: `http://localhost:3000`

---

### Phần 2: Mobile App (Flutter)

1.  **Truy cập thư mục ứng dụng:**
    ```bash
    cd web_app_1771020591
    ```

2.  **Cài đặt thư viện Flutter:**
    ```bash
    flutter pub get
    ```

3.  **Chạy ứng dụng:**
    *   Mở máy ảo Android/iOS hoặc kết nối thiết bị thật.
    *   Chạy lệnh:
    ```bash
    flutter run
    ```

---

