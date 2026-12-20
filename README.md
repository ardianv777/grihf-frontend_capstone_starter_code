# Medical Appointment Booking (StayHealthy)

**Medical Appointment Booking** is the front-end capstone project for **StayHealthy**, a non-profit digital healthcare platform designed to help patients in remote and underserved areas connect with doctors anytime and from anywhere.

## Project Overview
- **Project Name:** Medical Appointment Booking (StayHealthy)
- **Objective:** Enable patients to search doctors by specialty, book scheduled or instant online consultations, receive app-wide appointment notifications, submit doctor reviews, manage profiles, and access medical reports.
- **Tech Stack:** React.js, Vite, HTML5, CSS3, React Router, and Express.js authentication API.

## Setup Instructions

### 1. Clone the repository
```bash
git clone https://github.com/ardianv777/grihf-frontend_capstone_starter_code.git
cd grihf-frontend_capstone_starter_code
```

### 2. Install & run the back-end authentication server
```bash
cd server
npm install
node index.js
```

### 3. Install & run the front-end React application
```bash
cd ..
npm install
npm run dev
```

### 4. Build for production
```bash
npm run build
```
The production build is created inside the `server/build` directory.

## Key Pages & Features
- Navigation Bar (`Home`, `Appointments`, `Instant Consultation`, `Reviews`, `Sign Up`, `Login`, `Logout`)
- User Registration & Authentication (`/api/auth/register`, `/api/auth/login`)
- Doctor Search & Appointment Booking with Cancel Appointment logic
- Instant Consultation Booking (`Name` and `Phone Number`)
- App-Wide Appointment Notification Banner
- Reviews & Ratings Form (disabled after submission)
- Profile Card & Edit Form
- Downloadable Patient Report (`patient_report.pdf`)
