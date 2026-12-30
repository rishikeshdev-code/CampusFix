<div align="center">

<img src="./docs/social-preview.png" width="100%" alt="CampusFix Banner" />

<br/><br/>

# 🛠️ CampusFix

**Campus Complaint & Real-Time Issue Tracking System**

[![Live Frontend](https://img.shields.io/badge/Frontend-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://campus-fix-flax.vercel.app/)
[![Live Backend](https://img.shields.io/badge/Backend-Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)](https://campusfix-backend-figy.onrender.com/)
[![CI](https://img.shields.io/github/actions/workflow/status/rishikeshdev-code/CampusFix/ci.yml?style=for-the-badge&label=CI)](https://github.com/rishikeshdev-code/CampusFix/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-38BDF8?style=for-the-badge)](./LICENSE)

</div>

---

## 📌 Overview

**CampusFix** replaces slow, untracked manual campus grievance reporting with a fast, transparent web platform. Students submit categorized complaints with priority levels and receive a **unique public tracking ID**, while campus moderators triage, update statuses, and trigger automated email notifications via **Resend**.

- **Live Frontend:** https://campus-fix-flax.vercel.app/
- **Live Backend API:** https://campusfix-backend-figy.onrender.com/

---

## ✨ Key Features

- **Role-Based Authentication:** Separate Student & Moderator flows secured with `bcryptjs` hashing and 7-day `JWT` sessions.
- **Streamlined Reporting:** Location-free, campus-tailored submission form with title, category, description, and priority.
- **Unique Public Tracking IDs:** Every complaint receives a trackable ID for real-time status lookup.
- **Automated Email Notifications:** Status updates and confirmations delivered via the **Resend** API.
- **Paper-Minimal / Neobrutalist UI:** Responsive, high-contrast interface designed for speed on desktop and mobile.

---

## 🧰 Tech Stack & Architecture

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Node.js, Express 5, Mongoose 9 |
| **Auth & Security** | JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, CORS |
| **Notifications** | Resend Email API |
| **Deployment** | Vercel (Frontend), Render (Backend API) |

```text
CampusFix/
├── public/           # Frontend static UI & client assets
├── server/           # Express 5 API, auth middleware, MongoDB models & Resend alerts
├── docs/             # Project banner & documentation assets
├── package.json
└── vercel.json       # Vercel deployment configuration
```

---

## ⚙️ Environment Variables

| Variable | Description | Required |
| :--- | :--- | :---: |
| `PORT` | Express server port (default `5000`) | No |
| `MONGO_URI` | MongoDB connection string | Yes |
| `JWT_SECRET` | Secret key for signing 7-day JWT tokens | Yes |
| `RESEND_API_KEY` | API key for automated status emails | Yes |

---

## 🚀 Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/rishikeshdev-code/CampusFix.git
cd CampusFix

# 2. Install dependencies
npm install

# 3. Create .env with MONGO_URI, JWT_SECRET, RESEND_API_KEY

# 4. Start the server
npm start
```

---

## 🤝 Contributing, Security & License

- Read [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines on submitting issues and pull requests.
- See [SECURITY.md](./SECURITY.md) for reporting vulnerabilities responsibly.
- Covered by our [Code of Conduct](./CODE_OF_CONDUCT.md) and licensed under the [MIT License](./LICENSE).

⭐ **If you found CampusFix helpful, consider giving this repo a star!**

## 👤 Author

**Rishikesh Dubey** — [@rishikeshdev-code](https://github.com/rishikeshdev-code)
