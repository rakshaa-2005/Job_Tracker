# JobTrack – Job Application Tracker

A full-stack, beginner-friendly **Job Application Tracker** built using the MERN Stack (MongoDB, Express.js, React.js, and Node.js).

JobTrack helps job seekers manage all their job applications in one organized workspace with live dashboard statistics, dynamic search, status filtering, form validation, application details, and confirmation-protected deletion.

---

## Table of Contents

1. [Project Description](#1-project-description)
2. [Problem Statement](#2-problem-statement)
3. [Features](#3-features)
4. [Technologies Used](#4-technologies-used)
5. [Project Folder Structure](#5-project-folder-structure)
6. [Application Architecture](#6-application-architecture)
7. [MongoDB Database Structure](#7-mongodb-database-structure)
8. [API Endpoint Documentation](#8-api-endpoint-documentation)
9. [Installation Instructions](#9-installation-instructions)
10. [Environment Variable Configuration](#10-environment-variable-configuration)
11. [Running the Application](#11-running-the-application)
12. [Screenshots](#12-screenshots)
13. [Testing Information](#13-testing-information)
14. [Known Limitations](#14-known-limitations)
15. [Code0 AI Development Experience](#15-code0-ai-development-experience)
16. [Future Enhancements](#16-future-enhancements)

---

## 1. Project Description

JobTrack provides a clean and responsive dashboard to record, monitor, and update job applications from initial submission through interview scheduling and final outcomes.

All application records and dashboard statistics are fetched dynamically from MongoDB through a validated Express.js REST API, without using hardcoded mock data.

## 2. Problem Statement

Job seekers applying through multiple platforms, such as company career pages, LinkedIn, referrals, and job portals, often maintain application details across scattered spreadsheets, notes apps, and email threads.

This makes it difficult to:

- Keep track of submitted applications.
- Remember interview schedules.
- Monitor application statuses.
- Maintain recruiter communication notes.
- Understand overall job search progress.

JobTrack solves this problem by centralizing application information in a single database-backed web application with dynamic search, status filtering, and live dashboard statistics.

## 3. Features

### 3.1 Dynamic Dashboard

- Displays six live statistics calculated using MongoDB aggregation:
  - Total Applications
  - Applied
  - In Progress
  - Interviews Scheduled
  - Selected
  - Rejected
- Displays a visual application pipeline breakdown.
- Shows the five most recently dated applications.
- Clicking a statistic card navigates directly to the corresponding filtered applications view.

### 3.2 Add Job Application

- Dedicated form to add new job applications.
- Client-side and server-side validation.
- Validates required fields, URL formats, and character limits.

### 3.3 View Applications

Responsive table displaying:

- Company Name
- Job Role
- Location
- Application Date
- Application Status
- Available Actions (View, Edit, Delete)

### 3.4 Application Details Modal

- Displays complete application information.
- Includes job description, clickable job posting URL, personal notes, application date, and last updated timestamp.

### 3.5 Edit Application

- Retrieves existing application details from MongoDB.
- Automatically populates the shared application form.
- Saves updates using the `PUT /api/applications/:id` endpoint.

### 3.6 Delete with Confirmation

- Displays a confirmation modal before deleting an application.
- Prevents accidental deletion.
- Deletes the record from MongoDB after confirmation.

### 3.7 Dynamic Search

- Debounced search with a 250 ms delay.
- Searches by company name or job role.
- Supports case-insensitive matching.
- Uses regex escaping for safer search queries.

### 3.8 Status Filtering

Supports filtering applications by:

- All Applications
- Applied
- In Progress
- Interview Scheduled
- Selected
- Rejected

Filters are synchronized with URL query parameters.

### 3.9 Error Handling and Feedback

- Loading indicators.
- Clear empty states for applications and search results.
- Inline form validation messages.
- Retry messages for API failures.
- Auto-dismissing success and error toast notifications.

### 3.10 Responsive Design

- Responsive layouts for desktop, tablet, and mobile.
- Collapsible dark slate-navy sidebar drawer on mobile devices.

## 4. Technologies Used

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

## 5. Project Folder Structure

The project follows a separate frontend and backend structure to maintain clean organization and separation of responsibilities.

```text
Job_Tracker/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── .env
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── assets/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env
│   ├── package.json
│   └── vite.config.js
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

*Note: This is a simplified folder structure. Refer to the repository for the complete implementation.*

## 6. Application Architecture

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

The `/stats` route is registered before the `/:id` route in `applicationRoutes.js` so Express does not treat `"stats"` as an application ID.

**2. Vite Development Proxy**

The frontend Vite configuration proxies `/api` requests to the backend running on port 5000, allowing seamless same-origin requests during local development.

## 7. MongoDB Database Structure

- **Database Name:** `job_tracker`
- **Collection Name:** `applications`

### Application Schema

| Field | Data Type | Required | Default / Constraints |
|---|---|---|---|
| `_id` | ObjectId | Auto | MongoDB-generated ID |
| `companyName` | String | Yes | Trimmed, maximum 120 characters |
| `jobRole` | String | Yes | Trimmed, maximum 120 characters |
| `location` | String | No | Not specified |
| `applicationDate` | Date | Yes | Date.now |
| `status` | String | Yes | Applied |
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

- `{ companyName: 1, jobRole: 1 }`
- `{ status: 1 }`
- `{ applicationDate: -1 }`

## 8. API Endpoint Documentation

**Base URL:** `http://localhost:5000/api`

### API Endpoints

| HTTP Method | Endpoint | Description | Status |
|---|---|---|---|
| GET | `/health` | Check API server status | 200 |
| GET | `/applications/stats` | Retrieve dashboard statistics | 200 |
| GET | `/applications` | Retrieve all applications | 200 |
| GET | `/applications/:id` | Retrieve a single application | 200 |
| POST | `/applications` | Create a new application | 201 |
| PUT | `/applications/:id` | Update an application | 200 |
| DELETE | `/applications/:id` | Delete an application | 200 |

### Query Parameters

The applications endpoint supports:

- `search` – Search by company name or job role.
- `status` – Filter applications by status.

**Examples:**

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

**1. GET `/api/applications/stats`**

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

**2. POST `/api/applications` – Request Body**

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

**3. POST `/api/applications` – Validation Error**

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

## 9. Installation Instructions

### Prerequisites

Before running the application, ensure you have installed:

- Node.js (v18 or above recommended).
- npm.
- MongoDB (MongoDB Atlas, local MongoDB Community Server, or Docker).
- Visual Studio Code.

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Job_Tracker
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

## 10. Environment Variable Configuration

### Backend Configuration

Create a `.env` file inside the `backend` folder:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/job_tracker
CLIENT_URL=http://localhost:5173,http://127.0.0.1:5173
NODE_ENV=development
```

If using MongoDB Atlas, replace `MONGO_URI` with your MongoDB Atlas connection string.

### Frontend Configuration

Create a `.env` file inside the `frontend` folder:

```env
VITE_API_BASE_URL=/api
```

**Important:** Never upload your actual `.env` files or MongoDB credentials to GitHub. Keep environment files excluded through `.gitignore`.

## 11. Running the Application

### Step 1: Start MongoDB

If using Docker:

```bash
docker compose up -d
```

Alternatively, start your local MongoDB service or configure MongoDB Atlas in `backend/.env`.

### Step 2: Start the Backend Server

```bash
cd backend
npm run dev
```

**Expected output:**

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

## 12. Screenshots

### Live Application Dashboard

<!-- Add your dashboard screenshot here -->

### Applications Management

<!-- Add your applications page screenshot here -->

### Add Job Application

<!-- Add your application form screenshot here -->

### Application Details

<!-- Add your application details screenshot here -->

*Replace the placeholders with actual screenshots from the application.*

## 13. Testing Information

### Backend API and Database Verification

All 15 automated API test checks passed against MongoDB using the `job_tracker.applications` collection.

| # | Test Case | Expected Result | Status |
|---|---|---|---|
| 1 | GET `/api/health` | 200 OK | Pass |
| 2 | GET statistics with empty database | All counts 0 | Pass |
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

### End-to-End Frontend UI Verification

The application was tested in a real browser at 1280 × 800 resolution against the Express backend and MongoDB database with zero console errors and zero failed network requests.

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

## 14. Known Limitations

- **Single-user workspace:** Authentication and multiple user accounts are not implemented.
- **No pagination:** All matching application records are currently returned in one table. Server-side pagination can be added as a future improvement.
- **No file attachments:** Resume and cover letter uploads are not supported. Users can store relevant links or notes instead.
- **No automated test runner:** Backend verification was performed using a Node.js HTTP test script and frontend end-to-end browser testing instead of Jest, Supertest, or Playwright test suites.

## 15. Code0 AI Development Experience

Code0, a VS Code AI development extension, was used during local development in Visual Studio Code to review backend logic, query handling, and frontend form validation.

| # | Development Activity | What Code0 Helped With | Independent Verification | Final Outcome |
|---|---|---|---|---|
| 1 | Backend Input Validation Review | Reviewed `backend/middleware/validateApplication.js` for edge cases, missing required fields, and status/URL validation rules, and ran its Security Reviewer check. | Manually inspected the middleware code and tested valid and invalid POST/PUT requests locally against MongoDB Atlas. | Confirmed malformed requests return 400 validation errors while valid records persist cleanly. |
| 2 | Backend Query & Sorting Review | Audited `backend/controllers/applicationController.js` (`getApplications`) for case-insensitive search regex escaping, status filtering, newest-first sorting, and empty-result handling. | Tested search queries, special characters, and status filters via GET `/api/applications` and verified filtered results in the UI. | Verified safe, accurate search and filtering behavior with clean empty-state responses. |
| 3 | Frontend Form UX & Accessibility Check | Reviewed `frontend/src/components/ApplicationForm.jsx` for label associations (`htmlFor`), required field indicators, URL format checks, and submit state feedback. | Tested form submission with empty fields, invalid URLs, and valid entries at `http://localhost:5173/add` and verified database persistence. | Confirmed accessible form controls, inline validation feedback, and smooth end-to-end submission. |

## 16. Future Enhancements

- User authentication and multi-user workspaces.
- Resume and cover letter file attachments.
- Server-side pagination for large application lists.
- Interview reminders and calendar notifications.
- Export application records to CSV or Excel.
- Advanced dashboard analytics and response-rate charts.

---

**Built with the MERN Stack – MongoDB, Express.js, React.js, and Node.js.**
