<div align="center">

# 🛠️ CampusFix

**Campus Complaint & Real-Time Issue Tracking System**

[![Live Frontend](https://img.shields.io/badge/Frontend-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://campus-fix-flax.vercel.app/)
[![Live Backend](https://img.shields.io/badge/Backend-Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)](https://campusfix-backend-figy.onrender.com/)
[![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)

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

## 🧰 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Node.js, Express 5, Mongoose 9 |
| **Auth & Security** | JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, CORS |
| **Notifications** | Resend Email API |
| **Deployment** | Vercel (Frontend), Render (Backend API) |

---

## 🚀 Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/rishikeshdev-code/CampusFix.git
cd CampusFix

# 2. Install dependencies
npm install

# 3. Configure environment variables (.env)
# PORT=5000
# MONGO_URI=your_mongodb_connection_string
# JWT_SECRET=your_jwt_secret
# RESEND_API_KEY=your_resend_api_key

# 4. Start the server
npm start
```

---

## 📄 License & Support

Licensed under the **MIT License**.  
⭐ **If you found CampusFix helpful, consider giving this repo a star!**

## 👤 Author

**Rishikesh Dubey** — [@rishikeshdev-code](https://github.com/rishikeshdev-code)
