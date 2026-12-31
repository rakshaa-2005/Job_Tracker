# JobTrack – Job Application Tracker

A full-stack, beginner-friendly **Job Application Tracker** built using the **MERN Stack (MongoDB, Express.js, React.js, and Node.js)**.

JobTrack helps job seekers manage all their job applications in one organized workspace with live dashboard statistics, dynamic search, status filtering, form validation, application details, and confirmation-protected deletion.

---

## Table of Contents

1. [Project Description](#project-description)
2. [Problem Statement](#problem-statement)
3. [Features](#features)
4. [Technologies Used](#technologies-used)
5. [Project Folder Structure](#project-folder-structure)
6. [Application Architecture](#application-architecture)
7. [MongoDB Database Structure](#mongodb-database-structure)
8. [API Endpoint Documentation](#api-endpoint-documentation)
9. [Installation Instructions](#installation-instructions)
10. [Environment Variable Configuration](#environment-variable-configuration)
11. [Running the Application](#running-the-application)
12. [Screenshots](#screenshots)
13. [Testing Information](#testing-information)
14. [Known Limitations](#known-limitations)
15. [Code0 AI Development Experience](#code0-ai-development-experience)

---

## Project Description

**JobTrack** provides a clean and responsive dashboard to record, monitor, and update job applications from initial submission through interview scheduling and final outcomes.

All application records and dashboard statistics are fetched dynamically from **MongoDB** through a validated **Express.js REST API**, without using hardcoded mock data.

---

## Problem Statement

Job seekers applying through multiple platforms, such as company career pages, LinkedIn, referrals, and job portals, often maintain application details across different spreadsheets, notes applications, and email conversations.

This makes it difficult to:

- Keep track of submitted applications.
- Remember interview schedules.
- Monitor application statuses.
- Maintain recruiter communication notes.
- Understand the overall job application progress.

JobTrack solves this problem by centralizing application information in a single database-backed web application with dynamic search, status filtering, and live dashboard statistics.

---

## Features

### 1. Dynamic Dashboard
- Displays six live statistics calculated using MongoDB aggregation:
  - Total Applications
  - Applied
  - In Progress
  - Interviews Scheduled
  - Selected
  - Rejected
- Displays a visual application pipeline breakdown.
- Shows the five most recently dated applications.
- Clicking a statistic card navigates to the corresponding filtered applications view.

### 2. Add Job Application
- Dedicated form to add new job applications.
- Client-side and server-side validation.
- Validates required fields, URL formats, and character limits.

### 3. View Applications
- Responsive table displaying:
  - Company Name
  - Job Role
  - Location
  - Application Date
  - Application Status
  - Available Actions (View, Edit, Delete)

### 4. Application Details Modal
- Displays complete application information.
- Includes job description, clickable job posting URL, personal notes, application date, and last updated timestamp.

### 5. Edit Application
- Retrieves existing application details from MongoDB.
- Automatically populates the shared application form.
- Saves updates using the `PUT /api/applications/:id` endpoint.

### 6. Delete with Confirmation
- Displays a confirmation modal before deleting an application.
- Prevents accidental deletion.
- Deletes the record from MongoDB after confirmation.

### 7. Dynamic Search
- Debounced search with a 250 ms delay.
- Searches by company name or job role.
- Supports case-insensitive matching.
- Uses regex escaping for safer search queries.

### 8. Status Filtering
Supports filtering applications by:

- All Applications
- Applied
- In Progress
- Interview Scheduled
- Selected
- Rejected

Filters are synchronized with URL query parameters.

### 9. Error Handling and Feedback
- Loading indicators.
- Clear empty states for applications and search results.
- Inline form validation messages.
- Retry messages for API failures.
- Auto-dismissing success and error toast notifications.

### 10. Responsive Design
- Responsive layouts for desktop, tablet, and mobile.
- Collapsible dark slate-navy sidebar drawer on mobile devices.

---

## Technologies Used

| Layer | Technology |
|---|---|
| Frontend | React.js 18, Vite 6, JavaScript (ES6+), HTML5, CSS |
| Routing | React Router 7 |
| HTTP Client | Axios |
| Backend | Node.js, Express.js 4 |
| Database | MongoDB 7, Mongoose 8 |
| Environment Management | dotenv |
| API Configuration | CORS |
| Development Tools | Visual Studio Code, Git, GitHub |
| Optional Database Setup | Docker |
| AI Development Tool | Code0 VS Code Extension |

---

## Project Folder Structure

```text
job-application-tracker/
│
├── backend/
│   ├── config/
│   │   └── db.js
│   │
│   ├── controllers/
│   │   └── applicationController.js
│   │
│   ├── middleware/
│   │   ├── errorHandler.js
│   │   └── validateApplication.js
│   │
│   ├── models/
│   │   └── Application.js
│   │
│   ├── routes/
│   │   └── applicationRoutes.js
│   │
│   ├── .env.example
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ApplicationForm.jsx
│   │   │   ├── ApplicationModal.jsx
│   │   │   ├── ApplicationTable.jsx
│   │   │   ├── ConfirmModal.jsx
│   │   │   ├── Loader.jsx
│   │   │   ├── Notification.jsx
│   │   │   ├── Sidebar.jsx
│   │   │   ├── StatCard.jsx
│   │   │   └── StatusBadge.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── AddApplicationPage.jsx
│   │   │   ├── ApplicationsPage.jsx
│   │   │   ├── DashboardPage.jsx
│   │   │   └── EditApplicationPage.jsx
│   │   │
│   │   ├── services/
│   │   │   └── applicationService.js
│   │   │
│   │   ├── styles/
│   │   │   └── index.css
│   │   │
│   │   ├── utils/
│   │   │   └── constants.js
│   │   │
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── .env.example
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── docs/
│   └── screenshots/
│       ├── dashboard.png
│       ├── applications.png
│       ├── add-application.png
│       ├── application-details-modal.png
│       └── delete-confirmation-modal.png
│
├── .gitignore
├── docker-compose.yml
└── README.md
```

---

## Application Architecture

The application follows a three-layer MERN architecture.

```text
       React.js Frontend
       (Vite :5173)
              |
              | HTTP / JSON (Axios)
              |
              v
       Express.js REST API
          (Port :5000)
              |
              v
       Routes and Middleware
              |
              v
       Controllers
              |
              v
        Mongoose ODM
              |
              v
       MongoDB Database
       (job_tracker)
              |
              v
       applications Collection
```

### Architecture Explanation

- **Frontend:** React handles the user interface, navigation, forms, and application data presentation.
- **Backend:** Express.js handles API requests, validation, business logic, and error handling.
- **Database:** MongoDB stores application records, while Mongoose manages database operations.

### Important Implementation Details

**1. Route Ordering**

The `/stats` route is registered before the `/:id` route in `applicationRoutes.js`.

This prevents Express from interpreting `"stats"` as an application ID.

**2. Vite Development Proxy**

The frontend Vite configuration proxies `/api` requests to the backend running on port `5000`.

This allows frontend requests to use the same origin during local development.

---

## MongoDB Database Structure

- **Database Name:** `job_tracker`
- **Collection Name:** `applications`

### Application Schema

| Field | Data Type | Required | Default / Constraints |
|---|---|---|---|
| `_id` | ObjectId | Auto | MongoDB-generated ID |
| `companyName` | String | Yes | Trimmed, maximum 120 characters |
| `jobRole` | String | Yes | Trimmed, maximum 120 characters |
| `location` | String | No | `Not specified` |
| `applicationDate` | Date | Yes | `Date.now` |
| `status` | String | Yes | `Applied` |
| `jobDescription` | String | No | Maximum 5000 characters |
| `jobUrl` | String | No | Valid HTTP/HTTPS URL |
| `notes` | String | No | Maximum 3000 characters |
| `createdAt` | Date | Auto | Managed by Mongoose |
| `updatedAt` | Date | Auto | Managed by Mongoose |

### Allowed Application Statuses

- Applied
- In Progress
- Interview Scheduled
- Selected
- Rejected

### Database Indexes

The following indexes are configured:

- `{ companyName: 1, jobRole: 1 }`
- `{ status: 1 }`
- `{ applicationDate: -1 }`

---

## API Endpoint Documentation

**Base URL:** `http://localhost:5000/api`

| HTTP Method | Endpoint | Description | Status |
|---|---|---|---|
| GET | `/api/health` | Check API server status | 200 |
| GET | `/api/applications/stats` | Retrieve dashboard statistics | 200 |
| GET | `/api/applications` | Retrieve all applications | 200 |
| GET | `/api/applications/:id` | Retrieve a single application | 200 |
| POST | `/api/applications` | Create a new application | 201 |
| PUT | `/api/applications/:id` | Update an application | 200 |
| DELETE | `/api/applications/:id` | Delete an application | 200 |

### Query Parameters

The applications endpoint supports:

- `search` – Search by company name or job role.
- `status` – Filter applications by status.

Example:

```http
GET /api/applications?search=razorpay
GET /api/applications?status=Interview%20Scheduled
```

### Error Status Codes

| Status Code | Description |
|---|---|
| 400 | Invalid input, validation failure, malformed JSON, or invalid ObjectId |
| 403 | Request blocked by CORS policy |
| 404 | Application or API route not found |
| 500 | Unexpected server or database error |

### Sample API Responses

**1. GET /api/applications/stats**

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

**2. POST /api/applications – Request Body**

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

**3. POST /api/applications – Validation Error**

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

Before running the application, ensure you have installed:

- Node.js (v18 or above recommended)
- npm
- MongoDB (MongoDB Atlas, local MongoDB Community Server, or Docker)
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
cd job-application-tracker
```

### Step 2: Install Backend Dependencies

```bash
cd backend
npm install
```

### Step 3: Install Frontend Dependencies

Open another terminal or return to the project root:

```bash
cd frontend
npm install
```

---

## Environment Variable Configuration

### Backend Configuration

Create a `.env` file inside the `backend` folder.

Copy the following configuration:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/job_tracker
CLIENT_URL=http://localhost:5173,http://127.0.0.1:5173
NODE_ENV=development
```

If using MongoDB Atlas, replace `MONGO_URI` with your MongoDB Atlas connection string.

### Frontend Configuration

Create a `.env` file inside the `frontend` folder.

```env
VITE_API_BASE_URL=/api
```

**Important:** Never upload your actual `.env` files or MongoDB credentials to GitHub. Keep environment files excluded through `.gitignore`.

---

## Running the Application

### Step 1: Start MongoDB

If using Docker:

```bash
docker compose up -d
```

Alternatively, start your local MongoDB service or configure MongoDB Atlas in the backend `.env` file.

### Step 2: Start the Backend Server

Open a terminal:

```bash
cd backend
npm run dev
```

For production mode:

```bash
npm start
```

Expected output:

```text
MongoDB connected: 127.0.0.1/job_tracker
Server running on http://localhost:5000 (development)
```

### Step 3: Start the Frontend Server

Open a second terminal:

```bash
cd frontend
npm run dev
```

### Step 4: Open the Application

Visit the following URL in your browser:

```text
http://localhost:5173
```

The JobTrack application should now be running.

---

## Screenshots

### 1. Dashboard

Displays live application statistics, pipeline breakdown, and recent applications.

![Dashboard](docs/screenshots/dashboard.png)

### 2. Applications Table

Displays all job applications with search, filtering, and action options.

![Applications Table](docs/screenshots/applications.png)

### 3. Add Application Form

Displays the application form with input validation.

![Add Application](docs/screenshots/add-application.png)

### 4. Application Details Modal

Displays complete application information, including job description, URL, and notes.

![Application Details](docs/screenshots/application-details-modal.png)

### 5. Delete Confirmation Modal

Displays a confirmation dialog before deleting an application.

![Delete Confirmation](docs/screenshots/delete-confirmation-modal.png)

---

## Testing Information

### Backend API and Database Verification

All **15 automated API test checks** passed against MongoDB 7 using the `job_tracker.applications` collection.

| # | Test Case | Expected Result | Status |
|---|---|---|---|
| 1 | GET `/api/health` | 200 OK | Pass |
| 2 | GET `/api/applications/stats` with empty database | All counts 0 | Pass |
| 3 | POST with invalid fields | 400 + validation errors | Pass |
| 4 | Invalid ObjectId for GET, PUT, DELETE | 400 Bad Request | Pass |
| 5 | Nonexistent valid ObjectId | 404 Not Found | Pass |
| 6 | POST six records across statuses | 201 Created | Pass |
| 7 | GET all applications | 200 OK, six records | Pass |
| 8 | GET application by ID | Correct record returned | Pass |
| 9 | Dynamic search | Correct filtered results | Pass |
| 10 | Status filtering | Correct results and invalid filter rejection | Pass |
| 11 | PUT application | Updated fields persisted | Pass |
| 12 | DELETE application | Deleted record returns 404 on subsequent GET | Pass |
| 13 | GET dashboard statistics | Correct status counts | Pass |
| 14 | Malformed JSON request | 400 Bad Request | Pass |
| 15 | Unknown API route | 404 Not Found | Pass |

MongoDB collection verification confirmed that application documents store the expected fields, including `_id`, `companyName`, `jobRole`, `location`, `applicationDate`, `status`, `jobDescription`, `jobUrl`, `notes`, `createdAt`, and `updatedAt`.

### End-to-End Frontend UI Verification

The application was tested in a real browser at `1280 × 800` resolution against the Express backend and MongoDB database.

**Verification Results:**
- Zero console errors.
- Zero failed network requests.
- All major frontend workflows tested successfully.

The following scenarios were verified:

1. Dashboard loads all six dynamic statistics and recent applications.
2. Applications page displays records with search and status filtering.
3. Dynamic search correctly matches company names and handles empty results.
4. Status filtering works correctly and resets to all applications.
5. Add Application form displays inline validation messages.
6. New applications are saved successfully to MongoDB.
7. Application details modal displays all saved information.
8. Editing an application updates the database successfully.
9. Delete confirmation modal prevents accidental deletion.
10. Dashboard statistics update after application deletion.

---

## Known Limitations

- **Single-user workspace:** Authentication and multiple user accounts are not implemented.
- **No pagination:** All matching application records are currently returned in one table. Server-side pagination can be added as a future improvement.
- **No file attachments:** Resume and cover letter uploads are not supported. Users can store relevant links or notes instead.
- **No automated test runner:** Backend verification was performed using a Node.js HTTP test script and frontend end-to-end browser testing instead of Jest, Supertest, or Playwright test suites.

---

## Code0 AI Development Experience

Code0, a VS Code AI development extension, was used as a development assistance tool during the project.

| # | Development Activity | What Code0 Helped With | Independent Verification | Final Outcome |
|---|---|---|---|---|
| 1 | Backend Input Validation Review | Reviewed `backend/middleware/validateApplication.js` for potential edge cases and triggered its Security Reviewer agent. | Manually reviewed validation rules and tested API requests locally against MongoDB Atlas. | Confirmed that invalid requests are blocked and valid application records are saved successfully. |

---

## Future Enhancements

The following features can be considered for future versions:

- User authentication and authorization.
- Resume and cover letter attachments.
- Server-side pagination.
- Interview reminders and notifications.
- Export application records to CSV or Excel.
- Advanced dashboard analytics.

---

**Built with the MERN Stack – MongoDB, Express.js, React.js, and Node.js.**
