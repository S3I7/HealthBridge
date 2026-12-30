# HealthBridge

HealthBridge is a doctor appointment booking platform that connects patients, doctors, and administrators in one web application. Patients can find doctors and book appointments, doctors can manage their schedules, and admins can review doctor applications and oversee the platform.

## Features

### For Patients

- Create an account and log in securely.
- Browse the list of available doctors by specialisation, experience, and fees.
- Book an appointment with a preferred doctor by choosing a date and time.
- View all booked appointments and their status (Pending or Completed).
- Update profile details and profile picture.
- Receive notifications for appointment bookings, completions, and doctor application updates.
- Send queries through the contact form.
- Apply to join the platform as a doctor.

### For Doctors

- View appointments booked by patients.
- Mark appointments as completed.
- Receive notifications when a patient books or completes an appointment.

### For Administrators

- View and manage all registered users.
- Review doctor applications and approve or reject them.
- View all registered doctors and remove a doctor when needed.
- View all appointments across the platform and mark them as completed.

## Tech Stack

- **Frontend:** React, Redux Toolkit, React Router, Axios, React Hot Toast
- **Backend:** Node.js, Express.js
- **Database:** MongoDB with Mongoose
- **Authentication:** JSON Web Tokens (JWT) and bcrypt
- **File Uploads:** Cloudinary
- **Contact Form:** Formspree

## Getting Started

### Prerequisites

- Node.js and npm installed
- A MongoDB database (local or MongoDB Atlas)
- A Cloudinary account for profile image uploads
- A Formspree form endpoint for the contact page

### 1. Clone the repository

```bash
git clone https://github.com/S3I7/HealthBridge.git
cd HealthBridge
```

### 2. Install dependencies

Install backend dependencies from the project root:

```bash
npm install
```

Install frontend dependencies:

```bash
cd client
npm install
```

### 3. Configure environment variables

Copy `.env.example` to `.env` in the project root and fill in the values:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Copy `client/.env.example` to `client/.env` and fill in the values:

```env
REACT_APP_SERVER_DOMAIN=http://localhost:5000/api
REACT_APP_CLOUDINARY_BASE_URL=https://api.cloudinary.com/v1_1/<your_cloud_name>/image/upload
REACT_APP_CLOUDINARY_CLOUD_NAME=your_cloud_name
REACT_APP_CLOUDINARY_PRESET=your_unsigned_upload_preset
REACT_FORMIK_SECRET=your_formspree_form_id
```

### 4. Run the app

Start the backend from the project root:

```bash
npm start
```

In a second terminal, start the frontend:

```bash
cd client
npm start
```

The app will be available at `http://localhost:3000`. The backend runs on `http://localhost:5000` by default.

## Creating an Admin Account

1. Register a normal account on the website.
2. Open your MongoDB database and find the user in the `users` collection.
3. Change the `isAdmin` field to `true`.
4. Log out and log in again. The admin dashboard will now be available.

## Project Structure

```text
HealthBridge/
├── client/                  # React frontend
│   ├── public/
│   └── src/
│       ├── components/      # Reusable UI components
│       ├── helper/          # API and image helpers
│       ├── middleware/      # Route guards for protected pages
│       ├── pages/           # Page components
│       ├── redux/           # Redux store and reducers
│       └── styles/          # CSS styles
├── controllers/             # Backend request handlers
├── db/                      # MongoDB connection
├── middleware/              # JWT authentication middleware
├── models/                  # Mongoose schemas
├── routes/                  # Express API routes
├── .env.example
├── package.json
└── server.js
```

## API Overview

All API routes are prefixed with `/api`.

| Route | Description |
| --- | --- |
| `/api/user` | Register, login, profile updates, and user management |
| `/api/doctor` | List doctors, apply as a doctor, approve or reject applications |
| `/api/appointment` | Book appointments and update their status |
| `/api/notification` | Fetch user notifications |

Most routes require an `Authorization: Bearer <token>` header.
