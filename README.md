# Team Task Manager (Full Stack)

A scalable and feature-rich full-stack team collaboration and task management platform built using the MERN stack (MongoDB, Express.js, React.js, Node.js). This system enables teams to efficiently manage projects, assign tasks, track progress, and collaborate through a secure role-based workflow.


---

# Overview

The Team Task Manager is designed to simplify project coordination and improve productivity within teams. The application provides secure authentication, project management capabilities, task assignment workflows, progress tracking dashboards, and role-based access control for Admins and Members.

The platform supports collaborative task handling where administrators can create projects, manage teams, assign responsibilities, and monitor overall progress, while members can update task statuses and manage their assigned work efficiently.

---

# Features

## Authentication & Security
* Secure User Registration & Login using JWT Authentication
* Password Hashing with Bcrypt
* Protected API Routes
* Role-Based Access Control (RBAC)
* Session Management & Authorization Middleware

---

## Admin Panel
* Create, Edit, and Delete Projects
* Add or Remove Team Members
* Assign Tasks to Specific Users
* Set Task Priorities & Deadlines
* Monitor Team Progress
* Dashboard Analytics
* View Overdue Tasks
* Manage User Roles & Permissions

---

## Member Panel
* View Assigned Projects & Tasks
* Update Task Status (Pending / In Progress / Completed)
* Track Deadlines
* Personal Productivity Dashboard
* Profile Management
* View Team Activity

---

## Dashboard Features
* Task Statistics Overview
* Completed vs Pending Tasks
* Overdue Task Monitoring
* Team Performance Tracking
* Real-Time Progress Updates

---

# Tech Stack

## Frontend
* **React.js** – Component-based frontend architecture
* **React Router DOM** – Dynamic routing and navigation
* **Redux Toolkit / Context API** – State management
* **Tailwind CSS / CSS3** – Responsive UI design
* **Axios** – API communication

---

## Backend
* **Node.js** – Runtime environment
* **Express.js** – Backend framework
* **MongoDB** – NoSQL database
* **Mongoose** – ODM for MongoDB
* **JWT** – Secure authentication
* **Bcrypt.js** – Password hashing
* **Express Validator** – Input validation

---

# Core Functionalities

## Role-Based Access Control (RBAC)

### Admin
* Full project access
* Manage users & teams
* Create & assign tasks
* View analytics and reports

### Member
* Access assigned projects only
* Update personal task status
* View team progress

---

# Database Models

## User Model
* Name
* Email
* Password
* Role
* Assigned Tasks

## Project Model
* Project Name
* Description
* Team Members
* Status
* Deadline

## Task Model
* Task Title
* Description
* Assigned User
* Priority
* Deadline
* Status

---

# Prerequisites

Before running the project locally, ensure you have:

* Node.js (v16 or higher)
* MongoDB Atlas or Local MongoDB
* Git
* npm or yarn

---

# Installation & Setup

## 1. Clone the Repository

```bash
git clone https://github.com/ashukla001122/Team_Task_Manager.git
cd Team_Task_Manager
```

---

# Backend Setup

Navigate to the backend directory:

```bash
cd backend
npm install
```

## Environment Variables

Create a `.env` file inside the backend folder:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
```

---

# Frontend Setup

Navigate to the frontend directory:

```bash
cd ../frontend
npm install
```

---

# Running the Application

## Start Backend Server

```bash
cd backend
npm start
```

## Start Frontend Server

```bash
cd frontend
npm start
```

The frontend will run at:

```bash
http://localhost:3000
```

---

# Project Structure

```bash
├── backend/
│   ├── config/            # Database configuration
│   ├── controllers/       # Business logic
│   ├── middleware/        # Authentication & authorization
│   ├── models/            # Mongoose schemas
│   ├── routes/            # API routes
│   ├── utils/             # Utility functions
│   ├── validations/       # Request validations
│   └── server.js          # Backend entry point
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── api/           # Axios API calls
│       ├── components/    # Reusable components
│       ├── pages/         # Application pages
│       ├── redux/         # State management
│       ├── hooks/         # Custom hooks
│       ├── context/       # Global context
│       ├── layouts/       # Dashboard layouts
│       ├── styles/        # CSS/Tailwind files
│       └── App.js         # Main application component
```

---

# REST API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **POST** | `/api/auth/register` | Register a new user |
| **POST** | `/api/auth/login` | Login user |
| **GET** | `/api/projects` | Get all projects |
| **POST** | `/api/projects/create` | Create new project |
| **PUT** | `/api/projects/:id` | Update project |
| **DELETE** | `/api/projects/:id` | Delete project |
| **POST** | `/api/tasks/create` | Create task |
| **PUT** | `/api/tasks/:id/status` | Update task status |
| **GET** | `/api/tasks/user` | Get assigned tasks |
| **GET** | `/api/dashboard/stats` | Dashboard analytics |

---

# Validations & Security

* Server-side request validation
* Protected API endpoints
* Password encryption
* JWT-based authentication
* Secure role authorization middleware
* MongoDB schema validation

---

# Future Enhancements

* Real-Time Notifications using Socket.IO
* Kanban Board Drag & Drop
* Email Notifications
* File Attachments
* Team Chat System
* Activity Logs
* Dark Mode
* Docker Deployment
* AWS Cloud Deployment
* CI/CD Integration

---

# Deployment

## Suggested Deployment Platforms

### Frontend
* Vercel
* Netlify

### Backend
* Render
* Railway

### Database
* MongoDB Atlas