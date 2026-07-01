# 🌿 Herbal Website — Website Y học Cổ truyền / Đông y

> Đồ án môn học **CSE310** — Trần Khánh Bình & Trần Thị Như Quỳnh

Website giới thiệu và kinh doanh các sản phẩm thảo dược, y học cổ truyền (Đông y), với 3 vai trò sử dụng: **Khách hàng (Customer)**, **Bác sĩ/Thầy thuốc (Doctor)** và **Quản lý (Manager)**.

## 📖 Giới thiệu

Herbal Website là một dự án web full-stack cho phép:
- Khách hàng tìm hiểu, so sánh, và mua các sản phẩm thảo dược, dịch vụ y học cổ truyền (xông hơi, châm cứu, massage, giác hơi, ngâm chân, bôi bổ thận...).
- Tra cứu kiến thức Đông y qua nhiều quốc gia (Việt Nam, Trung Quốc, Nhật Bản, Hàn Quốc) và các bài viết/bài báo khoa học liên quan.
- Đăng ký/đăng nhập tài khoản với xác minh email.
- Quản lý giỏ hàng, thanh toán, và danh sách yêu thích (wishlist).
- Bác sĩ quản lý hồ sơ bệnh nhân qua dashboard riêng.
- Quản trị viên (Manager) quản lý sản phẩm thảo dược, người dùng, và hệ thống chung qua dashboard riêng.

## 🛠️ Công nghệ sử dụng

**Backend**
- [Node.js](https://nodejs.org/) + [Express](https://expressjs.com/)
- [bcrypt](https://www.npmjs.com/package/bcrypt) — mã hoá mật khẩu
- [nodemailer](https://www.npmjs.com/package/nodemailer) — gửi email xác minh tài khoản qua Gmail SMTP
- [uuid](https://www.npmjs.com/package/uuid) — sinh token xác minh
- [dotenv](https://www.npmjs.com/package/dotenv) — quản lý biến môi trường
- [cors](https://www.npmjs.com/package/cors), [body-parser](https://www.npmjs.com/package/body-parser)

**Frontend**
- HTML5, CSS3, JavaScript (vanilla)

## 📂 Cấu trúc thư mục

```
Herbal_Project/
├── front_end/
│   ├── customer_view/       # Giao diện khách hàng: giỏ hàng, thanh toán, dashboard
│   ├── doctor_view/         # Giao diện bác sĩ: dashboard, quản lý bệnh nhân
│   ├── manager_view/        # Giao diện quản lý: dashboard, quản lý thảo dược & người dùng
│   ├── pages/                # Các trang nội dung: trang chủ, giới thiệu, sản phẩm,
│   │                          #   kiến thức Đông y theo quốc gia, dịch vụ, liên hệ, FAQ...
│   ├── css/, js/, fonts/, images/
│   └── style.css
├── Đồ án word/               # Báo cáo đồ án (Word/PDF)
├── server.js                 # Server Express: đăng ký, xác minh email, đăng nhập
├── package.json
└── .env                      # Biến môi trường (không commit — xem hướng dẫn bên dưới)
```

## 🚀 Cài đặt & chạy dự án

### Yêu cầu
- [Node.js](https://nodejs.org/) (khuyến nghị bản LTS mới nhất)
- Tài khoản Gmail để gửi email xác minh (khuyến nghị dùng [Mật khẩu ứng dụng - App Password](https://support.google.com/accounts/answer/185833))

### Các bước

1. **Clone dự án**
   ```bash
   git clone https://github.com/Binhhere/Herbal_Project.git
   cd Herbal_Project
   ```

2. **Cài đặt các gói phụ thuộc**
   ```bash
   npm install
   ```

3. **Cấu hình biến môi trường**

   Tạo file `.env` ở thư mục gốc với nội dung:
   ```env
   EMAIL_USER=your_gmail@gmail.com
   EMAIL_PASS=your_gmail_app_password
   ```
   > ⚠️ **Lưu ý:** Không commit file `.env` chứa thông tin thật lên GitHub. Nên thêm `.env` vào `.gitignore`.

4. **Chạy server**
   ```bash
   node server.js
   ```
   Server sẽ chạy tại: `http://localhost:3000`

5. **Truy cập website**

   Mở trình duyệt và truy cập các trang trong `front_end/pages/`, ví dụ trang chủ: `front_end/pages/index.html`

## 🔑 API hiện có

| Method | Endpoint    | Mô tả                                      |
|--------|-------------|---------------------------------------------|
| POST   | `/register` | Đăng ký tài khoản, gửi email xác minh       |
| GET    | `/verify`   | Xác minh tài khoản qua link trong email     |
| POST   | `/login`    | Đăng nhập, kiểm tra mật khẩu đã mã hoá      |

> Hiện dữ liệu người dùng đang được lưu tạm trong bộ nhớ (biến `users` trong `server.js`), phù hợp cho môi trường demo/học tập. Để triển khai thực tế, nên kết nối tới cơ sở dữ liệu (MongoDB, MySQL, PostgreSQL...).

## 👥 Vai trò người dùng

- **Customer**: xem sản phẩm, so sánh, thêm giỏ hàng, thanh toán, quản lý wishlist.
- **Doctor**: xem dashboard, quản lý thông tin bệnh nhân.
- **Manager**: quản lý sản phẩm thảo dược và tài khoản người dùng trên hệ thống.

## 📄 Tài liệu đồ án

Báo cáo chi tiết của đồ án được lưu tại thư mục [`Đồ án word/`](./Đồ án word), bao gồm bản Word (`.docx`) và PDF.

## 👨‍💻 Tác giả

- Trần Khánh Bình
- Trần Thị Như Quỳnh

## 📃 Giấy phép

Dự án phục vụ mục đích học tập (đồ án môn CSE310). Chưa xác định giấy phép mã nguồn mở cụ thể.
