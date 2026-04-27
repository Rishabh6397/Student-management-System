# 🎓 Student Management System

A full-stack web application to manage student data with secure authentication, admin dashboard, and real-time data handling.

---

## 🚀 Features

* 🔐 JWT-based Authentication (Login & Protected Routes)
* 📊 Admin Dashboard with analytics and statistics
* 👨‍🎓 Student Management (Add, Edit, Delete, View)
* 🖼 Image Upload with validation (Multer)
* ⚡ Real-time API integration using Axios
* 🛡 Global error handling and secure middleware
* 📱 Fully responsive UI

---

## 🛠 Tech Stack

### Frontend

* React (Vite)
* React Router DOM
* Context API
* Axios
* Custom UI Components

### Backend

* Node.js
* Express.js
* MongoDB (Mongoose)
* JWT Authentication
* Multer (File Upload)

---

## 📂 Project Structure

Backend:

* server.js (Main server setup)
* config/db.js (Database connection)
* models/ (Admin, Student schemas)
* controllers/ (Auth & Student logic)
* routes/ (API routes)
* middleware/ (Auth, Error handling, Upload)

Frontend:

* App.jsx (Routing)
* context/AuthContext.jsx (Auth state)
* services/api.js (Axios setup)
* pages/ (Login, Dashboard, Students)
* components/ui/ (Reusable components)

---

## ⚙️ Installation & Setup

### 1️⃣ Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file and add:

```
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_secret_key
```

Run backend:

```bash
npm run dev
```

---

### 2️⃣ Seed Admin (Run Once)

```bash
curl -X POST http://localhost:5000/api/auth/seed
```

---

### 3️⃣ Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## 🌐 Application URLs

* Backend: http://localhost:5000
* Frontend: http://localhost:5173

---

## 💡 Key Highlights

* Built scalable backend with proper MVC structure
* Implemented secure authentication system
* Designed reusable frontend components
* Optimized API calls and error handling

---

## 📌 Future Improvements

* Role-based access control
* Pagination & search filters
* Deployment (AWS / Vercel)
* Export data (CSV/PDF)

---

## 👨‍💻 Author

Rishabh Thakur
Frontend & WordPress Developer
