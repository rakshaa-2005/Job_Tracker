# JobTrack — Job Application Tracker (MERN Stack)

A full-stack, beginner-friendly **Job Application Tracker** built with **MongoDB, Express.js, React.js, and Node.js**. Track every job application in one organized workspace with live dashboard statistics, dynamic search, status filtering, form validation, detail views, and confirmation-protected deletion.

---

## Table of Contents

- [Project Description](#project-description)
- [Problem Statement](#problem-statement)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Project Folder Structure](#project-folder-structure)
- [Application Architecture](#application-architecture)
- [MongoDB Database Structure](#mongodb-database-structure)
- [API Endpoint Documentation](#api-endpoint-documentation)
- [Installation Instructions](#installation-instructions)
- [Environment Variable Configuration](#environment-variable-configuration)
- [Running the Application](#running-the-application)
- [Screenshots](#screenshots)
- [Testing Information](#testing-information)
- [Known Limitations](#known-limitations)
- [Code0 AI Development Experience](#code0-ai-development-experience)

---

## Project Description

**JobTrack** gives job seekers a clean, responsive dashboard to record, monitor, and update their job applications from initial submission through interview scheduling and final outcome. All records and dashboard statistics are fetched dynamically from **MongoDB** through a validated **Express.js REST API** — with no hardcoded mock data.

---

## Problem Statement

Job seekers applying across multiple portals (company career pages, LinkedIn, referrals, job boards) often scatter application details across spreadsheets, notes apps, and email threads. This makes it hard to remember which roles were applied for, when interviews are scheduled, what notes were taken during recruiter calls, and how the overall pipeline is performing.

JobTrack solves this by centralizing every application in a single database-backed web application with instant search, status filtering, and real-time pipeline counts.

---

## Features

- **Dynamic Dashboard**: Displays 6 live statistics calculated via MongoDB aggregation (`Total Applications`, `Applied`, `In Progress`, `Interviews Scheduled`, `Selected`, `Rejected`), a visual pipeline breakdown bar, and the 5 most recently dated applications. Clicking any stat card jumps straight to the filtered Applications view.
- **Add Job Application**: Dedicated form with client-side and server-side validation for required fields, URL format checks, and character limits.
- **View Applications**: Clean, responsive table displaying company name, job role, location, application date, semantic status badge, and quick action icons (`View`, `Edit`, `Delete`).
- **Application Detail Modal**: Opens the full record including job description, clickable posting URL, notes, application date, and last updated timestamp.
- **Edit Application**: Retrieves existing data from MongoDB via `GET /api/applications/:id`, pre-populates the shared form component, and saves changes via `PUT /api/applications/:id`.
- **Delete with Confirmation**: Opens a custom confirmation modal before issuing `DELETE /api/applications/:id`, preventing accidental removals.
- **Dynamic Search**: Debounced search (250 ms) that queries MongoDB by **company name** or **job role** (case-insensitive, regex-escaped for safety).
- **Status Filtering**: Filter dropdown covering `All Applications`, `Applied`, `In Progress`, `Interview Scheduled`, `Selected`, and `Rejected`, synchronized with URL query parameters.
- **Resilient Error Handling & Feedback**: Loading spinners, clear empty states (separating "no applications yet" from "no matching search results"), inline validation messages, retry banners on API failures, and auto-dismissing bottom-right success/error toast notifications.
- **Responsive Design**: Collapsible dark slate-navy sidebar drawer on mobile and fluid layouts for desktop, tablet, and phone screens.

---

## Technologies Used

| Layer | Technology |
| --- | --- |
| **Frontend** | React.js 18, Vite 6, JavaScript (ES6+), HTML5, Vanilla CSS, Axios, React Router 7 |
| **Backend** | Node.js, Express.js 4, CORS, dotenv |
| **Database** | MongoDB 7, Mongoose 8 |
| **Tools** | Visual Studio Code, Git & GitHub, Docker (optional local MongoDB), Code0 VS Code Extension |

---

## Project Folder Structure

```text
job-application-tracker/
├── backend/
│   ├── config/
│   │   └── db.js                      # Mongoose MongoDB connection handler
│   ├── controllers/
│   │   └── applicationController.js   # Business logic & MongoDB aggregation
│   ├── middleware/
│   │   ├── errorHandler.js            # 404 & centralized error middleware
│   │   └── validateApplication.js     # ObjectId & request body validation
│   ├── models/
│   │   └── Application.js             # Mongoose schema -> "applications" collection
│   ├── routes/
│   │   └── applicationRoutes.js       # Express REST routes (/stats registered before /:id)
│   ├── .env.example                   # Sample backend environment variables
│   ├── package.json
│   └── server.js                      # Express app entry point
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ApplicationForm.jsx    # Shared form for Add & Edit pages
│   │   │   ├── ApplicationModal.jsx   # Read-only detail view modal
│   │   │   ├── ApplicationTable.jsx   # Reusable table + empty state
│   │   │   ├── ConfirmModal.jsx       # Reusable delete confirmation dialog
│   │   │   ├── Loader.jsx             # Accessible loading spinner
│   │   │   ├── Notification.jsx       # Auto-dismissing toast notification
│   │   │   ├── Sidebar.jsx            # Responsive navigation sidebar
│   │   │   ├── StatCard.jsx           # Clickable dashboard KPI card
│   │   │   └── StatusBadge.jsx        # Semantic status pill badge
│   │   ├── pages/
│   │   │   ├── AddApplicationPage.jsx
│   │   │   ├── ApplicationsPage.jsx
│   │   │   ├── DashboardPage.jsx
│   │   │   └── EditApplicationPage.jsx
│   │   ├── services/
│   │   │   └── applicationService.js  # Axios client & API methods
│   │   ├── styles/
│   │   │   └── index.css              # Vanilla CSS design system & responsive rules
│   │   ├── utils/
│   │   │   └── constants.js           # Allowed statuses & date formatting helpers
│   │   ├── App.jsx                    # React Router routes & layout shell
│   │   └── main.jsx                   # React DOM root
│   ├── .env.example                   # Sample frontend environment variables
│   ├── index.html
│   ├── package.json
│   └── vite.config.js                 # Dev server & /api proxy to backend
├── docs/
│   └── screenshots/                   # Verified application screenshots
├── .gitignore
├── docker-compose.yml                 # Optional local MongoDB 7 setup
└── README.md
```

---

## Application Architecture

```text
┌───────────────────────────┐        HTTP / JSON (Axios)       ┌──────────────────────────────┐
│     React.js Frontend     │  ─────────────────────────────▶  │     Express.js REST API      │
│  (Vite dev server :5173)  │   /api proxied to :5000 locally  │         (Port :5000)         │
│                           │  ◀─────────────────────────────  │                              │
│  Pages -> Components ->   │                                  │  Routes -> Validation ->     │
│  applicationService.js    │                                  │  Controllers -> ErrorHandler │
└───────────────────────────┘                                  └──────────────┬───────────────┘
                                                                              │
                                                                         Mongoose ODM
                                                                              │
                                                                              ▼
                                                               ┌──────────────────────────────┐
                                                               │       MongoDB Database       │
                                                               │   Collection: applications   │
                                                               └──────────────────────────────┘
```

- **Why `/stats` is defined before `/:id`**: In `backend/routes/applicationRoutes.js`, `router.get('/stats', ...)` is declared before `router.route('/:id')`. Otherwise, Express would match `"stats"` as an `:id` parameter and fail ObjectId validation.
- **Dev proxy for local simplicity**: `frontend/vite.config.js` proxies `/api` requests from `http://localhost:5173` (or `http://127.0.0.1:5173`) to `http://127.0.0.1:5000`, keeping local requests same-origin while backend CORS remains properly configured with trailing-slash normalization for separate deployments.

---

## MongoDB Database Structure

- **Database**: `job_tracker` (configurable via `MONGO_URI`)
- **Collection**: `applications`

| Field | Type | Required | Default | Constraints / Notes |
| --- | --- | --- | --- | --- |
| `_id` | `ObjectId` | Auto | Generated | MongoDB primary key |
| `companyName` | `String` | Yes | — | Trimmed, max 120 chars |
| `jobRole` | `String` | Yes | — | Trimmed, max 120 chars |
| `location` | `String` | No | `"Not specified"` | Trimmed, max 120 chars |
| `applicationDate` | `Date` | Yes | `Date.now` | Stored as ISO Date |
| `status` | `String` | Yes | `"Applied"` | Enum: `Applied`, `In Progress`, `Interview Scheduled`, `Selected`, `Rejected` |
| `jobDescription` | `String` | No | `""` | Trimmed, max 5000 chars |
| `jobUrl` | `String` | No | `""` | Validated `http://` or `https://` URL when provided |
| `notes` | `String` | No | `""` | Trimmed, max 3000 chars |
| `createdAt` | `Date` | Auto | Managed | Added by Mongoose `timestamps: true` |
| `updatedAt` | `Date` | Auto | Managed | Updated automatically on save/update |

Indexes are created on `{ companyName: 1, jobRole: 1 }`, `{ status: 1 }`, and `{ applicationDate: -1 }`.

---

## API Endpoint Documentation

Base URL: `http://localhost:5000/api`

| Method | Endpoint | Description | Success Status |
| --- | --- | --- | --- |
| `GET` | `/api/health` | Check if API server is running | `200 OK` |
| `GET` | `/api/applications/stats` | Get dynamic dashboard counts via MongoDB aggregation | `200 OK` |
| `GET` | `/api/applications` | Get all applications (supports `?search=` and `?status=`) | `200 OK` |
| `GET` | `/api/applications/:id` | Get a single application by MongoDB ObjectId | `200 OK` |
| `POST` | `/api/applications` | Create a new job application | `201 Created` |
| `PUT` | `/api/applications/:id` | Update an existing job application | `200 OK` |
| `DELETE` | `/api/applications/:id` | Delete a job application | `200 OK` |

### Error Status Codes

- `400 Bad Request`: Empty/invalid form fields (includes field-level `errors` map), malformed JSON, invalid status filter, or invalid MongoDB ObjectId format.
- `403 Forbidden`: Request blocked by CORS policy.
- `404 Not Found`: Application ID does not exist or route does not exist.
- `500 Internal Server Error`: Unexpected server/database error (internal stack traces are not exposed to clients).

### Sample Responses

**`GET /api/applications/stats`**
```json
{
  "success": true,
  "message": "Dashboard statistics retrieved successfully.",
  "data": {
    "total": 5,
    "applied": 1,
    "inProgress": 1,
    "interviewScheduled": 1,
    "selected": 1,
    "rejected": 1
  }
}
```

**`POST /api/applications` (Request Body)**
```json
{
  "companyName": "Razorpay",
  "jobRole": "Full Stack Developer",
  "location": "Bengaluru, India",
  "applicationDate": "2026-12-28",
  "status": "Interview Scheduled",
  "jobUrl": "https://razorpay.com/jobs/full-stack-developer",
  "jobDescription": "Build payment dashboard features using React, Node.js, Express, and MongoDB.",
  "notes": "Technical round scheduled for Jan 5, 2027."
}
```

**`POST /api/applications` (400 Validation Error)**
```json
{
  "success": false,
  "message": "Validation failed. Please review the highlighted fields.",
  "errors": {
    "companyName": "Company name is required.",
    "jobRole": "Job role is required."
  }
}
```

---

## Installation Instructions

### Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- **MongoDB** (choose one: local MongoDB Community Server, MongoDB Atlas cloud URI, or Docker)

### 1. Clone the repository

```bash
git clone <your-github-repo-url>
cd job-application-tracker
```

### 2. Install backend dependencies

```bash
cd backend
npm install
```

### 3. Install frontend dependencies

```bash
cd ../frontend
npm install
```

---

## Environment Variable Configuration

### Backend (`backend/.env`)

Copy `backend/.env.example` to `backend/.env` and update values for your environment:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/job_tracker
CLIENT_URL=http://localhost:5173,http://127.0.0.1:5173
NODE_ENV=development
```

> Never commit your `.env` file or real MongoDB Atlas credentials to GitHub. `.env` is already excluded via `.gitignore`.

### Frontend (`frontend/.env`)

Copy `frontend/.env.example` to `frontend/.env`:

```env
VITE_API_BASE_URL=/api
```

In production (when frontend and backend are hosted on separate domains), set `VITE_API_BASE_URL` to your deployed backend URL (e.g., `https://your-api.example.com/api`) and include your frontend domain in the backend's `CLIENT_URL`.

---

## Running the Application

### 1. Start MongoDB

If using Docker (recommended for quick local setup):

```bash
docker compose up -d
```

Alternatively, start your locally installed `mongod` service or use a MongoDB Atlas connection string in `backend/.env`.

### 2. Start the Backend Server

```bash
cd backend
npm run dev    # Uses nodemon for auto-restart (or "npm start" for production)
```

Expected output:
```text
MongoDB connected: 127.0.0.1/job_tracker
Server running on http://localhost:5000 (development)
```

### 3. Start the Frontend Dev Server

Open a second terminal:

```bash
cd frontend
npm run dev
```

Open **`http://localhost:5173`** in your browser.

---

## Screenshots

### Dashboard
![Dashboard showing live MongoDB statistics, pipeline breakdown bar, and recent applications](docs/screenshots/dashboard.png)

### Applications Table
![Applications page with dynamic search bar, status filter dropdown, and action icons](docs/screenshots/applications.png)

### Add Application Form (with Validation)
![Add Application form showing inline client-side validation feedback](docs/screenshots/add-application.png)

### Application Details Modal
![Application details modal showing full job description, URL, and personal notes](docs/screenshots/application-details-modal.png)

### Delete Confirmation Modal
![Delete confirmation dialog protecting against accidental deletion](docs/screenshots/delete-confirmation-modal.png)

---

## Testing Information

### Backend API & Database Verification

All 15 automated API test checks passed against live MongoDB 7 (`job_tracker.applications`):

| # | Test Case | Expected | Result |
| --- | --- | --- | --- |
| 1 | `GET /api/health` | `200 OK` | Pass |
| 2 | `GET /api/applications/stats` (empty DB) | `200 OK`, all counts `0` | Pass |
| 3 | `POST /api/applications` with invalid fields | `400 Bad Request` + field `errors` | Pass |
| 4 | Invalid ObjectId on `GET`, `PUT`, `DELETE` | `400 Bad Request` | Pass |
| 5 | Nonexistent valid ObjectId on `GET`, `PUT`, `DELETE` | `404 Not Found` | Pass |
| 6 | `POST /api/applications` (6 records across all statuses) | `201 Created` | Pass |
| 7 | `GET /api/applications` | `200 OK`, count `6` | Pass |
| 8 | `GET /api/applications/:id` | `200 OK`, exact matching record | Pass |
| 9 | Dynamic search (`?search=razorpay`, `?search=MERN`, empty) | `200 OK`, filtered count (`1`, `1`, `0`) | Pass |
| 10 | Status filter (`?status=Interview Scheduled`, invalid status) | `200 OK` (`1`), `400 Bad Request` | Pass |
| 11 | `PUT /api/applications/:id` | `200 OK`, updated fields persisted | Pass |
| 12 | `DELETE /api/applications/:id` + confirm `GET` | `200 OK`, then `404 Not Found` | Pass |
| 13 | `GET /api/applications/stats` (populated DB) | `200 OK`, total `5` (1 per status) | Pass |
| 14 | Malformed JSON body on `POST` | `400 Bad Request` | Pass |
| 15 | Unknown route | `404 Not Found` | Pass |

MongoDB collection verification via `mongosh` confirmed the collection name is `applications` and documents store `_id`, `companyName`, `jobRole`, `location`, `applicationDate`, `status`, `jobDescription`, `jobUrl`, `notes`, `createdAt`, and `updatedAt`.

### End-to-End Frontend UI Verification

Tested in a real browser (`1280×800`) against the live Express backend and MongoDB database with **0 console errors** and **0 failed network requests**:

1. Dashboard loads all 6 dynamic stats, pipeline breakdown bar, and 5 recent applications.
2. Applications page renders all records with search bar and status filter dropdown.
3. Dynamic search matches company names (`Razorpay`), shows empty search state (`NoSuchCompanyXYZ`), and resets cleanly.
4. Status dropdown filters accurately (`Interview Scheduled`) and restores all rows (`All Applications`).
5. Add Application form validates empty required fields inline; sidebar highlights only `Add Application`.
6. Creating `Postman Labs` persists to MongoDB, triggers success toast, and increments table count to 6.
7. Detail modal displays all saved fields including clickable job URL, description, and notes.
8. Editing `Postman Labs` updates status to `Interview Scheduled` and appends notes in MongoDB.
9. Deleting `Postman Labs` prompts confirmation modal, deletes from MongoDB on confirm, and restores count to 5.
10. Returning to Dashboard reflects restored live MongoDB statistics (`Total = 5`, 1 per status).

---

## Known Limitations

- **Single-user workspace**: Intentionally omits user authentication/accounts to stay focused on core MERN CRUD, search, filtering, and aggregation workflows.
- **No pagination yet**: All matching applications are returned in one table. For very large datasets (hundreds/thousands of applications), server-side pagination (`?page=&limit=`) would be the next natural improvement.
- **No file attachments**: Resumes and cover letters are not uploaded; users can store links or notes instead.
- **No automated test runner configured**: Verification was performed via Node HTTP test script and end-to-end browser testing rather than Jest/Supertest or Playwright suites.

---

## Code0 AI Development Experience

| # | Development Activity | What Code0 Helped With | What I Independently Verified | Final Outcome |
| --- | --- | --- | --- | --- |
| 1 | Backend Input Validation Review | Prompted Code0 to review `backend/middleware/validateApplication.js` for edge cases and triggered its Security Reviewer agent. | Manually checked `validateApplication.js` validation rules and tested the API locally on `http://localhost:5000` with MongoDB Atlas. | Confirmed validation blocks bad requests and saves valid entries to `test.applications`. |
#   J o b _ T r a c k e r  
 