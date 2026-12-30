# Smart Hostel Management System

A full-stack MERN (MongoDB, Express, React, Node.js) application for managing hostel accommodations, with separate portals for Students and Administrators. It is containerized with Docker and deployed on AWS using a CI/CD pipeline.

**Live URL:** https://d2thkxo6su502p.cloudfront.net

## Features

### Landing Page
- Modern responsive design
- Hero section with call-to-action buttons
- Features showcase
- Hostel rules and regulations
- Room facilities information
- Contact form
- Footer with quick links

### Student Features
- Submit hostel application
- View application status
- Access assigned room details
- View personal profile
- View hostel rules and facilities

### Admin Features
- Dashboard with statistics
- Review and manage student applications
- Approve/reject applications with room assignment
- Create and manage rooms
- View approved students list
- Room occupancy tracking

## Technology Stack

**Backend:** Node.js, Express.js, MongoDB with Mongoose, JWT authentication, bcrypt

**Frontend:** React.js with Vite, React Router DOM, Tailwind CSS, Axios, React Icons

**DevOps and Cloud:** Docker, GitHub Actions, Amazon ECR, Amazon ECS, Application Load Balancer, Amazon CloudFront, AWS Secrets Manager

## AWS Architecture

```
User
  │ HTTPS
  ▼
Amazon CloudFront
  │ HTTP
  ▼
Application Load Balancer (shms-alb)
  ├── /api/*, /uploads/*, /socket.io/*  ──► Backend (Amazon ECS)
  └── everything else                   ──► Frontend
```

Region: `ap-southeast-2` (Sydney)

### CloudFront Behaviors

All behaviors use the ALB as origin and redirect HTTP to HTTPS.

| Path | Cache policy | Origin request policy |
|------|--------------|-----------------------|
| `/api/*` | CachingDisabled | AllViewer |
| `/uploads/*` | CachingDisabled | AllViewer |
| `/socket.io/*` | CachingDisabled | AllViewer |
| Default (`*`) | CachingOptimized | None |

## CI/CD Pipeline

The backend is deployed automatically with GitHub Actions when code is pushed:

1. Check out the code
2. Configure AWS credentials
3. Log in to Amazon ECR
4. Build the Docker image and push it to ECR
5. Download the current ECS task definition
6. Insert the new image into the task definition
7. Deploy to Amazon ECS

AWS credentials are used by the workflow and must never be committed to the repository.

## Project Structure

```
SHMS/
├── .github/workflows/         # CI/CD pipeline
├── backend/
│   ├── config/db.js           # Database configuration
│   ├── controllers/           # auth, application, room, student
│   ├── middleware/auth.js     # JWT middleware
│   ├── models/                # User, Room, StudentApplication
│   ├── routes/                # auth, application, room, student
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── layouts/           # Main, Admin, Student
│   │   ├── pages/             # Landing, Login, Apply, admin/, student/
│   │   ├── services/api.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   └── vite.config.js
└── README.md
```

## Local Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or MongoDB Atlas)

### 1. Clone the repository
```bash
git clone https://github.com/Nadeem4054/SHMS.git
cd SHMS
```

### 2. Backend
```bash
cd backend
npm install
```

Create a `.env` file in the `backend` directory:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/smart-hostel
JWT_SECRET=your-secret-key-here
```

```bash
npm run dev
```

The backend runs on http://localhost:5000

### 3. Frontend
In a new terminal:
```bash
cd frontend
npm install
npm run dev
```

The frontend runs on http://localhost:3000

### 4. Create the Initial Admin User
```bash
curl -X POST http://localhost:5000/api/auth/setup-admin \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Admin User",
    "email": "admin@example.com",
    "password": "<choose-a-strong-password>"
  }'
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user
- `POST /api/auth/setup-admin` - Create initial admin

### Applications
- `POST /api/apply` - Submit student application
- `GET /api/admin/applications` - Get all applications (Admin)
- `PUT /api/admin/approve/:id` - Approve application (Admin)
- `PUT /api/admin/reject/:id` - Reject application (Admin)
- `GET /api/admin/approved-students` - Get approved students (Admin)

### Rooms
- `POST /api/admin/rooms` - Create room (Admin)
- `GET /api/rooms` - Get all rooms
- `GET /api/rooms/available` - Get available rooms

### Student
- `GET /api/student/my-room` - Get student's room
- `GET /api/student/profile` - Get student profile

## Usage Guide

### Students
1. Click "Apply Now" on the landing page
2. Fill out and submit the application form
3. Wait for admin approval
4. Once approved, log in to view your assigned room

### Administrators
1. Log in with admin credentials
2. Review pending applications under "Student Applications"
3. Approve (and assign a room) or reject each application
4. Add or manage rooms under "Rooms"
5. View assignments under "Approved Students"

## Application Status Flow
1. **Pending** - Submitted, awaiting review
2. **Approved** - Room assigned and user account created
3. **Rejected** - Application rejected

## Security Features
- HTTPS between users and CloudFront
- JWT-based authentication (tokens expire after 30 days)
- Protected routes and role-based access control
- Password hashing with bcrypt

## Troubleshooting

| Problem | What to check |
|---------|---------------|
| MongoDB connection error | MongoDB is running and `MONGODB_URI` is correct |
| CORS error | The frontend origin is allowed in `backend/server.js` |
| 502 / 504 on CloudFront | ALB origin protocol is HTTP only; ECS tasks are healthy |
| 403 / 405 on login | `/api/*` behavior allows all HTTP methods |
| Old version of the site | Create a CloudFront invalidation for `/*` |
| Login fails for a student | The application must be approved first |

## License

Developed and deployed by **Nadeem** ([@Nadeem4054](https://github.com/Nadeem4054)).

Copyright © 2026 Nadeem. This project is created for educational purposes.
