# Herbal

**A traditional medicine storefront and account-management coursework prototype.**

Built with Node.js, Express and vanilla HTML/CSS/JavaScript, Herbal explores product browsing and a role-based interface for customers, doctors and managers.

| Area | What the project contains |
| --- | --- |
| Customer | Product catalogue, cart, wishlist and checkout screens |
| Doctor | Patient-management dashboard UI |
| Manager | Product and account-management dashboard UI |
| Backend | Registration, email verification and login |

The account backend uses in-memory storage, so this is a learning/demo project, not a production healthcare or commerce platform.

## Run locally

```bash
npm install
```

Copy [the environment template](.env.example) to `.env`, supply your own SMTP configuration, and run:

```bash
node server.js
```

The API runs at `http://localhost:3000`. Browse the HTML pages in [front_end/](front_end/).

## API

| Method | Route | Purpose |
| --- | --- | --- |
| POST | /register | Create an account |
| GET | /verify | Verify the email link |
| POST | /login | Authenticate |

## Project
Developed for CSE310 by Trần Khánh Bình and Trần Thị Như Quỳnh. The original report and front-end materials remain in the repository. No open-source license is specified.