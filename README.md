# 🗑️ WasteManagement — Employee Dashboard

A full-stack employee dashboard built for a fictional waste-management company, developed as a two-person project for my Full-Stack Development course at Langara College.
Employees can log in, view their schedule, submit and review feedback, and manage their profile — with role-based access separating **Admin** and **Employee** views.

---

## ✨ Features

[#-features](#-features)

🔐 **Role-Based Login** — Separate Admin and Employee recognition and access
📅 **Weekly & Monthly Schedule** — View assigned shifts pulled live from PostgreSQL
💬 **Feedback System** — Submit and review performance feedback per employee, with average score
👤 **Employee Profiles** — Personal info, contact details, and team assignment
🖥️ **Responsive Dashboard UI** — Sidebar navigation, header, and reusable card components

---

## 🎥 Preview

[#-preview](#-preview)

**Operator Login**
![Login page](screenshots/login.png)

**Dashboard — Light & Dark Mode**
![Dashboard](screenshots/dashboard.png)
![Dashboard dark mode](screenshots/dashboard-dark.png)

**Employee Profile**
![Profile page](screenshots/profile.png)

**Feedback & Performance Scoring**
![Feedback page](screenshots/feedback.png)

**Monthly Schedule**
![Monthly schedule](screenshots/monthly-schedule.png)

---

## 🛠️ Technologies Used

[#️-technologies-used](#️-technologies-used)

### **Frontend**

[#frontend](#frontend)

- **React (Vite)** — UI components and page routing
- **React Router** — Client-side routing across dashboard, profile, schedule, and admin views
- **Axios** — API requests to the backend
- **CSS** — Layout and styling

### **Backend**

[#backend](#backend)

- **Node.js + Express** — REST API and route handling
- **PostgreSQL (pg)** — Relational database for employees, schedules, and feedback
- **dotenv, CORS** — Environment config and cross-origin handling

---

## 🔧 Process Overview

[#-process-overview](#-process-overview)

🎨 Designed and built the full interface — header, sidebar, dashboard layout, and reusable cards (profile, feedback, next-shift)
📅 Built the weekly and monthly schedule feature end to end, from the PostgreSQL query through to the calendar UI
🗄️ Collaborated on the full database design and schema (employees, schedules, feedback, role assignment)
🔑 Partnered on login authentication and Admin/Employee role recognition
🌿 Developed across feature branches (`add-header-layout`, `add-basic-components`, `add-style-and-design`, `add-login-page`, `implement-backend`, `Implement-schedule`, `userAdministration`) with pull requests merged into `main`

---

## 🤝 Collaboration

This was a two-person project built with a classmate, [Marcia Aguilar](https://github.com/marcia1aguilar), for our Full-Stack Development course.

- **My focus:** the full interface (layout, header, sidebar, cards, schedule views), the weekly/monthly schedule feature end to end, and shared work on the database design
- **Marcia's focus:** Admin/Employee role recognition and backend authentication logic, and shared work on the database design

---

## 📌 Note on this repository

The original repository lived under my collaborator's GitHub account and is no longer accessible. This repo was rebuilt from a local clone, preserving the full original commit history — both contributors' commits, all feature branches, and the merged pull requests — exactly as they were.

---

## 🚀 Future Improvements

[#-future-improvements](#-future-improvements)

🔒 Move authentication to hashed passwords and sessions/JWT instead of plain credential checks
✅ Add form validation and error states across login and admin views
🧪 Add automated tests for the schedule and feedback routes
📱 Improve mobile responsiveness across dashboard views
☁️ Redeploy a live demo
