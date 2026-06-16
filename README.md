# NextGen Alumni Association Platform - Frontend 🎓

The NextGen Alumni Association Platform Frontend is a modern React.js application designed to connect students, alumni, and administrators through mentorship programs, internship opportunities, events, announcements, and community engagement. The application provides role-based dashboards and an intuitive user experience for managing alumni-student interactions.

> ⚠️ This repository contains the frontend application for the platform. The backend API is maintained separately and provides authentication, mentorship, internship, event, and notification services.

---

## 🚀 Overview

The platform helps educational institutions build a thriving alumni ecosystem by enabling:

* Alumni Networking
* Mentorship Programs
* Internship Opportunities
* Event Management
* Announcements & Notifications
* Alumni Discovery & Search
* Role-Based Dashboards
* Secure Authentication & Authorization

The application supports three user roles:

* **Student**
* **Alumni**
* **Admin**

Each role has dedicated dashboards and features tailored to its responsibilities.

---

## ✨ Features

### Authentication

* User Registration
* User Login
* Protected Routes
* JWT-Based Authentication Integration
* Role-Based Access Control

### Student Features

* Student Dashboard
* Student Profile Management
* Browse Internship Opportunities
* Search Alumni Profiles
* Request Mentorship
* Receive Notifications

### Alumni Features

* Alumni Dashboard
* Alumni Profile Management
* Manage Mentorship Requests
* View Incoming Requests
* Post Internship Opportunities
* Participate in Alumni Engagement Activities

### Admin Features

* Admin Dashboard
* Platform Monitoring
* Event Management
* User Oversight

### Mentorship System

* Alumni Search & Filtering
* Mentorship Request Workflow
* Request Management
* Peer Discovery Features

### Platform Features

* Notification Center
* Event Creation & Management
* Internship Opportunity Management
* Responsive User Interface
* Role-Based Navigation

---

## 🛠️ Tech Stack

### Frontend

* React.js
* JavaScript (ES6+)
* React Router DOM
* CSS3

### API Integration

* REST APIs
* JWT Authentication

### Development Tools

* Vite
* npm

---

## 🏗️ Project Structure

```text
src
├── assets
│   └── react.svg
│
├── components
│   ├── EventModal.jsx
│   ├── NotificationDropdown.jsx
│   ├── ProtectedRoute.jsx
│   │
│   └── Mentorship
│       ├── AlumniGrid.jsx
│       ├── AlumniIncomingSidebar.jsx
│       ├── AlumniSearchFilter.jsx
│       ├── MentorshipSidebar.jsx
│       ├── PeerSearchWidget.jsx
│       ├── RequestDetailCard.jsx
│       └── RequestModal.jsx
│
├── pages
│   ├── Home.jsx
│   ├── Login.jsx
│   ├── Register.jsx
│   │
│   ├── StudentDashboard.jsx
│   ├── StudentProfile.jsx
│   ├── StudentInternships.jsx
│   │
│   ├── AlumniDashboard.jsx
│   ├── AlumniProfile.jsx
│   ├── AlumniMentorshipPage.jsx
│   │
│   ├── AdminDashboard.jsx
│   ├── CreateEvent.jsx
│   └── PostInternship.jsx
│
├── App.jsx
├── App.css
├── index.css
└── main.jsx
```

---

## 📱 Core Modules

### Authentication Module

* User Registration
* User Login
* Protected Routes
* Session-Based Access Control

### Student Portal

* Student Dashboard
* Student Profile Management
* Internship Discovery
* Mentorship Requests

### Alumni Portal

* Alumni Dashboard
* Alumni Profile Management
* Mentorship Request Handling
* Internship Posting

### Admin Portal

* Admin Dashboard
* Event Creation & Management
* Platform Monitoring

### Mentorship Module

* Alumni Discovery
* Alumni Search & Filtering
* Mentorship Requests
* Request Tracking & Management

### Notification Module

* Notification Dropdown
* User Notifications
* Platform Updates

---

## 👥 User Workflows

### Student Workflow

1. Register or log in.
2. Complete student profile.
3. Search and filter alumni profiles.
4. Send mentorship requests.
5. Browse internship opportunities.
6. Receive notifications and updates.

### Alumni Workflow

1. Register or log in.
2. Manage alumni profile.
3. Review mentorship requests.
4. Accept or reject mentorship requests.
5. Post internship opportunities.
6. Engage with students and the alumni network.

### Admin Workflow

1. Manage platform activities.
2. Create and manage events.
3. Monitor platform engagement.
4. Oversee overall system operations.

---

## 🔐 Security Features

* Protected Routes
* JWT Authentication Integration
* Role-Based Access Control
* Secure API Communication
* Authentication-Based Navigation

---

## 🌐 Backend Integration

The frontend communicates with a Spring Boot backend that provides:

* Authentication & Authorization
* Mentorship Management
* Internship Management
* Event Management
* Notification Services
* User Management

---

## ▶️ Running Locally

### Clone Repository

```bash
git clone https://github.com/Amit1374/nextgen-alumni-frontend.git
```

### Navigate to Project

```bash
cd nextgen-alumni-frontend
```

### Install Dependencies

```bash
npm install
```

### Start Development Server

```bash
npm run dev
```

Application will start on:

```text
http://localhost:5173
```

---

## 🚀 Future Enhancements

* Real-Time Notifications
* Real-Time Chat & Messaging
* Alumni Networking Feed
* Advanced Dashboard Analytics
* Event Registration System
* Resume Sharing & Career Resources
* Dark Mode Support
* Mobile App Integration

---

## 👨‍💻 Author

**Amit Vishwakarma**

* GitHub: https://github.com/Amit1374
* LinkedIn: https://www.linkedin.com/in/amit-vishwakarma-7154b8331
* Portfolio: https://amit-vishwakarma.vercel.app/
* Email: [amitvishwakarma0137@gmail.com](mailto:amitvishwakarma0137@gmail.com)

---

## ⭐ Support

If you found this project useful, consider:

* Starring the repository
* Sharing it with fellow developers
* Reporting issues and bugs
* Suggesting improvements and new features

Your feedback and contributions are always appreciated.

---

⭐ If you like this project, don't forget to star the repository!
