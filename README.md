# Ghar-mai-Kaksha — Full-Stack Learning Management System (LMS)

A two-sided **Learning Management System** built with the **MERN** stack (**MongoDB, Express.js, React.js, Node.js**), **Cloudinary** media pipelines, and **PayPal Sandbox** checkout. Instructors can publish courses with bulk video uploads, while students can discover, purchase, and track lecture-by-lecture progress.

---

## Features

- **Role-Based Experience**: Dedicated dashboards and navigation flows for **Students** and **Instructors** (`JWT` + `bcryptjs` authentication).
- **Course Creation & Bulk Media Upload**:
  - Instructors create courses, organize multi-lecture curricula, and mark free previews.
  - Upload single or **up to 10 lecture videos/assets in parallel** via **Multer** + **Cloudinary** (`/media/bulk-upload`).
- **PayPal Sandbox Checkout**:
  - Two-step payment lifecycle (`POST /student/order/create` -> PayPal approval redirect -> `POST /student/order/capture`).
  - Unlocks purchased courses in `StudentCourses` and records payment details in `Order`.
- **Course Player & Progress Tracking**:
  - Track lecture completion states (`mark-lecture-viewed`, `reset-progress`) backed by the `CourseProgress` schema.
- **Responsive UI**: Built with **React.js**, **Vite**, **Tailwind CSS**, and **shadcn / Radix UI** primitives.

---

## Tech Stack

- **Frontend**: React 18, Vite, React Router, Axios, Tailwind CSS, Radix UI, Framer Motion, React Player
- **Backend**: Node.js, Express.js, Mongoose, JSON Web Token (`jsonwebtoken`), `bcryptjs`, Multer, Cloudinary SDK, PayPal REST SDK
- **Database**: MongoDB (`User`, `Course`, `Order`, `StudentCourses`, `CourseProgress`)

---

## Project Structure

```text
LMS/
├── client/                  # React + Vite frontend
│   ├── src/
│   │   ├── api/             # Axios instance with Bearer token interceptor
│   │   ├── components/      # Instructor, student, and Radix UI components
│   │   ├── context/         # Auth, Instructor, and Student state contexts
│   │   ├── pages/           # Auth, Instructor dashboard, Student course/player views
│   │   └── services/        # Frontend API service helpers
│   └── .env.example
└── server/                  # Express + MongoDB backend
    ├── controllers/         # Auth, instructor course, student course/order/progress
    ├── helpers/             # Cloudinary & PayPal SDK setup
    ├── middleware/          # JWT authentication middleware
    ├── models/              # 5 Mongoose schemas
    ├── routes/              # 7 Express route groups (19 REST endpoints)
    ├── uploads/             # Ephemeral Multer staging directory (git-ignored)
    ├── server.js
    └── .env.example
```

---

## API Overview (19 Endpoints across 7 Route Groups)

| Group | Base Path | Endpoints | Description |
| :--- | :--- | :--- | :--- |
| Auth | `/auth` | `POST /register`, `POST /login`, `GET /check-auth` | User registration, login, and token verification |
| Media | `/media` | `POST /upload`, `DELETE /delete/:id`, `POST /bulk-upload` | Single & 10-file Cloudinary media management |
| Instructor Courses | `/instructor/course` | `POST /add`, `GET /get`, `GET /get/details/:id`, `PUT /update/:id` | Create, list, inspect, and update courses |
| Student Catalog | `/student/course` | `GET /get`, `GET /get/details/:id`, `GET /purchase-info/:id/:studentId` | Browse courses and check enrollment |
| Orders (PayPal) | `/student/order` | `POST /create`, `POST /capture` | PayPal Sandbox order creation and capture |
| Enrollments | `/student/courses-bought` | `GET /get/:studentId` | Retrieve courses owned by a student |
| Progress | `/student/course-progress` | `GET /get/:userId/:courseId`, `POST /mark-lecture-viewed`, `POST /reset-progress` | Track and reset lecture completion |

---

## Local Setup

### 1. Clone the repository
```bash
git clone https://github.com/Chouhan1m/lms.git
cd lms
```

### 2. Backend setup (`server/`)
```bash
cd server
npm install
cp .env.example .env
```
Fill in `server/.env` with your MongoDB URI, `JWT_SECRET`, Cloudinary credentials, and PayPal Sandbox credentials, then run:
```bash
npm run dev
```

### 3. Frontend setup (`client/`)
```bash
cd client
npm install
cp .env.example .env
```
Ensure `VITE_BACKEND_URI=http://localhost:5000` (matching your backend port), then start Vite:
```bash
npm run dev
```
