# Timetable Buddy

**Timetable Buddy** — A full-stack web application for students and faculty to manage lecture schedules easily.

---

## 🚀 Tech Stack

### Backend

* Node.js 18+
* Express.js 4.18+
* MongoDB 7.0
* Mongoose 8.0+
* JWT (Authentication & Authorization)
* bcryptjs (Password hashing)
* Joi (Data validation)
* Helmet (Security headers)
* Morgan (HTTP request logging)
* CORS (Cross-origin resource sharing)
* Rate Limiting (API protection)
* Compression (Response compression)

### Frontend

* React 18.3+
* TypeScript 5.5+
* Vite 5.4+
* Tailwind CSS 3.4+
* React Router 6.20+
* Axios 1.6+
* Lucide React 0.344+
* React Hook Form 7.48+
* Zod 3.22+
* React Hot Toast 2.4+
* Date-fns 2.30+

---

## 📁 Project Structure

```text
LSP-6/
├── project/
│   ├── backend/
│   │   ├── src/
│   │   │   ├── controllers/
│   │   │   ├── middleware/
│   │   │   ├── models/
│   │   │   ├── routes/
│   │   │   ├── utils/
│   │   │   ├── __tests__/
│   │   │   └── server.js
│   │   ├── package.json
│   │   └── package-lock.json
│   ├── frontend/
│   │   ├── src/
│   │   │   ├── components/
│   │   │   ├── contexts/
│   │   │   ├── pages/
│   │   │   ├── utils/
│   │   │   ├── App.tsx
│   │   │   ├── main.tsx
│   │   │   └── index.css
│   │   ├── package.json
│   │   └── package-lock.json
│   ├── docker/
│   │   └── mongo-init.js
│   ├── docker-compose.yml
│   ├── Dockerfile.backend
│   ├── Dockerfile.frontend
│   ├── package.json
│   ├── package-lock.json
│   └── README.md
```

---

## ✨ Features

### 🎓 Student Features

* Browse lecture slots with filters
* Enroll and manage waitlists
* Weekly timetable view
* Profile management
* Real-time notifications

### 👨‍🏫 Faculty Features

* Create and manage lecture slots
* Track enrolled students
* Dashboard analytics
* Schedule management
* Capacity control

### 🔐 Authentication & Security

* JWT-based authentication
* Role-based access control
* Secure password hashing
* Rate limiting
* Secure CORS configuration

### 🎨 User Experience

* Responsive design
* Modern UI
* Toast notifications
* Client & server validation
* Smooth loading states

---

## 🛠️ Development Setup

### Prerequisites

* Node.js v18+
* npm v9+
* MongoDB (local or Atlas)
* Docker & Docker Compose (optional)

---

## 🗄️ Database Setup & Recovery

This project uses MongoDB. If the database or collections are deleted, 
the project can be restored by following these steps.

### Option 1: MongoDB Atlas (Recommended)

1. Create a new database in MongoDB Atlas
2. Copy the connection string
3. Update `backend/.env`

```env
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/college_scheduling
```

4. Restart backend server
5. Collections will be auto-created when API requests are made
Note: MongoDB collections are created automatically using Mongoose schemas.

## ⚙️ Environment Variables

### Backend (`backend/.env`)

```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/college_scheduling
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=7d
ALLOWED_ORIGINS=http://localhost:5173
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

### Frontend (`frontend/.env`)

```env
VITE_API_URL=http://localhost:5000/api
```

---

## ▶️ Running the Project

```bash
npm install
npm run dev
```

* Backend: [http://localhost:5000](http://localhost:5000)
* Frontend: [http://localhost:5173](http://localhost:5173)

---

## 🐳 Docker Setup

```bash
docker-compose up -d
docker-compose logs -f
docker-compose down
```

---

## 🌐 API Endpoints (Sample)

### Authentication

* POST `/api/auth/register`
* POST `/api/auth/login`
* GET `/api/auth/me`

### Courses

* GET `/api/courses`
* POST `/api/courses`
* PUT `/api/courses/:id`
* DELETE `/api/courses/:id`

### Lecture Slots

* GET `/api/lecture-slots`
* POST `/api/lecture-slots`
* PUT `/api/lecture-slots/:id`
* DELETE `/api/lecture-slots/:id`

---

## 🚀 Deployment

```bash
npm run build
npm run start
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push and open a Pull Request

---

## 📝 License

MIT License

---

## 📞 Support

Create an issue or contact the project maintainer.
