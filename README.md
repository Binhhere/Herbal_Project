# 🌿 Herbal Website — Traditional Medicine (Herbal) Website

> Course project for CSE310 — Trần Khánh Bình & Trần Thị Như Quỳnh

A web project for presenting and selling herbal products and traditional medicine (Eastern medicine). The site supports three user roles: Customer, Doctor, and Manager (Administrator).

## 📖 Overview

The Herbal Website is a full-stack web project that allows:
- Customers to browse, compare, and purchase herbal products and traditional medicine services (steam therapy, acupuncture, massage, cupping, foot soak, tonics, etc.).
- Browsing traditional medicine knowledge across countries (Vietnam, China, Japan, Korea) and related articles/scientific papers.
- User registration/login with email verification.
- Cart management, checkout, and wishlist.
- Doctors to manage patient records via a private dashboard.
- Managers (administrators) to manage herbal products, users, and system-wide settings via a manager dashboard.

## 🛠️ Technologies

**Backend**
- Node.js + Express
- bcrypt — password hashing
- nodemailer — send verification emails via Gmail SMTP
- uuid — generate verification tokens
- dotenv — environment variable management
- cors, body-parser

**Frontend**
- HTML5, CSS3, vanilla JavaScript

## 📂 Project structure

```
Herbal_Project/
├── front_end/
│   ├── customer_view/       # Customer UI: cart, checkout, dashboard
│   ├── doctor_view/         # Doctor UI: dashboard, patient management
│   ├── manager_view/        # Manager UI: dashboard, product & user management
│   ├── pages/               # Content pages: home, about, products,
│   │                         #  country knowledge pages, services, contact, FAQ...
│   ├── css/, js/, fonts/, images/
│   └── style.css
├── Project report/          # Project report (Word/PDF)
├── server.js                # Express server: register, verify email, login
├── package.json
└── .env                     # Environment variables (do not commit — see instructions)
```

## 🚀 Install & run

### Requirements
- Node.js (recommended: latest LTS)
- A Gmail account for sending verification emails (recommended to use an App Password)

### Steps

1. Clone the project
```bash
git clone https://github.com/Binhhere/Herbal_Project.git
cd Herbal_Project
```

2. Install dependencies
```bash
npm install
```

3. Configure environment variables

Create a `.env` file in the project root with:
```env
EMAIL_USER=your_gmail@gmail.com
EMAIL_PASS=your_gmail_app_password
```
> ⚠️ Note: Do not commit `.env` with real credentials to GitHub. Add `.env` to `.gitignore`.

4. Run the server
```bash
node server.js
```
Server will run at: `http://localhost:3000`

5. Open the website

Open frontend pages in the browser, e.g. `front_end/pages/index.html`

## 🔑 Available API endpoints

| Method | Endpoint    | Description                                 |
|--------|-------------|---------------------------------------------|
| POST   | `/register` | Register an account and send verification email |
| GET    | `/verify`   | Verify account via the link in the email    |
| POST   | `/login`    | Log in and check hashed password            |

> Currently user data is stored in-memory (the `users` variable in `server.js`), suitable for demo/learning only. For production use, replace with a persistent database.

## 👥 User roles

- Customer: view products, compare, add to cart, checkout, manage wishlist.
- Doctor: access a dashboard to view and manage patient information.
- Manager: manage herbal products and user accounts.

## 📄 Project report

Detailed project report (Word and PDF) is in the `Project report/` folder.

## 👨‍💻 Authors

- Trần Khánh Bình
- Trần Thị Như Quỳnh

## 📃 License

This project is for educational purposes (CSE310 course project). No open-source license specified yet — see LICENSE file.
